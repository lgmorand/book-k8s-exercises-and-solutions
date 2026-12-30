# Exercises: ReplicaSets

These cumulative exercises use Bash (WSL 2 on Windows), a disposable reference cluster (book, Chapter 2), and the `default` Namespace with no existing `web-rs` or unrelated `app=web` Pods. Stop watches with **Ctrl+C**.

## Exercise 1 – Create a ReplicaSet and inspect it

Create a ReplicaSet named `web-rs` that maintains 3 replicas of `nginx:1.30` exposing port 80, selected by the label `app: web`. Apply it and confirm that three Pods are running and owned by the ReplicaSet.

### Solution

```yaml
# replicaset.yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web-rs
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:1.30
          ports:
            - containerPort: 80
```

```bash
kubectl apply -f replicaset.yaml
kubectl wait --for=jsonpath='{.status.replicas}'=3 rs/web-rs --timeout=120s
kubectl wait --for=condition=Ready pod -l app=web --timeout=120s
kubectl get rs web-rs
kubectl describe rs web-rs
kubectl get pods -l app=web
```

> **Expected result**: 3 Pods in `Running` state, all owned by `web-rs`. The `ownerReferences` field on each Pod (`kubectl get pod <name> -o jsonpath='{.metadata.ownerReferences[0].name}'`) returns `web-rs`.

## Exercise 2 – Observe self-healing

Delete one of the Pods managed by the ReplicaSet and watch it get replaced automatically.

### Solution

```bash
# Get the name of one pod
POD=$(kubectl get pods -l app=web -o jsonpath='{.items[0].metadata.name}')
echo "Deleting $POD"

# Delete it and watch the ReplicaSet recreate it
kubectl delete pod $POD
kubectl get pods -l app=web -w
```

> **Expected result**: the controller creates a replacement asynchronously and the scheduler places it. It eventually becomes Ready if scheduling and pulls succeed; no exact delay is guaranteed. A container crash alone normally causes kubelet to restart it within the same Pod.

## Exercise 3 – Scale the ReplicaSet

Scale up to 5 replicas imperatively, then back down to 2 declaratively.

### Solution

```bash
# Scale up imperatively
kubectl scale rs web-rs --replicas=5
kubectl get pods -l app=web

# Scale down declaratively: edit replicaset.yaml, set replicas: 2, then:
kubectl apply -f replicaset.yaml
kubectl get rs web-rs
kubectl get pods -l app=web
```

> **Expected result**: the replica count follows whichever value was applied last. Both the imperative `scale` command and the declarative `apply` update `spec.replicas`; the controller reconciles the Pod count accordingly.

## Exercise 4 – Understand label adoption

Create a standalone Pod with the same label as the ReplicaSet selector and observe what happens.

### Solution

```yaml
# stray-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: stray-pod
  labels:
    app: web          # same label as the ReplicaSet selector!
spec:
  containers:
    - name: web
      image: nginx:1.30
```

```bash
# Make sure the ReplicaSet is at 3 replicas first
kubectl scale rs web-rs --replicas=3
kubectl wait --for=jsonpath='{.status.replicas}'=3 rs/web-rs --timeout=120s
kubectl wait --for=condition=Ready pod -l app=web --timeout=120s

# Create the stray pod
kubectl apply -f stray-pod.yaml

# Watch what happens to the total pod count
kubectl get pods -l app=web -w
```

> **Expected result**: a matching Pod in the same Namespace with no other controller owner is eligible for adoption. The controller asynchronously reduces excess replicas using scale-down criteria; it can remove `stray-pod` or another replica. Do not assume that the manually created Pod will survive or that every transient count will be observable.

## Cleanup

```bash
kubectl delete rs web-rs
kubectl delete pod stray-pod --ignore-not-found
```
