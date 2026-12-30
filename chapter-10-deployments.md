# Exercises: Deployments

These exercises mirror the ones at the end of the Deployments chapter. Each exercise restates the task, then provides a complete **Solution** you can compare against. You need a working cluster (kind, minikube, or Docker Desktop) with `kubectl` configured.

Use Bash in a disposable context with namespace `default` and no existing `web-app`. Exercise 6 uses a separate two-worker cluster. Outputs are illustrative. Exercise 4 requires the pinned Metrics Server prerequisite (book, Chapter 10); do not install a second copy.

## Exercise 1 – Create a Deployment

Create `web-app` with three replicas of `nginx:1.30.6`, a `100m` CPU request, port 80, readiness on `/`, and RollingUpdate with surge 1 / unavailable 0. Confirm `3/3` ready.

### Solution

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  labels:
    app: web-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: web
          image: nginx:1.30.6
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              memory: "128Mi"
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 3
            periodSeconds: 5
```

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/web-app
kubectl get deployments
kubectl get pods -l app=web-app
kubectl describe deployment web-app
```

> **Expected result**: 3 Pods running; the Deployment shows `3/3` ready.

A Deployment creates ReplicaSets, which create Pods; the scheduler assigns nodes. `maxUnavailable: 0` governs rollout decisions, not an absolute uptime guarantee against failures. Surge capacity, readiness, graceful termination, and application compatibility still matter.

## Exercise 2 – Perform a rolling update

Label the current revision, update `nginx:1.30.6` to `nginx:1.31.8`, label the new revision, wait for rollout, and inspect history.

### Solution

```bash
# Label the current revision (nginx 1.30.6)
kubectl annotate deployment/web-app kubernetes.io/change-cause="nginx 1.30.6" --overwrite

# Update the image, then label the new revision
kubectl set image deployment/web-app web=nginx:1.31.8
kubectl annotate deployment/web-app kubernetes.io/change-cause="Upgrade to nginx 1.31.8" --overwrite

# Watch the rollout progress
kubectl rollout status deployment/web-app

# Inspect the new ReplicaSet and the history
kubectl get rs -l app=web-app
kubectl rollout history deployment/web-app
```

> **Expected result**: a ReplicaSet for `nginx:1.31.8` scales up as the old one scales down, and the history shows two different messages:

```text
REVISION  CHANGE-CAUSE
1         nginx 1.30.6
2         Upgrade to nginx 1.31.8
```

`kubectl set image` mutates the Pod template, which triggers the Deployment controller to roll out a new ReplicaSet. The `kubernetes.io/change-cause` annotation populates the `CHANGE-CAUSE` column. The controller copies it to the **current** revision, so annotate **after** the template change: annotating before would relabel the old revision.

## Exercise 3 – Roll back a bad deployment

Simulate a bad image push by setting the image to a non-existent tag, observe the failed rollout, then roll back to the previous working version.

### Solution

```bash
# Deploy a non-existent image tag, and record it
kubectl set image deployment/web-app web=nginx:this-tag-does-not-exist
kubectl annotate deployment/web-app kubernetes.io/change-cause="Broken image tag" --overwrite

# Watch pods fail to pull the image
kubectl rollout status deployment/web-app --timeout=30s   # expected nonzero exit
kubectl get pods -l app=web-app             # ImagePullBackOff on new pods
kubectl rollout history deployment/web-app

# Roll back to the previous working version
kubectl rollout undo deployment/web-app
kubectl rollout status deployment/web-app
kubectl rollout history deployment/web-app
kubectl get pods -l app=web-app
```

> **Expected result**: the new Pods stay in `ImagePullBackOff` and the rollout stalls, but the old Pods keep serving; after `rollout undo`, the Deployment returns to the previous working image and reports ready again. The history shows revisions 1, 3 and 4: revision 2 reappears as revision 4, with its message.

`kubectl` may warn that the Deployment was managed with `kubectl apply`. A rollback changes the cluster, not `deployment.yaml`: a later `kubectl apply` would override it.

In this lab, with healthy old Pods, `maxUnavailable: 0` keeps them available while the bad image stalls progress. It does not protect against unrelated failures. Undo initiates reconciliation to the retained template; wait for rollout status before declaring recovery.

## Exercise 4 – Scale and configure the HPA

Scale the Deployment to 5 replicas imperatively, then create a HorizontalPodAutoscaler that targets 70% CPU utilisation between 2 and 8 replicas.

### Solution

```bash
kubectl scale deployment web-app --replicas=5
kubectl rollout status deployment/web-app
kubectl top pods -l app=web-app
kubectl get pods -l app=web-app
```

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-app
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

```bash
kubectl apply -f hpa.yaml
kubectl get hpa
kubectl describe hpa web-app-hpa
```

> **Expected result**: once metrics are available, HPA shows numeric utilisation; with sustained idle CPU it can gradually scale towards two replicas. Downscale stabilization (normally five minutes), missing samples, readiness, and policy affect timing.

CPU utilisation is usage divided by the CPU request, not by the limit. The `100m` request in Exercise 1 makes 70% equal to `70m` average CPU per Pod. Do not repeatedly apply a fixed replica count while HPA owns scaling.

To explore scale-up on a disposable cluster, run a bounded CPU loop in one web container in a separate terminal:

```bash
kubectl exec deployment/web-app -- sh -c 'timeout 120 sh -c "while :; do :; done"'
```

In another terminal, watch `kubectl get hpa web-app-hpa -w` and `kubectl get deployment web-app`. Predict whether the average CPU across all replicas will exceed the target; stop the watch with Ctrl+C. The bounded command exits with status 124 when `timeout` stops it. A scale-up is not guaranteed: samples, CPU contention, replica count and HPA policies affect the result. After the loop exits, observe whether utilization falls and, after the stabilization window, replicas decrease.

## Exercise 5 – Pause, update, and resume

Use `kubectl rollout pause` and `kubectl rollout resume` to batch two changes (a new image and a new environment variable) into a single rollout.

### Solution

```bash
# Stop Exercise 4's HPA so scaling does not obscure the template experiment
kubectl delete hpa web-app-hpa --ignore-not-found
kubectl rollout pause deployment/web-app

# Make two changes while paused
kubectl set image deployment/web-app web=nginx:1.30.6
kubectl set env deployment/web-app LOG_LEVEL=info

# No rollout has started yet
kubectl get deployment web-app -o jsonpath='{.spec.paused}{"\n"}'
kubectl get rs -l app=web-app

# Resume triggers a single rollout for both changes
kubectl rollout resume deployment/web-app
kubectl rollout status deployment/web-app
```

> **Expected result**: while paused, no new ReplicaSet is created and the running Pods are unchanged; after `resume`, both changes ship together in one coordinated rollout.

Pausing stops the Deployment controller from acting on template changes, so you can stack as many edits as you like without triggering a rollout per change. A single `resume` then reconciles everything at once, avoiding redundant ReplicaSet revisions and extra Pod churn.

## Exercise 6 – Test a disruption budget during maintenance

On a separate, disposable kind cluster with two workers, place two Ready replicas on different workers and give them a PDB requiring both to remain healthy. Predict the result of a `kubectl drain`, then check the PDB and Pod placement. Lower the budget to one required healthy replica and repeat. Can a replacement start while one worker is cordoned if the Pods require different nodes? Contrast an eviction with a Deployment rollout and a direct Pod deletion: which operations does the PDB actually constrain?

### Solution

This optional lab creates a separate, disposable kind cluster with two workers and requires more local capacity than the reference lab. Do not use a shared cluster. First confirm that `kind get clusters` does **not** list `pdb-lab`; choose another name and adjust the commands if it does. Save your existing context so you can restore it:

```bash
kubectl config current-context
PREVIOUS_CONTEXT=$(kubectl config current-context)
kind get clusters
```

Save this as `pdb-kind.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

Create the cluster only if the name is unused. If creation fails, stop and investigate rather than continuing against another cluster.

```bash
kind create cluster --name pdb-lab --config pdb-kind.yaml --image kindest/node:v1.37.0@sha256:a1ed56cfb0e7b93589bdf97c8cd566405a265939e3620fc4f5de89adff580ae5
kubectl --context kind-pdb-lab get nodes
```

Save this as `pdb-lab.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: maintenance-web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: maintenance-web
  template:
    metadata:
      labels:
        app: maintenance-web
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: maintenance-web
              topologyKey: kubernetes.io/hostname
      containers:
        - name: web
          image: nginx:1.30
          readinessProbe:
            httpGet:
              path: /
              port: 80
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: maintenance-web
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: maintenance-web
```

```bash
kubectl --context kind-pdb-lab apply -f pdb-lab.yaml
kubectl --context kind-pdb-lab get pods -l app=maintenance-web -o wide
kubectl --context kind-pdb-lab get pdb maintenance-web
```

Wait until both Pods are Ready on different workers and the PDB reports zero allowed disruptions. Predict what happens before draining the first worker:

```bash
kubectl --context kind-pdb-lab drain pdb-lab-worker --ignore-daemonsets --timeout=20s
kubectl --context kind-pdb-lab describe pdb maintenance-web
```

The drain should time out without evicting the healthy application Pod because the PDB requires both replicas. The worker remains cordoned even after the failed drain. Change the budget to one healthy replica, wait for the PDB to report one allowed disruption, and retry:

```bash
kubectl --context kind-pdb-lab patch pdb maintenance-web --type=merge -p '{"spec":{"minAvailable":1}}'
kubectl --context kind-pdb-lab get pdb maintenance-web
kubectl --context kind-pdb-lab drain pdb-lab-worker --ignore-daemonsets --timeout=20s
kubectl --context kind-pdb-lab get pods -l app=maintenance-web -o wide
```

The eviction can now proceed. The replacement cannot schedule while the first worker is cordoned: the other worker already has a matching Pod and required anti-affinity excludes it. Once the first worker is available again, uncordon it and observe the replacement become Ready:

```bash
kubectl --context kind-pdb-lab uncordon pdb-lab-worker
kubectl --context kind-pdb-lab get pods -l app=maintenance-web -o wide
```

A Deployment rollout follows its own update strategy rather than the PDB; a direct Pod deletion also bypasses the Eviction API. Neither is equivalent to the drain above.

When finished, delete **only** the cluster you created for this exercise and restore the context saved in the same shell:

```bash
kind delete cluster --name pdb-lab
kubectl config use-context "$PREVIOUS_CONTEXT"
```

## Cleanup

```bash
kubectl delete deployment web-app
kubectl delete hpa web-app-hpa --ignore-not-found
```

Do not uninstall shared Metrics Server here; follow the chapter's optional add-on cleanup only if you installed it solely for this lab.
