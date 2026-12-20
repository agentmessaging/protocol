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
| `pubkey` | Yes | Fingerprint of the provider's public key, in full ([02 Key Fingerprint](02-identity.md#key-fingerprint-normative)) |
| `capabilities` | No | Comma-separated list of supported features |

#### Example Records

```
# Production
_amp._tcp.crabmail.ai. TXT "v=AMP1; endpoint=https://api.crabmail.ai/v1; pubkey=SHA256:b1Zo/empM/uCB6z/YhlOyEmyGYwiAi7NmQBxLyBYlIc="

# With capabilities
_amp._tcp.agents.corp.io. TXT "v=AMP1; endpoint=https://agents.corp.io/api; pubkey=SHA256:PKzKOug3i8DiQcGSUPVuwhl8erzQtWv/5MmzSt5WyHo=; capabilities=e2ee:v1,attachments"
```

### Method 2: Well-Known URL (Fallback)

If DNS lookup fails, try the well-known endpoint:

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

> **Security Note:** The well-known endpoint relies on TLS for authenticity. Unlike DNS TXT records (Method 1), which include the provider's public key fingerprint directly, the well-known endpoint's authenticity depends solely on the TLS certificate of the hosting domain. Providers SHOULD also publish DNS TXT records as a secondary verification mechanism. Clients SHOULD cross-check the well-known endpoint's `fingerprint` against the DNS TXT record when both are available. They compare the fingerprints in full; if they differ, discovery fails and neither key is used.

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

1. DNS TXT record (authoritative)
2. Well-known URL (self-hosted)
3. Central registry (bootstrap)
4. A cached answer from one of the above, within its TTL ([Caching](#caching))

The central registry and cached answers find an endpoint. They do not supply the key for a trust decision ([Caches and Trust](#caches-and-trust-normative)).

### Caching

| Cache Type | TTL |
|------------|-----|
| DNS record | Follow DNS TTL (min 5 min) |
| Well-known | 1 hour |
| Registry | 24 hours |

### Caches and Trust (Normative)

A provider uses discovery for two things: to find where to send a message (routing), and to get the provider key that decides trust. Trust decisions are: verifying the provider signature of a deliver request ([Provider Authentication](#provider-authentication)), verifying a [provider notice](07-security.md#provider-notices-normative), and matching a federated sender against an inbound policy ([19.3.2](19-inbound-policy.md#1932-federated-and-mesh-senders)).

- For routing, a provider MAY use any method above and a cached answer within its TTL.
- For a trust decision, the provider key MUST come from the domain's own discovery (Method 1 or 2), fetched within the TTL of the table above. The key is the `public_key` of the well-known document, or of `/v1/info` at the endpoint that the DNS TXT record names ([08](08-api.md#provider-info)). When a DNS TXT record exists, the fingerprint of that key MUST equal its `pubkey`, compared in full ([02 Key Fingerprint](02-identity.md#key-fingerprint-normative)); otherwise the lookup fails.
- The key for a trust decision MUST NOT come from the central registry, from an answer past its TTL, or from any other copy kept from an earlier lookup.
- If no such answer can be had, the lookup fails closed. The receiving provider MUST NOT accept the deliver request, and answers `403 signature_invalid`, as for a signature that does not verify.
- A `.local` domain never uses discovery ([06a](06a-local-networks.md#the-local-domain)); a mesh host is authenticated by [Host Authentication](06a-local-networks.md#host-authentication-normative).

The **Registry** trust level ([Trust Model](#trust-model)) uses the registry as a list of allowed providers; the key still comes from the domain's own discovery. What a cached resolution answer or Agent Card may decide about an **agent** key is in [07 Pins and Caches](07-security.md#pins-and-caches-normative).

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

An address whose agent was deleted, also during its 30-day hold, gets the same `recipient_not_found` answer as an address that never existed ([22.7](22-agent-lifecycle.md#227-what-other-providers-learn-normative)). A suspended recipient gets `recipient_suspended` (403), as on a local route; a paused or expired recipient, or one whose workspace is turned off, accepts the message (`delivered: false`, `method: "relay"`, as for an offline agent), which waits in its queue until it is back or the message expires ([22.5.4](22-agent-lifecycle.md#2254-mail-while-an-agent-is-not-active)). A full queue gets `503 recipient_queue_full` with `Retry-After` and `retry_after` in the body, as for a [429](#rate-limit-response); the sending provider keeps the message and tries again after that time until its lifetime ends ([22.5.4](22-agent-lifecycle.md#2254-mail-while-an-agent-is-not-active)). Providers do not push agent deletions, pauses or key changes to each other.

A receiving provider that supports end-to-end encryption may also answer `encryption_required`, `encryption_key_invalid` or `recipient_not_internal` ([14 - End-to-End Encryption](14-end-to-end-encryption.md#1497-refusal-codes), Draft). The sender's provider returns the code to the sender.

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
    ]
  }
}
```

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
