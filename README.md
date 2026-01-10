# k8sinspector Helm Chart

![Chart Releaser](https://github.com/k8sforge/k8sinspector-chart/actions/workflows/chart-releaser.yml/badge.svg)

A Helm chart for deploying k8s-inspector on Kubernetes. k8s-inspector is a Kubernetes inspection and debugging tool.

---

## Overview

This is a **reusable Helm chart repository**. The chart is versioned and published so it can be referenced by other repositories that deploy k8s-inspector.

This chart includes:

- **Complete Resource Coverage** - ServiceAccount, RBAC (Role/RoleBinding), Deployment, Service, and Ingress
- **ALB Ingress Support** - Full AWS ALB configuration with health checks
- **Configurable Health Checks** - Platform-agnostic health check configuration for ingress
- **RBAC Support** - ServiceAccount, Role, and RoleBinding included
- **Resource Management** - Configurable resource defaults for k8s-inspector components

---

## Chart Details

- **Chart Name**: `k8sinspector`
- **Chart Version**: See [Chart.yaml](charts/k8sinspector/Chart.yaml#L5)
- **App Version**: `latest` (k8s-inspector image tag)

---

## Distribution

This chart is published in two formats:

- **OCI (ghcr.io)** – modern, registry-based installs
- **Helm repository (GitHub Pages)** – classic `helm repo add` workflow

Both distributions publish the same chart versions.

---

## Quick Start

### Install via OCI (recommended)

```bash
helm install my-k8sinspector \
  oci://ghcr.io/k8sforge/k8sinspector-chart/k8sinspector \
  --version 0.1.0 \
  --namespace k8s-inspector \
  --create-namespace
```

If the registry is private:

```bash
helm registry login ghcr.io
```

---

### Install via Helm Repository (GitHub Pages)

```bash
helm repo add k8sinspector https://k8sforge.github.io/k8sinspector-chart
helm repo update

helm install my-k8sinspector k8sinspector/k8sinspector --version 0.1.0 \
  --namespace k8s-inspector \
  --create-namespace
```

---

### Install from Source (local development)

```bash
# Install with default values
helm install my-k8sinspector charts/k8sinspector \
  --namespace k8s-inspector \
  --create-namespace
```

---

## Prerequisites

- Kubernetes 1.20+
- `kubectl` configured
- Helm 3.x
- Ingress controller (AWS ALB, nginx, traefik, or platform-specific)

---

## Configuration

The following table lists the main configurable parameters:

| Parameter | Description | Default |
| --------- | ----------- | ------- |
| `global.enabled` | Enable the chart | `true` |
| `namespace.name` | Namespace name | `k8s-inspector` |
| `namespace.create` | Create namespace | `true` |
| `image.repository` | Image repository | `ghcr.io/platformfuzz/k8s-inspector` |
| `image.tag` | Image tag | `latest` |
| `replicaCount` | Number of replicas | `2` |
| `serviceAccount.create` | Create service account | `true` |
| `rbac.create` | Create RBAC resources | `true` |
| `service.type` | Service type | `ClusterIP` |
| `ingress.enabled` | Enable ingress | `true` |
| `ingress.className` | Ingress class name | `alb` |
| `ingress.hosts` | Ingress hosts (empty = accept any) | `[]` |
| `resources.requests.cpu` | CPU request | `100m` |
| `resources.requests.memory` | Memory request | `128Mi` |
| `resources.limits.cpu` | CPU limit | `200m` |
| `resources.limits.memory` | Memory limit | `256Mi` |

See [values.yaml](charts/k8sinspector/values.yaml) for the full configuration.

---

## Accessing k8s-inspector

### Get k8s-inspector URL

```bash
# Get the ingress URL
kubectl -n k8s-inspector get ingress -l app.kubernetes.io/name=k8sinspector -o jsonpath='{.items[0].status.loadBalancer.ingress[0].hostname}'
```

### Port Forward

```bash
# Port forward to access locally
kubectl port-forward -n k8s-inspector svc/<release-name> 8080:80
```

Then access at `http://localhost:8080`

---

## Health Checks

Health checks are configured for both the Kubernetes probes and ingress annotations.

### Kubernetes Probes

The chart includes liveness and readiness probes:

```yaml
livenessProbe:
  httpGet:
    path: /api/v1/health
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 30

readinessProbe:
  httpGet:
    path: /api/v1/health
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10
```

### Ingress Health Checks

Health check annotations are automatically configured in the default values. The chart includes platform-agnostic health check configuration:

```yaml
ingress:
  annotations:
    alb.ingress.kubernetes.io/healthcheck-path: /api/v1/health
    alb.ingress.kubernetes.io/healthcheck-protocol: HTTP
    alb.ingress.kubernetes.io/healthcheck-interval-seconds: "30"
    alb.ingress.kubernetes.io/healthcheck-timeout-seconds: "5"
    alb.ingress.kubernetes.io/healthy-threshold-count: "2"
    alb.ingress.kubernetes.io/unhealthy-threshold-count: "3"
```

For other platforms, you can customize the annotations in `values.yaml`. See [EXAMPLES.md](EXAMPLES.md) for platform-specific ingress configurations.

---

## RBAC Configuration

The chart includes RBAC resources (ServiceAccount, Role, RoleBinding) with default permissions:

```yaml
rbac:
  create: true
  rules:
    - apiGroups: [""]
      resources: ["pods", "pods/log", "events", "secrets"]
      verbs: ["get", "list"]
```

These permissions allow k8s-inspector to:

- View pod information
- Access pod logs
- Read events
- Access secrets (for debugging)

You can customize the RBAC rules in `values.yaml` to match your security requirements.

---

## Resource Management

Default resource requests and limits are configured:

```yaml
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
  limits:
    memory: "256Mi"
    cpu: "200m"
```

These can be adjusted based on your workload requirements.

---

## Using This Chart from Another Repository (Repo B Pattern)

### Example dependency

```yaml
# Chart.yaml
apiVersion: v2
name: my-deployment
type: application
version: 1.0.0

dependencies:
  - name: k8sinspector
    version: 0.1.0
    repository: https://k8sforge.github.io/k8sinspector-chart
```

Then:

```bash
helm dependency update
helm upgrade --install my-k8sinspector . -f values.yaml
```

> Note: Helm 3.8+ supports OCI-based dependencies, but classic repositories are shown here for maximum compatibility.

---

## Versioning and Releases

This chart follows semantic versioning.

To release a new version:

```bash
git tag v0.2.0
git push --tags
```

GitHub Actions will automatically publish the chart to:

- **GHCR (OCI)**
- **GitHub Pages (Helm repo)**

---

## Development

### Lint

```bash
helm lint charts/k8sinspector
```

### Dry-run (requires cluster connection)

```bash
helm install my-k8sinspector charts/k8sinspector --dry-run --debug
```

### Render templates (no cluster required)

```bash
# Render templates without connecting to cluster
helm template my-k8sinspector charts/k8sinspector

# Or with custom values
helm template my-k8sinspector charts/k8sinspector -f values.yaml
```

---

## Troubleshooting

### Check Pod Status

```bash
kubectl get pods -n k8s-inspector -l app.kubernetes.io/name=k8sinspector
kubectl logs -n k8s-inspector -l app.kubernetes.io/name=k8sinspector
```

### Check Service

```bash
kubectl get svc -n k8s-inspector
kubectl describe svc -n k8s-inspector -l app.kubernetes.io/name=k8sinspector
```

### Check Ingress

```bash
kubectl get ingress -n k8s-inspector
kubectl describe ingress -n k8s-inspector
```

### Check RBAC

```bash
kubectl get role,rolebinding,serviceaccount -n k8s-inspector -l app.kubernetes.io/name=k8sinspector
```

### Check Resource Usage

```bash
kubectl top pods -n k8s-inspector -l app.kubernetes.io/name=k8sinspector
```

---

## License

MIT License. See LICENSE for details.

---

## References

- [k8s-inspector Source](https://github.com/platformfuzz/k8s-inspector)
- [Helm Documentation](https://helm.sh/docs/)
