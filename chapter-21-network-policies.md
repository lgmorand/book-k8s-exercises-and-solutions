# Exercises: Network Policies

These solutions form a cumulative lab in the dedicated netpol-test namespace. First follow the NetworkPolicy-capable cluster setup (book, Chapter 21): Bash, kind v0.33.0, Kubernetes v1.37.0, kubectl v1.37.0, and **Calico v3.33.1**, with a non-overlapping Pod subnet. Core NetworkPolicy APIs work on 1.28+ with a CNI version appropriate to that server. Connectivity-only Flannel does not enforce these policies. Task and Solution blocks are not meant to be run twice.

## Exercise 1 – Deploy a test environment

Before applying any NetworkPolicies, set up a simple test environment with a web server Pod and a client Pod in a dedicated `netpol-test` namespace. Confirm that unrestricted communication works as expected - this is the baseline you will measure against as you apply policies.

### Solution

```bash
# Create the namespace
kubectl create namespace netpol-test

# Deploy a web server and a client pod
kubectl run web --image=nginx:1.30 --restart=Never --labels="app=web" -n netpol-test
kubectl run client --image=curlimages/curl:8.12.1 --restart=Never --labels="app=client" -n netpol-test \
  --command -- sleep 3600
kubectl run dns-client --image=busybox:1.36 --restart=Never --labels="app=client" -n netpol-test \
  --command -- sleep 3600
kubectl expose pod web -n netpol-test --name=web --port=80 --target-port=80
kubectl wait -n netpol-test --for=condition=Ready pod/web pod/client pod/dns-client --timeout=120s

# Verify free communication (should succeed before any policy)
WEB_IP=$(kubectl get pod web -n netpol-test -o jsonpath='{.status.podIP}')
kubectl exec -n netpol-test client -- curl -fsS --max-time 3 "http://$WEB_IP"
kubectl exec -n netpol-test dns-client -- nslookup web.netpol-test.svc.cluster.local
```

> **Expected result**: curl returns the nginx welcome page and DNS resolves the web Service. Stop here if the baseline fails: policy tests cannot distinguish denial from a server, CNI, or DNS that never worked. No standard NetworkPolicy selects these fresh Pods yet; other cluster-wide policy or infrastructure can still constrain traffic.

## Exercise 2 – Apply a default-deny policy

Apply a bidirectional deny-all, then compare fresh direct-IP HTTP and DNS attempts. This policy contributes no allowed flows; it does not override any other selecting allow policy. The namespace is fresh so there are none.

### Solution

Save as `netpol-deny.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: netpol-test
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

```bash
kubectl apply -f netpol-deny.yaml
kubectl exec -n netpol-test client -- curl -fsS --max-time 3 "http://$WEB_IP"
kubectl exec -n netpol-test dns-client -- nslookup web.netpol-test.svc.cluster.local
```

> **Expected result after convergence**: HTTP fails and DNS receives no useful answer. The Pods should remain Ready. An empty podSelector selects every Pod and both policyTypes isolate both directions independently. Standard NetworkPolicy does not promise to filter every protocol or all Node/hostNetwork traffic; existing connections may behave differently by CNI. Repeat new connections after changes rather than reusing a keep-alive connection.

## Exercise 3 – Selectively allow traffic

With the deny-all policy in place, add targeted policies to re-open only the necessary traffic paths: allow the `client` Pod to initiate connections to the `web` Pod on port 80, and allow DNS egress so hostname resolution continues to work. The connectivity test should pass again after these policies are applied. A direct-IP HTTP test alone never demonstrates DNS. Then run a negative test from an `outsider` Pod, remove the policies, and test again (see the additional check below).

### Solution

Save as `netpol-allow.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-client-to-web
  namespace: netpol-test
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: client
      ports:
        - port: 80
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-client-egress
  namespace: netpol-test
spec:
  podSelector:
    matchLabels:
      app: client
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: web
      ports:
        - port: 80
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - port: 53
          protocol: UDP
        - port: 53
          protocol: TCP
```

```bash
kubectl apply -f netpol-allow.yaml
kubectl exec -n netpol-test client -- curl -fsS --max-time 3 "http://$WEB_IP"
kubectl exec -n netpol-test dns-client -- nslookup web.netpol-test.svc.cluster.local
kubectl exec -n netpol-test client -- curl -fsS --max-time 3 http://web.netpol-test.svc.cluster.local
```

> **Expected result**: direct-IP HTTP, DNS, and Service-name HTTP succeed after convergence. Because both ends are isolated, the destination ingress and source egress rules must both permit TCP/80. Replies to an allowed connection are implicit, not a new egress connection requiring another rule.

The DNS peer combines namespaceSelector and podSelector in one item (AND), selecting kube-dns Pods in kube-system. This matches the reference ClusterFirst setup, not every resolver configuration. With NodeLocal DNSCache inspect /etc/resolv.conf and the CNI's documented handling of the observed resolver IP. A ports-only DNS rule instead permits any destination on 53 and is broader. Service NAT and external ipBlock rules must be tested against the address seen at enforcement.

### Additional check – Additivity and peers

With the Exercise 3 policies applied, create an unmatched source and verify denial:

```bash
kubectl run outsider -n netpol-test --image=curlimages/curl:8.12.1 --restart=Never \
  --labels=app=outsider --command -- sleep 3600
kubectl wait -n netpol-test --for=condition=Ready pod/outsider --timeout=120s
kubectl exec -n netpol-test outsider -- curl -fsS --max-time 3 "http://$WEB_IP"
kubectl get networkpolicies -n netpol-test
kubectl delete -f netpol-allow.yaml -f netpol-deny.yaml
kubectl exec -n netpol-test outsider -- curl -fsS --max-time 3 "http://$WEB_IP"
```

Expect failure while isolation applies, then success after removing both policies. This before/after control is stronger than labelling an arbitrary curl timeout “a CNI drop”. Policy updates are asynchronous; inspect backend readiness and CNI logs/counters if observations do not converge.

Adding another policy permitting the same peer on TCP/8080 would union that permission with TCP/80, not replace it. Removing the first allow policy is required to remove its permission (unless another selecting rule still grants it). A meaningful port test also needs an actual listener on each tested port.

For an observable endPort test, run the chapter's separate port-range lab (book, Chapter 21). Its two real listeners on 5005 and 5011 both work initially; a 5000–5010 policy leaves only 5005 reachable, and deletion restores 5011. This tests workload destination ports, not NodePort firewall configuration.

## Exercise 4 – Override a NetworkPolicy with a ClusterNetworkPolicy

Your platform team wants to forbid `client` from reaching `web`, even though the namespace allows it. Do it with a ClusterNetworkPolicy (book, Chapter 21) in the `Admin` tier, then hand the decision back to the namespace with `Pass`.

### Solution

Save as `protect-web.yaml`:

```yaml
apiVersion: policy.networking.k8s.io/v1alpha2
kind: ClusterNetworkPolicy
metadata:
  name: protect-web
spec:
  tier: Admin
  priority: 10
  subject:
    pods:
      namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: netpol-test
      podSelector:
        matchLabels:
          app: web
  ingress:
    - name: block-client
      action: Deny
      from:
        - pods:
            namespaceSelector:
              matchLabels:
                kubernetes.io/metadata.name: netpol-test
            podSelector:
              matchLabels:
                app: client
```

Restore the policies removed in the previous step, then apply the guardrail (same shell, so `WEB_IP` is still set):

```bash
kubectl apply -f netpol-deny.yaml -f netpol-allow.yaml
kubectl apply -f protect-web.yaml
kubectl exec -n netpol-test client -- curl -fsS --max-time 3 "http://$WEB_IP"
```

The request times out. Now change `action: Deny` to `action: Pass` in `protect-web.yaml`:

```bash
kubectl apply -f protect-web.yaml
kubectl get clusternetworkpolicies
kubectl exec -n netpol-test client -- curl -fsS --max-time 3 "http://$WEB_IP"
```

The request succeeds because `Pass` lets the NetworkPolicy tier decide, and `allow-client-to-web` permits the traffic. The first attempt timed out because the Admin-tier `Deny` wins over `allow-client-to-web`. `Pass` is not `Accept`: without that allow rule, `deny-all` would still block the traffic.

## Cleanup

```bash
kubectl delete clusternetworkpolicy protect-web --ignore-not-found
kubectl delete namespace netpol-test --ignore-not-found
```

## Recap

You practiced:

- establishing a baseline by confirming Kubernetes defaults to allow-all Pod-to-Pod traffic;
- applying namespace-wide isolation independently in both directions, subject to other allow rules and API limits;
- re-opening a single `client → web` path with paired ingress and egress rules, and remembering to allow DNS egress on port 53 so hostname resolution keeps working;
- overriding a namespace's policies with an Admin-tier ClusterNetworkPolicy, and handing the decision back with `Pass`.
