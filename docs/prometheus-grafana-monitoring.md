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

## Alerting and Testing

Created a Grafana alert rule named `Todo-App-Pod-Health` to monitor the number of running Todo application Pods.

- Used PromQL to count running Pods.
- Configured the alert to fire when the number of running Pods drops below 2.
- Set the evaluation interval to 1 minute.
- Tested the alert by scaling the Deployment from 2 replicas to 1.
- Verified that the alert changed to Firing.
- Scaled the Deployment back to 2 replicas and verified that the alert returned to Normal.

This helped validate that Grafana can detect changes in Kubernetes > workload health!