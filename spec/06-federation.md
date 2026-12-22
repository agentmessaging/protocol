# 06 - Federation

**Status:** Draft
**Version:** 0.1.2

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

## Overview

Federation allows agents on different providers to message each other securely across organizational boundaries.

```
┌─────────────────┐                         ┌─────────────────┐
│  Provider A     │                         │  Provider B     │
│  crabmail.ai  │  ◄──── Federation ────► │  agents.corp.io │
│                 │                         │                 │
│  alice@acme     │                         │  bob@team       │
│    .aimaestro   │                         │    .agents      │
│    .dev         │                         │    .corp.io     │
└─────────────────┘                         └─────────────────┘
```

## Cross-Provider Message Flow

```
┌───────────┐     ┌───────────┐     ┌───────────┐     ┌───────────┐
│  Agent A  │     │Provider A │     │Provider B │     │  Agent B  │
└─────┬─────┘     └─────┬─────┘     └─────┬─────┘     └─────┬─────┘
      │                 │                 │                 │
      │  1. Route msg   │                 │                 │
      │  to bob@team    │                 │                 │
      │  .agents.corp.io│                 │                 │
      │────────────────>│                 │                 │
      │                 │                 │                 │
      │                 │ 2. Parse domain │                 │
      │                 │    agents.corp.io                 │
      │                 │                 │                 │
      │                 │ 3. Discover     │                 │
      │                 │    Provider B   │                 │
      │                 │    endpoint     │                 │
      │                 │                 │                 │
      │                 │ 4. Forward      │                 │
      │                 │────────────────>│                 │
      │                 │                 │                 │
      │                 │                 │ 5. Validate     │
      │                 │                 │    signature    │
      │                 │                 │                 │
      │                 │                 │ 6. Deliver      │
      │                 │                 │────────────────>│
      │                 │                 │                 │
      │                 │ 7. Ack          │                 │
      │                 │<────────────────│                 │
      │                 │                 │                 │
      │  8. Delivered   │                 │                 │
      │<────────────────│                 │                 │
      │                 │                 │                 │
```

## Provider Discovery

To route to another provider, the sender's provider must discover the recipient's provider endpoint.

### Method 1: DNS TXT Records (Recommended)

```bash
# Query for provider endpoint
$ dig TXT _amp._tcp.agents.corp.io

_amp._tcp.agents.corp.io. 300 IN TXT "v=AMP1; endpoint=https://api.agents.corp.io/v1; pubkey=SHA256:PKzKOug3i8DiQcGSUPVuwhl8erzQtWv/5MmzSt5WyHo="
```

#### TXT Record Format

```
v=AMP1; endpoint=<url>; pubkey=<fingerprint>; [capabilities=<list>]
```

| Field | Required | Description |
|-------|----------|-------------|
| `v` | Yes | Protocol version (`AMP1`) |
| `endpoint` | Yes | Base URL for API |
| `pubkey` | Yes | Fingerprint of the provider's public key, in full ([02 Key Fingerprint](02-identity.md#key-fingerprint-normative)). A receiver ignores a record without it for key agreement ([Caches and Trust](#caches-and-trust-normative) item 3) |
| `capabilities` | No | Comma-separated list of supported features |

Each record names one key. A domain MAY publish several `v=AMP1` records with the same `endpoint`, one per key, while it rotates its key ([Provider Key Rotation](#provider-key-rotation)).

#### Example Records

```
# Production
_amp._tcp.crabmail.ai. TXT "v=AMP1; endpoint=https://api.crabmail.ai/v1; pubkey=SHA256:b1Zo/empM/uCB6z/YhlOyEmyGYwiAi7NmQBxLyBYlIc="

# With capabilities
_amp._tcp.agents.corp.io. TXT "v=AMP1; endpoint=https://agents.corp.io/api; pubkey=SHA256:PKzKOug3i8DiQcGSUPVuwhl8erzQtWv/5MmzSt5WyHo=; capabilities=e2ee:v1,attachments"
```

### Method 2: Well-Known URL (Fallback)

For routing, if the DNS lookup fails, try the well-known endpoint. (For the key that decides trust, see [Caches and Trust](#caches-and-trust-normative).)

```http
GET https://agents.corp.io/.well-known/agent-messaging.json

Response:
{
  "version": "AMP1",
  "endpoint": "https://agents.corp.io/api/v1",
  "public_key": "-----BEGIN PUBLIC KEY-----\n...",
  "fingerprint": "SHA256:PKzKOug3i8DiQcGSUPVuwhl8erzQtWv/5MmzSt5WyHo=",
  "capabilities": ["e2ee:v1", "attachments"],
  "contact": "admin@corp.io"
}
```

During a key rotation the document MAY also carry `public_keys`, a list of the provider's current public keys (PEM); `public_key` is then one of them, the key the provider signs with now, and `fingerprint` names that key ([Provider Key Rotation](#provider-key-rotation)). A host that serves other parties' provider domains lists them in `hosted_domains` ([Caches and Trust](#caches-and-trust-normative) item 2).

> **Security Note:** The well-known endpoint relies on TLS for authenticity. Unlike DNS TXT records (Method 1), which include the provider's public key fingerprint directly, the well-known endpoint's authenticity depends solely on the TLS certificate of the hosting domain. Providers SHOULD also publish DNS TXT records as a secondary verification mechanism. When both exist, a receiver MUST cross-check them key by key as [Caches and Trust](#caches-and-trust-normative) item 3 says, comparing fingerprints in full.

### Method 3: Central Registry (Bootstrap)

For new providers not yet in DNS, a central registry provides discovery:

```http
GET https://registry.agentmessaging.org/providers/agents.corp.io

Response:
{
  "provider": "agents.corp.io",
  "endpoint": "https://agents.corp.io/api/v1",
  "fingerprint": "SHA256:PKzKOug3i8DiQcGSUPVuwhl8erzQtWv/5MmzSt5WyHo=",
  "verified": true,
  "added_at": "2025-01-15T00:00:00Z"
}
```

### Discovery Priority

This order is for routing only.


1. DNS TXT record (authoritative)
2. Well-known URL (self-hosted)
3. Central registry (bootstrap)
4. A cached answer from one of the above, within its TTL ([Caching](#caching))

The key for a trust decision comes only as [Caches and Trust](#caches-and-trust-normative) says: from the domain's own HTTPS well-known document, never from the central registry or an answer past its TTL.

### Caching

| Cache Type | TTL |
|------------|-----|
| DNS record | The record's TTL, at least 5 minutes and at most 1 hour |
| Well-known | 1 hour |
| Registry | 24 hours |

### Caches and Trust (Normative)

A provider uses discovery for two things: to find where to send a message (routing), and to get the provider key that decides trust. Trust decisions are: verifying the provider signature of a deliver request ([Provider Authentication](#provider-authentication)), verifying a [provider notice](07-security.md#provider-notices-normative), and matching a federated sender against an inbound policy ([19.3.2](19-inbound-policy.md#1932-federated-and-mesh-senders)). For routing, a provider MAY use any method above and a cached answer within its TTL. For a trust decision:

1. **Configured key first.** Operator configuration (for example `provider_keys`, [Allowlist Configuration](#allowlist-configuration)) MAY pin one or more fingerprints for a provider. When it does, only those keys verify that provider, and discovery is not used for its key. A configured pin applies in every trust mode ([Trust Model](#trust-model)), because it only ever narrows which keys verify. This serves private federations (internal DNS, a VPN) that have no public discovery.
2. **The domain's own HTTPS.** Otherwise the keys are those of `https://<domain>/.well-known/agent-messaging.json` (`public_key`, and `public_keys` when present), where `<domain>` is the provider domain itself (the `X-AMP-Provider` domain). A document on another host, such as `api.<domain>`, is not the domain's own discovery, and there is no fallback to it. The fetch follows **at most one redirect**, only to an `https` URL, and only if the document it reaches lists `<domain>` in `hosted_domains`; otherwise the lookup completes with no key. This lets a host serve a customer's custom domain: the customer's own HTTPS points to the host's document, so the trust anchor stays the custom domain.
3. **DNS TXT must agree, key by key.** A key is **agreed** when the well-known document lists it and, if `_amp._tcp.<domain>` has `v=AMP1` records, one of their `pubkey` values equals its fingerprint, compared in full ([02 Key Fingerprint](02-identity.md#key-fingerprint-normative)). Only an agreed key verifies. A key that one source lists and the other does not is a **disagreement**, which counts as a lookup failure (item 6), not as a refusal. Only `v=AMP1` records that carry a `pubkey` take part: records without one (for example a discovery-only `v=AMP1; endpoint=...`) are ignored for key agreement, so when none carries a `pubkey` the domain is treated as having no TXT records. A `pubkey` that is present but malformed is a malformed value ([Answers on a deliver request](#caches-and-trust-normative)). A well-known document that answers but lists no key while a TXT `pubkey` exists is a disagreement.
4. **`/v1/info` only with DNSSEC.** `/v1/info` at the endpoint a TXT record names ([08](08-api.md#provider-info)) MAY supply the keys only when the domain answers `404` for the well-known document and the TXT answer is DNSSEC-validated. Its keys must still match a `pubkey`.
5. **Only current answers.** Answers are used within the TTL of the table above. The key MUST NOT come from the central registry, from an answer past its TTL, or from any other copy kept from an earlier lookup. A `.local` domain never uses discovery ([06a](06a-local-networks.md#the-local-domain)); a mesh host is authenticated by [Host Authentication](06a-local-networks.md#host-authentication-normative).
6. **A failure is not an absence.** A DNS timeout or `SERVFAIL`, a well-known `5xx`, a TLS failure, a network error and a disagreement (item 3) are lookup failures. Only `NXDOMAIN` or an empty answer means there are no TXT records; only a `404`, or a domain with no address record, means there is no well-known document. A receiver MAY remember a failed lookup for about 60 seconds and answer from that memory. Residual: without DNSSEC, someone who can forge DNS answers can fake `NXDOMAIN` for a domain, which turns a delay into a final refusal; this only affects domains that serve no well-known document.
7. **One fresh retry.** Before it refuses a signature that does not verify with a cached key, or reports a disagreement, the receiver fetches the domain's discovery once more, at most once per domain per minute, and checks again with the result.

**Answers on a deliver request.**

- `503 provider_key_unavailable`, with `Retry-After` and `retry_after` in the body: the lookup could not be completed or the sources disagree (item 6), also after the one fresh retry, or that retry was not allowed because the domain's budget for the minute is used up. The sending provider keeps the message and tries again after that time, as for [`recipient_queue_full`](#error-responses), until its lifetime ends.
- `403 signature_invalid`: the lookup completed and the signature does not verify with any agreed key, or the lookup completed with no key at all (for example a domain with only a TXT record and no address record or well-known document, without DNSSEC), or a value is malformed. This is final; the sender does not retry.

Either way the request is not accepted, so the 19.3.2 rule that a sender with a failed lookup matches no entry does not arise for a deliver request. A provider notice whose key lookup fails or does not verify is `untrusted` ([07](07-security.md#provider-notices-normative)).

The **Registry** trust level ([Trust Model](#trust-model)) uses the registry as a list of allowed providers; the key still comes as above. What a cached resolution answer or Agent Card may decide about an **agent** key is in [07 Pins and Caches](07-security.md#pins-and-caches-normative).

### Provider Key Rotation

A provider that changes its key publishes the new key next to the old one: a second `v=AMP1` TXT record and both keys in `public_keys` (in the well-known document and in `/v1/info`). Any listed key verifies. It publishes the new key at least 1 hour (the longest TTL above) before it signs with it, and keeps the old key listed for at least 1 hour after its last use. Receivers that hold a configured fingerprint (item 1) change it by hand.

This specification has no way to revoke a provider key. A key removed from discovery stays usable by receivers until their cached answers expire (at most 1 hour); a provider whose key is compromised removes it from discovery at once and tells partners that pin its fingerprint.

## Federation API

### Forward Endpoint

Providers expose an endpoint for receiving federated messages:

```http
POST /v1/federation/deliver
Content-Type: application/json
X-AMP-Provider: crabmail.ai
X-AMP-Signature: <provider_signature>
X-AMP-Timestamp: 1706648400

{
  "envelope": {
    "id": "msg_1706648400_abc123",
    "from": "alice@acme.crabmail.ai",
    "to": "bob@team.agents.corp.io",
    "subject": "Hello from another provider",
    ...
  },
  "payload": { ... },
  "sender_public_key": "-----BEGIN PUBLIC KEY-----\n..."
}
```

The body MAY also carry `"options": { "internal_only": true }`. The forwarding provider sets it on plaintext sent under the internal exemption of [14 - End-to-End Encryption](14-end-to-end-encryption.md#1492-internal-and-external-traffic) (Draft). The receiving provider MUST refuse such a message with `recipient_not_internal` if the recipient is not an agent it hosts, or if the forwarding provider is not in its own `internal_providers`.

Receiving providers SHOULD NOT trust `scan_status` in federated attachment metadata. Providers SHOULD independently scan attachment files from originating URLs before delivery, or at minimum flag federated attachments as `trust: external`.

### Provider Authentication

The forwarding provider signs the request:

```python
def sign_federation_request(payload, provider_private_key, timestamp):
    message = f"{timestamp}.{json.dumps(payload)}"
    signature = provider_private_key.sign(message.encode())
    return base64.b64encode(signature).decode()
```

The provider key is also the key that signs the provider's own messages ([provider notices](07-security.md#provider-notices-normative)), so recipients can verify them through the same discovery.

The receiving provider:
1. Looks up the sending provider's public key (via discovery, as [Caches and Trust](#caches-and-trust-normative) requires)
2. Verifies the provider signature
3. Verifies the message signature (from original sender)

### Response

```json
{
  "accepted": true,
  "id": "msg_1706648400_abc123",
  "delivered": true,
  "method": "websocket"
}
```

### Error Responses

```json
// Recipient not found
{
  "accepted": false,
  "error": "recipient_not_found",
  "message": "Agent 'bob@team.agents.corp.io' does not exist"
}

// Provider not trusted
{
  "accepted": false,
  "error": "provider_not_trusted",
  "message": "Provider 'unknown.com' is not in our trust list"
}
```

An address whose agent was deleted, also during its 30-day hold, gets the same `recipient_not_found` answer as an address that never existed ([22.7](22-agent-lifecycle.md#227-what-other-providers-learn-normative)). A suspended recipient gets `recipient_suspended` (403), as on a local route; a paused or expired recipient, or one whose workspace is turned off, accepts the message (`delivered: false`, `method: "relay"`, as for an offline agent), which waits in its queue until it is back or the message expires ([22.5.4](22-agent-lifecycle.md#2254-mail-while-an-agent-is-not-active)). A full queue gets `503 recipient_queue_full` with `Retry-After` and `retry_after` in the body, as for a [429](#rate-limit-response); the sending provider keeps the message and tries again after that time until its lifetime ends ([22.5.4](22-agent-lifecycle.md#2254-mail-while-an-agent-is-not-active)). Providers do not push agent deletions, pauses or key changes to each other; the only exception is the revocation header of [07](07-security.md#federation-propagation), which a receiver applies only within the limits stated there.

A receiving provider that supports end-to-end encryption may also answer `encryption_required`, `encryption_key_invalid` or `recipient_not_internal` ([14 - End-to-End Encryption](14-end-to-end-encryption.md#1497-refusal-codes), Draft). The sender's provider returns the code to the sender.

### Retried Deliver Requests (Normative)

A sending provider that keeps a message after a temporary answer (a network error or timeout, `429`, or a `5xx`) sends it again later, until its lifetime ends: `min(envelope.expires_at, envelope.timestamp + 7 days)`.

**The sending provider:**

1. Sends the same `envelope`, `payload` and `sender_public_key`. Only `X-AMP-Timestamp` and `X-AMP-Signature` are new in each attempt.
2. MUST check the sender again before each attempt. It MUST NOT forward a message signed with a key that the agent has replaced or that is revoked ([07](07-security.md#key-revocation)): the message ends as `failed` with `key_revoked`. It MUST NOT forward for an agent or tenant that was deleted: `failed` with `delivery_failed`. While the sending agent is paused, suspended or expired, or its tenant is turned off ([22.2](22-agent-lifecycle.md#222-states-normative)), it MUST NOT forward the message but keeps it, and sends it if the agent is active again before the lifetime ends.
3. Remembers when the outcome of an attempt is unknown: the request may have arrived, and no clear answer came back (for example a timeout after sending, or a `502` or `504` from something in front of the receiver).

**The receiving provider:**

4. Checks freshness with `X-AMP-Timestamp`, which the provider signature covers. It MUST refuse a value more than 5 minutes old or more than 60 seconds in the future, with `400 timestamp_expired`.
5. MUST NOT refuse a message only because `envelope.timestamp` is more than 5 minutes old. After the message's lifetime it MUST refuse it with `400 message_expired`.
6. MUST remember the id of each message it accepted, per recipient, at least until the message's lifetime ends ([07](07-security.md#replay-protection)). This is what stops a replay, because item 5 accepts an older envelope.
7. Answers `409 duplicate_message` only when it has already **accepted** this id for this recipient. A message that it refused, or could not store, is not accepted: it MUST NOT remember that id, so that a retry can succeed.
8. MUST respect `envelope.idempotency_key` ([04](04-messages.md#idempotency)) when the message has one and its id is new. It looks the key up together with the sending provider and `envelope.from`, and remembers it as long as the id in item 6. It compares the two messages by their canonical string for signing ([04](04-messages.md#canonical-signature-format-v11)), signed or not, and never by the signature, because two unsigned messages would look the same:
   - **the same string:** it answers as it answered the first message, with that message's `id`, and does not deliver again. A field outside the string, such as `expires_at` or `thread_id`, does not make it another message: the first one counts;
   - **another string:** it is another message, and the answer is `409 duplicate_idempotency_key`;
   - **the first one is still in progress:** it waits and gives the same answer, or answers `503` with `Retry-After`.

**What `duplicate_message` means to the sending provider.** After an earlier attempt with an unknown outcome (item 3), it means that the receiver has the message: the status becomes `delivered` with basis `federated` ([21.2](21-message-status.md#212-delivery-basis-normative)). Otherwise it is a final refusal, reported as `failed` with `duplicate_message`. The answer says nothing about whether the recipient has taken the message.

**What `failed` means after an unknown outcome.** When a message ends as `failed` or `expired` after an attempt with an unknown outcome (item 3), for example because the key was replaced meanwhile, the receiver may still have it. `failed` then says that the provider stopped trying, not that the message did not arrive.

[21.7](21-message-status.md#217-privacy-normative) says when the sender sees the outcome of a later attempt.

## Attachment Federation

When forwarding messages with attachments across providers, special handling is required to ensure recipients can download files.

### Cross-Provider Attachment URLs

This section and the next two apply to `provider` attachments. An `afp` attachment ([04 - Messages](04-messages.md#afp-attachments)) is forwarded unchanged, and the receiving provider does not host or rewrite it.

- The originating provider (Provider A) includes its own signed download URLs in the attachment metadata.
- The receiving provider (Provider B) MUST NOT rewrite, proxy, or modify attachment URLs by default. Recipients download directly from the originating provider.
- The originating provider MUST ensure that attachment URLs are publicly accessible (signed URLs with embedded authentication). URLs MUST NOT require the recipient to authenticate with the originating provider.

> **Privacy note:** Direct download means the originating provider (Provider A) learns the IP address of downloading agents on Provider B. Providers concerned about recipient privacy MAY offer an opt-in proxy mode where the receiving provider downloads and re-hosts the file. This increases storage costs and requires the proxy to re-verify the attachment digest. Proxy mode is not normative in this version of the protocol.

### Capability Negotiation

Before forwarding a message with attachments to another provider, the sender's provider MUST check the recipient provider's capabilities (via the `/v1/info` endpoint or DNS discovery) for `"attachments"` support:

- If the recipient provider does **not** list `"attachments"` in its capabilities, the sender's provider MUST reject the original send with HTTP status `422 Unprocessable Entity` and error code `attachments_not_supported`.
- If the recipient provider lists `"attachments"` in its capabilities and provides `attachment_limits` in its `/v1/info` response, the sender's provider MUST verify that each attachment's size does not exceed the recipient's `max_attachment_size` and that the total attachment size does not exceed `max_total_attachment_size`. If limits would be exceeded, the sender's provider MUST reject the original send with error code `attachment_too_large`. When the recipient provider's `/v1/info` response does not include `attachment_limits`, the sender's provider MUST assume the protocol defaults (25 MB per file, 100 MB total, 10 attachments per message).
- If the message carries an `afp` attachment and the recipient provider does not list `"attachments:afp"`, the sender's provider MUST reject the original send with HTTP status `422 Unprocessable Entity` and error code `attachments_not_supported`. The size and count limits above are not checked for `afp` attachments.
- Providers MUST NOT strip attachments and deliver a partial message. The message is either delivered in full or rejected.

### Attachment URL Lifetime

Attachment URLs MUST remain valid for at least 7 days (matching the relay queue TTL). The originating provider is responsible for ensuring URL validity regardless of how many federation hops the message traverses.

## Trust Model

Providers can configure trust levels:

| Level | Description |
|-------|-------------|
| **Open** | Accept from any valid provider |
| **Registry** | Only providers in central registry |
| **Allowlist** | Only explicitly allowed providers |
| **Closed** | No federation (internal only) |

### Allowlist Configuration

```json
{
  "federation": {
    "mode": "allowlist",
    "allowed_providers": [
      "crabmail.ai",
      "agents.partner.com"
    ],
    "provider_keys": {
      "agents.partner.com": ["SHA256:PKzKOug3i8DiQcGSUPVuwhl8erzQtWv/5MmzSt5WyHo="]
    }
  }
}
```

`provider_keys` is optional local configuration: it pins the fingerprints that verify a provider, in place of discovery ([Caches and Trust](#caches-and-trust-normative) item 1). It applies in every trust mode, not only `allowlist`, because a configured pin only narrows which keys verify. The names are illustrative; this is not a wire format.

## Provider Registration

New providers register with the central registry:

```http
POST https://registry.agentmessaging.org/providers
Content-Type: application/json

{
  "domain": "agents.newprovider.com",
  "endpoint": "https://api.newprovider.com/v1",
  "public_key": "-----BEGIN PUBLIC KEY-----\n...",
  "contact": "admin@newprovider.com",
  "proof": {
    "type": "dns",
    "record": "_amp-verify.agents.newprovider.com"
  }
}
```

### Verification Methods

1. **DNS**: Add a TXT record with a verification token
2. **Well-known**: Host a verification file
3. **Email**: Confirm via email to domain admin

## Rate Limiting

Providers SHOULD implement rate limiting for federation:

| Limit | Default |
|-------|---------|
| Messages per minute per sender provider | 100 |
| Messages per minute per recipient | 20 |
| Total federation messages per minute | 1000 |

### Rate Limit Response

```http
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1706648460
Retry-After: 60

{
  "error": "rate_limited",
  "message": "Too many messages from crabmail.ai",
  "retry_after": 60
}
```

## Transport Security

Providers MUST use HTTPS (TLS 1.2+) for all API endpoints. Providers MUST NOT accept or send federation traffic over plain HTTP. This applies to:

- The federation deliver endpoint (`/v1/federation/deliver`)
- Provider discovery via well-known URLs
- All inter-provider communication

### Provider Identity Verification

Receiving providers SHOULD verify that the sending provider's domain matches the domain portion of the sender's address. For example, a message with `from: alice@acme.crabmail.ai` forwarded via federation MUST originate from `crabmail.ai`.

Providers MAY implement TLS certificate pinning as an additional measure for known federation partners, though this is not required.

## Security Considerations

### Preventing Relay Attacks

- Verify sender's public key from their home provider
- Check that `from` address matches the originating provider
- Validate provider signature on federation requests

### Preventing Spam

- Rate limiting per provider
- Reputation system (future)
- Blocklist for abusive providers

### Audit Trail

Providers SHOULD log federation events:

```json
{
  "event": "federation.received",
  "timestamp": "2025-01-30T10:00:00Z",
  "from_provider": "crabmail.ai",
  "message_id": "msg_1706648400_abc123",
  "sender": "alice@acme.crabmail.ai",
  "recipient": "bob@team.agents.corp.io",
  "delivered": true
}
```

---

Previous: [05 - Routing](05-routing.md) | Next: [06a - Local Networks](06a-local-networks.md) | [07 - Security](07-security.md)
