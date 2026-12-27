# Lab 004 — Independent practice solutions

These examples use the [lab prerequisites](README.md). Commands change the cluster. Read each task in [exercises.md](exercises.md) first. Apply snippets from a shell; inspect and adapt them if these names already exist.

## 1. Gateway

```bash
kubectl apply -f - <<'YAML'
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: practice-gateway
  namespace: cka-ingress
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
YAML
kubectl describe gatewayclass eg
kubectl describe gateway practice-gateway -n cka-ingress
```

Check acceptance and listener conditions. `AddressNotAssigned` can indicate that no LoadBalancer address is available; port-forwarding the managed proxy can still test routing. Discover its Service using the ownership labels, as in the guide, substituting `practice-gateway` for `prod-web`, then forward local port 8889 to Service port 80.

## 2. Hostname route

```bash
kubectl apply -f - <<'YAML'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: practice-web
  namespace: cka-ingress
spec:
  parentRefs:
    - name: practice-gateway
  hostnames:
    - practice.lab.example.com
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: web-svc
          port: 8080
YAML
kubectl describe httproute practice-web -n cka-ingress
curl -i -H 'Host: practice.lab.example.com' http://localhost:8889/
```

The route references the Service port, not the container port.

## 3. Path prefixes

```bash
kubectl apply -f - <<'YAML'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: practice-paths
  namespace: cka-ingress
spec:
  parentRefs:
    - name: practice-gateway
  hostnames:
    - paths.lab.example.com
  rules:
    - matches:
        - path: {type: PathPrefix, value: /web}
      filters:
        - type: URLRewrite
          urlRewrite:
            path: {type: ReplaceFullPath, replaceFullPath: /}
      backendRefs:
        - {name: web-svc, port: 8080}
    - matches:
        - path: {type: PathPrefix, value: /api}
      filters:
        - type: URLRewrite
          urlRewrite:
            path: {type: ReplaceFullPath, replaceFullPath: /}
      backendRefs:
        - {name: api-svc, port: 9090}
YAML
for path in /web /api /api-v2; do
  curl -i -H 'Host: paths.lab.example.com' "http://localhost:8889$path"
done
```

The rewrite serves `/` from each backend. `/api-v2` does not match the `/api` segment prefix.

## 4. Repair a backend reference

```bash
kubectl patch httproute practice-paths -n cka-ingress --type=json \
  -p='[{"op":"replace","path":"/spec/rules/1/backendRefs/0/port","value":9080}]'
kubectl describe httproute practice-paths -n cka-ingress
kubectl get svc api-svc -n cka-ingress -o yaml
kubectl patch httproute practice-paths -n cka-ingress --type=json \
  -p='[{"op":"replace","path":"/spec/rules/1/backendRefs/0/port","value":9090}]'
kubectl describe httproute practice-paths -n cka-ingress
curl -i -H 'Host: paths.lab.example.com' http://localhost:8889/api
```

Wait for reconciliation. The incorrect port should report an unresolved reference; the Service exposes 9090.

## 5. HTTPS

Add the listener without replacing the existing one:

```bash
kubectl patch gateway practice-gateway -n cka-ingress --type=json -p='[{"op":"add","path":"/spec/listeners/-","value":{"name":"https","protocol":"HTTPS","port":443,"hostname":"practice.lab.example.com","tls":{"mode":"Terminate","certificateRefs":[{"kind":"Secret","name":"web-tls"}]}}}]'
kubectl describe gateway practice-gateway -n cka-ingress
```

The Lab 003 certificate is for `web.lab.example.com`, not `practice.lab.example.com`. For a successful verified request, use a Secret and matching CA certificate with the practice hostname, or change the listener and route hostname to `web.lab.example.com` and use `/tmp/web.crt` that matches `web-tls`. Forward the practice Service port 443 to local 8445. To use the existing web certificate, update the listener and route hostnames, then verify:

```bash
kubectl patch gateway practice-gateway -n cka-ingress --type=json -p='[{"op":"replace","path":"/spec/listeners/1/hostname","value":"web.lab.example.com"}]'
kubectl patch httproute practice-web -n cka-ingress --type=json -p='[{"op":"replace","path":"/spec/hostnames/0","value":"web.lab.example.com"}]'
curl -i --cacert /tmp/web.crt --resolve web.lab.example.com:8445:127.0.0.1 https://web.lab.example.com:8445/
```

## 6. Status diagnosis

```bash
kubectl get gateway practice-gateway -n cka-ingress -o yaml
kubectl get httproute practice-paths -n cka-ingress -o yaml
kubectl get svc,endpointslices,pods -n cka-ingress
```

Read reasons and messages rather than assuming every false condition has the same cause. Gateway/listener programming and route parent reference resolution report different parts of reconciliation.

## 7. Weighted traffic

```bash
kubectl apply -f - <<'YAML'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: practice-split
  namespace: cka-ingress
spec:
  parentRefs:
    - name: practice-gateway
  hostnames: [split.lab.example.com]
  rules:
    - backendRefs:
        - {name: web-svc, port: 8080, weight: 80}
        - {name: api-svc, port: 9090, weight: 20}
YAML
for i in {1..100}; do
  curl -s -H 'Host: split.lab.example.com' http://localhost:8889/ | grep -E '<title>'
done | sort | uniq -c
```

These are relative weights, not exact sample quotas.

## 8. Namespace access

Use a separate namespace and same-namespace backend. This example reuses the lab frontend resources, so verify ownership before applying them.

```bash
kubectl apply -f labs/04-gateway-api/manifests/frontend-namespace.yaml
kubectl apply -f labs/04-gateway-api/manifests/frontend-deployment.yaml
kubectl apply -f labs/04-gateway-api/manifests/frontend-service.yaml
kubectl apply -f - <<'YAML'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: practice-frontend
  namespace: cka-apps
spec:
  parentRefs:
    - name: practice-gateway
      namespace: cka-ingress
      sectionName: http
  hostnames: [frontend-practice.lab.example.com]
  rules:
    - backendRefs:
        - {name: frontend, port: 8000}
YAML
kubectl describe httproute practice-frontend -n cka-apps
kubectl label namespace cka-ingress cka-apps practice-access=enabled --overwrite
kubectl patch gateway practice-gateway -n cka-ingress --type=json -p='[{"op":"add","path":"/spec/listeners/0/allowedRoutes","value":{"namespaces":{"from":"Selector","selector":{"matchLabels":{"practice-access":"enabled"}}}}}]'
kubectl describe httproute practice-frontend -n cka-apps
curl -i -H 'Host: frontend-practice.lab.example.com' http://localhost:8889/
```

Before the selector change, `Same` denies the cross-namespace attachment. Confirm original routes still attach. Cross-namespace backend references require separate authorization, such as a ReferenceGrant in the backend namespace; this example does not configure one.

## Cleanup

```bash
kubectl delete httproute practice-frontend -n cka-apps --ignore-not-found
kubectl delete httproute practice-web practice-paths practice-split -n cka-ingress --ignore-not-found
kubectl delete gateway practice-gateway -n cka-ingress --ignore-not-found
```

Stop the practice port-forward. Remove `practice-access` labels only if no other resources use them, restoring prior values if needed. The example frontend resources and namespaces may be shared with the main lab; use the guide's cleanup instructions and inspect ownership before removing them.
