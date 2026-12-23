# OtyaHQ hybrid cloud release and continuity policy

This is a proposed organization-wide source policy, not an infrastructure change or activation approval.

| Boundary | Owner |
| --- | --- |
| OEnd, OID, Oweb, O, OBackup, Atlas private API and authoritative business ledger | Cloudflare |
| MTN/Airtel Uganda external payment execution, fixed egress IP, provider credentials and separate connector execution database | AWS |
| Existing messaging, biller and other integrations | Existing runtime; do not move to AWS by default |
| Independent, encrypted backups and recovery release artifacts | Separate recovery account, plus offline encrypted copy |
| Source and CI | GitHub, with independently recoverable source/release artifacts |

## Release gates
- Review OEnd #554 and #555 and Atlas #248; one canonical D1 target inventory, exact-version receipt, isolated restore and separately controlled credentials. Record connector PostgreSQL backup evidence separately from D1. Do not describe untested archives as recoverable.
- Provider credentials stay isolated in AWS and are never committed. No production money movement until Uganda contract/callback/status, provider IP allow-list, sandbox, reconciliation and idempotency are accepted. No new provider implicitly enabled by a deployment.
- No shared account/admin token for routine backup and release. Retain independent source, data, keys, configuration and runbooks. Test data restoration outside the failing provider.
- During connector failure, suspend financial execution, prove old executor fenced, verify replacement egress and reconcile uncertain references before explicit activation. No blind retries, provider substitution, two writers or direct Atlas writes from AWS. During Cloudflare failure the connector must not authorize new operations.
- Keep cost approval distinct from source approval. Infrastructure templates must not be automatically applied on PR, push or merge; owner separately approves region, data residency, network, estimate, credential custody, and production rollback.
- Evidence: precise commit, CI results, unverified items, tested RPO/RTO and rollback owner. Existing PR checklist proposal #9 remains separate.

Review OEnd docs/architecture/HYBRID_PAYMENT_RECOVERY.md and Atlas docs/HYBRID_PAYMENT_CONTINUITY.md alongside the corresponding draft changes.
