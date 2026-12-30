# Exercises: Volumes & Persistent Storage

These exercises mirror the ones at the end of the Volumes & Persistent Storage chapter. Each exercise restates the task, then provides a complete **Solution** you can compare against. You need a working cluster (kind, minikube, or Docker Desktop) with `kubectl` configured.

These cumulative exercises require a disposable **single-node** cluster, Bash, namespace `default`, and no conflicting names or valuable existing data. Check `kubectl get sc -o yaml`: the reference kind `standard` uses local-path and WaitForFirstConsumer; other clusters may differ. Static hostPath PVs have no node affinity and are unsuitable for this persistence test on multiple nodes.

## Exercise 1 – Share data between containers with emptyDir

Create a Pod where one container writes a file and another reads it.

### Solution

```yaml
# shared-vol-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-vol-pod
spec:
  containers:
    - name: writer
      image: busybox:1.37.0
      command: ["sh", "-c", "while true; do date > /shared/timestamp.txt; sleep 2; done"]
      volumeMounts:
        - name: shared
          mountPath: /shared
      resources:
        requests:
          cpu: "50m"
          memory: "32Mi"
    - name: reader
      image: busybox:1.37.0
      command: ["sh", "-c", "until test -s /shared/timestamp.txt; do sleep 1; done; while true; do cat /shared/timestamp.txt; sleep 3; done"]
      volumeMounts:
        - name: shared
          mountPath: /shared
      resources:
        requests:
          cpu: "50m"
          memory: "32Mi"
  volumes:
    - name: shared
      emptyDir: {}
```

```bash
kubectl apply -f shared-vol-pod.yaml
kubectl wait pod/shared-vol-pod --for=condition=Ready --timeout=120s
kubectl exec shared-vol-pod -c writer -- cat /shared/timestamp.txt
kubectl logs shared-vol-pod -c reader -f
```

> **Expected result**: the reader container logs show the current timestamp written by the writer container.

The writer redirects output to a file, not stdout. Stop log streaming with Ctrl+C. This disk-backed emptyDir survives container restart, not Pod deletion.

An `emptyDir` volume is created when the Pod is assigned to a node and is shared by every container in that Pod, so the `writer` and `reader` see the same `/shared` directory. The data lives only as long as the Pod does, which makes `emptyDir` ideal for inter-container communication and scratch space but unsuitable for anything that must survive a Pod deletion.

## Exercise 2 – Create a PersistentVolume and PersistentVolumeClaim

Create a PV backed by a local directory (for testing) and a matching PVC.

### Solution

```yaml
# pv-pvc.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /tmp/k8s-pv-data
    type: DirectoryOrCreate
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual
  volumeName: local-pv
  resources:
    requests:
      storage: 500Mi
```

```bash
kubectl apply -f pv-pvc.yaml
kubectl get pv,pvc
```

> **Expected result**: the PV status is `Bound` and the PVC status is `Bound`, both linked to each other.

The PV describes physical storage (capacity, access mode, reclaim policy) while the PVC is a developer's request that only states what is needed. Kubernetes binds them because their `storageClassName` matches (`manual`) and the PV's 1Gi capacity satisfies the PVC's 500Mi request. The `Retain` reclaim policy keeps the PV and its data even after the PVC is deleted.

## Exercise 3 – Use a PVC in a Pod

Mount the PVC from Exercise 2 into a Pod and verify data persists across pod restarts.

### Solution

```yaml
# pvc-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pvc-writer
spec:
  containers:
    - name: app
      image: busybox:1.37.0
      command: ["sh", "-c", "echo 'Data written at: '$(date) >> /data/log.txt && cat /data/log.txt && sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
      resources:
        requests:
          cpu: "50m"
          memory: "32Mi"
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: my-pvc
```

```bash
kubectl apply -f pvc-pod.yaml
kubectl wait pod/pvc-writer --for=condition=Ready --timeout=120s
kubectl logs pvc-writer

# Delete and recreate the pod
kubectl delete pod pvc-writer
kubectl apply -f pvc-pod.yaml
kubectl wait pod/pvc-writer --for=condition=Ready --timeout=120s
kubectl logs pvc-writer
```

> **Expected result**: the log file shows two entries-the data written before and after the pod restart. This confirms persistence.

Because the data lives on the PersistentVolume rather than inside the container, it is independent of the Pod lifecycle. When the Pod is deleted and recreated, it re-mounts the same PVC and appends a second line to the existing `log.txt`, proving the storage outlived the Pod.

## Exercise 4 – Explore StorageClasses

List the available StorageClasses in your cluster and understand their properties, then create a PVC that relies on dynamic provisioning.

### Solution

```bash
kubectl get storageclass
kubectl describe storageclass    # inspect all classes
```

```yaml
# dynamic-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  # storageClassName omitted - uses the default StorageClass
```

```bash
kubectl apply -f dynamic-pvc.yaml
kubectl get pvc dynamic-pvc
# Pending may be correct: delayed binding requires a consumer.
```

Create this consumer as `dynamic-consumer.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dynamic-consumer
spec:
  containers:
    - name: app
      image: busybox:1.37.0
      command: ["sh", "-c", "echo dynamically-provisioned > /data/message; sleep 3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: dynamic-pvc
```

```bash
kubectl apply -f dynamic-consumer.yaml
kubectl wait pod/dynamic-consumer --for=condition=Ready --timeout=180s
kubectl get pvc dynamic-pvc
kubectl exec dynamic-consumer -- cat /data/message
```

Expect Bound and `dynamically-provisioned` once topology-aware provisioning completes. `WaitForFirstConsumer` deliberately delays this until a Pod needs the claim. A missing default class/provisioner or scheduling problem can leave it Pending. Local-path is an external provisioner, not a CSI driver.

## Exercise 5 – Deploy a StatefulSet with persistent storage

Deploy a simple StatefulSet where each Pod gets its own PVC.

### Solution

```yaml
# statefulset.yaml
apiVersion: v1
kind: Service
metadata:
  name: data-store
spec:
  clusterIP: None
  selector:
    app: data-store
  ports:
    - port: 80
      targetPort: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: data-store
spec:
  serviceName: data-store
  replicas: 2
  selector:
    matchLabels:
      app: data-store
  template:
    metadata:
      labels:
        app: data-store
    spec:
      containers:
        - name: app
          image: busybox:1.37.0
          command: ["sh", "-c", "echo Pod=$POD_NAME > /data/info.txt && sleep 3600"]
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
          volumeMounts:
            - name: data
              mountPath: /data
          resources:
            requests:
              cpu: "50m"
              memory: "32Mi"
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 100Mi
```

```bash
kubectl apply -f statefulset.yaml
kubectl rollout status statefulset/data-store
kubectl get pods -l app=data-store
kubectl get pvc                        # two PVCs: data-data-store-0 and data-data-store-1

# Verify each pod wrote to its own volume
kubectl exec data-store-0 -- cat /data/info.txt
kubectl exec data-store-1 -- cat /data/info.txt
```

> **Expected result**: each pod has its own dedicated PVC, and the `/data/info.txt` file in each pod contains that pod's name.

The `volumeClaimTemplates` section acts as a blueprint: the StatefulSet controller creates one PVC per replica, named `<template>-<statefulset>-<ordinal>` (here `data-data-store-0` and `data-data-store-1`). Each Pod therefore gets dedicated storage with a stable identity, and if a Pod is deleted it is re-bound to the same PVC-unlike a Deployment, where all replicas would share a single claim.

## Cleanup

Stop consumers first. Deleting dynamically provisioned claims with `Delete` can delete data; the static `Retain` PV leaves its directory behind even after the PV object is deleted. PVC protection delays deletion while Pods still reference the claim. Do not delete unrelated claims.

```bash
kubectl delete statefulset data-store
kubectl delete service data-store --ignore-not-found
kubectl delete pod shared-vol-pod pvc-writer dynamic-consumer --ignore-not-found
kubectl delete pvc my-pvc dynamic-pvc data-data-store-0 data-data-store-1 --ignore-not-found
kubectl delete pv local-pv --ignore-not-found
```

The headless Service supplies DNS identity only; BusyBox does not run an HTTP server. Node-local data is not replicated and does not survive disposal of the kind node/cluster.
