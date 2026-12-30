# Exercises: Helm

Use Bash, Helm v4.3.3, `jq` for exercise 2 and a fresh `helm-demo` namespace in a disposable cluster. If continuing the chapter walkthrough (book, Chapter 25), reuse its release instead of installing it again.

## Exercise 1 – Install a chart from a public repository

Add the podinfo repository, inspect [chart 6.9.2](https://github.com/stefanprodan/podinfo/tree/6.9.2/charts/podinfo), then install `demo-podinfo` in `helm-demo` with two replicas and a ClusterIP Service. The chart pins the application image to 6.9.2 and declares Kubernetes 1.23+; the book's lab targets Kubernetes 1.37.

### Solution

```bash
# Add and search the application repository
helm repo add podinfo https://stefanprodan.github.io/podinfo
helm repo update
helm search repo podinfo/podinfo --versions

# Install a pinned chart with explicit overrides
helm install demo-podinfo podinfo/podinfo --version 6.9.2 \
  --namespace helm-demo \
  --create-namespace \
  --set replicaCount=2 \
  --set service.type=ClusterIP --wait=watcher --timeout 5m

# Verify the release
helm list -n helm-demo
helm status demo-podinfo -n helm-demo
kubectl rollout status deployment/demo-podinfo -n helm-demo
kubectl get pods -n helm-demo
```

> **Why it works:** `helm repo add` registers a remote chart index locally so `helm search` and `helm install` can resolve chart names. `--create-namespace` lets Helm provision `helm-demo` in the same step, and each `--set` flag overrides a key from the chart's default `values.yaml`. `helm list` confirms the release reached `deployed` status while `kubectl get pods` shows the two replicas the override requested.

For a response test, run `kubectl port-forward -n helm-demo svc/demo-podinfo 9898:9898` in one terminal and `curl -fsS http://127.0.0.1:9898` in another. Expect podinfo JSON containing the served Pod's identity. Stop forwarding with Ctrl+C before upgrading; it will not automatically reconnect to a replacement Pod.

## Exercise 2 – Upgrade and rollback

Upgrade `demo-podinfo` to three replicas, explicitly select SSA, inspect revision history and field-manager operations, then roll back to revision 1. Run this directly after exercise 1 to ensure revision 1 means two replicas.

### Solution

```bash
# Upgrade the release to increase replicas
helm upgrade demo-podinfo podinfo/podinfo --version 6.9.2 \
  --namespace helm-demo \
  --set replicaCount=3 --set service.type=ClusterIP \
  --server-side=true --wait=watcher --timeout 5m

# View revision history
helm history demo-podinfo -n helm-demo
kubectl get deployment demo-podinfo -n helm-demo -o json --show-managed-fields | \
  jq '.metadata.managedFields[] | {manager, operation}'

# Roll back to revision 1
helm rollback demo-podinfo 1 -n helm-demo --wait=watcher --timeout 5m
kubectl rollout status deployment/demo-podinfo -n helm-demo

# Verify rollback
kubectl get pods -n helm-demo
```

> **Why it works:** Helm's default storage driver keeps release revisions in Secrets. Rollback to revision 1 starts another reconciliation and records a new revision; wait for rollout before counting ready replicas. Recovery is limited to retained history and compatible application/data state. `--server-side=true` selects SSA; `--force-conflicts` would be a separate ownership override and is not needed here. The `managedFields` query shows Helm as the SSA manager of the Deployment (operation `Apply`).

## Exercise 3 – Create and install a custom chart

Scaffold a chart with `helm create`, render its templates locally with `helm template` to inspect the output before touching the cluster, install it as release `my-release` into `helm-demo`, then print the deployed manifest.

### Solution

```bash
# Create a chart scaffold
helm create my-chart

# Render the templates locally to inspect the output
helm template my-release ./my-chart --set-string image.tag=1.30

# Install it (Helm 4 uses SSA by default for a new release)
helm install my-release ./my-chart --namespace helm-demo \
  --set-string image.tag=1.30 --wait=watcher --timeout 5m

# Check release state, then the live Deployment rollout
helm status my-release -n helm-demo
kubectl rollout status deployment/my-release-my-chart -n helm-demo

# Check what was deployed
helm get manifest my-release -n helm-demo
```

> **Why it works:** `helm create` generates a complete, working chart skeleton (`Chart.yaml`, `values.yaml`, and `templates/`) you can customise. `helm template` runs the Go template engine fully offline-no API server is contacted-so it is the right tool to review exactly what YAML will be produced. After installing, `helm get manifest` shows the final rendered objects Helm actually sent to the cluster, which is invaluable for confirming overrides took effect.

The scaffold contains **Go templates**, not directly applicable YAML. The image override fixes nginx at `1.30` rather than inheriting a scaffold default. Local rendering does not certify admission, image availability or runtime health.

## Cleanup

```bash
helm uninstall demo-podinfo -n helm-demo
helm uninstall my-release -n helm-demo
kubectl delete namespace helm-demo --ignore-not-found
```

Delete this namespace only if it is exclusively owned by these exercises.
