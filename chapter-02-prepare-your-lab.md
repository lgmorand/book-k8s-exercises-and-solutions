# Exercises: Preparing Your Lab Environment

These exercises mirror the lab-preparation chapter (book, Chapter 2). Use its reference versions, a running container engine, internet access for pulls, and Bash (WSL 2 on Windows). The exercises are cumulative and create a disposable cluster.

## Exercise 1 – Create a local cluster with kind

Install [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation), create a cluster named `my-first-cluster`, and explore its nodes.

### Solution

```bash
kind create cluster --name my-first-cluster --image kindest/node:v1.37.0@sha256:a1ed56cfb0e7b93589bdf97c8cd566405a265939e3620fc4f5de89adff580ae5

kubectl cluster-info --context kind-my-first-cluster
kubectl wait --for=condition=Ready nodes --all --timeout=120s
kubectl get nodes
kubectl get nodes -o wide
```

> **Expected result**: one node in `Ready` state. In a single-node kind cluster the control-plane node also acts as a worker, so a single `Ready` node is enough to schedule Pods.

## Exercise 2 – Inspect the system namespaces

List the namespaces and the system-managed workloads that already exist in a fresh cluster, then look more closely at the CoreDNS Pod.

### Solution

```bash
# List all namespaces
kubectl get namespaces

# Inspect the system pods
kubectl get pods -n kube-system

# Look at a specific component, e.g. the CoreDNS pod
kubectl describe pod -n kube-system -l k8s-app=kube-dns
```

> **Expected result**: Namespaces such as `default`, `kube-system`, `kube-public`, and `kube-node-lease`. The `kube-system` Namespace hosts platform workloads (CoreDNS, kube-proxy, the CNI agent). The architecture chapter (book, Chapter 4) explains their roles.

## Cleanup

Keep the cluster for subsequent labs if desired. Delete it only if you created it for these exercises.

```bash
kind delete cluster --name my-first-cluster
```
