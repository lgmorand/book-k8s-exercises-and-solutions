# Exercises: Security Contexts

These solutions mirror Security Contexts (book, Chapter 19). Use Bash and Linux Pods on a disposable cluster. Core settings work on 1.28+; structured AppArmor needs 1.30+ and enabled Node support. Exercises 1–3 assume your context namespace is default and does not enforce restricted PSA; Exercise 4 creates its own namespace. Run one copy of each Task/Solution sequence.

## Exercise 1 – Run a container as a non-root user

Create a Pod that runs as a specific non-root user and verify it. Then try to create a Pod that runs as root and observe Pod Security Admission (PSA) behaviour.

### Solution

```yaml
# nonroot-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: nonroot-pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 3000
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "id && sleep 3600"]
      resources:
        requests:
          cpu: "50m"
          memory: "32Mi"
```

```bash
kubectl apply -f nonroot-pod.yaml
kubectl wait --for=condition=Ready pod/nonroot-pod --timeout=120s
kubectl logs nonroot-pod    # should show: uid=1000 gid=3000
```

Now try to create a Pod that runs as root and observe PSA behaviour:

```yaml
# root-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: root-pod
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "id && sleep 3600"]
      securityContext:
        runAsUser: 0          # explicitly root
      resources:
        requests:
          cpu: "50m"
          memory: "32Mi"
```

```bash
kubectl apply -f root-pod.yaml
kubectl wait --for=condition=Ready pod/root-pod --timeout=120s
kubectl logs root-pod       # shows uid=0 – root inside the container
```

> **Note**: In a namespace with PSA `restricted` enforcement, the root Pod would be rejected. In a `baseline` or unconfigured namespace it is allowed-illustrating why you need explicit security policies.

The Pod security context pins UID and GID. Without overrides, the image USER determines identity, not the mere presence or absence of a security context. runAsNonRoot prevents root startup. Namespace PSA and other admission checks can also reject the Pod.

## Exercise 2 – Enforce a read-only root filesystem

Create a Pod with `readOnlyRootFilesystem: true` and verify that the container cannot write to its root filesystem, while an `emptyDir` mounted at `/tmp` stays writable.

### Solution

```yaml
# readonly-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: readonly-pod
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo test > /etc/illegal-write 2>&1 || echo 'Write blocked as expected'; sleep 3600"]
      securityContext:
        readOnlyRootFilesystem: true
      volumeMounts:
        - name: tmp
          mountPath: /tmp      # allow writes in /tmp only
      resources:
        requests:
          cpu: "50m"
          memory: "32Mi"
  volumes:
    - name: tmp
      emptyDir: {}
```

```bash
kubectl apply -f readonly-pod.yaml
kubectl wait --for=condition=Ready pod/readonly-pod --timeout=120s
kubectl logs readonly-pod    # should show "Write blocked as expected"

# Verify that writing to the allowed /tmp path works
kubectl exec readonly-pod -- sh -c "echo 'allowed' > /tmp/test.txt && cat /tmp/test.txt"
```

The root filesystem is read-only, while emptyDir at /tmp stays writable. emptyDir survives container restarts within the same Pod; its data disappears when that Pod is removed, not whenever a container restarts.

## Exercise 3 – Drop Linux capabilities

Create a Pod that drops all capabilities. Inspect the local process masks and no_new_privs rather than inferring privileges from external network reachability.

### Solution

```yaml
# drop-caps-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: drop-caps-pod
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
      resources:
        requests:
          cpu: "50m"
          memory: "32Mi"
```

```bash
kubectl apply -f drop-caps-pod.yaml
kubectl wait --for=condition=Ready pod/drop-caps-pod --timeout=120s

kubectl exec drop-caps-pod -- sh -c 'grep -E "^(CapEff|CapPrm|CapBnd|NoNewPrivs):" /proc/1/status'
# Local behavioral check: non-root cannot change /tmp ownership to root
kubectl exec drop-caps-pod -- chown 0:0 /tmp
```

> **Expected result**: the effective, permitted, and bounding masks are zero, NoNewPrivs is 1, and chown to root fails.

NET_RAW controls raw sockets, but ping implementations may use ICMP datagram sockets allowed by ping_group_range. A ping result also depends on routing and firewalls. The /proc masks provide local evidence that capabilities were dropped; do not treat a ping success or timeout as proof either way, and do not grant extra capabilities just to make ping work.

## Exercise 4 – Apply Pod Security Admission to a namespace

Create a dedicated namespace, enforce the `restricted` PSA profile, confirm it blocks a non-compliant Pod, then deploy a compliant Pod that is admitted.

### Solution

```bash
# Create a namespace with restricted enforcement
kubectl create namespace psa-test
kubectl label namespace psa-test \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=v1.37 \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/warn-version=v1.37
```

Try to create a non-compliant Pod (running as root, no security context):

```bash
kubectl run insecure --image=nginx:1.30 -n psa-test
```

> **Expected result**: rejection mentions `restricted:v1.37`. On a 1.28 cluster use v1.28 for both profile version labels.

Now configure nginx so UID 101 can actually run it: use port 8080, move PID and temporary files to /tmp, and bypass entrypoint configuration rewriting. fsGroup makes this emptyDir writable; it does not change all image files or universally change every volume type.

```yaml
# compliant-pod.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nonroot-nginx-config
  namespace: psa-test
data:
  nginx.conf: |
    worker_processes 1;
    pid /tmp/nginx.pid;
    error_log /dev/stderr;
    events { worker_connections 128; }
    http {
      access_log /dev/stdout;
      client_body_temp_path /tmp/client_temp;
      proxy_temp_path /tmp/proxy_temp;
      fastcgi_temp_path /tmp/fastcgi_temp;
      uwsgi_temp_path /tmp/uwsgi_temp;
      scgi_temp_path /tmp/scgi_temp;
      server {
        listen 8080;
        location / { return 200 "non-root nginx\n"; }
      }
    }
---
apiVersion: v1
kind: Pod
metadata:
  name: compliant-pod
  namespace: psa-test
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 101
    runAsGroup: 101
    fsGroup: 101
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: nginx:1.30
      command: ["nginx"]
      args: ["-g", "daemon off;"]
      ports:
        - containerPort: 8080
      readinessProbe:
        httpGet:
          path: /
          port: 8080
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
      volumeMounts:
        - name: config
          mountPath: /etc/nginx/nginx.conf
          subPath: nginx.conf
          readOnly: true
        - name: tmp
          mountPath: /tmp
      resources:
        requests:
          cpu: "50m"
          memory: "32Mi"
  volumes:
    - name: config
      configMap:
        name: nonroot-nginx-config
    - name: tmp
      emptyDir: {}
```

```bash
kubectl apply -f compliant-pod.yaml
kubectl wait -n psa-test --for=condition=Ready pod/compliant-pod --timeout=120s
kubectl get pod compliant-pod -n psa-test
kubectl logs compliant-pod -n psa-test
kubectl exec compliant-pod -n psa-test -- id
kubectl port-forward -n psa-test pod/compliant-pod 8080:8080
```

In another terminal run `curl -fsS http://localhost:8080`; expect `non-root nginx`. Stop forwarding with Ctrl+C. Restricted admission does not guarantee runtime readiness, hence the wait, logs, and HTTP test. This Pod drops all capabilities and uses an unprivileged port.

Restricted **does not require readOnlyRootFilesystem**. Change only that field to false in the file and run `kubectl apply --dry-run=server -f compliant-pod.yaml` before initial creation, or use a new Pod name if the Pod already exists; admission still accepts it. Security settings of a running bare Pod are generally immutable. Keep read-only root FS as extra hardening, not as a PSA requirement. The ConfigMap subPath mount does not receive live configuration updates.

## Cleanup

```bash
kubectl delete pod nonroot-pod root-pod readonly-pod drop-caps-pod --ignore-not-found
kubectl delete namespace psa-test --ignore-not-found
```
