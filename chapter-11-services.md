# Exercises: Services

These exercises mirror the ones at the end of the Services chapter. Each exercise restates the task, then provides a complete **Solution** you can compare against. You need a working cluster (kind, minikube, or Docker Desktop) with `kubectl` configured.

Use Bash, a disposable context with namespace `default`, and no conflicting `backend` names. The exercises are cumulative; outputs and Pod IPs are illustrative.

## Exercise 1 – Create a Deployment and a ClusterIP Service

Deploy `backend` with two replicas of `nginx:1.30.6` on port 80 and ClusterIP Service `backend-svc` mapping 80 to 80; wait for readiness before inspecting endpoints.

### Solution

```yaml
# app-with-service.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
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
        - name: web
          image: nginx:1.30.6
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
spec:
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

```bash
kubectl apply -f app-with-service.yaml
kubectl rollout status deployment/backend
kubectl get pods,svc
kubectl describe service backend-svc
kubectl get endpointslices -l kubernetes.io/service-name=backend-svc
```

> **Expected result**: the EndpointSlice lists 2 Pod IPs.

The Service selects ready Pods by `app: backend` in its own namespace. The control plane updates backend addresses asynchronously; repeat the query if it still shows an intermediate state. The legacy `kubectl get endpoints backend-svc` still works, but the Endpoints API is deprecated starting in Kubernetes 1.33 and kubectl prints a warning.

## Exercise 2 – Test service discovery from inside the cluster

Launch a temporary Pod to reach `backend-svc` through cluster DNS, both by its short name and by its fully-qualified domain name.

### Solution

```bash
kubectl run test-client --image=busybox:1.37.0 --rm -it --restart=Never -- \
  sh -c "wget -qO- http://backend-svc"
```

Also test the fully-qualified DNS name:

```bash
kubectl run test-client --image=busybox:1.37.0 --rm -it --restart=Never -- \
  sh -c "nslookup backend-svc.default.svc.cluster.local"
```

> **Expected result**: the wget command returns the nginx welcome page HTML; nslookup resolves to the ClusterIP.

Normal ClusterIP Services resolve to their virtual IP. Inside the same namespace use `backend-svc`; across namespaces, `backend-svc.default` also suffices, or use the FQDN shown above. `cluster.local` is configurable.

## Exercise 3 – Observe endpoint updates

Scale the `backend` Deployment down to 1 replica and back up to 3, watching the EndpointSlice track the change each time.

### Solution

```bash
kubectl scale deployment backend --replicas=1
kubectl rollout status deployment/backend
kubectl get endpointslices -l kubernetes.io/service-name=backend-svc

kubectl scale deployment backend --replicas=3
kubectl rollout status deployment/backend
kubectl get endpointslices -l kubernetes.io/service-name=backend-svc
```

> **Expected result**: after readiness and asynchronous endpoint reconciliation, EndpointSlices contain one ready address, then three; repeat queries rather than requiring the first query to show the final state.

The EndpointSlice is the live link between the Service and its Pods. As the Deployment adds or removes Pods, the EndpointSlice controller updates the list in real time, which is how the Service load-balances over a constantly changing set of backends without consumers ever needing to know individual Pod IPs.

## Exercise 4 – Create a NodePort Service

Create a NodePort Service named `backend-nodeport` on port 30080. Inspect its configuration and test a selected backend using `port-forward`. To test the actual NodePort path from the host, prepare the optional kind port mapping described below before creating the cluster.

### Solution

```yaml
# nodeport-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-nodeport
spec:
  selector:
    app: backend
  type: NodePort
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
```

```bash
kubectl apply -f nodeport-svc.yaml
kubectl get svc backend-nodeport

# Terminal 1: tests a selected backend, not the NodePort dataplane
kubectl port-forward svc/backend-nodeport 8080:80
# Terminal 2:
curl http://localhost:8080
```

> **Expected result**: the Service shows `80:30080/TCP`, and the `curl` returns the nginx welcome page.

A NodePort Service additionally exposes node port 30080. Port-forward bypasses Service dataplane routing and validates only a selected backend. For an actual kind NodePort test, create the cluster beforehand with node `extraPortMappings` from container port 30080 to host 8080 bound to `127.0.0.1`; then curl the mapped host port without a forward. See the complete mapped kind configuration (book, Chapter 12). Stop the diagnostic forward with Ctrl+C.

## Exercise 5 – Create a headless Service

Create a headless Service named `backend-headless` (with `clusterIP: None`) and verify that DNS resolves directly to the Pod IPs instead of a single virtual IP.

### Solution

```yaml
# headless-svc.yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-headless
spec:
  clusterIP: None
  selector:
    app: backend
  ports:
    - port: 80
```

```bash
kubectl apply -f headless-svc.yaml

kubectl run test-client --image=busybox:1.37.0 --rm -it --restart=Never -- \
  sh -c "nslookup backend-headless.default.svc.cluster.local"
```

> **Expected result**: DNS returns multiple A records-one per Pod IP-instead of a single ClusterIP.

Setting `clusterIP: None` makes the Service headless: Kubernetes allocates no virtual IP and performs no proxying. Instead, DNS returns one A record per backing Pod, letting the client discover and connect to individual Pods directly. This is the foundation for stateful workloads where each Pod needs a stable, individually addressable identity.

## Cleanup

```bash
kubectl delete deployment backend
kubectl delete service backend-svc backend-nodeport backend-headless
```
