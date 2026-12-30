# Exercises: Resource Management

These exercises mirror the ones at the end of the Resource Management chapter. Each exercise restates the task, then provides a complete **Solution** you can compare against. You need a working cluster (kind, minikube, or Docker Desktop) with `kubectl` configured. Exercises that read live consumption with `kubectl top` require the **Metrics Server** to be installed (`kubectl top nodes` should return values, not an error).

Use Bash and `default` in a disposable cluster with no conflicting names. The pinned Metrics Server prerequisite (book, Chapter 10) uses v0.9.2 on Kubernetes 1.34+; the VPA installation (book, Chapter 15) uses VPA 1.8.1. Do not run artificial CPU/OOM loads on shared production nodes. Outputs are illustrative.

## Exercise 1 – Compare requests vs limits behaviour

Create a Pod with a low CPU request and a higher CPU limit, then generate CPU load from inside the container. Before applying it, compare node allocatable CPU and already allocated requests using `kubectl describe node`; predict which nodes have sufficient requested capacity. Then observe placement, usage and throttling. Capacity is only one scheduling filter.

### Solution

```yaml
# burst-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: burst-pod
spec:
  containers:
    - name: stress
      image: busybox:1.37.0
      command: ["sh", "-c", "while :; do :; done & pid=$!; sleep 120; kill \"$pid\"; wait \"$pid\"; sleep 3600"]
      resources:
        requests:
          cpu: "100m"      # scheduler accounts for 0.1 vCPU
          memory: "16Mi"
        limits:
          cpu: "500m"      # container may burst up to 0.5 vCPU, then throttled
          memory: "32Mi"
```

```bash
kubectl apply -f burst-pod.yaml
kubectl wait pod/burst-pod --for=condition=Ready --timeout=120s
kubectl exec burst-pod -- cat /sys/fs/cgroup/cpu.stat
sleep 10
kubectl exec burst-pod -- cat /sys/fs/cgroup/cpu.stat
kubectl top pod burst-pod        # actual usage hovers near the 500m limit
kubectl describe pod burst-pod   # Requests: cpu 100m, Limits: cpu 500m
```

**Why:** CPU placement accounts for the `100m` request against allocatable capacity and other requests, not instantaneous `top` usage. Other filters still apply. The busy loop attempts to consume a core for two minutes, while the `500m` limit constrains CPU time. Compare the two `cpu.stat` samples: increasing throttling counters are evidence of throttling during the interval. `top` is a recent usage sample and may vary with node contention. If metrics arrive after the loop stops, delete and recreate the Pod to repeat the test.

## Exercise 2 – Trigger and diagnose an OOMKill safely

Run a test Pod that intentionally allocates memory beyond its limit, then collect the evidence with `kubectl get pod`, `kubectl describe pod`, and `kubectl get events --sort-by=.lastTimestamp | tail -n 20`. The expected result is a container terminated with an OOM-related reason and then restarted.

### Solution

```yaml
# oom-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-pod
spec:
  containers:
    - name: hog
      image: python:3.12.13-alpine3.23
      command: ["python", "-c", "import time; time.sleep(5); data = bytearray(128 * 1024 * 1024); time.sleep(3600)"]
      resources:
        requests:
          memory: "16Mi"
          cpu: "50m"
        limits:
          memory: "32Mi"   # bounded 128 MiB allocation intentionally exceeds this
          cpu: "250m"
```

Its bounded allocation is an intentional failure scenario, not a production image recommendation.

```bash
kubectl apply -f oom-pod.yaml
kubectl wait pod/oom-pod --for=condition=Ready --timeout=120s
kubectl get pod oom-pod
# STATUS eventually shows CrashLoopBackOff with restarts climbing
kubectl describe pod oom-pod | grep -A 4 "Last State"
# Last State: Terminated  Reason: OOMKilled
kubectl get pod oom-pod -o jsonpath='{range .status.containerStatuses[*]}{.name}{": "}{.lastState.terminated.reason}{"\n"}{end}'
kubectl get events --sort-by=.lastTimestamp | tail -n 20
```

**Why:** this bounded allocation exceeds the cgroup limit without relying on `/dev/shm` capacity (which might instead fail with "No space left on device"). After reclaim fails, the kernel kills the container; kubelet restarts it under `Always`. Inspect repeatedly until the last termination is visible. `OOMKilled` and increasing restarts are expected, not a guarantee that every runtime emits an OOM Event. On a cgroup v2 node, the kubelet sets `memory.oom.group`, so an OOM kill takes down every process in the container, not only the one that allocated the memory.

## Exercise 3 – Use VPA in Off mode for recommendations

Create a `VerticalPodAutoscaler` in `Off` mode targeting a Deployment. Run a bounded, representative workload, record its duration and request rate, then inspect the recommendations with `kubectl get vpa` and `kubectl describe vpa <name>`. Compare recommendations and observed CPU/memory before and after a deliberate manifest change. Do not infer production stability from a short sample or automatically treat a recommendation as a safe limit.

### Solution

```yaml
# web-deploy.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.30.6
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
```

```yaml
# vpa-off.yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: web-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  updatePolicy:
    updateMode: "Off"     # recommend only, never evict or resize Pods
```

```bash
kubectl apply -f web-deploy.yaml
kubectl rollout status deployment/web
kubectl apply -f vpa-off.yaml
# Wait for the VPA recommender to gather metrics
kubectl get vpa
kubectl describe vpa web-vpa | grep -A 8 "Recommendation"
kubectl get vpa web-vpa -o yaml
# Target: cpu <value>, memory <value> - copy these into web-deploy.yaml
```

**Why:** in `Off` mode the VPA's recommender observes real usage and publishes `Target`, `LowerBound`, and `UpperBound` values under `status.recommendation`, but the updater never acts - no Pod is evicted or resized. This makes it a safe, read-only way to right-size workloads: you copy the `Target` requests into your manifest yourself and redeploy on your own schedule, avoiding the disruption an automatic `Recreate` or `InPlaceOrRecreate` mode can cause. Note that VPA is an add-on (`autoscaling.k8s.io/v1`) and must be installed in the cluster before the CRD is available.

Before you copy the values, remember the recommender's default floors: at least 25m CPU and 250Mi memory per Pod (`--pod-recommendation-min-cpu-millicores` and `--pod-recommendation-min-memory-mb`). This small nginx uses only about 10Mi, so its 250Mi memory `Target` reflects the floor, not its real need. Compare with `kubectl top pod` first.

## Cleanup

```bash
kubectl delete pod burst-pod oom-pod --ignore-not-found
kubectl delete deployment web --ignore-not-found
kubectl delete vpa web-vpa --ignore-not-found
```

Use Ctrl+C for any watchers. Uninstall VPA or Metrics Server only if installed solely for this disposable lab, following the chapter's pinned cleanup; do not remove shared CRDs/webhooks.
