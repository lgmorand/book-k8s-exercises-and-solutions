# Exercises: Role-Based Access Control (RBAC)

These solutions mirror RBAC (book, Chapter 20). Use Bash and an administrator identity with RBAC creation and impersonation permissions on a disposable cluster. APIs work on 1.28+. The cumulative lab uses default; set the context namespace to default or add `-n default` to every namespaced command. Expected denials assume no other bindings grant additional rights.

## Exercise 1 – Create a namespace-scoped read-only role

Create a `Role` that grants read access to the most common resources in the `default` namespace. Use only the `get`, `list`, and `watch` verbs so the role can inspect resources without modifying or deleting them.

### Solution

```yaml
# readonly-role.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: viewer
  namespace: default
rules:
  - apiGroups: ["", "apps", "batch"]
    resources: ["pods", "deployments", "services", "jobs"]
    verbs: ["get", "list", "watch"]
```

```bash
kubectl apply -f readonly-role.yaml
kubectl describe role viewer -n default
```

A `Role` is namespace-scoped, so the `viewer` rules only apply in `default`. Listing the core group (`""`) alongside `apps` and `batch` lets a single rule cover Pods and Services (core), Deployments (apps), and Jobs (batch) with the same read-only verb set.

## Exercise 2 – Bind the role to a ServiceAccount

A Role has no effect until it is bound to a subject. Create a dedicated `ServiceAccount` and a `RoleBinding` that grants it the `viewer` Role from Exercise 1, then verify the permissions with `kubectl auth can-i`.

### Solution

```yaml
# viewer-sa-binding.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: readonly-sa
  namespace: default
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: viewer-binding
  namespace: default
subjects:
  - kind: ServiceAccount
    name: readonly-sa
    namespace: default
roleRef:
  kind: Role
  name: viewer
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f viewer-sa-binding.yaml

# Verify the permissions
kubectl auth can-i list pods \
  --as=system:serviceaccount:default:readonly-sa

kubectl auth can-i delete pods \
  --as=system:serviceaccount:default:readonly-sa
# Expected: yes / no
```

The `RoleBinding` links the `readonly-sa` subject to the `viewer` Role, so `list pods` returns `yes` while `delete pods` returns `no` - the binding only grants the verbs defined in the Role. Using a dedicated ServiceAccount instead of `default` makes the permissions explicit and easy to audit.

## Exercise 3 – Use a Pod with a dedicated ServiceAccount

Assign the `readonly-sa` ServiceAccount to a Pod and confirm that the Pod can list resources (as allowed by the binding) but is blocked from performing any write operations.

### Solution

```yaml
# rbac-demo-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: rbac-demo
  namespace: default
spec:
  serviceAccountName: readonly-sa
  containers:
    - name: kubectl
      image: curlimages/curl:8.12.1
      command: ["sh", "-c"]
      args:
        - |
          SA=/var/run/secrets/kubernetes.io/serviceaccount
          curl -fsS --cacert "$SA/ca.crt" \
            --oauth2-bearer "$(cat "$SA/token")" \
            https://kubernetes.default.svc/api/v1/namespaces/default/pods
          sleep 3600
      resources:
        requests:
          cpu: "50m"
          memory: "32Mi"
```

```bash
kubectl apply -f rbac-demo-pod.yaml
kubectl wait -n default --for=condition=Ready pod/rbac-demo --timeout=120s
# The Pod can list pods (allowed by the 'viewer' role)...
kubectl logs rbac-demo

# ...but cannot delete them
kubectl exec -n default rbac-demo -- sh -c '
  SA=/var/run/secrets/kubernetes.io/serviceaccount
  curl -sS --cacert "$SA/ca.crt" \
    --oauth2-bearer "$(cat "$SA/token")" \
    -X DELETE https://kubernetes.default.svc/api/v1/namespaces/default/pods/rbac-demo
'
```

The Pod authenticates as system:serviceaccount:default:readonly-sa using its projected token and CA. Logs show a PodList; the DELETE call returns a Status with Forbidden and code 403. Do not print the token. The Role does not grant delete, but RBAC has no deny: another binding could still authorise it.

## Exercise 4 – Inspect existing RBAC rules

Auditing who can do what is critical for security. Use `kubectl` (and `jq`) to reveal all ClusterRoleBindings, identify subjects holding the powerful `cluster-admin` role, and list the RoleBindings in the `kube-system` namespace.

### Solution

```bash
# List all ClusterRoleBindings (shows who has cluster-wide access)
kubectl get clusterrolebindings -o wide

# Find all subjects with cluster-admin access
kubectl get clusterrolebindings -o json \
  | jq '.items[] | select(.roleRef.name=="cluster-admin") | .subjects'

# See all permissions granted in a namespace
kubectl get rolebindings -n kube-system -o wide
```

These queries reveal bindings to the named cluster-admin role, not every possible custom role with equivalent power. Bindings contain references and subjects; inspect Role and ClusterRole rules to find permissions. Use the chapter's jq filters for bind/escalate/impersonate and wildcards, then match those definitions to their bindings.

## Additional scenario – Reusable ClusterRole, limited grant

```bash
kubectl create serviceaccount reusable-sa -n default
kubectl auth can-i list pods -n default --as=system:serviceaccount:default:reusable-sa
# no on a fresh lab
kubectl create rolebinding reusable-viewer -n default --clusterrole=view \
  --serviceaccount=default:reusable-sa
kubectl auth can-i list pods -n default --as=system:serviceaccount:default:reusable-sa
kubectl auth can-i list pods -n kube-system --as=system:serviceaccount:default:reusable-sa
# yes, no on a fresh lab
kubectl delete rolebinding reusable-viewer -n default
kubectl auth can-i list pods -n default --as=system:serviceaccount:default:reusable-sa
# no on a fresh lab
kubectl delete serviceaccount reusable-sa -n default
kubectl auth reconcile -f readonly-role.yaml --dry-run=client
kubectl auth reconcile -f readonly-role.yaml
```

A ClusterRole definition does not make a RoleBinding cluster-wide. Reconcile compares RBAC permissions semantically and preserves extra rules/subjects by default; explicit removal flags prune them. An immutable roleRef change can still delete/recreate a binding. Apply instead uses three-way patching or SSA ownership, not textual replacement.

## Cleanup

```bash
kubectl delete role viewer -n default --ignore-not-found
kubectl delete rolebinding viewer-binding -n default --ignore-not-found
kubectl delete serviceaccount readonly-sa -n default --ignore-not-found
kubectl delete pod rbac-demo --ignore-not-found
```
