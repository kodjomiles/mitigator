# Mitigator Architecture

> Source: mitigator / docs/architecture.md

## System Components

```
+-----------------+     +-----------------+     +-----------------+
|  Alert Ingress  | --> |  Rule Engine    | --> |  Action Runner  |
+-----------------+     +-----------------+     +-----------------+
                               |
                        +------+------+
                        |   State DB  |
                        +-------------+
```

### Alert Ingress

Receives webhooks from monitoring tools (Datadog, Prometheus, CloudWatch) and normalizes them into a common schema.

### Rule Engine

Evaluates alerts against configured rules using a CEL expression engine. Matching rules trigger actions.

### Action Runner

Executes remediation steps: scaling deployments, restarting pods, toggling feature flags, or paging engineers.

## Data Flow

1. Alert webhook arrives at `/api/alerts`.
2. Ingress normalizes and publishes to Kafka topic `alerts.raw`.
3. Rule Engine consumes, evaluates, and publishes decisions to `alerts.actions`.
4. Action Runner consumes and executes.

## Deployment

Deployed on Kubernetes with Helm. See `charts/mitigator/` for manifests.
