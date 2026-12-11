# Lab 002 — Kubernetes Services and Networking

## Objective

Develop practical Kubernetes networking and troubleshooting skills through hands-on exercises covering:

- ClusterIP, NodePort, and LoadBalancer Services
- Service selectors and Pod labels
- EndpointSlice reconciliation
- DNS and service discovery
- Service port mapping
- Internal and external application connectivity
- Service troubleshooting

## Environment

| Component | Configuration |
|---|---|
| Kubernetes | Minikube |
| CLI | kubectl |
| Deployment | nginx |
| Container image | nginx:1.27 |
| Replicas | 2 |
| Namespace | default |
| Test client | BusyBox |

## Exercise 1 — ClusterIP Service

Create a ClusterIP Service:

```bash
kubectl create service clusterip nginx-svc --tcp=80:80
```

Verify the Service:

```bash
kubectl get svc nginx-svc
```

A ClusterIP Service provides a stable internal network endpoint for applications running within the Kubernetes cluster.

## Exercise 2 — Service Selectors and EndpointSlices

Inspect the Service configuration and Pod labels:

```bash
kubectl get svc nginx-svc -o yaml
kubectl get pods --show-labels
```

### Issue Encountered

The generated Service selector was `app: nginx-svc`, while the nginx Pods used `app: nginx`.

This mismatch prevented Kubernetes from discovering backend endpoints.

### Resolution

```bash
kubectl edit svc nginx-svc
```

Correct the selector:

```yaml
spec:
  selector:
    app: nginx
```

Verify the EndpointSlice:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-svc

kubectl get pods -l app=nginx -o wide
```

### Observed Results

| Resource | IP addresses |
|---|---|
| EndpointSlice | 10.244.0.215, 10.244.0.219 |
| nginx Pods | 10.244.0.215, 10.244.0.219 |

**Key takeaway:** Service selectors must match Pod labels. Service metadata labels do not determine backend membership.

### Alternative Creation Method

Use `kubectl expose` to automatically inherit the Deployment selector:

```bash
kubectl expose deployment nginx \
  --name=nginx-svc \
  --type=ClusterIP \
  --port=80 \
  --target-port=80
```

## Exercise 3 — DNS and Service Discovery

Create a temporary BusyBox client:

```bash
kubectl run client \
  --image=busybox:1.36 \
  --restart=Never \
  --command -- sleep 3600
```

Access the container:

```bash
kubectl exec -it client -- sh
```

Test DNS resolution and HTTP connectivity:

```bash
nslookup nginx-svc
wget -O- http://nginx-svc
wget -O- http://nginx-svc.default.svc.cluster.local
```

Inspect DNS configuration:

```bash
cat /etc/resolv.conf
```

### Kubernetes DNS Naming Convention

```text
<service-name>.<namespace>.svc.<cluster-domain>
```

| Access method | DNS name |
|---|---|
| Same namespace | nginx-svc |
| Cross-namespace | nginx-svc.default |
| Fully qualified | nginx-svc.default.svc.cluster.local |

HTTP connectivity was successfully verified using the Service name, ClusterIP, and FQDN across the lab sessions.

### Troubleshooting: CrashLoopBackOff

The initial BusyBox container exited immediately and was repeatedly restarted.

Inspect the previous container state:

```bash
kubectl get pod client \
  -o jsonpath='{.status.containerStatuses[0].lastState}'
```

The container reported exit code `0` and reason `Completed`.

A subsequent attempt failed with `ContainerCannotRun` because the command was incorrectly passed as a single string:

```bash
--command -- 'sleep 3600'
```

The corrected syntax separates the executable and its argument:

```bash
--command -- sleep 3600
```

**Key takeaway:** A container must have a running process to remain available for interactive troubleshooting.

## Exercise 4 — Service Resilience

Delete one nginx Pod and observe reconciliation:

```bash
kubectl get pods -l app=nginx -o wide
kubectl delete pod <pod-name>
kubectl get pods -l app=nginx -o wide
```

Inspect the Service and EndpointSlice:

```bash
kubectl get svc nginx-svc
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-svc
```

### Observed Results

| Resource | Before | After |
|---|---|---|
| Pod 1 IP | 10.244.0.215 | 10.244.0.227 |
| Pod 2 IP | 10.244.0.219 | 10.244.0.219 |
| ClusterIP | 10.103.11.67 | 10.103.11.67 |
| HTTP connectivity | Successful | Successful |

The EndpointSlice automatically updated with the replacement Pod IP address.

**Key takeaway:** Services decouple application connectivity from the lifecycle of individual Pods.

## Exercise 5 — NodePort Service

Expose the nginx Deployment:

```bash
kubectl expose deployment nginx \
  --name=nginx-nodeport \
  --type=NodePort \
  --port=8080 \
  --target-port=80
```

Verify:

```bash
kubectl get svc nginx-nodeport -o wide
kubectl describe svc nginx-nodeport
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-nodeport
```

### Observed Configuration

| Field | Value |
|---|---|
| ClusterIP | 10.111.95.73 |
| Service port | 8080 |
| Target port | 80 |
| NodePort | 30573 |

The NodePort Service was created and its backend endpoints were verified.

The default Kubernetes NodePort range is 30000–32767.

### External Connectivity

For Minikube environments where the node IP is not directly accessible:

```bash
minikube service nginx-nodeport --url
```

External NodePort connectivity remains a supplemental validation.

## Exercise 6 — Custom Port Mapping

Create a ClusterIP Service with a different Service port:

```bash
kubectl expose deployment nginx \
  --name=nginx-custom \
  --type=ClusterIP \
  --port=9090 \
  --target-port=80
```

Expected client URL:

```text
http://nginx-custom:9090
```

### Port Mapping Reference

| Field | Purpose |
|---|---|
| port | Port clients use to access the Service |
| targetPort | Backend application listening port |
| nodePort | Port exposed on Kubernetes nodes |

Changing the Service port does not require changing the application listening port.

HTTP connectivity to the custom Service remains to be explicitly verified.

## Exercise 7 — LoadBalancer Service

Create a LoadBalancer Service:

```bash
kubectl expose deployment nginx \
  --name=nginx-lb \
  --type=LoadBalancer \
  --port=8080 \
  --target-port=80
```

Verify:

```bash
kubectl get svc nginx-lb -o wide
kubectl describe svc nginx-lb
```

### Observed Configuration

| Field | Value |
|---|---|
| ClusterIP | 10.100.136.206 |
| Service port | 8080 |
| Target port | 80 |
| NodePort | 31184 |
| Initial external IP | Pending |

Test internal connectivity:

```bash
kubectl run -it busy \
  --image=busybox \
  --restart=Never \
  --rm
```

```bash
wget -O- http://nginx-lb:8080
```

Minikube supports LoadBalancer access through:

```bash
minikube tunnel
```

Host-side HTTP connectivity was successfully demonstrated:

```bash
curl http://127.0.0.1:8080
```

The assigned external IP and exact tunnel configuration were not explicitly captured.

### Access Methods

| Connection method | Destination |
|---|---|
| Internal DNS | nginx-lb:8080 |
| ClusterIP | 10.100.136.206:8080 |
| Direct node access | NodeIP:31184 |
| LoadBalancer | ExternalIP:8080 |
| Backend application | PodIP:80 |

## Exercise 8 — Service Troubleshooting

### Scenario

The nginx Deployment is healthy, but HTTP connectivity through its Service fails.

Simulate the issue by modifying the LoadBalancer Service:

```bash
kubectl edit svc nginx-lb
```

Incorrect configuration:

```yaml
ports:
  - port: 8080
    targetPort: 8081
    nodePort: 31184
```

### Investigation

```bash
kubectl get deployment nginx -o wide
kubectl describe svc nginx-lb
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-lb
```

The Deployment remained healthy with two ready replicas. The EndpointSlice contained valid Pod IP addresses but advertised the incorrect backend port.

Test connectivity:

```bash
wget -T 5 -O- http://nginx-lb:8080
```

Observed result:

```text
Connection refused
```

### Root Cause

The Service forwarded traffic to port 8081, while nginx was listening on port 80.

### Resolution

Restore the correct target port:

```yaml
ports:
  - port: 8080
    targetPort: 80
    nodePort: 31184
```

Verify:

```bash
kubectl describe svc nginx-lb
```

Final observed configuration:

```text
Port:         8080/TCP
TargetPort:   80/TCP
NodePort:     31184/TCP
Endpoints:    10.244.0.245:80,10.244.0.248:80
```

Retest using the same client URL:

```bash
wget -O- http://nginx-lb:8080
```

HTTP connectivity was successfully restored.

**Key takeaway:** Healthy Pods and valid endpoint addresses do not guarantee Service connectivity. The configured target port must match the application listening port.

## Troubleshooting Workflow

```text
Verify Service exists
        |
Inspect Service selector
        |
Compare Pod labels
        |
Inspect EndpointSlices
        |
Validate port and targetPort
        |
Verify application listening port
        |
Test DNS and HTTP connectivity
```

## Command Reference

| Command | Purpose |
|---|---|
| kubectl expose deployment | Expose an existing Deployment |
| kubectl get svc | List Services |
| kubectl describe svc | Inspect selectors, ports, and endpoints |
| kubectl edit svc | Modify a Service |
| kubectl get eps | Inspect EndpointSlices |
| kubectl get pods -o wide | Inspect Pod IP addresses |
| kubectl run -it --rm | Create a temporary interactive Pod |
| kubectl exec -it | Execute commands inside a container |
| nslookup | Test DNS resolution |
| wget -O- | Test HTTP connectivity |
| minikube tunnel | Enable LoadBalancer connectivity |

## Lessons Learned

1. Services provide stable network endpoints independent of Pod IP addresses.
2. Service selectors must match backend Pod labels.
3. EndpointSlices are automatically reconciled when Pods change.
4. ClusterIP supports internal cluster communication.
5. NodePort adds access through node IP addresses.
6. LoadBalancer Services provide external access when supported by a load balancer implementation.
7. Clients connect to the Service port, not the target port.
8. Incorrect numeric target ports can cause connectivity failures even when Pods are healthy.
9. Using kubectl expose avoids unnecessary selector remediation.
10. Troubleshooting should follow a systematic process of inspection, remediation, and verification.

## Completion Status

Core networking exercises practiced: 9/9.

Supplemental validations remaining:

- External NodePort connectivity
- Custom-port Service HTTP connectivity
- Explicit LoadBalancer external IP verification

## Next Lab

Lab 003 — HTTP Load Balancing with Ingress.

## References

- Kubernetes: Up and Running — Chapter 7, Service Discovery
- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
