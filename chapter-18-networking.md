# Exercises: Networking Deep Dive

These solutions form a cumulative lab in `packet-lab`. Use Bash. Core manifests use APIs available in 1.28+. For Exercise 3, use a cluster that enforces NetworkPolicy: a default kind cluster (kindnet, kind v0.24.0 or later) or the Calico v3.33.1 cluster (book, Chapter 21). Do not apply these examples in a namespace with unrelated workloads or policies.

## Exercise 1 – Trace Service routing from client to backend

Deploy a two-Pod test setup and a ClusterIP Service. Verify the routing pieces with `kubectl get pods -o wide`, `kubectl get svc`, and `kubectl get endpointslices`. Then run `curl` from a client Pod to the Service and observe endpoint selection by repeating requests.

### Solution

A ClusterIP Service points to ready backends discovered through EndpointSlices. Each backend writes its hostname (normally its Pod name) into the HTTP response, making backend selection observable.

```yaml
# backend.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  labels:
    app: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: echo
          image: busybox:1.36
          command: ["sh", "-c"]
          args:
            - mkdir -p /www; hostname > /www/index.html; exec httpd -f -p 8080 -h /www
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /
              port: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 8080
---
apiVersion: v1
kind: Pod
metadata:
  name: client
  labels:
    app: client
spec:
  containers:
    - name: curl
      image: curlimages/curl:8.12.1
      command: ["sh", "-c", "sleep 3600"]
```

```bash
kubectl create namespace packet-lab
kubectl apply -n packet-lab -f backend.yaml
kubectl rollout status -n packet-lab deployment/backend
kubectl wait -n packet-lab --for=condition=Ready pod/client --timeout=120s

kubectl get pods -n packet-lab -o wide
kubectl get svc -n packet-lab
kubectl get endpointslices -n packet-lab -l kubernetes.io/service-name=backend -o yaml

# Repeat the request and observe endpoint selection
for i in $(seq 1 12); do
  kubectl exec -n packet-lab client -- curl -fsS --max-time 3 http://backend
done
```

> **Expected result**: EndpointSlices contain two ready backend addresses on port 8080. Responses contain backend Pod names. Each curl invocation opens a new connection; a short random sample is not guaranteed to alternate or visit every backend. If one never answers, compare direct Pod-IP requests and EndpointSlice readiness.

## Exercise 2 – Validate DNS resolution behaviour

From a test Pod, resolve `kubernetes.default.svc.cluster.local`, then `kubernetes.default`, and inspect `/etc/resolv.conf`. Compare how the short name and the fully-qualified name resolve.

### Solution

The client resolver uses search domains and ndots to generate query names. CoreDNS answers the resulting queries; it does not expand the client's short name itself.

```bash
kubectl run dns-client -n packet-lab --image=busybox:1.36 --restart=Never --command -- sleep 3600
kubectl wait -n packet-lab --for=condition=Ready pod/dns-client --timeout=120s
kubectl exec -n packet-lab dns-client -- nslookup kubernetes.default.svc.cluster.local
kubectl exec -n packet-lab dns-client -- nc -zv -w3 kubernetes.default 443
kubectl exec -n packet-lab dns-client -- cat /etc/resolv.conf
```

> **Expected result**: on the reference ClusterFirst cluster with domain `cluster.local`, `nslookup` returns the ClusterIP of the `kubernetes` Service, and `nc` reports the same address as `open` on port 443.

`kubernetes.default` has one dot, fewer than `ndots:5`, so the resolver tries the search domains first: `kubernetes.default.packet-lab.svc.cluster.local` does not exist, then `kubernetes.default.svc.cluster.local` answers. BusyBox `nslookup` does not apply the search domains to a name that contains a dot and answers `NXDOMAIN`, which is why the short name is tested with `nc`. A NodeLocal DNSCache installation, dnsPolicy Default/None, or a custom cluster domain changes the resolver configuration.

## Exercise 3 – Gather evidence for a policy-blocked flow

Keep the running client from Exercise 1. Compare direct-IP requests before denial, after denial, after a targeted allow, and after deleting both policies. Keep backend readiness unchanged. A timeout by itself does not identify the failing layer.

### Solution

A NetworkPolicy that selects a Pod switches it to default-deny for the chosen policy types; connectivity only returns once an explicit `from`/`ports` rule re-opens the path, which is why the targeted allow policy restores the flow.

```yaml
# default-deny-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
```

```yaml
# allow-from-client.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-client
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: client
      ports:
        - protocol: TCP
          port: 8080
```

```bash
BACKEND_IP=$(kubectl get pods -n packet-lab -l app=backend -o jsonpath='{.items[0].status.podIP}')
# 1. Baseline
kubectl exec -n packet-lab client -- curl -fsS --max-time 3 "http://$BACKEND_IP:8080"
# 2. Denial
kubectl apply -n packet-lab -f default-deny-ingress.yaml
kubectl exec -n packet-lab client -- curl -fsS --max-time 3 "http://$BACKEND_IP:8080"
# 3. Targeted allow
kubectl apply -n packet-lab -f allow-from-client.yaml
kubectl get networkpolicies -n packet-lab
kubectl describe networkpolicy allow-from-client -n packet-lab
kubectl exec -n packet-lab client -- curl -fsS --max-time 3 "http://$BACKEND_IP:8080"
# 4. Remove the experiment's policies
kubectl delete -n packet-lab -f allow-from-client.yaml -f default-deny-ingress.yaml
kubectl exec -n packet-lab client -- curl -fsS --max-time 3 "http://$BACKEND_IP:8080"
```

> **Expected result after convergence**: success, failure, success, success. Policy application is asynchronous; repeat fresh connections until the new state is observable, and investigate if it never appears. The client is not egress-isolated here. For stronger drop-location evidence on the reference Calico iptables dataplane, compare filter-chain packet counters on the relevant Node (`iptables -t filter -nvL` with host privileges) while issuing requests. Do not equate every curl error with a CNI drop: a curl failure alone does not prove the drop location. Policy hooks and Service translation need not occur at the same point.

## Cleanup

```bash
kubectl delete namespace packet-lab --ignore-not-found
```
