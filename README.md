# Seshnova Production Runbooks

Practical production runbook templates for small teams that operate real services with limited ceremony.

These documents are intentionally vendor-light and copy-friendly. They are designed to help teams write down the actions that matter before an incident, deploy, rollback, or production readiness review.

## What is included

- `runbooks/incident-response.md` - incident timeline, roles, containment, and follow-up.
- `runbooks/deploy-checklist.md` - preflight, rollout, verification, and rollback checkpoints.
- `runbooks/rollback-checklist.md` - fast rollback decision and execution checklist.
- `runbooks/production-readiness-review.md` - operational readiness review for a new service.
- `runbooks/postmortem-template.md` - blameless postmortem template.
- `runbooks/change-record.md` - lightweight change record for risky production changes.

## How to use

Copy a template into your service repo or internal docs, then replace the bracketed fields with service-specific details.

Keep the templates short. A runbook that is easy to use during stress is more valuable than a perfect document nobody opens.

## Principles

- Prefer specific commands over vague instructions.
- Separate decision criteria from execution steps.
- Record rollback signals before rollout starts.
- Keep evidence close to the change: logs, dashboards, commit SHA, PR, ticket, deploy ID.
- Review runbooks after incidents and failed deploys.

## About Seshnova

These templates are maintained by [Seshnova](https://www.seshnova.com), a UK telecoms software company building modern voice, billing, and operational platforms.

## License

MIT. Use these templates freely in commercial and internal projects.
