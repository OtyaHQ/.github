# OtyaHQ hybrid cloud release and continuity policy

This is a proposed organization-wide source policy, not an infrastructure change or activation approval.

| Boundary | Owner |
| --- | --- |
| OEnd, OID, O (internal owner intelligence), Atlas private API and authoritative business ledger | Cloudflare default hosting; portable runtimes and recovery remain independent |
| MTN/Airtel Uganda external payment execution, fixed egress IP, provider credentials and separate connector execution database | AWS |
| Messaging, billing adapters and other approved business integrations | Current runtime or an independent adapter; do not move to AWS by default |
| OBackup, independent encrypted backups and recovery release artifacts | Separate recovery account, plus offline encrypted copy; never rely on a single cloud account |
| Source and CI | GitHub, with independently recoverable source/release artifacts |

## Business scope and dependency removal

- Only Otya Client (customer application) and Atlas Web (private staff and management website) are application products. The public Otya website provides information, support and approved Otya Client downloads; never distribute legacy staff or media APKs as Otya Client. OID, OEnd, OBackup, O, OHub and Space are supporting capabilities; OWeb and OPoint are compatibility implementation identifiers, not additional products.
- Retired media functionality must not be reactivated by a leftover route, binding, queue or build. Existing account access, privacy, deletion, legacy support and historical recovery records remain protected.
- Retain dependencies required for identity/security, customer service, audited financial operations, Uganda provider contracts, backup and recovery. Remove unused code, dependencies and credentials only after source/reference checks, usage review, independent restoration and appropriate authorization. Preserve migration history and required financial records.
- A company-owned installation must not require Cloudflare or AWS credentials for locally rehearsed identity, records and read-only Atlas recovery. Cloudflare may remain the edge/hosting provider; AWS remains limited to the MTN/Airtel connector. External carrier connectivity, DNS, internet transit, mail delivery and regulatory services cannot be assumed replaceable by local software.
- No new provider or product without a documented business need, data ownership, cost, failure behavior, exit procedure and acceptance tests.

## Release gates
- Review the integrated OEnd #559 and Atlas #252 drafts alongside the earlier OEnd #554/#555 and Atlas #248 changes; one canonical D1 target inventory, exact-version receipt, isolated restore and separately controlled credentials. Record connector PostgreSQL backup evidence separately from D1. Do not describe untested archives as recoverable.
- Provider credentials stay isolated in AWS and are never committed. No production money movement until Uganda contract/callback/status, provider IP allow-list, sandbox, reconciliation and idempotency are accepted. No new provider implicitly enabled by a deployment.
- No shared account/admin token for routine backup and release. Retain independent source, data, keys, configuration and runbooks. Test data restoration outside the failing provider.
- During connector failure, suspend financial execution, prove old executor fenced, verify replacement egress and reconcile uncertain references before explicit activation. No blind retries, provider substitution, two writers or direct Atlas writes from AWS. During Cloudflare failure the connector must not authorize new operations.
- Keep cost approval distinct from source approval. Infrastructure templates must not be automatically applied on PR, push or merge; owner separately approves region, data residency, network, estimate, credential custody, and production rollback.
- Evidence: precise commit, CI results, unverified items, tested RPO/RTO and rollback owner. Existing PR checklist proposal #9 remains separate.

Review OEnd docs/architecture/HYBRID_PAYMENT_RECOVERY.md and Atlas docs/HYBRID_PAYMENT_CONTINUITY.md alongside the corresponding draft changes.
