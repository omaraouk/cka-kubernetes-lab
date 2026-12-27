# Lab 004 — Independent practice

Try these tasks without consulting the [solutions](solutions.md). Use a disposable cluster with Gateway API CRDs, Envoy Gateway, GatewayClass `eg`, the `cka-ingress` namespace, Lab 003's web and API backends, and a TLS Secret `web-tls` available as described in the [lab guide](README.md). Use a separate Gateway named `practice-gateway` to avoid changing `prod-web`. Use local port-forwarding to its managed Service when testing. Clean up practice resources afterward. These are practice tasks, not a claim about actual exam questions.

## Core Gateway API practice

1. **Gateway:** Create `practice-gateway` in `cka-ingress` using class `eg` with an HTTP listener on port 80. Verify class acceptance, listener configuration, and Gateway conditions; investigate an unassigned address if present.
2. **Hostname route:** Attach a route for `practice.lab.example.com` to that Gateway, forwarding `/` to `web-svc` on its Service port. Verify parent acceptance and an NGINX response through the proxy.
3. **Path prefixes:** Create a route for `paths.lab.example.com` that sends `/web` to `web-svc` and `/api` to `api-svc`. Verify both matching paths reach their intended backends and `/api-v2` does not match `/api`; account for applications serving only `/`.
4. **Repair:** Make the API backend reference an incorrect Service port, diagnose the route status, and repair it. Verify resolved references and the Apache response.
5. **HTTPS:** Add an HTTPS listener for `practice.lab.example.com`, terminating TLS with the existing Secret. Verify a trusted HTTPS request reaches NGINX, with the correct hostname and SNI.
6. **Status diagnosis:** Inspect the Gateway and route conditions, listener route counts, Services, and EndpointSlices. Explain what a false `Programmed` or `ResolvedRefs` condition means in the observed case, then verify the correction.

## Extended practice

7. **Weighted traffic:** Route `split.lab.example.com` to the web and API Services with weights 80 and 20. Send a sample of requests and verify both responses appear; explain why counts vary.
8. **Namespace access:** Permit routes only from namespaces labeled `practice-access=enabled`, and attach a route from a second namespace with a same-namespace backend. Verify denial before labeling and acceptance after labeling, while retaining access for the original namespace. Explain why a cross-namespace backend would be a separate authorization issue.
