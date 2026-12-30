# Exercises: Namespaces

These cumulative exercises use Bash (WSL 2 on Windows) and a disposable reference cluster (book, Chapter 2). Use unused `dev`, `staging`, and `prod` Namespaces with no external admission defaults. Set the current context to `default` before starting; never run the cleanup on existing team Namespaces.

## Exercise 1 – Create and inspect namespaces

Create three namespaces declaratively using a single manifest file, each labelled with its `environment`. Apply the manifest, list every namespace, then filter the list to show only the namespace labelled `environment=dev`.

### Solution

```yaml
# namespaces.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
  labels:
    environment: dev
---
apiVersion: v1
kind: Namespace
metadata:
  name: staging
  labels:
    environment: staging
---
apiVersion: v1
kind: Namespace
metadata:
  name: prod
  labels:
    environment: prod
```

```bash
kubectl apply -f namespaces.yaml
kubectl get namespaces
kubectl get namespaces -l environment=dev
```

A single manifest can describe several objects separated by `---`. The labels you attach to each Namespace let you select them later, which is exactly what `kubectl get namespaces -l environment=dev` does - it returns only the `dev` namespace.

> **Expected result**: the three namespaces `dev`, `staging`, and `prod` appear in `kubectl get namespaces`, and the label-filtered command lists only `dev`.

## Exercise 2 – Work within a namespace

Deploy an nginx Pod into the `dev` namespace and verify it is isolated from the `default` namespace.

### Solution

```bash
# Run an nginx pod in the dev namespace
kubectl run webserver --image=nginx:1.30 -n dev

# It should NOT appear in the default namespace
kubectl get pods -n default      # empty (or no webserver pod)
kubectl get pods -n dev          # shows the webserver pod

# Describe the pod including its namespace
kubectl describe pod webserver -n dev
```

The `-n` flag scopes a command to a single namespace. Because the Pod was created in `dev`, it is invisible to commands that target `default`. This name isolation is the core purpose of namespaces.

> **Expected result**: `webserver` is listed only when you query the `dev` namespace; the `default` namespace shows no such Pod.

## Exercise 3 – Set a default namespace for your context

Switch your current context so that `dev` becomes the default namespace, verify that commands now target `dev` without `-n`, then switch back to `default`.

### Solution

```bash
kubectl config set-context --current --namespace=dev

# Now commands target dev without -n
kubectl get pods                 # shows pods in dev

# Switch back to default when done
kubectl config set-context --current --namespace=default
```

Setting the namespace on your context saves you from typing `-n dev` on every command. It only changes your local kubeconfig, not the cluster, so remember to switch back to avoid acting on the wrong namespace later.

> **Expected result**: after the first command, `kubectl get pods` shows the Pods in `dev`; after the last command, it targets `default` again.

## Exercise 4 – Apply a ResourceQuota

Protect the `dev` namespace with a ResourceQuota that caps CPU, memory, and the number of Pods. Apply it, inspect it, then create a Pod without resource requests and observe whether the quota blocks or allows it.

### Solution

```yaml
# dev-quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 2Gi
    limits.cpu: "4"
    limits.memory: 4Gi
    pods: "10"
```

```bash
kubectl apply -f dev-quota.yaml
kubectl describe resourcequota dev-quota -n dev
```

```bash
kubectl run minimal --image=nginx:1.30 -n dev
```

This quota constrains CPU/memory requests and limits. Without admission defaults or Pod-level resource settings, every container must specify all four fields. On Kubernetes 1.34, the enabled-by-default `PodLevelResources` feature can provide these values at the Pod level. The new Pod is rejected, not admitted with zero usage. A quota constraining only `requests.cpu` would require a CPU request but would not itself require a CPU limit.

> **Expected result**: `describe` shows usage and hard limits; Pod creation fails with a missing-resource-fields error (the exact error ordering can vary). Existing Pods are not retroactively defaulted, modified, or deleted. Exercise 5 can retry `minimal` because the failed request created no Pod.

## Exercise 5 – Apply a LimitRange

Add a LimitRange that automatically injects default resource values into any container that omits them, then create a Pod without resource requests and confirm the defaults were applied.

### Solution

```yaml
# dev-limitrange.yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-limits
  namespace: dev
spec:
  limits:
    - type: Container
      default:
        cpu: "200m"
        memory: "128Mi"
      defaultRequest:
        cpu: "100m"
        memory: "64Mi"
      max:
        cpu: "1"
        memory: "512Mi"
```

```bash
kubectl apply -f dev-limitrange.yaml

# Create a pod without resource requests
kubectl run minimal --image=nginx:1.30 -n dev
kubectl get pod minimal -n dev -o jsonpath='{.spec.containers[0].resources}'
```

A LimitRange supplies default `requests` and `limits` to containers that do not declare their own, and can also enforce a maximum per container. Paired with a ResourceQuota, it removes the friction of every developer having to remember resource values while still keeping the namespace within budget.

> **Expected result**: the Pod's resources show the LimitRange-injected defaults, even though you didn't specify any.

## Cleanup

```bash
kubectl config set-context --current --namespace=default
kubectl delete namespace dev staging prod
```
