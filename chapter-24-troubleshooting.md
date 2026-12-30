# Exercises: Troubleshooting Kubernetes

These exercises mirror the ones at the end of the Troubleshooting chapter. Each exercise restates the task, then provides a complete **Solution** you can compare against. You need a working cluster (kind, minikube, or Docker Desktop) with `kubectl` configured. Exercise 1 also benefits from the Metrics Server (book, Chapter 23) so `kubectl top` works. Use Bash and a fresh disposable context whose namespace is `default`, or add `-n default` consistently.

## Exercise 1 – Diagnose and fix an OOMKilled Pod

Deploy a container with a memory limit far below what it needs so it enters `CrashLoopBackOff`. Use `kubectl describe` to confirm the termination reason is `OOMKilled`, then raise the limit and verify the restarts stop.

### Solution

Create a Deployment with a memory footprint deliberately larger than its 32Mi limit. Python allocates and touches 150 MiB in the main process, making a container-limit OOM likely on the lab runtime; exact timings still depend on the kernel/runtime:

```yaml
# oom-demo.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: oom-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: oom-demo
  template:
    metadata:
      labels:
        app: oom-demo
    spec:
      containers:
        - name: allocator
          image: python:3.13.7-slim
          command: ["python", "-c"]
          args:
            - "import time; data = bytearray(150 * 1024 * 1024); time.sleep(3600)"
          resources:
            requests:
              memory: "32Mi"
            limits:
              memory: "32Mi"   # far below the 150M the container tries to use
```

```bash
kubectl apply -f oom-demo.yaml

# Watch it crash-loop
kubectl get pod -l app=oom-demo -w
# Observe several transitions, then stop the watch with Ctrl+C.
# NAME                        READY   STATUS             RESTARTS   AGE
# oom-demo-6d5f8c9b7c-x2k9p   0/1     OOMKilled          1          15s
# oom-demo-6d5f8c9b7c-x2k9p   0/1     CrashLoopBackOff   1          20s

# Confirm the cause
kubectl describe pod -l app=oom-demo | grep -A3 "Last State"
#     Last State:     Terminated
#       Reason:       OOMKilled
#       Exit Code:    137
```

Now raise the limit above the workload's real footprint with an imperative update:

```bash
kubectl set resources deployment/oom-demo \
  --limits=memory=256Mi --requests=memory=200Mi

kubectl rollout status deployment/oom-demo
kubectl get pod -l app=oom-demo
# NAME                        READY   STATUS    RESTARTS   AGE
# oom-demo-....               1/1     Running   0          25s
```

> **Why it works**: this lab deliberately exceeds the container's memory limit. The kernel kills the container's processes together (on cgroup v2 nodes), and the runtime should record `OOMKilled`. In other incidents a node-wide OOM is also possible, and 137 alone only proves SIGKILL. Raising the limit creates a new Pod; zero restarts there is not the old instance recovering. Observe it for longer than the original failure interval and use historical monitoring, not `top`, for dead-instance peaks.

The file `oom-demo.yaml` still describes the intentionally broken state. Update it to match the live requests and limits if you want to rebuild the repaired Deployment; reapplying the original file would restore the fault.

### Cleanup

```bash
kubectl delete deployment oom-demo
```

## Exercise 2 – Track down a bad ConfigMap value

Run an app that reads a value from a ConfigMap, deliberately set a wrong value, observe that the Pod is `Running` yet misbehaving, correct the value, and use `kubectl rollout restart` to make the change take effect. This HTTP echo server deliberately simplifies the same environment refresh mechanism as a stale `DATABASE_URL`: verify the fix through a **new** port-forward.

### Solution

Use `hashicorp/http-echo`, whose response text comes from an argument we source from a ConfigMap via an environment variable:

```yaml
# config-demo.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: echo-config
data:
  MESSAGE: "WRONG-VALUE"      # deliberately wrong to start
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: echo-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: echo-demo
  template:
    metadata:
      labels:
        app: echo-demo
    spec:
      containers:
        - name: echo
          image: hashicorp/http-echo:1.0.0
          args: ["-text=$(MESSAGE)", "-listen=:5678"]
          ports:
            - containerPort: 5678
          env:
            - name: MESSAGE
              valueFrom:
                configMapKeyRef:
                  name: echo-config
                  key: MESSAGE
```

```bash
kubectl apply -f config-demo.yaml
kubectl rollout status deployment/echo-demo

# The Pod is Running, but returns the wrong body
kubectl port-forward deployment/echo-demo 5678:5678
# Keep this terminal open; in a second terminal:
curl -fsS localhost:5678
# WRONG-VALUE

# Inspect the current ConfigMap source
kubectl get configmap echo-config -o jsonpath='{.data.MESSAGE}'; echo
# WRONG-VALUE
```

Fix the value and restart so the new env var is injected:

```bash
kubectl patch configmap echo-config \
  --type merge -p '{"data":{"MESSAGE":"hello-kubernetes"}}'

# Without this, the running Pod keeps the old value
kubectl rollout restart deployment/echo-demo
kubectl rollout status deployment/echo-demo

# In the forwarding terminal, stop the old process with Ctrl+C and restart:
kubectl port-forward deployment/echo-demo 5678:5678
# In the second terminal, after "Forwarding from ..." appears:
curl -fsS localhost:5678
# hello-kubernetes
```

> **Why it works**: environment variables sourced from a ConfigMap are resolved once, when the container starts. Editing the ConfigMap does not touch the running Pod - `kubectl rollout restart` creates new Pods that read the updated value at startup. This is why "I changed the config but nothing happened" is such a common trap.

The HTTP response shows the value used by this application; reading the ConfigMap alone only shows the current source. Update `config-demo.yaml` as well if you intend to recreate the repaired configuration. The original file deliberately contains the fault.

### Cleanup

```bash
# Stop the active port-forward with Ctrl+C in its terminal first.
kubectl delete deployment echo-demo
kubectl delete configmap echo-config
```

## Exercise 3 – Debug connectivity with an ephemeral container

Deploy a Service backed by zero replicas and inspect its EndpointSlices. Use an ephemeral `curlimages/curl:8.16.0` container to observe the connection failure, then scale up and repeat the HTTP request. A Service without endpoints can reject or time out depending on the dataplane.

### Solution

Deploy a client Pod, plus an nginx Deployment scaled to zero behind a Service:

```yaml
# connectivity-demo.yaml
apiVersion: v1
kind: Pod
metadata:
  name: client
  labels:
    app: client
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sleep", "3600"]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 0                 # start with no Pods behind the Service
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: nginx
          image: nginx:1.30
          ports:
            - containerPort: 80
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
      targetPort: 80
```

```bash
kubectl apply -f connectivity-demo.yaml
kubectl wait --for=condition=Ready pod/client --timeout=60s

# The Service exists but has no endpoints
kubectl get endpointslices -l kubernetes.io/service-name=backend -o yaml
# Expect no ready backend addresses.

# Attach an ephemeral debug container into the client Pod and test
kubectl debug -it client --image=curlimages/curl:8.16.0 --target=app -- \
  curl -v --connect-timeout 3 --max-time 5 http://backend
# Inspect "Host ... resolved" and the refusal/timeout message.
```

Scale the backend up so the Service gains an endpoint, then re-test:

```bash
kubectl scale deployment/backend --replicas=1
kubectl rollout status deployment/backend

kubectl get endpointslices -l kubernetes.io/service-name=backend -o yaml
# Wait until an endpoint has conditions.ready: true.

kubectl debug -it client --image=curlimages/curl:8.16.0 --target=app -- \
  curl -fsS --connect-timeout 3 --max-time 5 http://backend
# Expect the nginx welcome page.
```

> **Why it works**: with zero replicas this Service has no backend; its dataplane determines the failure response. After scale-up and readiness propagation, the same DNS name routes to nginx. This comparison tests Service connectivity, not the port-forward path. The Pod network namespace is shared; `--target` process-namespace sharing depends on runtime support. Ephemeral containers remain in the Pod's spec after exiting and are removed with the Pod.

### Cleanup

```bash
kubectl delete -f connectivity-demo.yaml
```
