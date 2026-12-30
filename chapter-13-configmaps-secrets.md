# Exercises: ConfigMaps & Secrets

These exercises mirror the ones at the end of the ConfigMaps & Secrets chapter. Each exercise restates the task, then provides a complete **Solution** you can compare against. You need a working cluster (kind, minikube, or Docker Desktop) with `kubectl` configured.

Use Bash and namespace `default` in a disposable context with no conflicting names. The exercises are cumulative and outputs are illustrative. All passwords are fictional: never decode/log real credentials or commit Secret manifests.

## Exercise 1 – Create and inspect a ConfigMap

Create a ConfigMap from literal values, then create a second ConfigMap from a configuration file, and inspect both.

### Solution

```bash
# From literal values
kubectl create configmap app-config \
  --from-literal=LOG_LEVEL=debug \
  --from-literal=MAX_CONNECTIONS=50

kubectl get configmap app-config
kubectl describe configmap app-config
kubectl get configmap app-config -o yaml
```

Create a configuration file and load it:

Save this text as `app.properties`:

```text
server.port=8080
server.timeout=30s
feature.flag.new_ui=true
```

```bash
kubectl create configmap app-file-config --from-file=app.properties
kubectl describe configmap app-file-config
```

> **Expected result**: `app-config` holds two keys (`LOG_LEVEL`, `MAX_CONNECTIONS`); `app-file-config` holds a single key named after the file (`app.properties`) whose value is the entire file content.

The `--from-literal` flag creates one key per value, while `--from-file` stores the whole file under a key named after the filename. `kubectl describe` and `-o yaml` are the quickest ways to confirm a ConfigMap's keys before a Pod consumes them.

## Exercise 2 – Consume a ConfigMap as environment variables

Run a Pod that injects every key of the `app-config` ConfigMap as environment variables using `envFrom`.

### Solution

```yaml
# configmap-env-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-env-pod
spec:
  containers:
    - name: app
      image: busybox:1.37.0
      command: ["sh", "-c", "echo LOG_LEVEL=$LOG_LEVEL MAX_CONN=$MAX_CONNECTIONS && sleep 3600"]
      envFrom:
        - configMapRef:
            name: app-config
```

```bash
kubectl apply -f configmap-env-pod.yaml
kubectl wait pod/configmap-env-pod --for=condition=Ready --timeout=120s
kubectl logs configmap-env-pod
```

> **Expected result**: the pod logs show `LOG_LEVEL=debug MAX_CONN=50`.

`envFrom` with a `configMapRef` injects eligible keys of the ConfigMap as environment variables. Values are resolved when the container starts and do not update in an already running process. A later container restart can resolve the source again; recreate Pods deliberately when you need a controlled rollout of configuration changes.

## Exercise 3 – Mount a ConfigMap as a volume

Mount the `app-file-config` ConfigMap as a volume so its data appears as files inside the container.

### Solution

```yaml
# configmap-vol-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-vol-pod
spec:
  containers:
    - name: app
      image: busybox:1.37.0
      command: ["sh", "-c", "cat /etc/config/app.properties && sleep 3600"]
      volumeMounts:
        - name: config-vol
          mountPath: /etc/config
          readOnly: true
  volumes:
    - name: config-vol
      configMap:
        name: app-file-config
```

```bash
kubectl apply -f configmap-vol-pod.yaml
kubectl wait pod/configmap-vol-pod --for=condition=Ready --timeout=120s
kubectl logs configmap-vol-pod

# You can also exec into the pod to browse the mounted files
kubectl exec configmap-vol-pod -- ls /etc/config
kubectl exec configmap-vol-pod -- cat /etc/config/app.properties
```

> **Expected result**: the pod logs print the contents of `app.properties`, and `/etc/config` contains one file per ConfigMap key.

A volume-mounted ConfigMap exposes each key as a file under the mount path. Unlike environment variables, files mounted from a ConfigMap are refreshed automatically when the ConfigMap changes, which makes the volume approach the right choice for applications that read their configuration from disk.

## Exercise 4 – Create and consume a Secret

Create a database credential Secret, inspect how it is stored, then inject its values into a Pod as environment variables.

### Solution

```bash
kubectl create secret generic db-creds \
  --from-literal=username=admin \
  --from-literal=password='SuperS3cr3t!'

# Verify (values are base64-encoded in the output)
kubectl get secret db-creds -o yaml

# Decode manually
kubectl get secret db-creds -o jsonpath='{.data.password}' | base64 -d
```

```yaml
# secret-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-pod
spec:
  containers:
    - name: app
      image: busybox:1.37.0
      command: ["sh", "-c", "test -n \"$DB_USER\" && test -n \"$DB_PASS\" && echo 'credentials present (values hidden)' && sleep 3600"]
      env:
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: db-creds
              key: username
        - name: DB_PASS
          valueFrom:
            secretKeyRef:
              name: db-creds
              key: password
```

```bash
kubectl apply -f secret-pod.yaml
kubectl wait pod/secret-pod --for=condition=Ready --timeout=120s
kubectl logs secret-pod
```

> **Expected result**: API values are base64-encoded and the deliberately fictional password can be decoded; Pod logs report only `credentials present (values hidden)`.

Secrets are consumed exactly like ConfigMaps but their values are base64-encoded in the API. Base64 is an encoding, not encryption - anyone able to read the Secret can decode it - so real protection relies on RBAC and etcd encryption at rest. Use `secretKeyRef` to inject individual keys as environment variables.

## Exercise 5 – Observe live ConfigMap updates

Mount a ConfigMap as a volume into a Pod that reads the file in a loop, then update the ConfigMap and watch the mounted file refresh without restarting the Pod.

### Solution

```bash
# Create a configmap with a message
kubectl create configmap live-config --from-literal=message="Hello, World!"

# Create a pod that reads the file every 5 seconds
kubectl run live-reader --image=busybox:1.37.0 \
  --overrides='{"spec":{"containers":[{"name":"live-reader","image":"busybox:1.37.0","command":["sh","-c","while true; do cat /etc/live/message; echo; sleep 5; done"],"volumeMounts":[{"name":"cfg","mountPath":"/etc/live"}]}],"volumes":[{"name":"cfg","configMap":{"name":"live-config"}}]}}'

kubectl wait pod/live-reader --for=condition=Ready --timeout=120s
# Terminal 1: watch; stop with Ctrl+C
kubectl logs -f live-reader

# Terminal 2: update
kubectl create configmap live-config --from-literal=message="Updated message!" --dry-run=client -o yaml | kubectl apply -f -

# Refresh is eventual, not a fixed deadline.
```

> **Expected result**: logs repeat `Hello, World!`, then eventually switch to `Updated message!` without Pod recreation.

Delay depends on kubelet sync period and change-detection/cache strategy. Normal mounted files update, but `subPath` mounts do not; the application must reopen/reload files. This loop explicitly rereads the file. Environment consumers need Pod recreation. Dry-run/apply updates the API object, not an immediate guaranteed refresh in each Pod.

## Cleanup

```bash
kubectl delete pod configmap-env-pod configmap-vol-pod secret-pod live-reader --ignore-not-found
kubectl delete configmap app-config app-file-config live-config --ignore-not-found
kubectl delete secret db-creds --ignore-not-found
rm -f app.properties
```
