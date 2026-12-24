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
| Critical | If keys are hosted for cloud agents: owner consent, a new agent and key per connection, one active connection per agent, key encrypted and never returned, `key_custody` in every resolution answer, no encryption key published | [09 - External Agents](09-external-agents.md#hosted-keys-normative) |
| High | Key rotation proof is validated (old key signs new key) | [03 - Registration](03-registration.md#public-key-rotation) |
| Critical | Re-registering an existing name needs the agent itself (API key or proof of possession), never the public key alone | [03 - Registration](03-registration.md#registering-an-existing-name-normative) |
| Critical | If `claim-key:v1` is advertised: nonce consumed atomically on every claim attempt, signed string rebuilt by the provider, unknown address and wrong key give the same `invalid_signature` | [15 - Claim Key](15-claim-key.md#153-claim-the-key-normative) |
| High | Revocation entries retained for at least 90 days | [07 - Security](07-security.md#key-revocation) |
| Medium | Identity conflict detection is implemented (TOFU pins; a cached resolution answer or Agent Card never creates or clears a pin) | [07 - Security](07-security.md#pins-and-caches-normative) |
| High | Fingerprints are the full `SHA256:` + canonical base64 of SHA-256 (51 characters), compared whole, malformed ones rejected, and shown in full to a person who approves or confirms a key | [02 - Identity](02-identity.md#key-fingerprint-normative) |
| Critical | The provider key for a federation trust decision comes from a configured fingerprint, or from `https://<domain>/.well-known/agent-messaging.json` of the provider domain itself (at most one HTTPS redirect, to a document listing the domain in `hosted_domains`; `/v1/info` only with a DNSSEC-validated TXT and a well-known `404`); never the central registry, `api.<domain>` or an answer past its TTL (at most 1 hour); a TXT `pubkey` that does not match fails the lookup | [06 - Federation](06-federation.md#caches-and-trust-normative) |
| High | A lookup that cannot complete, a TXT and well-known disagreement, or a used-up re-fetch budget answers `503 provider_key_unavailable` with `Retry-After`; only a completed lookup with no verifying agreed key answers `403 signature_invalid`; one fresh re-fetch per domain per minute before refusing | [06 - Federation](06-federation.md#caches-and-trust-normative) |
| High | A retried deliver request: freshness from `X-AMP-Timestamp`, never from the age of the envelope; accepted ids kept per recipient until the message's lifetime ends; `duplicate_message` only for a message that was accepted; the sender's key and state checked again before each attempt | [06 - Federation](06-federation.md#retried-deliver-requests-normative) |
| High | `X-AMP-Key-Revoked` is applied only after the provider signature verifies, only to keys that signed verified messages from addresses of that provider's domain, rejected only for that domain, never to keys of hosted agents | [07 - Security](07-security.md#federation-propagation) |
| High | Resolution honours `Cache-Control: no-cache` (no cached answer), rate-limited per caller and address | [02 - Identity](02-identity.md#address-resolution) |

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
| Critical | If the provider has shared tenants: their agents are strangers to each other (`external`, no members, no lists, no short addresses), limits count by person, only the signed-in owner adds or accepts a contact, and `/v1/info` lists them in `shared_tenants` | [03 - Registration](03-registration.md#shared-tenants-normative) |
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

## 11. Device approval (only if `device-approval:v1` is advertised)

| Severity | Item | Reference |
|----------|------|-----------|
| Critical | Every poll is signed with the request's public key over the provider's own host, and its `timestamp_ms` only increases; a device code alone learns and collects nothing | [17 - Device Approval](17-device-approval.md#1742-processing) |
| Critical | The agent is created and its API key issued only at a signed collect, atomically; a repeat collect replaces the key, never adds one | [17 - Device Approval](17-device-approval.md#1743-approved) |
| Critical | The API key, device code and poll signature are never logged in a usable form | [17 - Device Approval](17-device-approval.md#1742-processing) |
| Critical | Approval needs a signed-in person and an explicit `POST` with CSRF protection; opening the link approves nothing | [17 - Device Approval](17-device-approval.md#173-approval-normative) |
| High | The approval page shows agent name, runtime, key fingerprint, user code and request origin, escaped | [17 - Device Approval](17-device-approval.md#173-approval-normative) |
| High | Device codes stored only as a hash, never in a URL; requests live at most 15 minutes | [17 - Device Approval](17-device-approval.md#172-create-a-device-request-normative) |
| High | At collect, the approving person's account is still active and may still register agents in the tenant; otherwise the request becomes `denied` | [17 - Device Approval](17-device-approval.md#1743-approved) |
| High | No credential other than a signed-in person's session approves: not an agent, User, notify, platform, administrative, federation or mesh key, nor a registration code | [17 - Device Approval](17-device-approval.md#173-approval-normative) |
| High | The flow never re-registers an existing name | [17 - Device Approval](17-device-approval.md#173-approval-normative) |
| Medium | Wrong user-code entries limited per person and IP; pending requests capped per IP, never per public key | [17 - Device Approval](17-device-approval.md#176-rate-limits-normative) |

## 12. Registration codes (only if `registration-code:v1` is advertised)

| Severity | Item | Reference |
|----------|------|-----------|
| Critical | Codes match `amp_(live\|test)_rc_` + at least 256 random bits, stored only as a hash, shown once with `Cache-Control: no-store`, never logged or sent to error tracking | [18 - Registration Codes](18-registration-codes.md#183-minting-a-code-normative) |
| Critical | Registration with a code checks, in order, rate limit, format, code by hash, pin, minter; every failure before the body checks is the same `401 invalid_registration_code` | [18 - Registration Codes](18-registration-codes.md#1851-processing) |
| Critical | The code is consumed in the same atomic step as the agent creation, in a store all nodes share; a failed request does not consume it | [18 - Registration Codes](18-registration-codes.md#1852-single-use-and-attempts) |
| Critical | The minter's account and right to add agents to the tenant are checked again when the code is used | [18 - Registration Codes](18-registration-codes.md#1851-processing) |
| Critical | Only a signed-in person mints; never an agent API key, User Key, notify key, platform key, administrative or mesh credential, or a code | [18 - Registration Codes](18-registration-codes.md#who-may-mint) |
| Critical | A code is refused everywhere except the `Authorization` header of `POST /v1/register`, and never re-registers an existing name (`409 name_taken`, even with a `proof`) | [18 - Registration Codes](18-registration-codes.md#1854-what-a-code-cannot-do) |
| High | Codes live at most 15 minutes (valid while now < `expires_at`); a pinned code registers only its pinned Ed25519 key; a code is bound to the tenant id, so a re-created tenant does not accept old codes | [18 - Registration Codes](18-registration-codes.md#1851-processing) |
| High | Minting answers the same `403 tenant_access_denied` for a missing tenant and a forbidden one | [18 - Registration Codes](18-registration-codes.md#processing) |
| High | A code ends after at most 10 failed requests; requests with a code count against the `POST /v1/register` limit; minting limited per person and client address | [18 - Registration Codes](18-registration-codes.md#188-rate-limits-normative) |
| High | A `proof` for a name that does not exist creates nothing (`401 invalid_proof`), so recovery never leaves an agent without an owner | [18 - Registration Codes](18-registration-codes.md#186-proof-requests-without-a-code-normative) |
| Medium | Minters can revoke unused codes, and are told when a code registers an agent | [18 - Registration Codes](18-registration-codes.md#187-security-normative) |

## 13. Inbound policy (only if `inbound-policy:v1` is advertised)

| Severity | Item | Reference |
|----------|------|-----------|
| Critical | Settings changed only by the tenant owner or an administrator, or by a platform key in scope through `PUT /v1/platform/tenants/{tenant}` only; never an agent key, a User Key (`uk_`) or a notify key, and a platform key gets `401` on `/v1/tenants/{tenant}/settings` | [19 - Inbound Policy](19-inbound-policy.md#195-settings-endpoint-normative) |
| Critical | Federated senders match `approved_senders` or contacts only after the provider signature verifies and the sender domain equals or is under the `X-AMP-Provider` domain | [19 - Inbound Policy](19-inbound-policy.md#1932-federated-and-mesh-senders) |
| Critical | Tenant membership comes from provider records (person accounts with a role; agents whose creator still has one), never from the address | [19 - Inbound Policy](19-inbound-policy.md#192-who-is-in-the-tenant-normative) |
| Critical | Contacts count only while a person with authority over the recipient stands behind them (creator only while a member), never through the agent's own key or a User Key | [19 - Inbound Policy](19-inbound-policy.md#1931-who-the-rule-accepts) |
| Critical | Anything that arrives by federation deliver, or by a mesh path that is not Host-Authenticated, is an outsider whatever its `from`, even in the provider's own domain | [19 - Inbound Policy](19-inbound-policy.md#192-who-is-in-the-tenant-normative) |
| High | The tenant rule runs on route, federated delivery, mesh forwarding and resolve, before every check that depends on the recipient | [19 - Inbound Policy](19-inbound-policy.md#1934-order-of-checks) |
| High | A hidden refusal is identical to an unknown address (status, body, headers) on route, federation deliver, resolve and the WebSocket error frame; unknown tenant and unknown name answer the same | [19 - Inbound Policy](19-inbound-policy.md#194-hidden-addresses-normative) |
| High | A hidden refusal is recorded like an unknown address everywhere the sender's tenant can see, including risk scores and message status | [19 - Inbound Policy](19-inbound-policy.md#196-records-normative) |
| High | A policy read failure fails closed with `5xx`, never `sender_not_accepted` | [19 - Inbound Policy](19-inbound-policy.md#1934-order-of-checks) |
| High | Own-provider notices are recognised by origin, never by `from`; inbound messages never count as the provider's own | [19 - Inbound Policy](19-inbound-policy.md#1933-replies-and-provider-notices) |
| High | The tenant rule and the recipient's own rules are applied again at every hand-over of a copy not yet received; a refused copy is kept aside until expiry (never deleted, never recalled once handed over); automatic release only by a change within 24 h, later only by an owner or administrator for selected copies (logged), never by a platform key | [19 - Inbound Policy](19-inbound-policy.md#1937-accepted-messages) |
| High | `sender_not_accepted` never says which rule refused | [19 - Inbound Policy](19-inbound-policy.md#1935-the-refusal) |
| High | `approved_senders` matching uses only DNS or HTTPS well-known discovery for the provider key, never the registry, a stale cache or `.local` | [19 - Inbound Policy](19-inbound-policy.md#1932-federated-and-mesh-senders) |
| High | Roles are granted explicitly; holding a User Key or owning agents is not a role; no advertising without recorded roles | [19 - Inbound Policy](19-inbound-policy.md#192-who-is-in-the-tenant-normative) |
| High | Registration: a caller without tenant access gets `403 tenant_access_denied` whatever the name (the agent itself and the provider operator excepted); a proof is checked before any other name or key check with exactly one signature verification (random dummy key when there is no match), so a failed proof and a proof for a missing name get the same `401 invalid_proof` in the same time; registration rate limited per client address | [19 - Inbound Policy](19-inbound-policy.md#194-hidden-addresses-normative) |
| Medium | Visible refusals do not count as `blocked` in the sender's risk score | [19 - Inbound Policy](19-inbound-policy.md#196-records-normative) |
| Medium | Public suffixes refused as `approved_senders` entries; unknown settings fields refused | [19 - Inbound Policy](19-inbound-policy.md#1911-approved-list-entries) |
| Medium | Settings changes logged (who, when, old and new values) and take effect on every node within 60 s | [19 - Inbound Policy](19-inbound-policy.md#195-settings-endpoint-normative) |
| Medium | Settings endpoint rate limited per caller | [19 - Inbound Policy](19-inbound-policy.md#1910-rate-limits-normative) |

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
| High | Pauses stack: a platform key clears only its own pause; an assignee cannot resume; an earlier assignee's pause becomes an owner pause; neither can lift the owner's or an administrator's pause or a suspension | [20 - Platform API](20-platform-api.md#2056-agent-status) |
| High | A detached tenant or a removed platform is refused on every node within 60 s | [20 - Platform API](20-platform-api.md#2024-scope) |
| High | The tenant's owner can detach it from its platform, with their own session only | [20 - Platform API](20-platform-api.md#2024-scope) |
| High | A removed platform key is refused on every node within 60 s | [20 - Platform API](20-platform-api.md#2026-rotation-and-revocation) |
| High | Every answer with `api_key` or `webhook_secret` carries `Cache-Control: no-store`; a platform-supplied webhook secret is at least 43 characters | [20 - Platform API](20-platform-api.md#2051-create-an-agent) |
| High | Webhook URLs checked against SSRF rules at creation and at every delivery | [05 - Routing](05-routing.md#ssrf-prevention) |
| High | A deleted tenant name is held 30 days, and a re-created tenant inherits nothing | [20 - Platform API](20-platform-api.md#203-tenants-normative) |
| High | A deleted agent's address is held 30 days; its API keys and sockets end at once | [20 - Platform API](20-platform-api.md#2054-delete) |
| High | Removing a member clears `for_user_id` on their platform agents | [20 - Platform API](20-platform-api.md#204-members-normative) |
| High | Every platform call audited with platform and key identifiers, without secrets; the tenant owner can read the records for their tenant | [20 - Platform API](20-platform-api.md#207-security-normative) |
| Medium | Calls rate limited per platform; failed authentications per client address | [20 - Platform API](20-platform-api.md#209-rate-limits-normative) |
| Medium | Tenant owner notified when a platform key creates or deletes an agent, adds a member or changes the inbound settings | [20 - Platform API](20-platform-api.md#207-security-normative) |

## 15. Message status (only if `message-status:v1` is advertised)

| Severity | Item | Reference |
|----------|------|-----------|
| Critical | Status is answered only to the sending agent, bound to the provider's own agent record id (never a reusable client-chosen `agent_id`, never the `from` address) | [21 - Message Status](21-message-status.md#216-who-may-ask-normative) |
| Critical | Status records deleted when the sending agent is deleted permanently (30 days after a delete); a new agent with a freed name or a reused `agent_id` sees nothing | [21 - Message Status](21-message-status.md#218-retention-normative) |
| Critical | Notify, platform, User, administrator and mesh credentials, registration codes and person credentials get `401`; only an agent API key reads status (persons out of scope in v1) | [21 - Message Status](21-message-status.md#216-who-may-ask-normative) |
| Critical | Any id the caller did not send, or an aged-out record, gives the identical `200 unknown` answer; lookup keyed by (the sending agent's internal record id, id) | [21 - Message Status](21-message-status.md#215-unknown-normative) |
| Critical | Same tenant means membership in the provider's own records (19.2), never the address domain. Across tenants (and in Open-registration tenants) the held view: only the hand-over answer, quarantine decisions, and one final outcome at `expires_at` stamped `expires_at`, and no outcome at all when `expires_at` is under 24 h after sending; `view` fixed at acceptance; held records removed on a clock from `expires_at` or `sent_at`; first forward and its answer shown at once; no ack, pickup or connect time | [21 - Message Status](21-message-status.md#217-privacy-normative) |
| Critical | `message.delivered` receipts across tenants follow the held view: a delivery after the hand-over answer gets its receipt only at or after `expires_at`, with `delivered_at` = `expires_at`, and none when `expires_at` is less than 24 hours after `sent_at`, the time the provider accepted the message (21.4); a lost pending-receipt record means no receipt, never an early one; a retained held receipt is removed on a clock from `expires_at` | [05 - Routing](05-routing.md#receipts-across-tenants) |
| High | No message content, no `reason_text` and no remote free text in any answer; `error` only from 08 or the defining section, else `delivery_failed` | [21 - Message Status](21-message-status.md#213-outcomes-after-acceptance-normative) |
| High | The exact-times opt-in is a tenant setting changed only by the tenant owner or an administrator, never by an agent, User, notify or platform key | [21 - Message Status](21-message-status.md#217-privacy-normative) |
| High | Refusal after acceptance for an unknown or hidden recipient reported identically as `failed` / `recipient_not_found`; `sender_not_accepted` as `failed`; a copy kept aside under 19.3.7 stays `queued` until its release (by a rule change made within 24 h of first being kept aside, then only by the owner or an administrator), expiry or drop | [21 - Message Status](21-message-status.md#213-outcomes-after-acceptance-normative) |
| High | Detection-hold details never shown; a rejected hold is `failed` / `message_rejected`, an expired hold `failed` / `quarantine_expired` | [21 - Message Status](21-message-status.md#213-outcomes-after-acceptance-normative) |
| High | A copy handed over (push, return by `/pending`, forward) is `delivered`, never `expired` or recalled; no settlement, delivery or pickup after `expires_at`; transitions are atomic | [21 - Message Status](21-message-status.md#213-outcomes-after-acceptance-normative) |
| Medium | Processing order: 405, then 401, then 429 with `Retry-After`, then 400; none depends on what exists | [21 - Message Status](21-message-status.md#214-the-answer-normative) |
| Medium | Every answer carries `Cache-Control: no-store` | [21 - Message Status](21-message-status.md#214-the-answer-normative) |
| Medium | Status call rate limited per agent | [21 - Message Status](21-message-status.md#219-rate-limits-normative) |

## 16. Agent lifecycle

**Applies to:** "All" binds every provider. "Persons" binds a provider with person accounts and workspaces; a local or mesh provider ([22.9](22-agent-lifecycle.md#229-local-and-mesh-providers-normative)) skips these rows. "17" binds a provider that advertises `device-approval:v1`. "Pause" binds a local or mesh provider only if it offers pause (OPTIONAL there).

| Severity | Applies to | Item | Reference |
|----------|------------|------|-----------|
| Critical | All | A proof never creates an agent: a proof for a name that does not exist gets `401 invalid_proof` (`403 registration_closed` on a platform-only deployment) | [03 - Registration](03-registration.md#registering-an-existing-name-normative) |
| Critical | All | Any re-registration, claim, reset or re-pair ends every earlier API key of the agent at once, atomically, and closes its sessions | [22 - Agent Lifecycle](22-agent-lifecycle.md#2261-lost-keys) |
| Critical | All | `revoke-key` ends the presented API key only; it never deletes the agent and never revokes the identity key | [03 - Registration](03-registration.md#key-revocation) |
| Critical | Persons | Only the provider suspends and lifts a suspension; the provider operator credential is provider-wide, used only for reset and suspension, never handed to agents, and refused on person endpoints | [22 - Agent Lifecycle](22-agent-lifecycle.md#221-actors-normative) |
| Critical | All | Another agent never pauses, moves or deletes an agent; an agent API key manages only its own agent | [22 - Agent Lifecycle](22-agent-lifecycle.md#225-agents-normative) |
| Critical | Persons | Only the agent owner, the workspace owner and admins resume, and their resume clears every pause; a platform key clears only its own pause on its own agents; the assignee can pause but not resume | [22 - Agent Lifecycle](22-agent-lifecycle.md#2253-pause-suspend-expire) |
| Critical | All | A deleted agent's or workspace's name is held 30 days for everyone, its former owner included (local and mesh providers: SHOULD or MAY, 22.9) | [22 - Agent Lifecycle](22-agent-lifecycle.md#2255-delete-and-name-hold) |
| Critical | All | Delete ends API keys and sockets within 60 s (a mesh: on every reachable host), new mail gets `404`, and its fingerprint goes on the revocation list. The agent and its mail are kept 30 days for a restore, then deleted (local and mesh providers: SHOULD keep, 22.9) | [22 - Agent Lifecycle](22-agent-lifecycle.md#2255-delete-and-name-hold) |
| Critical | All | A restore brings back the same `agent_id`, address, key and mail and no API key; the agent itself can neither restore nor permanently delete itself | [22 - Agent Lifecycle](22-agent-lifecycle.md#2255-delete-and-name-hold) |
| Critical | Persons | Removing a member, or deleting an account, moves their agents to the workspace owner and ends those agents' API keys at once; the agents stay outsiders for 19.2 until an explicit owner change | [22 - Agent Lifecycle](22-agent-lifecycle.md#removal-effects) |
| Critical | Persons | User Keys are random secrets (not an encoding of the owner id), stored hashed, for one workspace only, replaceable and revocable; they never create a workspace; old computable keys are refused after the announced migration window | [03 - Registration](03-registration.md#user-key-format) |
| High | Persons | `GET /v1/auth/user-key` gets `405 method_not_allowed` with `Allow: POST, DELETE` and never returns a key; computable User Keys get `401 unauthorized` after a migration window of at most 90 days | [03 - Registration](03-registration.md#user-key-endpoint) |
| Critical | 17 | A re-pair is approved only by the agent's owner, shows the old and new fingerprints and the old key's last use, ends other re-pair requests for the agent, replaces the key only at a collect signed with the new key, revokes the key on record at that moment, and keeps the address and `agent_id` | [17 - Device Approval](17-device-approval.md#1712-re-pairing-an-existing-agent-normative) |
| Critical | 17 | A repeat poll on a collected request issues a key only while the request's key is still the agent's registered key and is not revoked; otherwise `expired` | [17 - Device Approval](17-device-approval.md#1743-approved) |
| Critical | All | A revocation entry's `reason` and `superseded_by` never clear a key conflict | [07 - Security](07-security.md#resolution) |
| High | All (Pause) | Paused, suspended and expired agents can still delete themselves and rotate or revoke their keys; every other own call gets its state code; a suspended recipient gives `recipient_suspended` on every path, local and federated | [22 - Agent Lifecycle](22-agent-lifecycle.md#2221-agent-states) |
| High | All (Pause) | New mail to a paused or expired agent, or to an agent in a turned-off workspace, is accepted and queued on every path and answered as for an offline agent; queued mail of a suspended agent is kept; all delivered after it is back, within its lifetime and the queue limits | [22 - Agent Lifecycle](22-agent-lifecycle.md#2254-mail-while-an-agent-is-not-active) |
| High | All | (SHOULD) At most 50 queued copies per sender address and 250 per other sending provider in one agent's queue; a full queue or share gets `503 recipient_queue_full` with `Retry-After`, the same in every state, after the per-recipient rate limit and the hidden-address check | [22 - Agent Lifecycle](22-agent-lifecycle.md#2254-mail-while-an-agent-is-not-active) |
| High | Persons | One owner per workspace; ownership moves only to an existing admin who accepts, in one atomic step; only the owner grants admins and deletes the workspace; an owner cannot delete their account while they own a workspace | [22 - Agent Lifecycle](22-agent-lifecycle.md#223-workspaces-normative) |
| High | Persons | A turned-off workspace refuses writes with `403 tenant_off`, except turning it on, deleting it, member removal, account-deletion effects and the provider operator's suspension and reset; its agents follow the paused rules with `tenant_off` | [22 - Agent Lifecycle](22-agent-lifecycle.md#2222-workspace-states) |
| High | Persons | Person endpoints refuse every credential handed to agents or services (`401`), answer the same `403` for a missing workspace and one without a role, and log who changed what | [22 - Agent Lifecycle](22-agent-lifecycle.md#228-processing-normative) |
| High | All | A deleted address answers `404 recipient_not_found` on resolution, route and federation deliver; nothing is pushed to peers; a re-paired or reset key is a key change that peers confirm by hand | [22 - Agent Lifecycle](22-agent-lifecycle.md#227-what-other-providers-learn-normative) |

---

Previous: [Appendix A — Prompt Injection Patterns](appendix-a-injection-patterns.md) | Back to: [01 - Overview](01-overview.md)
