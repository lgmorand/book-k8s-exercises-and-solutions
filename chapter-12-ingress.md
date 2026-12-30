# Exercises: Ingress

These cumulative exercises use a dedicated **kind** cluster, Bash, Helm 3 syntax, OpenSSL 1.1.1+, and host curl. Traefik v3.7.17 / chart 42.3.1 requires Kubernetes 1.30+. ingress-nginx is retired after March 2026; do not install it for this lab. Outputs are illustrative.

## Exercise 1 – Install Traefik in a dedicated kind cluster

Create a separate `ingress-lab` cluster and expose Traefik through node ports 30080 and 30443 mapped to host loopback ports 8080 and 8443. Do not change or delete your existing cluster. Record its context and ensure the two host ports are free.

### Solution

```yaml
# kind-ingress.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    image: kindest/node:v1.37.0@sha256:a1ed56cfb0e7b93589bdf97c8cd566405a265939e3620fc4f5de89adff580ae5
    extraPortMappings:
      - containerPort: 30080
        hostPort: 8080
        listenAddress: "127.0.0.1"
        protocol: TCP
      - containerPort: 30443
        hostPort: 8443
        listenAddress: "127.0.0.1"
        protocol: TCP
```

```yaml
# traefik-values.yaml
image:
  tag: v3.7.17
ingressClass:
  enabled: true
  name: traefik
  isDefaultClass: false
providers:
  kubernetesIngress:
    enabled: true
    strictPrefixMatching: true
  kubernetesCRD:
    enabled: true
service:
  spec:
    type: NodePort
ports:
  web:
    nodePort: 30080
  websecure:
    nodePort: 30443
```

```bash
kubectl config current-context
kind create cluster --name ingress-lab --config kind-ingress.yaml
kubectl config use-context kind-ingress-lab
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm upgrade --install traefik traefik/traefik --version 42.3.1 \
  --namespace traefik --create-namespace -f traefik-values.yaml \
  --wait --timeout 5m
kubectl rollout status deployment/traefik -n traefik
kubectl get pods,service -n traefik
kubectl get ingressclass traefik
```

> **Expected result**: Deployment `traefik` becomes ready, Service `traefik` exposes `80:30080/TCP` and `443:30443/TCP`, and Class `traefik` uses controller `traefik.io/ingress-controller`. Mappings send host traffic into the node's NodePorts, not directly to Pod ports. The chart pins the controller image; `strictPrefixMatching` preserves Kubernetes element-based Prefix semantics. See versioned sources and prerequisites (book, Chapter 12).

Traffic follows host loopback 8080/8443 → kind node 30080/30443 → controller Service → Traefik → backend. No hostNetwork, node labels, cloud load balancer, or privileged host port is required. A blank Ingress `ADDRESS` in this NodePort lab does not itself indicate a routing failure.

## Exercise 2 – Create a basic Ingress

Deploy frontend `nginx:1.30.6` behind `frontend-svc:80` and the multi-architecture image `hashicorp/http-echo:1.0.0` behind `api-svc:80` targeting 5678.

### Solution

```yaml
# apps.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: app
          image: nginx:1.30.6
---
apiVersion: v1
kind: Service
metadata:
  name: frontend-svc
spec:
  selector:
    app: frontend
  ports:
    - port: 80
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: app
          image: hashicorp/http-echo:1.0.0
          args: ["-text=Hello from the API"]
          ports:
            - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: api-svc
spec:
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 5678
```

```bash
kubectl apply -f apps.yaml
kubectl rollout status deployment/frontend
kubectl rollout status deployment/api
```

> **Expected result**: two Deployments and two Services are created. `frontend-svc` forwards port 80 to the nginx container, while `api-svc` exposes port 80 but forwards to the http-echo container's port 5678 via `targetPort`. These Services become the backends the Ingress references next.

## Exercise 3 – Configure path-based routing

Create an Ingress named `demo-ingress` for host `demo.localtest.me` that routes `/` to `frontend-svc` and `/api` to `api-svc`, both with `pathType: Prefix`. Apply it, inspect it, then test the routing with `curl`.

### Solution

```yaml
# ingress-paths.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-ingress
spec:
  ingressClassName: traefik
  rules:
    - host: demo.localtest.me
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-svc
                port:
                  number: 80
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-svc
                port:
                  number: 80
```

```bash
kubectl apply -f ingress-paths.yaml
kubectl get ingress demo-ingress
kubectl describe ingress demo-ingress

# Explicit resolution; no external DNS dependency
curl --resolve demo.localtest.me:8080:127.0.0.1 http://demo.localtest.me:8080/
curl --resolve demo.localtest.me:8080:127.0.0.1 http://demo.localtest.me:8080/api
curl --resolve demo.localtest.me:8080:127.0.0.1 http://demo.localtest.me:8080/api/users
curl --resolve demo.localtest.me:8080:127.0.0.1 http://demo.localtest.me:8080/apiv2
```

> **Expected result**: `/` returns nginx HTML; `/api` and `/api/users` return echo text; `/apiv2` goes to the frontend (normally nginx 404). Prefix matches path elements, not arbitrary strings. Requests preserve their original URI; the echo server accepts any path, so no rewrite is needed. `--resolve` supplies both the local destination and correct Host/SNI. A blank Ingress ADDRESS is normal in this NodePort setup.

## Exercise 4 – Configure TLS with a self-signed certificate

Generate a self-signed certificate for `demo.localtest.me`, store it as a Kubernetes TLS Secret named `demo-tls`, then update `demo-ingress` to serve HTTPS for that host. Test the HTTPS endpoints.

### Solution

```bash
# Generate a self-signed certificate
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt \
  -subj "/CN=demo.localtest.me" \
  -addext "subjectAltName=DNS:demo.localtest.me"

# Create the TLS Secret
kubectl create secret tls demo-tls \
  --cert=tls.crt --key=tls.key

kubectl get secret demo-tls
```

```yaml
# ingress-tls.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-ingress
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - demo.localtest.me
      secretName: demo-tls
  rules:
    - host: demo.localtest.me
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-svc
                port:
                  number: 80
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-svc
                port:
                  number: 80
```

```bash
kubectl apply -f ingress-tls.yaml

# Explicitly trust the lab certificate while retaining SAN validation
curl --cacert tls.crt --resolve demo.localtest.me:8443:127.0.0.1 https://demo.localtest.me:8443/
curl --cacert tls.crt --resolve demo.localtest.me:8443:127.0.0.1 https://demo.localtest.me:8443/api
```

> **Expected result**: the same routes work over HTTPS using `spec.tls[].secretName`. The SAN matches the hostname; `--cacert` supplies trust in this self-signed test certificate. `-k` would bypass verification, but is not required when you explicitly supply trust. Do not use this local hostname for public ACME issuance; the chapter provides a separate complete staging issuer scenario.

## Cleanup

```bash
kubectl delete ingress demo-ingress
kubectl delete deployment frontend api
kubectl delete service frontend-svc api-svc
kubectl delete secret demo-tls --ignore-not-found
rm -f tls.key tls.crt
```

Only if you created `ingress-lab` here:

```bash
helm uninstall traefik -n traefik
kind delete cluster --name ingress-lab
kubectl config use-context <original-context>
```
