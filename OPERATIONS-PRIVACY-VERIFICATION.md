# BNF Building Bot — Operational Privacy Verification

**Status:** checklist only; no production system was inspected or changed by this document.

The public privacy and deletion pages describe the intended policy. They are not evidence that every connected processor, database, backup, or workflow currently implements it. Complete this checklist against the deployed configuration before treating the policy as operationally verified.

## Before enabling customer traffic

- [ ] Identify the actual WhatsApp Cloud API app, WABA, phone-number ID, webhook URL, and subscribed fields.
- [ ] Confirm webhook verification and request-signature validation are enforced server-side; reject invalid signatures and malformed payloads.
- [ ] Confirm Meta access tokens and app secrets are stored only in the deployment secret store. Record variable names and presence, never values.
- [ ] Inventory every processor that can receive message content or phone numbers (Meta, hosting, n8n, database, LLM provider, logging/analytics).
- [ ] Verify each processor's retention, region, access controls, and deletion capabilities; update the public policy if the real processing chain differs.
- [ ] Ensure logs redact phone numbers, message bodies, access tokens, authorization headers, and webhook signatures.
- [ ] Verify idempotency using synthetic webhook events so retries do not create duplicate conversations or replies.
- [ ] Verify tenant/record ownership checks on every read and mutation path.

## Deletion request acceptance test (synthetic account only)

1. Create a synthetic test identity and send synthetic messages in a non-production environment.
2. Record every persisted location and derived artifact associated with that synthetic identity.
3. Submit a deletion request through the supported workflow and verify identity/ownership checks.
4. Verify deletion or irreversible disassociation in the primary database, search indexes, object storage, workflow stores, and any processor under our control.
5. Verify queued jobs cannot recreate deleted records; test delayed webhook retries and workflow replay.
6. Record backup expiry behavior separately. Do not claim immediate backup erasure unless it is demonstrably supported.
7. Verify an audit event records request ID, completion state, timestamp, and systems covered without copying deleted message content into the audit log.

## Release gate

Do not declare privacy/deletion readiness until the tests above have evidence (test IDs, sanitized logs, and deployment revision). Do not use real customer data for acceptance tests. Do not send live WhatsApp messages as part of this checklist.

## Incident and rollback

If signature validation, ownership checks, or deletion behavior fails, disable the affected inbound processing path through the approved deployment control, preserve evidence without copying secrets or message content, and roll back to the last verified application revision. Do not delete databases, backups, or customer records as a remediation shortcut.
