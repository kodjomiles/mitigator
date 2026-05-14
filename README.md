# Mitigator

> Source: mitigator / README.md

Automated incident mitigation service that triggers remediation workflows based on alert patterns.

## Features

- Pattern-based alert correlation.
- Automated runbook execution.
- Slack and PagerDuty integration.
- Audit logging for compliance.

## Architecture

See `docs/architecture.md` for system design details.

## Quick Start

```bash
docker-compose up -d
curl http://localhost:8080/health
```

## Configuration

Copy `.env.example` to `.env` and configure the required secrets.
