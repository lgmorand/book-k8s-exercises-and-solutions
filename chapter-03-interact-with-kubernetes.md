# Exercises: Interact with Kubernetes

These cumulative exercises use Bash (WSL 2 on Windows) and the reference toolchain (book, Chapter 2). Use a fresh lab cluster with no existing `hello-*` resources.

## Exercise 1 – Install kubectl and connect to a cluster

Install `kubectl` for your operating system. If you do not already have a cluster, create one with `kind`, then verify that `kubectl` can reach it.

### Solution

```bash
# Reuse the disposable cluster from the previous lab if it still exists.
# Otherwise create a new one:
# kind create cluster --name interact-lab --image kindest/node:v1.37.0@sha256:a1ed56cfb0e7b93589bdf97c8cd566405a265939e3620fc4f5de89adff580ae5

kubectl version
kubectl cluster-info
kubectl get nodes
```

> **Expected result**: both client and server versions are printed, the cluster endpoint is shown, and at least one node is in `Ready` state. If it still shows `NotReady`, repeat `kubectl get nodes` after a few seconds.

## Exercise 2 – Imperative commands

Use imperative commands to create a Deployment, expose it as a Service, and scale it to 3 replicas.

### Solution

```bash
# Create a Deployment
kubectl create deployment hello-imperative --image=nginx:1.30

# Verify it is running
kubectl get deployments
kubectl get pods

# Expose the Deployment
kubectl expose deployment hello-imperative --port=80 --type=ClusterIP

# Scale to 3 replicas
kubectl scale deployment hello-imperative --replicas=3

# Observe the new Pods appearing
kubectl get pods --watch
```

Stop the watch with **Ctrl+C** once the three Pods are ready, then inspect the Service:

```bash
kubectl get service hello-imperative
kubectl describe service hello-imperative
```

> **Observation**: you reach the result quickly, but nothing on disk records what you did. To recreate this setup you would have to remember every command - which is exactly the weakness the declarative approach solves.

## Exercise 3 – Declarative manifests

Recreate the same setup declaratively from a manifest, then change the replica count to `5` and re-apply.

### Solution

Write the following into `hello-declarative.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-declarative
spec:
  replicas: 3
  selector:
    matchLabels:
      app: hello-declarative
  template:
    metadata:
      labels:
        app: hello-declarative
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
  name: hello-declarative
spec:
  selector:
    app: hello-declarative
  ports:
    - port: 80
      targetPort: 80
  type: ClusterIP
```

```bash
kubectl apply -f hello-declarative.yaml
kubectl get deployments
kubectl get services
kubectl get pods

# Change replicas to 5 in the file, then apply again
kubectl apply -f hello-declarative.yaml
kubectl get pods
```

Pod creation is asynchronous. If the new Pods are not ready yet, repeat `kubectl get pods` after a few seconds.

> **Observation**: `kubectl apply` updated only the replica count without touching anything else. Running the command a third time with no changes produces no effect - this is idempotency in action.

## Exercise 4 – Compare the two approaches

Run the imperative create command for a resource that already exists, and compare it with the declarative apply.

### Solution

```bash
# This will fail because the Deployment already exists
kubectl create deployment hello-imperative --image=nginx:1.30

# This will succeed even though the resources already exist
kubectl apply -f hello-declarative.yaml
```

> **Expected result**: `kubectl create` returns an `AlreadyExists` error, while `kubectl apply` succeeds and reports the resources as `unchanged`; invalid updates or insufficient permissions can still make apply fail.

## Cleanup

```bash
kubectl delete deployment hello-imperative
kubectl delete service hello-imperative
kubectl delete -f hello-declarative.yaml
```

Only delete `interact-lab` if you created it for this lab and no longer need it. If you reused the earlier cluster, keep that cluster and its context. After deleting a separate lab cluster, select your retained context with `kubectl config use-context <context-name>` if needed.

```bash
kind delete cluster --name interact-lab
```
