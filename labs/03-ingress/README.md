# Lab 003 — HTTP Load Balancing with Ingress

## Objective

Develop practical Kubernetes Ingress administration and troubleshooting skills through hands-on exercises covering:

- Namespace and context management
- Ingress controllers and IngressClasses
- Host-based routing
- Path-based routing
- URL rewriting
- TLS Secrets and TLS termination
- HTTP and HTTPS connectivity
- Ingress and Service troubleshooting

## Environment

| Component | Configuration |
|---|---|
| Kubernetes | Minikube |
| CLI | kubectl |
| Ingress controller | ingress-nginx |
| IngressClass | nginx |
| Namespace | cka-ingress |
| Web application | nginx:1.27 |
| API application | httpd:2.4 |
| Replicas | 2 per Deployment |
| Client tools | curl, OpenSSL |

## Architecture

```mermaid
flowchart TD
    Client[HTTP / HTTPS Client] --> Controller[NGINX Ingress Controller]
    Controller --> Web[web-svc:8080]
    Controller --> API[api-svc:9090]
    Web --> Nginx[NGINX Pods:80]
    API --> Apache[Apache Pods:80]
    TLS[TLS Secret: web-tls] -.-> Controller
```

A single Ingress controller provides Layer 7 routing for multiple applications based on HTTP hostnames and URL paths.

## Exercise 1 — Verify the Ingress Environment

Inspect the existing Kubernetes environment:

```bash
minikube status
kubectl config current-context
kubectl get ingressclass
kubectl get ingress -A
kubectl get deployments,svc -A
```

The Minikube cluster already contained an operational ingress-nginx controller.

| Component | Observed configuration |
|---|---|
| Controller namespace | ingress-nginx |
| IngressClass | nginx |
| Controller Deployment | ingress-nginx-controller |
| Controller Service type | NodePort |
| HTTP NodePort | 32084 |
| HTTPS NodePort | 30874 |

**Key takeaway:** An Ingress resource defines routing rules, while an Ingress controller implements them. Creating an Ingress resource alone does not enable traffic routing.

## Exercise 2 — Namespace and Context Management

Create a dedicated namespace:

```bash
kubectl create namespace cka-ingress
```

Configure the current context:

```bash
kubectl config set-context --current --namespace=cka-ingress
kubectl config get-contexts
```

Verify resources:

```bash
kubectl get deploy,svc,pods
```

### Issue Encountered

The initial backend resources were created in the default namespace rather than cka-ingress.

Changing the context's default namespace did not move the existing resources.

The workloads were recreated in the correct namespace for subsequent exercises.

**Key takeaway:** Namespaces scope Kubernetes resources. Changing the context namespace affects subsequent commands but does not relocate existing resources.

## Exercise 3 — Create Backend Workloads

Create the web and API Deployments:

```bash
kubectl create deployment web \
  --image=nginx:1.27 \
  --replicas=2

kubectl create deployment api \
  --image=httpd:2.4 \
  --replicas=2
```

Expose the Deployments:

```bash
kubectl expose deployment web \
  --name=web-svc \
  --type=ClusterIP \
  --port=8080 \
  --target-port=80

kubectl expose deployment api \
  --name=api-svc \
  --type=ClusterIP \
  --port=9090 \
  --target-port=80
```

Verify:

```bash
kubectl get deploy,svc,pods

kubectl get endpointslices \
  -l kubernetes.io/service-name=web-svc

kubectl get endpointslices \
  -l kubernetes.io/service-name=api-svc
```

### Observed Configuration

| Service | ClusterIP | Port | TargetPort |
|---|---|---|---|
| web-svc | 10.103.113.65 | 8080 | 80 |
| api-svc | 10.100.48.33 | 9090 | 80 |

Both Deployments maintained two running Pods, and both Services discovered their backend endpoints.

**Key takeaway:** Ingress backends reference the Service port, not the application's target port.

## Exercise 4 — Host-Based Routing

Generate an Ingress manifest:

```bash
kubectl create ingress web-ingress \
  --class=nginx \
  --rule='web.lab.example.com/*=web-svc:8080' \
  --dry-run=client -o yaml > /tmp/web-ingress.yaml
```

Apply and verify:

```bash
kubectl apply -f /tmp/web-ingress.yaml
kubectl get ingress
kubectl describe ingress web-ingress
```

The asterisk in the imperative rule generates `pathType: Prefix`.

### Test Connectivity

Forward the Ingress controller's HTTP port:

```bash
kubectl port-forward -n ingress-nginx \
  svc/ingress-nginx-controller 8080:80
```

From another terminal:

```bash
curl http://localhost:8080

curl -H 'Host: web.lab.example.com' \
  http://localhost:8080
```

### Observed Results

| Request | Result |
|---|---|
| Default Host header | HTTP 404 |
| Matching Host header | NGINX welcome page |

### DNS and HTTP Host Headers

DNS resolves a hostname to an IP address. The HTTP Host header identifies the requested website.

By overriding the Host header, Ingress routing can be tested without configuring external DNS.

**Key takeaway:** Ingress operates at Layer 7 and can distinguish requests sharing the same destination IP and TCP port.

## Exercise 5 — Multiple Hostnames and Backend Port Troubleshooting

Create a second Ingress:

```bash
kubectl create ingress api-ingress \
  --class=nginx \
  --rule='api.lab.example.com/*=api-svc:9090'
```

### Issue Encountered

The initial API Ingress incorrectly referenced Service port 8080 instead of 9090.

The application returned:

```text
503 Service Temporarily Unavailable
```

### Investigation

```bash
kubectl describe ingress api-ingress
kubectl describe svc api-svc
```

### Root Cause

The Ingress backend referenced a port that did not exist on api-svc.

### Resolution

```bash
kubectl edit ingress api-ingress
```

Correct the backend port:

```yaml
backend:
  service:
    name: api-svc
    port:
      number: 9090
```

Verify both applications:

```bash
curl -H 'Host: api.lab.example.com' \
  http://localhost:8080

curl -H 'Host: web.lab.example.com' \
  http://localhost:8080
```

### Observed Results

| Hostname | Response |
|---|---|
| web.lab.example.com | Welcome to nginx! |
| api.lab.example.com | It works! |

Both applications were accessible through the same Ingress controller and port-forwarding session.

**Key takeaway:** Different Services can use identical port numbers without conflicting because each Service has its own network identity.

## Exercise 6 — Path-Based Routing

Generate an Ingress containing multiple routing rules:

```bash
kubectl create ingress apps-ingress \
  --class=nginx \
  --rule='apps.lab.example.com/web*=web-svc:8080' \
  --rule='apps.lab.example.com/api*=api-svc:9090' \
  --dry-run=client -o yaml > /tmp/apps-ingress.yaml
```

Apply:

```bash
kubectl apply -f /tmp/apps-ingress.yaml
kubectl describe ingress apps-ingress
```

### Routing Configuration

| Host | Path | Backend |
|---|---|---|
| apps.lab.example.com | /web | web-svc:8080 |
| apps.lab.example.com | /api | api-svc:9090 |

Test:

```bash
curl -i -H 'Host: apps.lab.example.com' \
  http://localhost:8080/web

curl -i -H 'Host: apps.lab.example.com' \
  http://localhost:8080/api

curl -i -H 'Host: apps.lab.example.com' \
  http://localhost:8080/api-v2
```

### Issue Encountered — HTTP 400

Including the URL path in the Host header produced an HTTP 400 response.

Incorrect:

```bash
curl -H 'Host: apps.lab.example.com/web' \
  http://localhost:8080
```

Correct:

```bash
curl -H 'Host: apps.lab.example.com' \
  http://localhost:8080/web
```

### Issue Encountered — HTTP 404

Both backend applications returned HTTP 404 because they served their welcome pages at the root path.

| Request | Observed response source |
|---|---|
| /web | NGINX backend |
| /api | Apache backend |
| /api-v2 | Ingress controller |
| / | Ingress controller |

**Key takeaway:** An Ingress matching a URL path does not automatically rewrite that path. HTTP 404 responses can originate from either the Ingress controller or the backend application.

## Exercise 7 — URL Rewriting

Configure the ingress-nginx rewrite annotation:

```bash
kubectl annotate ingress apps-ingress \
  nginx.ingress.kubernetes.io/rewrite-target=/
```

Verify:

```bash
kubectl describe ingress apps-ingress
```

Retest the application paths.

### Observed Results

| Path | Before rewriting | After rewriting |
|---|---|---|
| /web | 404 | 200 — NGINX |
| /api | 404 | 200 — Apache |
| /api-v2 | 404 | 200 — Apache |
| / | 404 | 404 |

### Controller-Specific Behavior

Standard Kubernetes Prefix matching operates on path segments. Under standard behavior, /api-v2 does not match /api.

However, ingress-nginx's rewrite annotation can enforce regex-based location matching for the hostname. This behavior was observed when /api-v2 returned the Apache welcome page after rewriting was enabled.

**Key takeaway:** Distinguish standard Kubernetes API behavior from controller-specific extensions. URL rewriting is supplemental practice rather than a portable Ingress API feature.

## Exercise 8 — TLS Termination

### Generate a Lab Certificate

Generate a self-signed certificate with a matching Subject Alternative Name:

```bash
openssl req -x509 -nodes -days 365 \
  -newkey rsa:2048 \
  -keyout /tmp/web.key \
  -out /tmp/web.crt \
  -subj "/CN=web.lab.example.com" \
  -addext "subjectAltName=DNS:web.lab.example.com"
```

### Create a TLS Secret

```bash
kubectl create secret tls web-tls \
  --cert=/tmp/web.crt \
  --key=/tmp/web.key \
  -n cka-ingress
```

Verify:

```bash
kubectl describe secret web-tls -n cka-ingress
```

The Secret type was `kubernetes.io/tls` and contained:

- tls.crt
- tls.key

### Configure Ingress TLS

```bash
kubectl edit ingress web-ingress
```

Add the following under spec:

```yaml
tls:
  - hosts:
      - web.lab.example.com
    secretName: web-tls
```

The existing backend Service port remains 8080.

### Test HTTPS

Forward the controller's HTTPS port:

```bash
kubectl port-forward -n ingress-nginx \
  svc/ingress-nginx-controller 8443:443
```

Initial test:

```bash
curl -v https://localhost:8443
```

The TLS handshake reached the server, but certificate verification failed.

Test while temporarily bypassing certificate verification:

```bash
curl -k \
  --resolve web.lab.example.com:8443:127.0.0.1 \
  https://web.lab.example.com:8443
```

Test with certificate verification enabled:

```bash
curl --cacert /tmp/web.crt \
  --resolve web.lab.example.com:8443:127.0.0.1 \
  https://web.lab.example.com:8443
```

The NGINX welcome page was returned successfully with certificate trust and hostname verification enabled.

### TLS Concepts

| Concept | Purpose |
|---|---|
| TLS termination | Decrypts HTTPS traffic at the Ingress controller |
| SNI | Identifies the requested hostname during the TLS handshake |
| HTTP Host header | Identifies the requested hostname at the HTTP layer |
| curl --resolve | Temporarily overrides DNS resolution |
| curl --cacert | Specifies a trusted certificate or CA bundle |
| curl -k | Disables certificate verification, not encryption |

**Key takeaway:** TLS can terminate at the Ingress controller while backend applications continue using HTTP. The TLS Secret must reside in the same namespace as the Ingress.

## Exercise 9 — Service Selector Troubleshooting

### Scenario

The API application returns HTTP 503 through Ingress despite both Apache Pods being healthy.

### Baseline

| Component | Configuration |
|---|---|
| Deployment | api — 2/2 ready |
| Service | api-svc |
| Selector | app=api |
| ClusterIP | 10.100.48.33 |
| Service port | 9090 |
| TargetPort | 80 |

### Simulate the Failure

```bash
kubectl edit svc api-svc
```

Change the selector:

```yaml
selector:
  app: broken
```

### Investigation

```bash
kubectl get pods
kubectl describe pods -l app=api
kubectl describe svc api-svc
kubectl describe ingress api-ingress

kubectl get endpointslices \
  -l kubernetes.io/service-name=api-svc
```

Test connectivity:

```bash
curl -H 'Host: api.lab.example.com' \
  http://localhost:8080
```

### Observed Failure

- Both Apache Pods remained running and ready.
- Neither Pod restarted.
- The API EndpointSlice contained no backend addresses.
- The API Ingress returned HTTP 503.
- The web application's endpoints remained available.

### Root Cause

The Service selector did not match the Apache Pod labels.

### Resolution

Restore the correct Service selector:

```yaml
selector:
  app: api
```

Verify EndpointSlice reconciliation:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=api-svc
```

The original backend addresses were restored:

```text
10.244.1.29:80
10.244.1.30:80
```

Retest API connectivity:

```bash
curl -H 'Host: api.lab.example.com' \
  http://localhost:8080
```

Verify web HTTPS connectivity:

```bash
curl --cacert /tmp/web.crt \
  --resolve web.lab.example.com:8443:127.0.0.1 \
  https://web.lab.example.com:8443
```

Both applications responded successfully without restarting the Deployments or Ingress controller.

### Additional Observation — HTTP 308

The web Ingress returned HTTP 308 when accessed over HTTP after TLS was enabled.

This was the controller's HTTP-to-HTTPS redirect behavior, not an application failure.

## Controller Responsibilities

| Controller | Responsibility |
|---|---|
| Deployment controller | Manages ReplicaSets |
| ReplicaSet controller | Maintains desired Pod replicas |
| EndpointSlice controller | Maintains backend endpoint membership |
| Ingress controller | Implements HTTP/HTTPS routing |

When a Service selector is corrected, the EndpointSlice controller reconciles backend membership. The Ingress controller consumes the updated endpoint information and adjusts its routing configuration.

## HTTP Troubleshooting Reference

| Status or error | Potential cause |
|---|---|
| DNS resolution failure | Missing or incorrect DNS record |
| Connection refused | TCP connection could not be established |
| 200 | Successful request |
| 308 | Permanent redirect, such as HTTP to HTTPS |
| 400 | Malformed HTTP request |
| 404 | Unmatched route or missing application resource |
| 503 | Backend unavailable or incorrectly configured |

## Troubleshooting Workflow

```text
Verify Ingress controller
        |
Verify IngressClass
        |
Inspect hostname and path rules
        |
Verify backend Service name and port
        |
Compare Service selectors and Pod labels
        |
Inspect EndpointSlices
        |
Verify application listening port
        |
Test HTTP / HTTPS connectivity
        |
Validate TLS configuration
```

## Reproduce the Lab

### Prerequisites

- Running Kubernetes cluster
- Compatible ingress-nginx controller
- IngressClass named nginx
- kubectl
- curl
- OpenSSL

The ingress-nginx controller is used to reproduce the observed lab behavior. It is a legacy controller and is not recommended for new production deployments.

From the repository root, create the namespace first:

```bash
kubectl apply -f labs/03-ingress/manifests/namespace.yaml
```

Generate the certificate and create the web-tls Secret using the commands in Exercise 8.

Apply the remaining resources:

```bash
kubectl apply -f labs/03-ingress/manifests/
```

Verify:

```bash
kubectl get deploy,svc,ingress,pods \
  -n cka-ingress
```

Validate the manifests without modifying existing resources:

```bash
kubectl apply --dry-run=server \
  -f labs/03-ingress/manifests/
```

All eight manifests passed server-side dry-run validation in the existing Minikube environment.

Certificate private keys and TLS Secret data are intentionally excluded from the repository.

## Command Reference

| Command | Purpose |
|---|---|
| kubectl config set-context | Configure context namespace |
| kubectl create ingress | Create Ingress resources |
| kubectl describe ingress | Inspect routing rules and backends |
| kubectl annotate | Manage resource annotations |
| kubectl explain ingress.spec.tls | Discover TLS configuration fields |
| kubectl create secret tls | Create a TLS Secret |
| kubectl port-forward | Forward local traffic to Kubernetes workloads |
| kubectl get eps | Inspect EndpointSlices |
| curl -H | Override HTTP headers |
| curl -i | Display HTTP response headers |
| curl -v | Inspect connection details |
| curl --resolve | Override DNS resolution |
| curl --cacert | Verify certificates using a specified trust source |

## Lessons Learned

1. Ingress resources require an Ingress controller to implement routing.
2. Multiple applications can share a single HTTP/HTTPS entry point.
3. Ingress backends reference Service ports rather than target ports.
4. Hostnames and URL paths are evaluated independently.
5. Prefix matching normally operates on path segments.
6. URL rewriting is controller-specific.
7. TLS termination allows backend applications to continue using HTTP.
8. SNI and HTTP Host headers operate at different stages of a connection.
9. Healthy Pods do not guarantee Service or Ingress connectivity.
10. Kubernetes controllers automatically reconcile configuration changes.
11. HTTP status codes must be interpreted in the context of the component returning them.

## Completion Status

All core practical exercises completed.

All eight reusable manifests passed server-side dry-run validation.

## Next Lab

Lab 004 — Kubernetes Gateway API.

## References

- Kubernetes: Up and Running — Chapter 8, HTTP Load Balancing with Ingress
- [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [Kubernetes Annotations](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/)
- [Kubernetes TLS Secrets](https://kubernetes.io/docs/concepts/configuration/secret/#tls-secrets)
- [Ingress-NGINX Rewrite Examples](https://kubernetes.github.io/ingress-nginx/examples/rewrite/)
- [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/)
