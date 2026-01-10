# k8sinspector Helm Chart Repository

![Auto Tag Release](https://github.com/k8sforge/k8sinspector-chart/actions/workflows/chart-releaser.yml/badge.svg)

This is a Helm chart repository for the [k8s-inspector](https://github.com/platformfuzz/k8s-inspector) Helm chart.

## Quick Start

### Add the Repository

```bash
helm repo add k8sinspector https://k8sforge.github.io/k8sinspector-chart
helm repo update
```

### Install the Chart

```bash
helm install my-k8sinspector k8sinspector/k8sinspector --version <version>
```

### List Available Versions

```bash
helm search repo k8sinspector/k8sinspector --versions
```

## Chart Information

- **Chart Name**: `k8sinspector`
- **Repository**: `https://k8sforge.github.io/k8sinspector-chart`
- **Latest Version**: See [index.yaml](index.yaml) for available versions

## Documentation

For complete documentation, configuration options, and examples, visit the [main repository](https://github.com/k8sforge/k8sinspector-chart).

## Alternative: OCI Installation

This chart is also available via OCI registry:

```bash
helm install my-k8sinspector \
  oci://ghcr.io/k8sforge/k8sinspector-chart/k8sinspector \
  --version <version>
```

## Support

- **Issues**: [GitHub Issues](https://github.com/k8sforge/k8sinspector-chart/issues)
- **Source Code**: [GitHub Repository](https://github.com/k8sforge/k8sinspector-chart)
- **Application Source**: [k8s-inspector](https://github.com/platformfuzz/k8s-inspector)
