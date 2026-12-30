# Exercises: The Kubernetes Scheduler

These exercises mirror the scheduler chapter (book, Chapter 17). Use Bash and a disposable cluster with Node label/taint permissions. The manifests use APIs available in 1.28+. Set the context namespace to default or add `-n default` to namespaced commands. A multi-node cluster makes spreading visible. The single node of the reference kind cluster works for the targeted-node exercises; elsewhere, use a schedulable worker and avoid Nodes dedicated to other workloads.

## Exercise 1 – Observe the scheduler in action

Create a Deployment and watch the scheduler assign Pods to nodes. List the Pods with their assigned nodes, then inspect the scheduling event for one Pod.

### Solution

```bash
kubectl create deployment sched-demo --image=nginx:1.30 --replicas=3
kubectl rollout status deployment/sched-demo

# See which node each Pod was assigned to
kubectl get pods -o wide -l app=sched-demo

# Inspect the scheduling event for one Pod
POD=$(kubectl get pods -l app=sched-demo -o jsonpath='{.items[0].metadata.name}')
kubectl events --for "pod/$POD"
```

> **Expected result**: the Events section shows a `Scheduled` event with the node name selected by the scheduler.

The scheduler binds through the API server, which persists the assignment in etcd; it does not start containers or write directly to etcd. The scheduler's `Scheduled` event identifies the chosen Node, after which kubelet drives container startup.

## Exercise 2 – Use nodeSelector to target a specific node

Label one of your nodes `disktype=ssd` and `scheduler-lab-target=true`, then create a Pod named `ssd-pod` that must run on a node carrying `scheduler-lab-target=true` by using a `nodeSelector`. Confirm the Pod ran on the labelled node.

### Solution

```bash
# The reference kind cluster has a single node
kubectl get nodes
NODE=my-first-cluster-control-plane  # replace with the name shown by kubectl
kubectl describe node "$NODE"
kubectl label node "$NODE" disktype=ssd scheduler-lab-target=true

# Verify the label
kubectl get node "$NODE" --show-labels
```

A single-node kind cluster leaves its control-plane Node untainted, so it accepts your Pod. Other clusters usually taint control-plane Nodes: an untolerated taint keeps the Pod `Pending` even if the label matches. There, pick a worker Node, or add a toleration to the disposable lab manifest without changing shared Nodes.

```yaml
# nodeselector-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: ssd-pod
spec:
  nodeSelector:
    scheduler-lab-target: "true"
  containers:
    - name: app
      image: nginx:1.30
      resources:
        requests:
          cpu: "50m"
          memory: "32Mi"
```

```bash
kubectl apply -f nodeselector-pod.yaml
kubectl wait --for=condition=Ready pod/ssd-pod --timeout=120s
kubectl get pod ssd-pod -o wide   # verify it ran on the labelled node
```

> **Expected result**: the Pod is `Running` and `kubectl get pod -o wide` reports the labelled node as the assignment.

`nodeSelector` is a hard filter in the scheduling cycle: if no node carries the required label, the Pod stays `Pending` forever rather than being relaxed like a preferred rule would be. Node affinity is its more expressive replacement.

## Exercise 3 – Use taints and tolerations

Taint a node so only Pods with the matching toleration can be scheduled there. Try to schedule a Pod without a toleration and observe the rejection, then create a Pod that declares the matching toleration and confirm it is scheduled.

### Solution

```bash
# Apply a taint
kubectl taint node "$NODE" dedicated=test:NoSchedule

# Try to schedule a Pod without a toleration
kubectl run no-toleration --image=nginx:1.30 --restart=Never \
  --overrides='{"spec":{"nodeSelector":{"scheduler-lab-target":"true"}}}'
kubectl describe pod no-toleration   # observe "0/N nodes ... had untolerated taints" in Events
```

```yaml
# toleration-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: tolerated-pod
spec:
  nodeSelector:
    scheduler-lab-target: "true"
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "test"
      effect: "NoSchedule"
  containers:
    - name: app
      image: nginx:1.30
      resources:
        requests:
          cpu: "50m"
          memory: "32Mi"
```

```bash
kubectl apply -f toleration-pod.yaml
kubectl wait --for=condition=Ready pod/tolerated-pod --timeout=120s
kubectl get pod tolerated-pod -o wide   # should be scheduled successfully
```

Cleanup:

```bash
kubectl delete pod no-toleration tolerated-pod --ignore-not-found
kubectl taint node "$NODE" dedicated=test:NoSchedule-
```

> **Expected result**: `no-toleration` reports an `untolerated taint` message in its Events; `tolerated-pod` is `Running`.

Both Pods target the same uniquely labelled node. This removes the multi-node escape route and makes the untolerated-taint result observable. A toleration permits placement but does not attract the Pod; the shared nodeSelector supplies that requirement. NoSchedule does not evict existing Pods.

## Exercise 4 – Spread Pods across nodes with anti-affinity

Create a Deployment that prefers spreading replicas with Pod anti-affinity and `kubernetes.io/hostname`. List Pods with `-o wide`; explain why co-location is still permitted.

### Solution

```yaml
# spread-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spread-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: spread-app
  template:
    metadata:
      labels:
        app: spread-app
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchLabels:
                    app: spread-app
                topologyKey: kubernetes.io/hostname
      containers:
        - name: app
          image: nginx:1.30
          resources:
            requests:
              cpu: "50m"
              memory: "32Mi"
```

```bash
kubectl apply -f spread-deployment.yaml
kubectl rollout status deployment/spread-app
kubectl get pods -o wide -l app=spread-app
```

> **Expected result**: the scheduler favours spreading, but other scores and constraints can still cause co-location. On a single-node cluster all three can run together. Required anti-affinity instead needs enough eligible Nodes and may leave extra replicas Pending.

`preferredDuringSchedulingIgnoredDuringExecution` adds a scoring signal that penalises nodes already running a Pod with the matching label, nudging replicas apart. Because it is soft, the scheduler falls back to packing when there are not enough nodes; switching to `requiredDuringScheduling…` would instead leave replicas `Pending` rather than co-locate them.

## Exercise 5 – Force a Pending Pod with insufficient resources

Create a Pod that requests more resources than any node can provide and observe the scheduler's response in its status and Events.

### Solution

```yaml
# oversized-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: oversized-pod
spec:
  containers:
    - name: app
      image: nginx:1.30
      resources:
        requests:
          cpu: "9999"        # 9999 cores – no real node has this
          memory: "9999Gi"
```

```bash
kubectl apply -f oversized-pod.yaml
kubectl get pod oversized-pod            # observe Pending status
kubectl describe pod oversized-pod       # look for "Insufficient cpu" in Events
```

> **Expected result**: the Pod stays `Pending` and the `FailedScheduling` event reports `Insufficient cpu` (and memory) because no node can satisfy the request.

Filtering compares requests with Node allocatable capacity minus existing scheduled requests, not instantaneous CPU usage. This deliberately oversized Pod cannot fit the lab Nodes. Reduce requests or provide suitable capacity; waiting alone will not change the current constraint.

## Cleanup

```bash
kubectl delete pod oversized-pod
kubectl delete deployment sched-demo spread-app --ignore-not-found
kubectl delete pod ssd-pod --ignore-not-found
kubectl label node "$NODE" disktype- scheduler-lab-target-
```

## Recap

In this chapter you practised:

- reading the scheduler's decision through Pod events;
- attracting Pods with `nodeSelector` (and, by extension, **node affinity**);
- repelling Pods with **taints** and opting in with **tolerations**;
- diagnosing a `Pending` Pod from the multi-line `FailedScheduling` message and redesigning it;
- preferring replica separation with **soft Pod anti-affinity**.
