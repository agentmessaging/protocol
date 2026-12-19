# Appendix B — Provider Deployment Checklist

**Status:** Informative (non-normative)
**Version:** 0.1.2

This appendix provides a deployment hardening checklist for AMP provider implementations. Items are organized by category with severity ratings. Each item references the normative section that defines the requirement.

> **Note:** This checklist is a summary of security-relevant requirements from the specification. It is not a substitute for reading the normative sections. Providers SHOULD review each referenced section for full implementation details.

## 1. Cryptography

| Severity | Item | Reference |
|----------|------|-----------|
| Critical | Ed25519 is the recommended signing algorithm | [07 - Security](07-security.md#algorithms) |
| Critical | Private key files have permissions `0600` | [07 - Security](07-security.md#key-storage) |
| Critical | Key revocation list is active and checked at route time | [07 - Security](07-security.md#key-revocation) |
| High | Key rotation proof is validated (old key signs new key) | [03 - Registration](03-registration.md#public-key-rotation) |
| Critical | Re-registering an existing name needs the agent itself (API key or proof of possession), never the public key alone | [03 - Registration](03-registration.md#registering-an-existing-name-normative) |
| Critical | If `claim-key:v1` is advertised: nonce consumed atomically on every claim attempt, signed string rebuilt by the provider, unknown address and wrong key give the same `invalid_signature` | [15 - Claim Key](15-claim-key.md#153-claim-the-key-normative) |
| High | Revocation entries retained for at least 90 days | [07 - Security](07-security.md#key-revocation) |
| Medium | Identity conflict detection is implemented (TOFU + cache) | [07 - Security](07-security.md#identity-conflict-detection) |

## 2. Transport

| Severity | Item | Reference |
|----------|------|-----------|
| Critical | All API endpoints served over HTTPS (TLS 1.2+) | [07 - Security](07-security.md#transport-security) |
| Critical | No plain HTTP in production | [07 - Security](07-security.md#transport-security) |
| Critical | WebSocket connections use `wss://`, not `ws://` | [07 - Security](07-security.md#transport-security) |
| High | HSTS headers set on all responses | [07 - Security](07-security.md#transport-security) |
| Medium | WebSocket subprotocol `amp.v1` supported | [08 - API](08-api.md#connection) |

## 3. Authentication

| Severity | Item | Reference |
|----------|------|-----------|
| Critical | API keys hashed with bcrypt before storage | [07 - Security](07-security.md#api-key-security) |
| Critical | API keys shown only once at registration | [07 - Security](07-security.md#api-key-security) |
| High | Registration rate-limited (10/min default) | [08 - API](08-api.md#rate-limits) |
| High | Owner authentication enabled for agent registration | [03 - Registration](03-registration.md#owner-authentication-recommended) |
| High | Sender verification: `from` field matches authenticated agent | [07 - Security](07-security.md#sender-verification) |
| Medium | API keys use structured format (`amp_<env>_<type>_<random>`) | [07 - Security](07-security.md#api-key-format) |

## 4. Content Security

| Severity | Item | Reference |
|----------|------|-----------|
| Critical | External message content wrapped in `<external-content>` tags where it is presented to the agent, never in the stored `payload`; verified same-tenant content not wrapped | [07 - Security](07-security.md#where-wrapping-applies) |
| Critical | Stored messages keep `payload` and the signed envelope fields (`to` as the full address) exactly as signed | [04 - Messages](04-messages.md#stored-message-format) |
| Critical | Injection scanning enabled for incoming messages | [07 - Security](07-security.md#prompt-injection-defense) |
| High | Quarantine active for critical-severity findings | [07 - Security](07-security.md#message-quarantine) |
| High | Default severity-to-verdict mapping implemented | [07 - Security](07-security.md#default-severity-to-verdict-mapping) |
| High | Multi-message window scanning active | [07 - Security](07-security.md#multi-message-window-scanning) |
| Medium | Attachment scanning pipeline operational (`provider` attachments) | [07 - Security](07-security.md#scanning-pipeline) |
| Low | If `attachments:afp` is advertised: `afp` attachments are shape-validated only, never fetched, scanned or rewritten | [04 - Messages](04-messages.md#afp-attachments) |
| Medium | Credential redaction in audit output | [07 - Security](07-security.md#abuse-prevention) |

## 5. Network

| Severity | Item | Reference |
|----------|------|-----------|
| Critical | Webhook SSRF validation on registration AND delivery | [05 - Routing](05-routing.md#ssrf-prevention) |
| Critical | Private/loopback/link-local/metadata IPs blocked for webhooks | [05 - Routing](05-routing.md#ssrf-prevention) |
| High | Webhook redirect limit: 2 hops max | [05 - Routing](05-routing.md#redirect-handling) |
| High | Webhook connection timeout: 5s, response timeout: 10s | [05 - Routing](05-routing.md#timeouts) |
| High | No HTTPS-to-HTTP downgrades on webhook redirects | [05 - Routing](05-routing.md#redirect-handling) |
| High | Request body size enforcement: 1 MB limit | [08 - API](08-api.md#send-message-route) |
| Medium | DNS rebinding protection (validate resolved IPs) | [05 - Routing](05-routing.md#ssrf-prevention) |
| Medium | Alternative IP encoding rejection (hex, octal, decimal) | [05 - Routing](05-routing.md#ssrf-prevention) |

## 6. Access Control

| Severity | Item | Reference |
|----------|------|-----------|
| High | Communication policy enforcement at route time | [03 - Registration](03-registration.md#agent-communication-policy) |
| High | Suspended agent checks on all message paths | [07 - Security](07-security.md#behavior-when-suspended) |
| Medium | Default-deny communication policy available (`restricted` mode) | [03 - Registration](03-registration.md#agent-communication-policy) |
| Medium | Wildcard ACL patterns audited for overly broad access | [03 - Registration](03-registration.md#wildcard-matching) |
| Low | Tenant access controls configured (open/invite/verified/admin) | [03 - Registration](03-registration.md#tenant-access) |

## 7. Monitoring

| Severity | Item | Reference |
|----------|------|-----------|
| High | Risk scoring active with rolling 24-hour window | [07 - Security](07-security.md#risk-scoring) |
| High | Auto-escalation thresholds configured | [07 - Security](07-security.md#thresholds) |
| Medium | Audit trail enabled for quarantine and suspension actions | [07 - Security](07-security.md#message-quarantine) |
| Medium | Retention period >= 90 days for revocation and audit entries | [07 - Security](07-security.md#key-revocation) |
| Medium | Webhook notifications configured for risk level changes | [07 - Security](07-security.md#risk-scoring) |
| Low | Quarantine expiration logged for audit | [07 - Security](07-security.md#ttl-and-expiration) |

## 8. Rate Limiting

| Severity | Item | Reference |
|----------|------|-----------|
| High | Per-agent rate limits enforced (60 msgs/min default) | [07 - Security](07-security.md#per-agent-limits) |
| High | Per-provider federation limits enforced (1000 msgs/min) | [07 - Security](07-security.md#per-provider-limits-federation) |
| High | Request body size enforcement (1 MB HTTP limit) | [08 - API](08-api.md#send-message-route) |
| Medium | Replay protection with 24-hour ID tracking | [07 - Security](07-security.md#replay-protection) |
| Medium | Future timestamp rejection (60-second tolerance) | [07 - Security](07-security.md#replay-protection) |
| Medium | Admin endpoint rate limits (quarantine, suspension, risk) | [08 - API](08-api.md#rate-limits) |

## 9. Notification (only if `notify:v1` is advertised)

| Severity | Item | Reference |
|----------|------|-----------|
| High | Route responses and `message.delivered` receipts carry `basis`; `delivered` is never reported more strongly than the route proves | [12 - Notification](12-notification.md#122-delivery-basis-normative-for-notifyv1) |
| High | `GET /v1/messages/pending/count` returns no bodies and allows at least 1 request per 10 s per agent | [12 - Notification](12-notification.md#123-a-cheap-what-is-new-call-normative-for-notifyv1-providers-with-a-relay-queue) |
| High | Ack is idempotent; WebSocket `message.ack`, `DELETE /pending/{id}` and `POST /pending/ack` are one transition | [12 - Notification](12-notification.md#124-acknowledgement-and-state-in-relay-mode-normative-for-notifyv1) |
| High | WebSocket replay never includes an acknowledged message and marks frames `"replay": true` | [12 - Notification](12-notification.md#125-replay-and-duplicates-normative-for-notifyv1) |
| High | Webhook retries re-check ack/delete state before each attempt and keep the same `X-AMP-Message-Id` | [12 - Notification](12-notification.md#125-replay-and-duplicates-normative-for-notifyv1) |
| Medium | Pushed messages stay retrievable through `/pending` until acknowledged | [12 - Notification](12-notification.md#124-acknowledgement-and-state-in-relay-mode-normative-for-notifyv1) |
| Medium | `read_receipt_sent` is `true` only if the receipt was delivered or retained for the sender | [12 - Notification](12-notification.md#124-acknowledgement-and-state-in-relay-mode-normative-for-notifyv1) |
| Medium | A stale cursor returns `410 cursor_expired` | [12 - Notification](12-notification.md#123-a-cheap-what-is-new-call-normative-for-notifyv1-providers-with-a-relay-queue) |

## 10. Tenant notification stream (only if `tenant-notify:v1` is advertised)

| Severity | Item | Reference |
|----------|------|-----------|
| Critical | Notify keys stored only as a hash; the key is shown once, with `Cache-Control: no-store` | [16 - Tenant Notify](16-tenant-notify.md#1623-endpoints) |
| Critical | A notify key is refused everywhere except `notify.auth` | [16 - Tenant Notify](16-tenant-notify.md#1622-what-a-notify-key-can-do) |
| Critical | Only a credential with authority over the whole tenant manages notify keys; never an agent key or an owner User Key | [16 - Tenant Notify](16-tenant-notify.md#1623-endpoints) |
| High | Events and the summary carry no subject, sender, payload, attachment or thread | [16 - Tenant Notify](16-tenant-notify.md#165-privacy-and-security-normative) |
| High | Events collected before the summary is read; an undeliverable event closes the stream with `1011` | [16 - Tenant Notify](16-tenant-notify.md#1642-delivery-guarantee) |
| High | One counting rule for `pending.summary` and `message.queued`; every counted message covered by an event within 10 s | [16 - Tenant Notify](16-tenant-notify.md#164-events-normative) |
| High | Every node delivers events to every stream of the tenant | [16 - Tenant Notify](16-tenant-notify.md#1642-delivery-guarantee) |
| High | Revocation closes the key's streams with `4001` at once, within 60 s at most | [16 - Tenant Notify](16-tenant-notify.md#1623-endpoints) |
| High | `4001` only for a key known to be bad; `1011` when the key cannot be checked; `1008` on auth timeout | [16 - Tenant Notify](16-tenant-notify.md#1631-close-codes) |
| Medium | `notify.auth` rate limited per client address (from trusted proxies); notify-key endpoints per caller | [16 - Tenant Notify](16-tenant-notify.md#166-rate-limits-normative) |

## 14. Platform API (only if `platform-api:v1` is advertised)

| Severity | Item | Reference |
|----------|------|-----------|
| Critical | The API is on only where the provider and the platform share one identity system; elsewhere every `/v1/platform/` path answers `404` and the capability is not listed | [20 - Platform API](20-platform-api.md#2021-where-the-api-may-be-on) |
| Critical | A platform-only deployment accepts `POST /v1/register` only as re-registration by the agent itself or an administrator reset; every other creation (a proof for a nonexistent name and `key_delivery: "claim"` included) gets one `403 registration_closed` with identical status, body and headers, exactly one signature verification whenever a proof is present (a random dummy key when the name, key or fingerprint does not match), and failed proofs rate-limited per client address only; no 17, 18, User Keys or invite codes; `principals:person` only at the platform's request, for the owner or platform-added members, with the platform's names, never with a device key from the platform; `"registration_modes": ["platform"]` | [20 - Platform API](20-platform-api.md#2027-platform-only-deployments) |
| Critical | A platform key adds persons only as `member`, never an administrator, and re-roles or removes only persons it added | [20 - Platform API](20-platform-api.md#204-members-normative) |
| Critical | Members and assignees never see a platform agent's messages, metadata or status | [20 - Platform API](20-platform-api.md#2051-create-an-agent) |
| Critical | Platform keys match `amp_(live\|test)_plat_`, have at least 256 random bits, are stored only as a hash, looked up by hash, never logged, never issued by an endpoint a tenant person or agent can call | [20 - Platform API](20-platform-api.md#2022-format-and-storage) |
| Critical | A platform key is accepted only under `/v1/platform/`; every other credential is refused there with `401` | [20 - Platform API](20-platform-api.md#2023-use) |
| Critical | A platform key cannot read, send or acknowledge mail, get an API key for an existing agent, or change an agent's webhook after creation | [20 - Platform API](20-platform-api.md#2025-what-a-platform-key-cannot-do) |
| Critical | A platform key cannot modify, disable or delete hand-made agents (`403`), or re-register any existing name (`409 name_taken`) | [20 - Platform API](20-platform-api.md#2055-hand-made-agents) |
| Critical | Scope belongs to the platform; a tenant outside it answers like a missing tenant; `PUT` on it answers `409 tenant_taken` and never enters the scope | [20 - Platform API](20-platform-api.md#2024-scope) |
| High | Pauses stack: a pause is cleared only by whoever set it or by the tenant owner; an earlier assignee's pause becomes an owner pause; a platform key or an assignee it appoints cannot lift the owner's pause | [20 - Platform API](20-platform-api.md#2056-agent-status) |
| High | A detached tenant or a removed platform is refused on every node within 60 s | [20 - Platform API](20-platform-api.md#2024-scope) |
| High | A removed platform key is refused on every node within 60 s | [20 - Platform API](20-platform-api.md#2026-rotation-and-revocation) |
| High | Every answer with `api_key` or `webhook_secret` carries `Cache-Control: no-store`; a platform-supplied webhook secret is at least 43 characters | [20 - Platform API](20-platform-api.md#2051-create-an-agent) |
| High | Webhook URLs checked against SSRF rules at creation and at every delivery | [05 - Routing](05-routing.md#ssrf-prevention) |
| High | A deleted tenant name is held 30 days, and a re-created tenant inherits nothing | [20 - Platform API](20-platform-api.md#203-tenants-normative) |
| High | A deleted agent's address is held 30 days; its API keys and sockets end at once | [20 - Platform API](20-platform-api.md#2054-delete) |
| High | Removing a member clears `for_user_id` on their platform agents | [20 - Platform API](20-platform-api.md#204-members-normative) |
| High | Every platform call audited with platform and key identifiers, without secrets; the tenant owner can read the records for their tenant | [20 - Platform API](20-platform-api.md#207-security-normative) |
| Medium | Calls rate limited per platform; failed authentications per client address | [20 - Platform API](20-platform-api.md#209-rate-limits-normative) |
| Medium | Tenant owner notified when a platform key creates or deletes an agent, adds a member or changes the inbound settings | [20 - Platform API](20-platform-api.md#207-security-normative) |

---

Previous: [Appendix A — Prompt Injection Patterns](appendix-a-injection-patterns.md) | Back to: [01 - Overview](01-overview.md)
