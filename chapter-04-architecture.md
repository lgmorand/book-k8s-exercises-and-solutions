# Exercises: Kubernetes Architecture Deep Dive

These cumulative exercises use Bash (WSL 2 on Windows), the reference cluster (book, Chapter 2), and the `default` Namespace with no resources bearing the lab's names.

## Exercise 1 – Explore the control plane components

Inspect the control-plane Pods in the `kube-system` Namespace and read the API server's command-line flags. This requires a kind/kubeadm-style cluster and permissions to view those Pods; a managed service can hide its control plane.

### Solution

```bash
kubectl get pods -n kube-system
kubectl get pods -n kube-system -o wide  # show which node each component runs on

# Find the API server pod name
kubectl get pod -n kube-system -l component=kube-apiserver

# Describe it to see flags like --authorization-mode and --enable-admission-plugins.
kubectl describe pod -n kube-system -l component=kube-apiserver
```

> **Expected result**: on a kubeadm/kind cluster you see static Pods such as `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, and `etcd`. The API server's `command` lists the flags that configure authentication, authorization, and admission control.

## Exercise 2 – Inspect the Kubernetes object model

Generate a Pod manifest with a client-side dry run, then create the Pod and read the `status` section that Kubernetes fills in.

### Solution

```bash
kubectl run inspect-me --image=nginx:1.30 --dry-run=client -o yaml

kubectl run inspect-me --image=nginx:1.30
kubectl wait --for=condition=Ready pod/inspect-me --timeout=120s
kubectl get pod inspect-me -o yaml
```

> **Expected result**: the dry run prints the desired `spec` without creating anything. After creation, the `status` block is populated by the system with fields such as `phase`, `podIP`, `startTime`, `containerStatuses`, and `conditions` - the observed state the controllers reconcile toward the spec.

## Exercise 3 – Understand labels and selectors

Apply labels to several Pods and use selectors to filter them.

### Solution

```bash
# Create pods with labels
kubectl run frontend --image=nginx:1.30 --labels="app=myapp,tier=frontend"
kubectl run backend --image=nginx:1.30 --labels="app=myapp,tier=backend"
kubectl run db --image=nginx:1.30 --labels="app=myapp,tier=database"

# List all pods for the application
kubectl get pods -l app=myapp

# List only frontend pods
kubectl get pods -l tier=frontend

# Exclude database tier
kubectl get pods -l 'tier notin (database)'

# Show labels in the output
kubectl get pods --show-labels
```

> **Expected result**: equality selectors (`tier=frontend`) and set-based selectors (`tier notin (database)`) filter the Pod list. Labels and selectors are the loose-coupling mechanism that lets controllers and Services find the objects they manage. A `notin` selector also matches Pods that have no `tier` label at all, so `inspect-me` from Exercise 2 appears with `frontend` and `backend`.

## Exercise 4 – Trace owner references

Deploy a Deployment and follow the ownership chain Deployment → ReplicaSet → Pod.

### Solution

```bash
kubectl create deployment trace-demo --image=nginx:1.30 --replicas=1
kubectl rollout status deployment/trace-demo

# Find the ReplicaSet owned by the Deployment
kubectl get rs -l app=trace-demo -o jsonpath='{.items[0].metadata.ownerReferences}'

# Find the Pod owned by the ReplicaSet
POD=$(kubectl get pod -l app=trace-demo -o jsonpath='{.items[0].metadata.name}')
kubectl get pod $POD -o jsonpath='{.metadata.ownerReferences}'
```

> **Expected result**: the ReplicaSet's `ownerReferences` points to the Deployment, and the Pod's points to the ReplicaSet. This chain is what drives cascade (garbage-collection) deletion: removing the Deployment removes the ReplicaSet, which removes the Pods.

## Exercise 5 – Observe the reconciliation loop

Scale a Deployment, then normally delete a Pod and watch the controller restore the desired count.

### Solution

```bash
# Scale a deployment to 3 replicas
kubectl scale deployment trace-demo --replicas=3
kubectl rollout status deployment/trace-demo

# In one terminal, watch pods
kubectl get pods -l app=trace-demo -w

# In another terminal, delete a pod and watch it get replaced
POD=$(kubectl get pod -l app=trace-demo -o jsonpath='{.items[0].metadata.name}')
kubectl delete pod "$POD"
kubectl rollout status deployment/trace-demo
```

The controller asynchronously creates the replacement, with a different name and UID, and the scheduler then places it on a node.

> **Expected result**: a new Pod with a different UID eventually restores the replica count if scheduling and image pulls succeed. Stop the watch with **Ctrl+C**. Reconciliation is asynchronous; there is no guaranteed replacement delay. Forced API deletion would not confirm that the old process had stopped.

## Cleanup

```bash
kubectl delete pod inspect-me frontend backend db --ignore-not-found
kubectl delete deployment trace-demo --ignore-not-found
```
