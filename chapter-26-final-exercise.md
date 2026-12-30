# Final Exercise: Deliver and Diagnose an Application

Use Bash, the single-node kind reference cluster and a fresh disposable `integration-lab` Namespace. The example uses its `standard` StorageClass and a public image. Check `kubectl get storageclass` first; adapt the class for another cluster. Do not use a PVC containing valuable data. This solution is a learning example, not a production storage design.

## Task

Without looking at the worked solution, create a small application in `integration-lab` that:

1. Runs two `nginx:1.30` replicas behind a ClusterIP Service and uses a readiness probe.
2. Uses a ConfigMap to provide an initial web page and a dynamically provisioned PVC to retain the page and a marker file when a Pod is replaced. This lab's two replicas share a claim on one node; do not generalise this layout to a multi-node database.
3. Uses a dedicated ServiceAccount. Grant it read access to Pods only in the lab Namespace, and check both an allowed and a denied operation.
4. Demonstrates the Service response, then creates a marker in the mounted volume, replaces one Pod, and demonstrates that the marker remains. Record which observation proves which claim.

Predict the result before each change. Save the manifests so you can recreate the same state, and distinguish an API object accepted by the server from an application ready to serve requests.

For a diagnostic challenge, a partner introduces one fault in the disposable Namespace without telling you which one. Start from the user-visible symptom, write down two hypotheses, choose an observation that distinguishes them, fix the smallest cause, and repeat the original functional test.

## Worked solution

Save the following as `integration.yaml`. Start with one replica so the init container seeds the page before a second replica is introduced. The init container copies the page only if it is absent, so replacing a Pod does not overwrite existing content. On this single-node lab, both replicas can mount the same ReadWriteOnce claim. That access mode is node-scoped and does not provide application-level locking.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: integration-lab
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-reader
  namespace: integration-lab
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: integration-lab
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader
  namespace: integration-lab
subjects:
  - kind: ServiceAccount
    name: app-reader
    namespace: integration-lab
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: page
  namespace: integration-lab
data:
  index.html: "Hello from Kubernetes\n"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: page-data
  namespace: integration-lab
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: standard
  resources:
    requests:
      storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: integration-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      serviceAccountName: app-reader
      initContainers:
        - name: seed
          image: busybox:1.36
          command: ["sh", "-c", "test -e /data/index.html || cp /seed/index.html /data/index.html"]
          volumeMounts:
            - name: page
              mountPath: /seed
            - name: data
              mountPath: /data
      containers:
        - name: web
          image: nginx:1.30
          ports:
            - containerPort: 80
          readinessProbe:
            httpGet:
              path: /
              port: 80
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              memory: 128Mi
          volumeMounts:
            - name: data
              mountPath: /usr/share/nginx/html
      volumes:
        - name: page
          configMap:
            name: page
        - name: data
          persistentVolumeClaim:
            claimName: page-data
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: integration-lab
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f integration.yaml
kubectl get pods,pvc,service -n integration-lab
```

Once the first Pod is Ready and the claim is Bound, change `replicas: 1` to `replicas: 2` in `integration.yaml` and reapply it. The file now records the desired final replica count. When recreating the lab with an empty claim, repeat the one-replica initialization first:

```bash
kubectl apply -f integration.yaml
kubectl get pods,pvc,service -n integration-lab
kubectl auth can-i list pods -n integration-lab --as=system:serviceaccount:integration-lab:app-reader
kubectl auth can-i delete pods -n integration-lab --as=system:serviceaccount:integration-lab:app-reader
```

On a fresh lab the authorization answers should be `yes` and `no`. These impersonation checks require your own identity to be allowed to impersonate the ServiceAccount. RBAC is additive; other bindings could grant additional rights. The application does not need an API token, so automounting it is disabled.

Once both Pods are Ready and the claim is Bound, create a client Pod and test the Service from inside the cluster:

```bash
kubectl run client -n integration-lab --image=busybox:1.36 \
  --restart=Never --command -- sleep 3600
kubectl get pod client -n integration-lab
```

When the client is Running, fetch the seeded page, create a marker and list the application Pods:

```bash
kubectl exec -n integration-lab client -- wget -qO- http://web/
kubectl exec -n integration-lab deployment/web -- sh -c 'echo retained > /usr/share/nginx/html/marker.txt'
kubectl get pods -n integration-lab -l app=web
```

Choose one listed Pod name and delete that Pod. After a replacement becomes Ready, inspect the marker directly in that replacement using `kubectl exec -n integration-lab <replacement-pod> -- cat /usr/share/nginx/html/marker.txt`, then run `kubectl exec -n integration-lab client -- wget -qO- http://web/marker.txt`. Both should return `retained`. The HTTP request exercises the Service path for that connection; the direct read demonstrates that the replacement sees data on the PVC. Neither proves multi-node availability or distributed filesystem safety.

## Partner-only fault

After the learner has recorded a successful HTTP response, a partner can change the Service selector in the live object:

```bash
kubectl patch service web -n integration-lab --type=merge -p '{"spec":{"selector":{"app":"missing"}}}'
```

Do not show that command to the learner before diagnosis. The Pod can still be healthy while the Service has no ready matching backend. Compare the Service selector, Pod labels and EndpointSlices; then restore the selector by reapplying `integration.yaml` and repeat the client Pod's HTTP test.

## Cleanup

Delete the Namespace only if it belongs exclusively to this exercise:

```bash
kubectl delete namespace integration-lab
```

Deleting the PVC can cause its dynamically provisioned volume to be deleted, depending on its reclaim policy.
