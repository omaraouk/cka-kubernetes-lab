# Lab 004 — Gateway API

## Overview

Use Envoy Gateway to route HTTP and HTTPS traffic to applications on Minikube. This guide records previously completed interactive practice; the results below are historical observations, not results from a new validation run. The manifests express the final configuration. Commands modify a cluster when run; use a disposable lab cluster and review shared resources first.

## CKA curriculum competencies

The [curriculum tracker](../../docs/curriculum-tracker.md) maps Gateway API and networking troubleshooting to this lab. See the [official CKA curriculum](https://github.com/cncf/curriculum/blob/main/cka/README.md). The core practice is Gateway and HTTPRoute configuration, inspection, and troubleshooting. Weighted splitting, rewriting, and namespace attachment are extended practice, not predictions of exam questions.

## Learning objectives

- Explain Gateway API resources, reconciliation, and request flow.
- Install and inspect a controller and configure HTTP and HTTPS listeners.
- Route by host and path, split traffic, and diagnose broken references.
- Control cross-namespace route attachment and verify TLS.

## Prerequisites

A disposable Minikube cluster, kubectl, Helm, curl, and OpenSSL; permission to install cluster-scoped CRDs and a controller. Run commands from the repository root. This lab reuses the `cka-ingress` namespace, `web` and `api` Deployments, `web-svc` and `api-svc` Services, and optionally `web-tls` from [Lab 003](../03-ingress/README.md). Do not apply all of Lab 003's manifests: its Ingress resources and TLS Secret are not prerequisites here.

## Lab environment

| Component | Environment used |
|---|---|
| Kubernetes | v1.33.1 on Minikube |
| Helm | v4.3.3 |
| Gateway API CRDs | v1.6.1, standard channel |
| Envoy Gateway | v1.9.5, Helm release `eg` in `envoy-gateway-system` |
| Gateway and existing backends | `cka-ingress` |
| Cross-namespace application | `cka-apps` |

The [Envoy Gateway compatibility matrix](https://gateway.envoyproxy.io/news/releases/matrix/) lists Kubernetes 1.33 and Gateway API 1.6.1 for Envoy Gateway 1.9. Helm 4.3.3 is the version used here; the matrix does not establish Helm patch compatibility. The lab's versions and outcomes are historical; consult the current matrix and [installation guide](https://gateway.envoyproxy.io/v1.9/install/install-helm/) before a new installation or upgrade. Local versions and configuration may differ from the exam environment.

## Fundamentals

A **GatewayClass** identifies a controller implementation. A **Gateway** selects a class and declares listeners. An **HTTPRoute** attaches to a Gateway and declares hostname, match, filter, and backend rules. The Envoy Gateway controller watches these Kubernetes resources and reconciles proxy configuration and infrastructure. The Envoy proxy is the data plane: it receives requests and forwards them toward backends. A **Service** defines a stable backend and selects Pods; **EndpointSlices** record eligible endpoint addresses and ports. The actual network path can target endpoints directly depending on controller configuration.

```mermaid
flowchart LR
  GC[GatewayClass eg] --> G[Gateway prod-web]
  R[HTTPRoutes] -->|parentRefs| G
  R -->|backendRefs| S[Services]
  S --> E[EndpointSlices]
  E --> P[Pods]
  G -. watched by .-> C[Envoy Gateway controller]
  R -. watched by .-> C
  S -. watched by .-> C
  E -. watched by .-> C
  C -. reconciles configuration .-> X[Envoy proxy]
  U[Client] -->|HTTP or HTTPS| X
  X -->|HTTP backend traffic| P
```

The dotted edges represent control-plane reconciliation. Client traffic goes to Envoy, not through the Kubernetes API server or controller.

## Guided exercises

### 1. Install and verify prerequisites

Inspect existing resources first; do not replace CRDs managed by another installation without planning ownership and upgrades:

```bash
kubectl config current-context
kubectl api-resources --api-group=gateway.networking.k8s.io
kubectl get crd gateways.gateway.networking.k8s.io
helm list -n envoy-gateway-system
```

For a fresh lab without existing Gateway API CRDs, install the standard channel and Envoy Gateway CRDs separately using the [official Helm instructions](https://gateway.envoyproxy.io/v1.9/install/install-helm/), then prevent the main chart from installing a second copy:

```bash
helm template eg oci://docker.io/envoyproxy/gateway-crds-helm \
  --version v1.9.5 --set crds.gatewayAPI.enabled=true \
  --set crds.gatewayAPI.channel=standard --set crds.envoyGateway.enabled=true \
  | kubectl apply --server-side -f -
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.9.5 -n envoy-gateway-system --create-namespace \
  --set crds.enabled=false
kubectl wait -n envoy-gateway-system deployment/envoy-gateway \
  --for=condition=Available --timeout=5m
kubectl apply -f labs/04-gateway-api/manifests/gatewayclass.yaml
kubectl describe gatewayclass eg
```

This chart-based standard-channel installation supplies the v1.6.1 CRDs bundled with Envoy Gateway 1.9. If compatible provider-managed CRDs exist, follow the guide's provider-managed procedure instead. The chart's default installation includes Gateway API and Envoy Gateway CRDs; do not blindly mix installations. GatewayClass `eg` uses `gateway.envoyproxy.io/gatewayclass-controller`; check `Accepted=True` before continuing.

### 2. Prepare applications and TLS

Create the Lab 003 namespace and only its shared workloads and Services, then label the namespace for the final HTTP listener. Applying these existing resources can update them if they already exist:

```bash
kubectl apply -f labs/03-ingress/manifests/namespace.yaml
kubectl label namespace cka-ingress gateway-access=enabled --overwrite
kubectl apply -f labs/03-ingress/manifests/web-deployment.yaml
kubectl apply -f labs/03-ingress/manifests/web-service.yaml
kubectl apply -f labs/03-ingress/manifests/api-deployment.yaml
kubectl apply -f labs/03-ingress/manifests/api-service.yaml
kubectl rollout status deployment/web -n cka-ingress
kubectl rollout status deployment/api -n cka-ingress
kubectl get secret web-tls -n cka-ingress
```

The original exercise reused Lab 003's TLS Secret and `/tmp/web.crt`. If the Secret or matching certificate is unavailable, create a disposable self-signed certificate with a hostname SAN and replace the Secret only after checking ownership:

```bash
openssl req -x509 -nodes -days 7 -newkey rsa:2048 \
  -keyout /tmp/web.key -out /tmp/web.crt \
  -subj '/CN=web.lab.example.com' \
  -addext 'subjectAltName=DNS:web.lab.example.com'
kubectl create secret tls web-tls -n cka-ingress \
  --cert=/tmp/web.crt --key=/tmp/web.key
```

The `create` command requires the Secret not to exist; if replacing it, coordinate with Lab 003 users because it may serve its Ingress too. Keep the private key and populated Secret out of Git. The client must trust the certificate that actually matches the Secret.

### 3. Gateway and status

Initially the Gateway had only an HTTP listener on port 80 with same-namespace attachment. The final [Gateway](manifests/gateway.yaml) adds HTTPS on 443 for `web.lab.example.com`, `tls.mode: Terminate`, and `certificateRefs` to `web-tls`; the HTTP listener now allows namespaces selected by label, while HTTPS retains `Same`.

```bash
kubectl apply -f labs/04-gateway-api/manifests/gateway.yaml
kubectl describe gateway prod-web -n cka-ingress
kubectl get gateway prod-web -n cka-ingress -o yaml
```

Gateway-level `Accepted` reports whether the controller accepts the Gateway, while `Programmed` reports whether configuration is programmed. `AddressNotAssigned` is a **reason**, observed with `Programmed=False` when no external address was assigned; it is not a separate condition. Inspect each listener's `Accepted`, `Programmed`, and `ResolvedRefs` conditions: `ResolvedRefs` reports whether listener references, such as the certificate, resolve. `attachedRoutes` is a listener status count, not a condition. HTTPRoute parent status also has its own `Accepted` and `ResolvedRefs` conditions. Always inspect the condition reason and message as well as its status.

### 4. Host routing and direct access

```bash
kubectl apply -f labs/04-gateway-api/manifests/web-route.yaml
kubectl apply -f labs/04-gateway-api/manifests/api-route.yaml
kubectl get httproute -n cka-ingress
kubectl describe httproute web-route -n cka-ingress
kubectl describe httproute api-route -n cka-ingress
```

`parentRefs` attach each route to `prod-web`; `hostnames` constrain requests; `rules` contain `matches` and `backendRefs`. Both routes match `PathPrefix: /`: `web.lab.example.com` goes to `web-svc:8080`, and `api.lab.example.com` goes to `api-svc:9090`. These are **Service ports**, not the `targetPort` 80 on which both containers listen. The web hostname attaches to both matching listeners; the API hostname matches HTTP only.

Find the Envoy-managed Service by ownership labels. The default deployment mode uses the controller namespace; inspect the list and confirm exactly one Service before forwarding. Other deployment modes can place it elsewhere.

```bash
kubectl get svc -n envoy-gateway-system \
  -l gateway.envoyproxy.io/owning-gateway-namespace=cka-ingress,gateway.envoyproxy.io/owning-gateway-name=prod-web
ENVOY_SERVICE=$(kubectl get svc -n envoy-gateway-system \
  -l gateway.envoyproxy.io/owning-gateway-namespace=cka-ingress,gateway.envoyproxy.io/owning-gateway-name=prod-web \
  -o jsonpath='{.items[0].metadata.name}')
# In a dedicated terminal; leave running:
kubectl port-forward -n envoy-gateway-system svc/$ENVOY_SERVICE 8888:80 8444:443
```

Wait for the proxy Service and endpoints if discovery is empty. Test from another terminal:

```bash
curl -i -H 'Host: web.lab.example.com' http://localhost:8888/
curl -i -H 'Host: api.lab.example.com' http://localhost:8888/
```

Port-forward reaches the selected Service's Pod directly; it does not require the Gateway's external LoadBalancer address. Thus it can work even while Gateway status says `AddressNotAssigned`, but it does not prove external access works. A LoadBalancer implementation is needed to test address assignment.

### 5. Paths and rewrites

```bash
kubectl apply -f labs/04-gateway-api/manifests/apps-route.yaml
for path in /web /api /api/users /api-v2 /; do
  curl -i -H 'Host: apps.lab.example.com' "http://localhost:8888$path"
done
```

Before rewriting, `/web` and `/api` reached their intended backends but returned backend-generated 404s because the applications served their welcome pages at `/`. The final rules match `/web` and `/api` as path prefixes and use `URLRewrite` with `ReplaceFullPath: /`. Historical results:

| Request | Observed result |
|---|---|
| /web | NGINX welcome page |
| /api | Apache welcome page |
| /api/users | Apache welcome page |
| /api-v2 | HTTP 404 |
| / | HTTP 404 |

`ReplaceFullPath` replaces the entire request path, including any suffix; `ReplacePrefixMatch` replaces only the matching prefix and preserves the suffix. PathPrefix matches path segments, so `/api-v2` does not match `/api`.

### 6. Weighted routing

The [canary route](manifests/canary-route.yaml) uses 50/50 as its final configuration. NGINX and Apache are distinguishable demonstration backends, not two versions of one application. To reproduce the initial 90/10 configuration, change the `web-svc` weight to 90 and `api-svc` to 10, apply the file, test, then restore 50/50 and reapply.

```bash
kubectl apply -f labs/04-gateway-api/manifests/canary-route.yaml
for i in {1..100}; do
  curl -s -H "Host: canary.lab.example.com" \
    http://localhost:8888 | grep -E '<title>'
done | sort | uniq -c
```

Previously observed, not guaranteed:

| Backend | Weight | Requests |
|---|---:|---:|
| NGINX | 90 | 89 |
| Apache | 10 | 11 |
| NGINX | 50 | 49 |
| Apache | 50 | 51 |

Weights are proportional, and individual samples need not match them exactly.

### 7. TLS termination

The HTTPS listener terminates TLS using a Kubernetes TLS Secret (`tls.crt` and `tls.key`) in the Gateway namespace. SNI selects the TLS hostname during handshake; the HTTP Host header (or HTTP/2 authority) selects the route afterward. Client-to-Gateway traffic is encrypted; the configured backend connections use HTTP, not TLS.

```bash
curl -i --cacert /tmp/web.crt \
  --resolve web.lab.example.com:8444:127.0.0.1 \
  https://web.lab.example.com:8444
```

The historical result was HTTP/2 200 and the NGINX welcome page. A self-signed certificate fails ordinary trust verification unless explicitly trusted; `--cacert` and the correct hostname provide verification rather than bypassing it.

### 8. Cross-namespace attachment

```bash
kubectl apply -f labs/04-gateway-api/manifests/frontend-namespace.yaml
kubectl apply -f labs/04-gateway-api/manifests/frontend-deployment.yaml
kubectl apply -f labs/04-gateway-api/manifests/frontend-service.yaml
kubectl apply -f labs/04-gateway-api/manifests/frontend-route.yaml
kubectl rollout status deployment/frontend -n cka-apps
kubectl describe httproute frontend-route -n cka-apps
curl -i -H 'Host: frontend.lab.example.com' http://localhost:8888/
curl -i -H 'Host: web.lab.example.com' http://localhost:8888/
curl -i -H 'Host: api.lab.example.com' http://localhost:8888/
```

Initially `allowedRoutes.namespaces.from: Same` denied the `cka-apps` route: parent status showed `Accepted=False`, reason `NotAllowedByListeners`, and `ResolvedRefs=True`; the request returned HTTP 404. Switching the HTTP listener to `Selector` with `matchLabels: {gateway-access: enabled}` and labeling **both** `cka-ingress` and `cka-apps` allowed the frontend route while retaining web and API attachments. The HTTPS listener remains `Same`. Verify route acceptance and all three responses after the change.

Cross-namespace Gateway attachment is controlled by the listener's `allowedRoutes`. A backend reference into a different namespace is a separate authorization problem, normally requiring a ReferenceGrant in the backend namespace. Here the frontend route and backend are both in `cka-apps`; ReferenceGrant was deferred and was not practised.

## Verification commands and expected outcomes

```bash
kubectl get gatewayclass eg -o yaml
kubectl get gateway prod-web -n cka-ingress -o yaml
kubectl get httproute -A
kubectl get svc,endpointslices,pods -n cka-ingress
kubectl get svc,endpointslices,pods -n cka-apps
```

Check class acceptance, Gateway and listener conditions, route parent acceptance and resolved references, ready Pods, and populated EndpointSlices with the expected backend ports. Exercise the hosts, paths, and HTTPS command above; these are expected outcomes to verify on a new run, not new observations. An unmatched hostname should return 404.

## Troubleshooting scenarios

| Historical symptom | Cause and resolution |
|---|---|
| Gateway `Programmed=False`, `AddressNotAssigned` | External address was not assigned; inspect the LoadBalancer and provide an address implementation. Port-forward can still test the proxy. |
| Unexpected NGINX on localhost:8080 | An existing Minikube SSH tunnel forwarded to an unrelated Service; inspect local listeners and use the identified Envoy Service on 8888. |
| API route HTTP 500; `ResolvedRefs=False`, `PortNotFound` | Backend referenced 8080 or 9080 instead of `api-svc` port 9090; correct the Service port and inspect route status. |
| Backend HTTP 404 | The application did not serve the original path; inspect the match and apply the intended rewrite. |
| TLS verification failed | The self-signed certificate was not trusted; use the matching certificate as a trust anchor and the correct hostname. |
| `NotAllowedByListeners` | Same-namespace policy denied the cross-namespace route; label both namespaces and use the HTTP listener selector. |
| Unknown hostname HTTP 404 | No matching HTTPRoute; inspect route hostnames and listener attachment. |

Workflow: identify the actual local listener and destination; inspect GatewayClass, Gateway address and listener status; inspect route parent conditions, hostname, path, and backend port; compare Service selectors, target ports, EndpointSlices, and Pod readiness; inspect logs and test the backend, then retest the full route and TLS.

```bash
lsof -nP -iTCP:8080 -sTCP:LISTEN
kubectl describe gatewayclass eg
kubectl describe gateway prod-web -n cka-ingress
kubectl describe httproute api-route -n cka-ingress
kubectl describe svc api-svc -n cka-ingress
kubectl get endpointslices -n cka-ingress -l kubernetes.io/service-name=api-svc -o yaml
kubectl get pods -n cka-ingress -o wide
kubectl logs -n envoy-gateway-system deployment/envoy-gateway --tail=100
curl -i -H 'Host: unknown.lab.example.com' http://localhost:8888/
```

## Independent exam-style exercises

Try [independent tasks](exercises.md) before consulting [solutions](solutions.md). The tasks are practice, not a guarantee of exam content.

## Cleanup

Stop the port-forward with Ctrl-C. Delete only resources owned by this lab after checking whether they are shared:

```bash
kubectl delete -f labs/04-gateway-api/manifests/frontend-route.yaml --ignore-not-found
kubectl delete -f labs/04-gateway-api/manifests/frontend-service.yaml --ignore-not-found
kubectl delete -f labs/04-gateway-api/manifests/frontend-deployment.yaml --ignore-not-found
kubectl delete -f labs/04-gateway-api/manifests/canary-route.yaml --ignore-not-found
kubectl delete -f labs/04-gateway-api/manifests/apps-route.yaml --ignore-not-found
kubectl delete -f labs/04-gateway-api/manifests/api-route.yaml --ignore-not-found
kubectl delete -f labs/04-gateway-api/manifests/web-route.yaml --ignore-not-found
kubectl delete -f labs/04-gateway-api/manifests/gateway.yaml --ignore-not-found
```

The cluster-scoped GatewayClass `eg`, CRDs, controller and Helm release may be shared: deleting them can disrupt other Gateways. `cka-ingress`, its applications and `web-tls` belong to Lab 003; retain them. `cka-apps` may contain other resources, so inspect it before optionally deleting the namespace. Remove namespace labels only if no other resources rely on them and restore any prior label values. Delete disposable `/tmp/web.key` and `/tmp/web.crt` only if no longer needed. If uninstalling the controller or CRDs separately, first assess all dependants and follow the official installation guide; deleting CRDs removes their custom resources cluster-wide.

## Lessons learned

Separate Service ports from container ports, distinguish route attachment from backend authorization, inspect status per listener and parent, and verify the actual endpoint behind any local tunnel. Gateway status and direct port-forward tests answer different questions.

## References

- [Gateway API documentation](https://gateway-api.sigs.k8s.io/)
- [Envoy Gateway documentation](https://gateway.envoyproxy.io/docs/)
- [Envoy Gateway Helm installation](https://gateway.envoyproxy.io/v1.9/install/install-helm/)
- [Envoy Gateway compatibility matrix](https://gateway.envoyproxy.io/news/releases/matrix/)
- [Kubernetes documentation](https://kubernetes.io/docs/)
- [CNCF CKA curriculum](https://github.com/cncf/curriculum/blob/main/cka/README.md)
