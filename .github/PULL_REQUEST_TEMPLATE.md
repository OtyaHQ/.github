## Summary

<!-- What changed, why, and which user-facing or operational behavior is affected? -->

## Validation
- [ ] Relevant automated tests, builds and security checks passed for this exact revision.
- [ ] Dependency and generated-file changes are reproducible and lockfiles are consistent.
- [ ] Compatibility with OEnd, OID, Atlas and the Otya customer application is verified where affected; retained legacy paths are checked when relevant.

<!-- List commands, test results, CI links and unverified behavior. Mark non-applicable items explicitly. -->

## Product experience
- [ ] User-facing screens use approved Otya branding, clear task labels and plain-language errors without provider details.
- [ ] Relevant journeys were checked on small screens, with enlarged text, keyboard or screen reader, and light/dark appearance where supported.
- [ ] Loading, empty, unavailable, offline and error states tell users what happened and what they can do next.
- [ ] Public product availability and private staff permissions are described accurately; no unauthorized provisioning or account access.

<!-- For non-UI changes, mark these not applicable and explain why. Link screenshots or test evidence where appropriate. -->

## Integration and release evidence
- [ ] Cross-repository API response fields, immutable release identity, and consumer parsing were tested together or against the same contract.
- [ ] External submissions distinguish requested, accepted, pending, failed and independently confirmed outcomes. Ambiguous outcomes are not blindly retried.
- [ ] If distributing binaries, the exact source revision, signing identity, ABI, checksum and approved release are verified; access and notification audiences are separate.
- [ ] If touching authentication or communications, duplicate submission, expiry, rate limits and recovery paths are tested without weakening required factors.

<!-- Mark non-applicable items explicitly. Provider acceptance is not device installation, email inbox placement or verified payment settlement. -->

## Safety and rollout
- [ ] No secrets, signing keys, account data or production credentials are included.
- [ ] Data migrations and external side effects are isolated, reviewed and reversible where possible.
- [ ] Production deployment, release publication, resource retirement and repository archival are individually gated.
- [ ] Affected data has verified recovery evidence; archive integrity alone is not restore certification.
- [ ] Payment/provider activation remains disabled unless separately approved; no customer or financial data is used in automated tests.
- [ ] Documentation and migration/rollback guidance are updated where applicable.

<!-- Describe the affected environments; note any remaining blockers. -->
