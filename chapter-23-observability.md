# Exercises: Observability

Use Bash, Helm v4.3.3 and the Observability chapter's reference lab (book, Chapter 23): kind v0.33.0 / Kubernetes v1.37.0 / kubectl v1.37.0. You need permission to install cluster RBAC/CRDs and several GiB of spare memory. Use a fresh `monitoring` namespace; if continuing the chapter, do not install the same stack again.

## Exercise 1 – Deploy the kube-prometheus-stack

The `kube-prometheus-stack` chart deploys Prometheus, Grafana, Alertmanager, kube-state-metrics and Node Exporter. Install it into the `monitoring` namespace with the Grafana admin password set to `changeme`, then use port-forwarding to access the Grafana UI and explore the pre-built **Kubernetes / Compute Resources / Cluster** and **Kubernetes / Compute Resources / Namespace (Pods)** dashboards.

### Solution

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  --version 96.13.1 \
  --namespace monitoring --create-namespace \
  --set grafana.adminPassword=changeme --wait --timeout 10m

# Verify Grafana after the chart's wait completes
kubectl rollout status deployment/monitoring-grafana -n monitoring

# Access Grafana
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
# Browse localhost:3000 (admin / changeme); stop with Ctrl+C.
```

> **Why it works**: the chart bundles Prometheus, Alertmanager, Grafana, kube-state-metrics and Node Exporter with dashboards. Prometheus scrapes the cluster components and Node Exporter, kube-state-metrics exposes object state, and Grafana queries Prometheus to render the **Compute Resources** dashboards-giving you a working observability stack with one `helm install`.

## Exercise 2 – Install Metrics Server and use kubectl top

The Metrics Server is a lightweight aggregator that collects recent CPU and memory usage from kubelets. First run `kubectl top nodes`. If metrics already work, reuse the existing installation and skip the installation commands below. Otherwise, on a disposable kind cluster, install it and allow time for the first samples. Then find which Pod in the whole cluster is currently using the most CPU.

### Solution

```bash
# Run this installation branch only if Metrics Server is absent from the disposable cluster.
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.9.2/components.yaml

# Only in disposable kind: bypass kubelet serving-cert validation.
kubectl patch deployment metrics-server -n kube-system --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl rollout status deployment/metrics-server -n kube-system
kubectl wait --for=condition=Available apiservice/v1beta1.metrics.k8s.io --timeout=180s
# Retry if individual Pods have not produced a first sample yet.

kubectl top nodes
kubectl top pods -A --sort-by=cpu
```

Metrics Server 0.9.2 requires Kubernetes 1.34+, the aggregation layer, kubelet webhook authentication/authorisation and network access to kubelets. On production clusters fix kubelet certificate trust instead of disabling validation. Do not patch an existing shared Metrics Server. `top` shows recent usage, not historical peaks or an integrated comparison with requests/limits.

> **Why it works**: the Metrics Server scrapes the `/metrics/resource` endpoint of every kubelet and serves the aggregated data through the `metrics.k8s.io` API. `kubectl top` is a thin client over that API, so once the first scrape completes you get live CPU and memory numbers per node and Pod-without the overhead of a full Prometheus deployment. The same pipeline feeds the Horizontal Pod Autoscaler.

## Exercise 3 – Write a PromQL query

Using Grafana's Explore view (or the Prometheus UI at port 9090), write a PromQL query that returns the CPU usage, in millicores, of each Pod in the `kube-system` namespace, averaged over five minutes and without counting any usage twice. Then modify the namespace and time range to see how the result changes.

### Solution

```promql
# CPU usage of all pods in the kube-system namespace
sum by (pod) (
  rate(container_cpu_usage_seconds_total{namespace="kube-system", container!="", container!="POD"}[5m])
) * 1000
```

> **Why it works**: `container_cpu_usage_seconds_total` is a counter of cumulative CPU seconds per container. `rate(...[5m])` converts it to per-second CPU usage averaged over the last five minutes; multiplying by `1000` expresses it in millicores. `sum by (pod)` aggregates the per-container series back up to one value per Pod, and the `container!=""` filter drops the synthetic pod-level cgroup series so totals are not double-counted.

## Cleanup

```bash
helm uninstall monitoring -n monitoring
# Do not delete a shared namespace or unrelated CRDs/PVCs.
```

Stop any port-forward first. If you installed Metrics Server only for this lab and nothing else depends on it, delete resources using its v0.9.2 install manifest. Inspect named retained PVCs and their reclaim policies before destroying data.
