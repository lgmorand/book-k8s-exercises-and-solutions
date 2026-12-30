# Exercises: Pods

These cumulative exercises use Bash (WSL 2 on Windows), a disposable reference cluster (book, Chapter 2), and the `default` Namespace with none of the lab's Pod names in use. Stop every blocking watch with **Ctrl+C** before continuing; wait for Ready before reading logs or executing commands.

## Exercise 1 – Create and inspect a Pod

Save the following manifest as `my-pod.yaml`, apply it, and inspect the running Pod - list it, show its node and IP, and read its events, probes, and resources.

### Solution

```yaml
# my-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    app: demo
spec:
  containers:
    - name: web
      image: nginx:1.30
      ports:
        - containerPort: 80
```

```bash
kubectl apply -f my-pod.yaml
kubectl wait --for=condition=Ready pod/my-pod --timeout=120s
kubectl get pods
kubectl get pod my-pod -o wide           # show node and IP
kubectl describe pod my-pod              # events, probes, resources
```

The `metadata` section gives the Pod its identity and a label for discoverability, while the `spec` declares the single `nginx:1.30` container and the port it exposes. `kubectl get pod -o wide` reveals the node the scheduler picked and the cluster IP assigned by the CNI, and `kubectl describe` walks the full lifecycle through the `Events` section.

> **Expected result**: `my-pod` reaches `Running` (1/1), `get -o wide` shows an assigned node and Pod IP, and `describe` lists the scheduling, image-pull, and start events.

## Exercise 2 – Inspect Pod events and conditions

Using the Pod from Exercise 1, inspect its events, conditions, and restart counters. Then delete and recreate the Pod to observe the lifecycle transitions, and answer: which phase transitions you observe, which events the kubelet emits during startup, and how to distinguish Pod phase from container state in the `describe` output.

### Solution

```bash
kubectl describe pod my-pod
kubectl get pod my-pod -o yaml
kubectl delete pod my-pod
kubectl apply -f my-pod.yaml
kubectl get pod my-pod -w
```

A Pod normally moves from Pending to Running as containers start. The **scheduler** emits `Scheduled`; the **kubelet** emits `Pulling`, `Pulled`, `Created`, and `Started`. Pod phase is a high-level summary in `status.phase`; per-container state (`Waiting`, `Running`, or `Terminated`) carries reasons and restart counts. Running can include a container being restarted.

> **Expected result**: kubectl can display Pending, ContainerCreating, and Running, but may miss short-lived transitions. ContainerCreating is a STATUS reason, not a Pod phase. YAML exposes `PodScheduled`, `Initialized`, `Ready`, and `ContainersReady` conditions.

## Exercise 3 – Use environment variables

Create a Pod whose container reads its configuration from two environment variables and prints them, then confirm the values in the logs.

Also inject `LOG_LEVEL` from a ConfigMap, a non-sensitive demo token from a Secret, and the Pod name using the Downward API. Do not use real credentials.

### Solution

```bash
kubectl create configmap env-config --from-literal=LOG_LEVEL=info
kubectl create secret generic env-demo-secret --from-literal=token=demo-only
```

```yaml
# env-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: env-pod
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo App=$APP_NAME env=$ENVIRONMENT level=$LOG_LEVEL pod=$POD_NAME; test -n \"$DEMO_TOKEN\" && echo 'Demo token injected'; exec sleep 3600"]
      env:
        - name: APP_NAME
          value: "my-demo-app"
        - name: ENVIRONMENT
          value: "development"
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: env-config
              key: LOG_LEVEL
        - name: DEMO_TOKEN
          valueFrom:
            secretKeyRef:
              name: env-demo-secret
              key: token
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
```

```bash
kubectl apply -f env-pod.yaml
kubectl wait --for=condition=Ready pod/env-pod --timeout=120s
kubectl logs env-pod
```

The `env` list injects static key/value pairs into the container's environment before the command runs, so the shell expands `$APP_NAME` and `$ENVIRONMENT` at startup. The container keeps running thanks to `sleep 3600`, which lets you read the logs after the initial `echo`.

> **Expected result**: logs include `App=my-demo-app env=development level=info pod=env-pod` and confirm injection without printing the token.

```bash
kubectl patch configmap env-config --type=merge -p '{"data":{"LOG_LEVEL":"debug"}}'
kubectl exec env-pod -- printenv LOG_LEVEL # remains info
kubectl delete pod env-pod
kubectl apply -f env-pod.yaml
kubectl wait --for=condition=Ready pod/env-pod --timeout=120s
kubectl exec env-pod -- printenv LOG_LEVEL # now debug
```

Environment consumers need recreation to pick up changed configuration; the image is unchanged.

## Exercise 4 – Use an init container

Create a Pod with an init container that waits a few seconds and completes before the main container starts, then read the logs of each container separately.

### Solution

```yaml
# init-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-pod
spec:
  initContainers:
    - name: wait
      image: busybox:1.36
      command: ["sh", "-c", "echo 'Init: waiting 5 seconds...' && sleep 5 && echo 'Init: done'"]
  containers:
    - name: main
      image: busybox:1.36
      command: ["sh", "-c", "echo 'Main container started' && sleep 3600"]
```

```bash
kubectl apply -f init-pod.yaml
# Watch the init container complete, then the main container start
kubectl get pod init-pod -w
kubectl wait --for=condition=Ready pod/init-pod --timeout=120s
kubectl logs init-pod -c wait    # logs from the init container
kubectl logs init-pod -c main    # logs from the main container
```

Init containers run to completion, one after another, before any regular container starts; the main container only launches once `wait` exits `0`. Because the two containers have distinct names, `kubectl logs -c <name>` targets each one individually, which is how you trace ordered startup logic.

> **Expected result**: the Pod shows `Init:0/1` for about five seconds, then transitions to `Running`; the `wait` logs show the waiting/done messages and `main` logs show `Main container started`.

## Exercise 5 – Multi-container Pod with a sidecar

Create a Pod where the main container writes log lines to a shared volume and a sidecar container tails and displays them, demonstrating a shared `emptyDir` volume between containers in the same Pod.

### Solution

```yaml
# sidecar-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-pod
spec:
  containers:
    - name: writer
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          i=1
          while true; do
            echo "$(date) - log line $i" >> /var/log/app/app.log
            i=$((i+1))
            sleep 2
          done
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
    - name: reader
      image: busybox:1.36
      command: ["sh", "-c", "until [ -f /var/log/app/app.log ]; do sleep 1; done; exec tail -f /var/log/app/app.log"]
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
  volumes:
    - name: logs
      emptyDir: {}
```

```bash
kubectl apply -f sidecar-pod.yaml
kubectl wait --for=condition=Ready pod/sidecar-pod --timeout=120s
kubectl exec sidecar-pod -c reader -- sh -c 'until [ -s /var/log/app/app.log ]; do sleep 1; done'

# Both containers share the same Pod IP – verify they are scheduled together
kubectl get pod sidecar-pod -o wide

# Inspect the file written by writer (its stdout is empty)
kubectl exec sidecar-pod -c writer -- cat /var/log/app/app.log

# Check the reader (sidecar) is tailing the same file via the shared volume
kubectl logs sidecar-pod -c reader

# Verify the same shared file through the reader's mount
kubectl exec sidecar-pod -c reader -- cat /var/log/app/app.log
```

Both containers mount the same `emptyDir` volume at `/var/log/app`, so the file the `writer` appends to is immediately visible to the `reader` with no network transfer. The containers also share one network namespace and one Pod IP, which is why the sidecar pattern can co-locate cooperating processes that communicate through the filesystem or `localhost`.

> **Expected result:** The writer's file and reader stdout contain the generated lines; writer logs are empty because it redirects output to the file. No process here listens on localhost. The native-sidecar example (book, Chapter 7) separately demonstrates loopback HTTP. `emptyDir` survives container restarts, but not Pod replacement.

## Exercise 6 – Debug a failing Pod

Create a Pod with a deliberately wrong image tag, observe and diagnose the failure, then fix the tag to `nginx:1.30` and re-apply.

### Solution

```yaml
# broken-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: broken-pod
spec:
  containers:
    - name: app
      image: nginx:does-not-exist
```

```bash
kubectl apply -f broken-pod.yaml
kubectl get pod broken-pod          # observe ErrImagePull or ImagePullBackOff
kubectl describe pod broken-pod     # look at the Events section for the error
```

Fix the image tag to `nginx:1.30` and re-apply:

```bash
# Edit the manifest and re-apply
kubectl apply -f broken-pod.yaml    # after fixing the image tag
kubectl get pod broken-pod -w
```

A non-existent tag means the kubelet cannot pull the image, so the container stays in the `Waiting` state with reason `ErrImagePull`, then `ImagePullBackOff` as Kubernetes backs off between retries. The `Events` section of `describe` is the fastest way to confirm the root cause; correcting the tag and re-applying lets the kubelet pull a valid image and bring the Pod to `Running`.

> **Expected result**: the Pod first appears as `ErrImagePull`/`ImagePullBackOff`; after fixing the tag it pulls successfully and reaches `Running` (1/1).

## Cleanup

```bash
kubectl delete pod my-pod env-pod init-pod sidecar-pod broken-pod
kubectl delete configmap env-config
kubectl delete secret env-demo-secret
```
