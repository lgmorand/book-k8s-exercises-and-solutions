# Exercises: Additional Workload Types

These exercises mirror the ones at the end of the Additional Workload Types chapter. Each exercise restates the task, then provides a complete **Solution** you can compare against. You need a working cluster (kind, minikube, or Docker Desktop) with `kubectl` configured.

## Exercise 1 – Run a DaemonSet

Deploy `node-info` in `default` using `busybox:1.36` and modest requests (`10m` CPU / `16Mi` memory). Inject `spec.nodeName` as `NODE_NAME` through the Downward API; `hostname` would print the Pod name instead. Verify one Pod per eligible node, not necessarily every node if taints exclude placement. Commands use Bash; add `-n default` to commands without an explicit namespace.

### Solution

Save as `node-info.yaml`:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-info
  namespace: default
spec:
  selector:
    matchLabels:
      app: node-info
  template:
    metadata:
      labels:
        app: node-info
    spec:
      containers:
        - name: node-info
          image: busybox:1.36
          command: ["sh", "-c", "echo Running on $NODE_NAME; sleep 3600"]
          env:
            - name: NODE_NAME
              valueFrom:
                fieldRef:
                  fieldPath: spec.nodeName
          resources:
            requests:
              cpu: "10m"
              memory: "16Mi"
```

```bash
kubectl apply -f node-info.yaml -n default
kubectl rollout status daemonset/node-info -n default
# Verify one Pod per eligible node
kubectl get daemonset node-info -n default
kubectl get pods -n default -l app=node-info -o wide
kubectl logs -n default -l app=node-info
```

A DaemonSet controller creates Pods for eligible nodes and the scheduler normally binds them. When reconciliation succeeds, `DESIRED`/`CURRENT`/`READY` converge to the eligible-node count. Each log prints `Running on <node-name>`, matching the `NODE` column. This example has no control-plane toleration.

## Exercise 2 – Run a one-shot Job

Create a `Job` named `pi-job` that computes PI to 100 decimal places with `perl:5.34`, using `restartPolicy: Never` and `ttlSecondsAfterFinished: 120`. After applying it, read the Pod logs.

### Solution

Save as `pi-job.yaml`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: pi-job
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: pi
          image: perl:5.34
          command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(100)"]
          resources:
            requests:
              cpu: "200m"
              memory: "64Mi"
  ttlSecondsAfterFinished: 120
```

```bash
kubectl apply -f pi-job.yaml -n default
kubectl wait --for=condition=Complete job/pi-job -n default --timeout=300s
kubectl get job pi-job -n default
kubectl logs -n default -l job-name=pi-job
```

A Job tracks successful completion and stops creating work once its completion target is met; unlike a Deployment, it does not try to keep a Pod running indefinitely. The container prints the computed value of PI and the Job reports `COMPLETIONS 1/1`. The first image pull can take several minutes; if the wait times out, inspect the Pod before retrying. The `ttlSecondsAfterFinished: 120` field tells the controller to garbage-collect the finished Job and its Pod automatically after two minutes.

## Exercise 3 – Schedule a CronJob

Create a `CronJob` named `hello-cron` that fires every minute (`*/1 * * * *`) and prints the date with `busybox:1.36`, keeping `successfulJobsHistoryLimit: 3` and `failedJobsHistoryLimit: 1`. After applying, wait a minute and inspect the Jobs it creates.

### Solution

Save as `hello-cron.yaml`:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello-cron
spec:
  schedule: "*/1 * * * *"   # every minute for testing
  timeZone: "Etc/UTC"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: hello
              image: busybox:1.36
              command: ["sh", "-c", "date; echo Hello from CronJob"]
              resources:
                requests:
                  cpu: "10m"
                  memory: "16Mi"
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
```

```bash
kubectl apply -f hello-cron.yaml -n default
# Wait a minute, then check for created Jobs
kubectl get cronjob hello-cron -n default
kubectl get jobs -n default
```

A CronJob is a controller that creates a Job on a cron schedule evaluated against the controller-manager's clock. The short `*/1 * * * *` schedule is chosen so you can observe Jobs being created and completed quickly; in production you would pick a less frequent schedule. The history limits keep the API clean by pruning old `Job` objects once their count exceeds the configured thresholds.

## Cleanup

```bash
kubectl delete daemonset node-info -n default --ignore-not-found
kubectl delete job pi-job -n default --ignore-not-found
kubectl delete cronjob hello-cron -n default --ignore-not-found
```
