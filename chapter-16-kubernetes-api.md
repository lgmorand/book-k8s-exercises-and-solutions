# Exercises: The Kubernetes API

These exercises mirror the ones at the end of the Kubernetes API chapter (book, Chapter 16). Use Bash, curl, jq, and an administrator identity able to create the lab RBAC objects and impersonate its ServiceAccount. Core APIs work on 1.28+. Use a fresh disposable cluster; expected `yes`/`no` results assume no other bindings grant the lab ServiceAccount extra rights. Task and Solution blocks are alternatives, not commands to execute twice.

## Exercise 1 – Discover API groups and resource endpoints

List the API groups and resource types known to your cluster, then identify the correct endpoint family for `Pod`, `Deployment`, and `Ingress`.

```bash
kubectl api-versions
kubectl api-resources
kubectl api-resources -o wide | grep -E "pods|deployments|ingresses"
```

### Solution

```bash
kubectl api-versions
# v1
# apps/v1
# networking.k8s.io/v1
# ...

kubectl api-resources -o wide | grep -E "pods|deployments|ingresses"
# pods          po       v1                     true   Pod
# deployments   deploy   apps/v1                true   Deployment
# ingresses     ing      networking.k8s.io/v1   true   Ingress
```

The `APIVERSION` column tells you which endpoint family each resource belongs to: a value with no slash (`v1`) means the legacy core group served under `/api/v1`, while a `group/version` value means a named group served under `/apis/<group>/<version>`. So `Pod` lives under `/api/v1`, `Deployment` under `/apis/apps/v1`, and `Ingress` under `/apis/networking.k8s.io/v1`.

## Exercise 2 – Query the API directly via kubectl proxy

Start a local proxy to the API server, then use `curl` to count the Pods and Deployments in the `default` namespace.

```bash
kubectl proxy --port=8001
```

In another terminal:

```bash
curl http://localhost:8001/api/v1/namespaces/default/pods | jq '.items | length'
curl http://localhost:8001/apis/apps/v1/namespaces/default/deployments | jq '.items | length'
```

### Solution

`kubectl proxy` opens a localhost listener that forwards requests with your kubeconfig identity. Do not expose it to other machines. Each curl path reads a collection and jq counts its items; counts depend on your cluster. Stop the proxy with Ctrl+C after the exercise.

## Exercise 3 – Troubleshoot and fix a forbidden API call

Create a ServiceAccount, confirm it is denied permission to list Pods, then create the minimal `Role` and `RoleBinding` needed to grant read access and verify the fix.

```bash
kubectl create serviceaccount api-reader -n default
kubectl auth can-i list pods --as=system:serviceaccount:default:api-reader -n default
```

### Solution

```bash
kubectl create serviceaccount api-reader -n default
kubectl auth can-i list pods --as=system:serviceaccount:default:api-reader -n default
# no
```

The `auth can-i` check returns `no` because the new ServiceAccount has no RBAC rules bound to it. Grant exactly the verbs and resource the API server requires for read access - nothing more:

```yaml
# rbac.yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: api-reader-role
  namespace: default
rules:
  - apiGroups: [""]                   # core API group → Pods live here
    resources: ["pods"]
    verbs: ["get", "list", "watch"]   # least privilege for read-only access
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: api-reader-binding
  namespace: default
subjects:
  - kind: ServiceAccount
    name: api-reader
    namespace: default
roleRef:
  kind: Role
  name: api-reader-role
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl apply -f rbac.yaml
kubectl auth can-i list pods --as=system:serviceaccount:default:api-reader -n default
# yes
```

Authorisation happens after authentication and before admission. An RBAC rejection usually describes the denied `(verb, resource, apiGroup, namespace)` tuple. Map it to minimum Role rules, then bind them to the identity. A 403 is not always RBAC: Pod Security, quota, or other admission can also reject authorised writes. Read the response reason and message rather than granting more permissions blindly.

## Additional practice – CRD readiness and write methods

Install a `Widget` CRD, wait until it is established, create an instance, and update it with `PATCH`. Use these two manifests:

```yaml
# crd-example.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: widgets.example.com
spec:
  group: example.com
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                color:
                  type: string
                size:
                  type: integer
  scope: Namespaced
  names:
    plural: widgets
    singular: widget
    kind: Widget
```

```yaml
# my-widget.yaml
apiVersion: example.com/v1
kind: Widget
metadata:
  name: blue-widget
  namespace: default
spec:
  color: blue
  size: 3
```

```bash
kubectl apply -f crd-example.yaml
kubectl wait --for=condition=Established crd/widgets.example.com --timeout=60s
kubectl apply -f my-widget.yaml
kubectl patch widget blue-widget -n default --type=merge -p '{"spec":{"size":4}}'
kubectl get widget blue-widget -n default -o jsonpath='{.spec.size}{"\n"}'
# 4
kubectl delete widget blue-widget -n default
kubectl delete crd widgets.example.com
```

The instance matches the CRD's integer `size` field. PATCH updates only that field. A CRD does not implement workload reconciliation by itself.

For Kubernetes 1.30+, also try a ValidatingAdmissionPolicy that rejects the `:latest` tag in labelled Namespaces only. Save it as `deny-latest.yaml`:

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: deny-latest-tag
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups:   ["apps"]
        apiVersions: ["v1"]
        operations:  ["CREATE", "UPDATE"]
        resources:   ["deployments"]
  validations:
    - expression: "object.spec.template.spec.containers.all(c, !c.image.endsWith(':latest'))"
      message: "Container images must not use the ':latest' tag."
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: deny-latest-tag-binding
spec:
  policyName: deny-latest-tag
  validationActions: ["Deny"]
  matchResources:
    namespaceSelector:
      matchLabels:
        environment: production
```

```bash
kubectl create namespace api-policy-demo
kubectl label namespace api-policy-demo environment=production
kubectl apply -f deny-latest.yaml
kubectl get validatingadmissionpolicy deny-latest-tag -o yaml
kubectl create deployment rejected -n api-policy-demo --image=nginx:latest --dry-run=server
kubectl create deployment accepted -n api-policy-demo --image=nginx:1.30 --dry-run=server
```

After policy reconciliation, the first dry run is rejected with the policy message and the second passes. No Pods are persisted by these dry runs. Clean up:

```bash
kubectl delete validatingadmissionpolicybinding deny-latest-tag-binding
kubectl delete validatingadmissionpolicy deny-latest-tag
kubectl delete namespace api-policy-demo
```

## Cleanup

```bash
kubectl delete serviceaccount api-reader -n default --ignore-not-found
kubectl delete role api-reader-role -n default --ignore-not-found
kubectl delete rolebinding api-reader-binding -n default --ignore-not-found
```

## Recap

In this chapter you practised:

- discovering **API groups and resource paths** with `kubectl api-versions` and `kubectl api-resources`;
- querying the API server directly through `kubectl proxy` and `curl`;
- diagnosing a forbidden API call and granting the **minimum** RBAC rule to resolve it.
