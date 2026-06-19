# Rollback Checklist

## Decision

- Service:
- Current version:
- Target version:
- Reason:
- Decision maker:
- Time:

## Before Rollback

- Confirm rollback target is known-good.
- Confirm database compatibility.
- Confirm config compatibility.
- Notify incident/change channel.
- Snapshot current symptoms and logs.

## Execute

```bash
# Add rollback command here.
```

## Verify

- Health checks passing:
- Error rate reduced:
- Latency recovered:
- Backlog stable or draining:
- Critical user flow works:

## After Rollback

- Leave evidence in ticket/change record.
- Keep incident open until recovery criteria are met.
- Decide whether forward fix is safe.
- Record any data repair needed.
