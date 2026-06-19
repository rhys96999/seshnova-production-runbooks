# Deploy Checklist

## Change

- Service:
- Ticket:
- PR:
- Commit SHA:
- Deploy target:
- Deployer:
- Reviewer:

## Preflight

- Acceptance criteria reviewed.
- Migration requirements reviewed.
- Feature flags reviewed.
- Config/secrets reviewed.
- Rollback path documented.
- Monitoring dashboard open.
- Error budget / maintenance window considered.
- Dependencies healthy.

## Rollout

```bash
# Add deploy command here.
```

## Verification

- Health endpoint:
- Logs:
- Metrics:
- User workflow:
- Background jobs:
- External integrations:

## Rollback Signals

Rollback if any of these happen:

- Error rate:
- Latency:
- Failed health checks:
- Queue/backlog:
- Customer-impacting symptom:

## Rollback Command

```bash
# Add rollback command here.
```

## Evidence

- Deploy ID:
- CI run:
- Dashboard link:
- Logs:
- Final status:
