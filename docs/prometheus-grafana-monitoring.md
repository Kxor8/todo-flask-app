## Objective

The objective of this setup is to monitor the Todo Flask application running on Kubernetes using Prometheus and Grafana.

- Prometheus collects and stores Kubernetes metrics.
- Grafana visualizes metrics through dashboards.
- We monitor Pod status, CPU usage, and memory usage.
- Alerting helps identify issues when the application Pods become unhealthy or unavailable.

This setup helps improve application visibility and makes troubleshooting easier.

## Components Used

| Component | Purpose |
|---|---|
| Prometheus | Collects and stores monitoring metrics. |
| Grafana | Visualizes metrics through dashboards. |
| Prometheus Operator | Manages Prometheus-related Kubernetes resources. |
| Alertmanager | Handles alert routing, grouping and notifications. |
| Node Exporter | Exposes host-level system metrics. |
| Kube State Metrics | Exposes Kubernetes object state metrics. |