# On-Call Guide

> Source: mitigator / docs/oncall.md

## Responsibilities

The on-call engineer monitors the Mitigator service and responds to alerts within SLA.

## Runbook

### Service Down

1. Check pod status: `kubectl get pods -l app=mitigator`.
2. Review logs: `kubectl logs -l app=mitigator --tail=100`.
3. If OOMKilled, increase memory limits and redeploy.

### Kafka Lag

1. Check consumer group lag in Kafka UI.
2. Scale the Rule Engine deployment if lag exceeds 1000 messages.
3. Investigate slow rules if lag persists.

### Database Connection Errors

1. Verify PostgreSQL is healthy.
2. Check connection pool exhaustion metrics.
3. Restart affected pods if connections are stuck.

## Escalation

If issues are not resolved within 30 minutes, escalate to the platform team lead.
