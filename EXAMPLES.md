# Usage Examples

This document provides practical examples of how to use the k8sinspector Helm chart.

## Table of Contents

1. [Basic Installation](#basic-installation)
2. [Installation with Custom Values](#installation-with-custom-values)
3. [Installation from OCI Registry](#installation-from-oci-registry)
4. [Health Check Configuration](#health-check-configuration)
5. [AWS ALB Example](#aws-alb-example)
6. [RBAC Configuration](#rbac-configuration)
7. [Resource Management](#resource-management)
8. [Using as a Dependency](#using-as-a-dependency)
9. [Accessing k8s-inspector](#accessing-k8s-inspector)
10. [Upgrade and Rollback](#upgrade-and-rollback)

---

## Basic Installation

### Install from Local Chart

```bash
# Clone the repository
git clone https://github.com/k8sforge/k8sinspector-chart.git
cd k8sinspector-chart

# Install with default values
helm install my-k8sinspector charts/k8sinspector \
  --namespace k8s-inspector \
  --create-namespace
```

### Install with Override Values

```bash
# Install and override specific values
helm install my-k8sinspector charts/k8sinspector \
  --namespace k8s-inspector \
  --create-namespace \
  --set ingress.className=alb \
  --set replicaCount=3 \
  --set ingress.enabled=true
```

---

## Installation with Custom Values

### Create a Custom Values File

Create `my-k8sinspector-values.yaml`:

```yaml
# my-k8sinspector-values.yaml
global:
  enabled: true

namespace:
  name: "k8s-inspector"
  create: true

image:
  repository: ghcr.io/platformfuzz/k8s-inspector
  tag: latest
  pullPolicy: IfNotPresent

replicaCount: 2

serviceAccount:
  create: true

rbac:
  create: true
  rules:
    - apiGroups: [""]
      resources: ["pods", "pods/log", "events", "secrets"]
      verbs: ["get", "list"]

service:
  type: ClusterIP
  port: 80
  targetPort: 8080

ingress:
  enabled: true
  className: "alb"
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}]'
    alb.ingress.kubernetes.io/healthcheck-path: /api/v1/health
    alb.ingress.kubernetes.io/healthcheck-protocol: HTTP
  hosts:
    - host: ""
      paths:
        - path: /
          pathType: Prefix

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 200m
    memory: 256Mi
```

### Install with Custom Values

```bash
# Install with custom values
helm install my-k8sinspector charts/k8sinspector \
  -f my-k8sinspector-values.yaml \
  --namespace k8s-inspector \
  --create-namespace
```

---

## Installation from OCI Registry

If the chart is published to an OCI registry (like GitHub Container Registry):

```bash
# For OCI registries, use direct reference (no helm repo add needed)
helm install my-k8sinspector \
  oci://ghcr.io/k8sforge/k8sinspector-chart/k8sinspector \
  --version 0.1.0 \
  --namespace k8s-inspector \
  --create-namespace

# Or with custom values
helm install my-k8sinspector \
  oci://ghcr.io/k8sforge/k8sinspector-chart/k8sinspector \
  --version 0.1.0 \
  -f my-k8sinspector-values.yaml \
  --namespace k8s-inspector \
  --create-namespace
```

---

## Installation from Helm Repository

```bash
# Add the repository
helm repo add k8sinspector https://k8sforge.github.io/k8sinspector-chart
helm repo update

# Install from repository
helm install my-k8sinspector k8sinspector/k8sinspector \
  --version 0.1.0 \
  --namespace k8s-inspector \
  --create-namespace
```

---

## Health Check Configuration

### Customize Health Check Probes

```yaml
livenessProbe:
  httpGet:
    path: /api/v1/health
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 30
  timeoutSeconds: 5
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /api/v1/health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 10
  timeoutSeconds: 3
  failureThreshold: 3
```

---

## AWS ALB Example

### Full ALB Configuration

```yaml
ingress:
  enabled: true
  className: "alb"
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}]'
    alb.ingress.kubernetes.io/healthcheck-path: /api/v1/health
    alb.ingress.kubernetes.io/healthcheck-protocol: HTTP
    alb.ingress.kubernetes.io/healthcheck-interval-seconds: "30"
    alb.ingress.kubernetes.io/healthcheck-timeout-seconds: "5"
    alb.ingress.kubernetes.io/healthy-threshold-count: "2"
    alb.ingress.kubernetes.io/unhealthy-threshold-count: "3"
  hosts:
    - host: ""
      paths:
        - path: /
          pathType: Prefix
```

### ALB with HTTPS

```yaml
ingress:
  enabled: true
  className: "alb"
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}, {"HTTPS": 443}]'
    alb.ingress.kubernetes.io/ssl-redirect: "443"
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:region:account:certificate/cert-id
    alb.ingress.kubernetes.io/healthcheck-path: /api/v1/health
  hosts:
    - host: inspector.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - hosts:
        - inspector.example.com
      secretName: inspector-tls
```

---

## RBAC Configuration

### Custom RBAC Rules

```yaml
rbac:
  create: true
  rules:
    - apiGroups: [""]
      resources: ["pods", "pods/log", "pods/exec", "events", "secrets", "configmaps"]
      verbs: ["get", "list", "watch"]
    - apiGroups: ["apps"]
      resources: ["deployments", "replicasets", "statefulsets"]
      verbs: ["get", "list"]
    - apiGroups: [""]
      resources: ["nodes"]
      verbs: ["get", "list"]
```

### Disable RBAC

```yaml
rbac:
  create: false
```

---

## Resource Management

### Custom Resource Limits

```yaml
resources:
  requests:
    cpu: 200m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

### High Resource Configuration

```yaml
resources:
  requests:
    cpu: 500m
    memory: 512Mi
  limits:
    cpu: 1000m
    memory: 1Gi
```

---

## Using as a Dependency

### Chart.yaml with Dependency

```yaml
apiVersion: v2
name: my-deployment
type: application
version: 1.0.0

dependencies:
  - name: k8sinspector
    version: 0.1.0
    repository: https://k8sforge.github.io/k8sinspector-chart
    condition: k8sinspector.enabled
```

### values.yaml for Parent Chart

```yaml
k8sinspector:
  enabled: true
  namespace:
    name: "k8s-inspector"
    create: true
  ingress:
    enabled: true
    className: "alb"
  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 200m
      memory: 256Mi
```

### Install with Dependency

```bash
# Update dependencies
helm dependency update

# Install parent chart (which includes k8sinspector)
helm install my-deployment . \
  --namespace my-namespace \
  --create-namespace
```

---

## Accessing k8s-inspector

### Get Ingress URL

```bash
# Get the ingress hostname
kubectl -n k8s-inspector get ingress -l app.kubernetes.io/name=k8sinspector \
  -o jsonpath='{.items[0].status.loadBalancer.ingress[0].hostname}'
```

### Port Forward

```bash
# Port forward to access locally
kubectl port-forward -n k8s-inspector svc/my-k8sinspector 8080:80
```

Then access at `http://localhost:8080`

### Access via Ingress

```bash
# Get the ingress URL
INGRESS_URL=$(kubectl -n k8s-inspector get ingress -l app.kubernetes.io/name=k8sinspector \
  -o jsonpath='{.items[0].status.loadBalancer.ingress[0].hostname}')

# Access the application
curl http://$INGRESS_URL/api/v1/health
```

---

## Upgrade and Rollback

### Upgrade

```bash
# Upgrade with new values
helm upgrade my-k8sinspector charts/k8sinspector -f my-k8sinspector-values.yaml

# Upgrade with new chart version from OCI registry
helm upgrade my-k8sinspector \
  oci://ghcr.io/k8sforge/k8sinspector-chart/k8sinspector \
  --version 0.2.0 \
  --namespace k8s-inspector
```

### Rollback

```bash
# Check release history
helm history my-k8sinspector -n k8s-inspector

# Rollback to previous version
helm rollback my-k8sinspector -n k8s-inspector

# Rollback to specific revision
helm rollback my-k8sinspector 3 -n k8s-inspector
```

---

## Troubleshooting

### Check Pod Status

```bash
# Check pods
kubectl get pods -n k8s-inspector -l app.kubernetes.io/name=k8sinspector

# Check logs
kubectl logs -n k8s-inspector -l app.kubernetes.io/name=k8sinspector --tail=100

# Describe pod for events
kubectl describe pod -n k8s-inspector -l app.kubernetes.io/name=k8sinspector
```

### Check Service

```bash
kubectl get svc -n k8s-inspector
kubectl describe svc -n k8s-inspector -l app.kubernetes.io/name=k8sinspector
```

### Check Ingress

```bash
# Get ingress details
kubectl get ingress -n k8s-inspector
kubectl describe ingress -n k8s-inspector

# Check ingress events
kubectl get events -n k8s-inspector --field-selector involvedObject.kind=Ingress
```

### Check RBAC

```bash
# Check RBAC resources
kubectl get role,rolebinding,serviceaccount -n k8s-inspector \
  -l app.kubernetes.io/name=k8sinspector

# Verify service account is used
kubectl get pod -n k8s-inspector -l app.kubernetes.io/name=k8sinspector \
  -o jsonpath='{.items[0].spec.serviceAccountName}'
```

### Check Resource Usage

```bash
# Check resource usage
kubectl top pods -n k8s-inspector -l app.kubernetes.io/name=k8sinspector

# Check resource limits
kubectl describe pod -n k8s-inspector -l app.kubernetes.io/name=k8sinspector | grep -A 5 "Limits"
```

### Validate Chart

```bash
# Lint
helm lint charts/k8sinspector

# Dry-run
helm install my-k8sinspector charts/k8sinspector --dry-run --debug -n k8s-inspector

# Template rendering
helm template my-k8sinspector charts/k8sinspector -f values.yaml
```

### Test Health Endpoint

```bash
# Port forward first
kubectl port-forward -n k8s-inspector svc/my-k8sinspector 8080:80

# Test health endpoint
curl http://localhost:8080/api/v1/health
```

---

## Next Steps

1. **Access k8s-inspector UI** using the ingress URL or port-forward
2. **Configure RBAC** to match your security requirements
3. **Adjust resources** based on your workload
4. **Customize ingress** for your platform (ALB)
5. **Monitor the application** using Kubernetes metrics
6. **Review logs** for troubleshooting
