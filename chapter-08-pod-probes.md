# Exercises: Pod Probes

These cumulative exercises use Bash (WSL 2 on Windows), the reference cluster (book, Chapter 2), and the `default` Namespace with none of the lab's names in use. Stop each watch with **Ctrl+C** before continuing. The images require internet access from the node runtime. The Python server is a lab model, not a production service.

## Exercise 1 – Configure all three probe types

A web service runs on port 8080 and exposes three endpoints:

- `/healthz` for process liveness
- `/ready` for traffic readiness
- `/startup` for initialisation completion

Start from [the probe-free server](probe-starter.yaml), then configure the probes:

- Startup: tolerate up to 5 minutes (`failureThreshold: 30`, `periodSeconds: 10`)
- Readiness: check every 5 seconds
- Liveness: check every 15 seconds

Then explain what Kubernetes does when each probe fails.

### Solution

```yaml
# probed-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: probed-app
  labels:
    app: probed-app
spec:
  containers:
    - name: web
      image: python:3.13.7-slim
      command: ["python", "-u", "-c"]
      args:
        - |
          import os
          import time
          from http.server import BaseHTTPRequestHandler, HTTPServer
          started = time.monotonic()
          class Handler(BaseHTTPRequestHandler):
              def do_GET(self):
                  booted = time.monotonic() - started >= 15
                  if self.path == "/startup":
                      ok = booted
                  elif self.path == "/ready":
                      ok = booted and not os.path.exists("/tmp/not-ready")
                  elif self.path == "/healthz":
                      ok = not os.path.exists("/tmp/not-live")
                  else:
                      self.send_response(404)
                      self.end_headers()
                      return
                  self.send_response(200 if ok else 503)
                  self.end_headers()
                  self.wfile.write(b"ok\n" if ok else b"unavailable\n")
          HTTPServer(("0.0.0.0", 8080), Handler).serve_forever()
      ports:
        - containerPort: 8080
      resources:
        requests:
          cpu: "200m"
          memory: "256Mi"
        limits:
          cpu: "500m"
          memory: "512Mi"
      startupProbe:
        httpGet:
          path: /startup
          port: 8080
        failureThreshold: 30
        periodSeconds: 10
      readinessProbe:
        httpGet:
          path: /ready
          port: 8080
        periodSeconds: 5
        failureThreshold: 3
      livenessProbe:
        httpGet:
          path: /healthz
          port: 8080
        periodSeconds: 15
        failureThreshold: 3
```

```bash
kubectl apply -f probed-pod.yaml
kubectl wait --for=condition=Ready pod/probed-app --timeout=360s
kubectl exec probed-app -- touch /tmp/not-ready
kubectl wait --for=condition=Ready=false pod/probed-app --timeout=60s
kubectl get pod probed-app # restart count should not change
kubectl exec probed-app -- rm /tmp/not-ready
kubectl wait --for=condition=Ready pod/probed-app --timeout=60s
kubectl exec probed-app -- touch /tmp/not-live
kubectl get pod probed-app -w
```

Stop the watch after `RESTARTS` increases. The restarted container has a new writable layer, so `/tmp/not-live` disappears and startup runs again. Inspect `kubectl describe pod probed-app` and `kubectl logs probed-app --previous`. Exact timing includes thresholds, termination grace, and backoff; a container restart does not change the Pod UID. This model exercises the probe signals; it does not simulate a real database.

> **Expected result**: startup failure restarts the affected container after its threshold window; readiness failure makes the Pod ineligible for normal Service routing without restart; liveness failure restarts the affected container.

The three probes answer three distinct questions: *has the app finished starting?* (startup), *can it serve traffic right now?* (readiness), and *is the process still healthy?* (liveness). Separating them prevents a slow start from being mistaken for a crash, and prevents a temporary unreadiness from triggering an unnecessary restart.

## Exercise 2 – Service impact of readiness

Deploy a Service selecting `app: probe-lab` and two Pods with that label:

- Pod A runs `nginx:1.30` (which listens on port 80) with a TCP readiness probe on port 80 → succeeds.
- Pod B runs the same image but its HTTP readiness probe targets a path that does not exist → fails.

Verify that only Pod A is a **ready** Service backend. Pod B can remain in EndpointSlice with `ready: false`. Then recreate B with corrected readiness and verify both become ready.

### Solution

```yaml
# probe-lab.yaml
apiVersion: v1
kind: Service
metadata:
  name: probe-lab-svc
spec:
  selector:
    app: probe-lab
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: v1
kind: Pod
metadata:
  name: probe-lab-a
  labels:
    app: probe-lab
spec:
  containers:
    - name: app
      image: nginx:1.30
      ports:
        - containerPort: 80
      readinessProbe:
        tcpSocket:
          port: 80
        periodSeconds: 5
---
apiVersion: v1
kind: Pod
metadata:
  name: probe-lab-b
  labels:
    app: probe-lab
spec:
  containers:
    - name: app
      image: nginx:1.30
      ports:
        - containerPort: 80
      readinessProbe:
        httpGet:
          path: /this-path-does-not-exist
          port: 80
        periodSeconds: 5
```

```bash
kubectl apply -f probe-lab.yaml
kubectl wait --for=condition=Ready pod/probe-lab-a --timeout=120s
kubectl get pods -l app=probe-lab -w
kubectl get endpointslices -l kubernetes.io/service-name=probe-lab-svc -o yaml
```

After stopping the watch, change B's readiness path to `/` in `probe-lab.yaml`. Probe fields are immutable on an existing bare Pod; delete and recreate B, not just re-apply:

```bash
kubectl delete pod probe-lab-b
kubectl apply -f probe-lab.yaml
kubectl wait --for=condition=Ready pod/probe-lab-b --timeout=120s
kubectl get endpointslices -l kubernetes.io/service-name=probe-lab-svc -o yaml
```

> **Expected result**: initially only A has `ready: true`; after propagation, both do. In legacy Endpoints (deprecated in 1.33), B can initially appear in `notReadyAddresses`.

Readiness is the gate between a Pod and the Service it backs. A Pod can be `Running` yet still excluded from traffic because its readiness probe is failing - which is exactly what protects clients from being routed to an instance that cannot serve requests.

## Exercise 3 – Identify and fix a probe anti-pattern

A team configured liveness to call `/ready`, and `/ready` returns failure whenever an external database is unavailable. During a brief database outage, all Pods restart repeatedly.

1. Explain why this is an anti-pattern.
2. Propose a corrected probe strategy.
3. Provide a corrected manifest fragment.

### Solution

Why this is an anti-pattern:

- Liveness should detect unrecoverable process failure, not temporary external dependency issues.
- Using dependency-aware readiness as liveness causes restart storms and can worsen outages.

Correct strategy:

- Keep dependency checks in readiness.
- Make liveness check only local process health.
- Add a startup probe for slow initialisation if needed.

```yaml
startupProbe:
  httpGet:
    path: /startup
    port: 8080
  periodSeconds: 10
  failureThreshold: 30

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  periodSeconds: 5
  failureThreshold: 2

livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  periodSeconds: 10
  failureThreshold: 3
```

> **Expected result**: during the database outage, backends become unready without restarting. They can remain present in EndpointSlice with `ready: false`. If every backend is unready, frontend requests can still fail; when the dependency recovers, readiness can recover without restart backoff. Readiness alone does not repair the database.

The root cause is conflating two different signals. Liveness asks "is this process broken beyond repair?" while readiness asks "can this process serve traffic right now?". A missing database makes a Pod temporarily unready, not permanently broken, so only readiness should reflect it.

## Cleanup

```bash
kubectl delete pod probed-app probe-lab-a probe-lab-b --ignore-not-found
kubectl delete svc probe-lab-svc --ignore-not-found
```
