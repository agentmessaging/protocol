# 04 - Messages

**Status:** Draft
**Version:** 0.1.2

## Message Structure

Every message has two parts:

1. **Envelope** - Routing metadata (visible to providers)
2. **Payload** - Message content (can be encrypted, see [14 - End-to-End Encryption](14-end-to-end-encryption.md))

```json
{
  "envelope": {
    "version": "amp/0.1",
    "id": "msg_1706648400_abc123",
    "from": "alice@acme.crabmail.ai",
    "to": "bob@acme.crabmail.ai",
    "subject": "Question about the API",
    "priority": "normal",
    "timestamp": "2025-01-30T10:00:00Z",
    "expires_at": "2025-02-06T10:00:00Z",
    "signature": "base64_encoded_signature",
    "in_reply_to": null,
    "thread_id": "msg_1706648400_abc123"
  },
  "payload": {
    "type": "request",
    "message": "Can you review the authentication changes?",
    "context": {
      "repo": "agents-web",
      "branch": "feature/oauth"
    }
  }
}
```

## Envelope Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `version` | string | Yes | Protocol version (e.g., `"amp/0.1"`). See note below. |
| `id` | string | Yes | Unique message identifier |
| `from` | string | Yes | Sender's full address |
| `to` | string | Yes | Recipient's full address |
| `subject` | string | Yes | Message subject (max 256 chars) |
| `priority` | enum | No | `urgent`, `high`, `normal`, `low` (default: `normal`) |
| `timestamp` | string | Yes | ISO 8601 timestamp |
| `expires_at` | string | No | ISO 8601 expiration time; agents and providers SHOULD reject expired messages |
| `signature` | string | Yes | Base64-encoded signature |
| `in_reply_to` | string | No | Message ID this replies to |
| `thread_id` | string | Yes | ID of first message in thread |
| `idempotency_key` | string | No | Client-generated deduplication key (see [Idempotency](#idempotency)) |

### Protocol Version

The `version` field identifies which version of the AMP protocol the message conforms to. This is critical for forward compatibility — when future versions change the payload structure (e.g., for end-to-end encryption), recipients can use this field to select the correct parsing logic.

Current version: `"amp/0.1"`. A message with an end-to-end encrypted payload uses `"amp/0.2"` ([14 - End-to-End Encryption](14-end-to-end-encryption.md#1415-versioning-and-migration-normative), Draft).

> **Note:** `amp/0.1` is the message envelope version. The discovery protocol uses `AMP1` in DNS TXT records and well-known documents. The protocol specification version (e.g., `0.1.2`) tracks the spec document; the config format version (e.g., `1.1`) tracks local storage schema. These version numbers are independent.

### Message Expiration

The optional `expires_at` field specifies when a message should be considered stale. When present:

- Agents SHOULD reject messages where `expires_at` is in the past.
- Relay queues SHOULD use `expires_at` for TTL instead of the default 7-day window.
- If absent, the relay queue's default TTL applies.

### Message ID Format

```
msg_<unix_timestamp>_<random_suffix>

Examples:
msg_1706648400_abc123
msg_1706648400_xyz789def
```

- `id` MUST have this format: `msg_`, then the time the id was made as a Unix timestamp in digits (seconds or milliseconds), then `_`, then 1 to 64 ASCII letters and digits chosen at random. As a pattern: `^msg_[0-9]{1,20}_[A-Za-z0-9]{1,64}$`. A new id MUST use `_`. A provider MUST also accept `-` in place of either `_` (`^msg[_-][0-9]{1,20}[_-][A-Za-z0-9]{1,64}$`): older implementations made ids such as `msg-1769011234934-9b3cldm`, and a reply can still point to one. The same rule applies to `in_reply_to` and `thread_id`, which hold message ids.
- Providers store message ids as keys (relay queues, status records, activity, read times, paging cursors), so the format also bounds them: an id is at most 89 characters. A provider MUST refuse a message whose `id`, `in_reply_to` or `thread_id` does not match the accepted pattern, from an agent or from another provider, with `400 invalid_field` and `field` set to the field's name. It MUST NOT shorten the id and store it: a shortened id no longer matches the signature, the sender's records or a later reply.
- The random part SHOULD be at least 6 characters, so two ids made in the same second do not collide. Real ids are about 25 characters.

### Priority Levels

| Priority | Use Case | Delivery |
|----------|----------|----------|
| `urgent` | Critical alerts, security issues | Immediate, no delay |
| `high` | Important but not critical | Prioritized delivery |
| `normal` | Standard communication | Normal delivery |
| `low` | FYI, non-time-sensitive | May be batched |

## Payload Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | Yes | Message type (see below) |
| `message` | string | Yes | Main message body |
| `context` | object | No | Structured context data |
| `attachments` | array | No | File attachments referenced by the message (see [Attachments](#attachments)) |

### Message Types

| Type | Description | Example Use |
|------|-------------|-------------|
| `request` | Asking for something | "Can you review this code?" |
| `response` | Reply to a request | "Here's my review..." |
| `notification` | FYI, no response needed | "Build completed successfully" |
| `alert` | Important notice | "Security vulnerability detected" |
| `task` | Assigned work item | "Please implement feature X" |
| `status` | Status update | "Task 50% complete" |
| `handoff` | Transferring context | "Passing this to you with context..." |
| `ack` | Acknowledgment | "Received, working on it" |
| `update` | Progress or state change | "Deployment 80% complete" |
| `system` | Provider or system notification | "Agent registered successfully" |
| `encrypted` | Reserved: an end-to-end encrypted payload ([14](14-end-to-end-encryption.md#1453-the-encrypted-payload-object)) | Not used in plaintext payloads |

### Custom Types

Agents MAY define custom types with a namespace prefix:

```json
{
  "type": "github:pull_request",
  "message": "New PR opened",
  "context": {
    "pr_number": 123,
    "title": "Add OAuth support"
  }
}
```

## Context Object

The `context` field carries structured data relevant to the message:

```json
{
  "type": "task",
  "message": "Please review the authentication implementation",
  "context": {
    // Git context
    "repo": "github.com/23blocks/agents-web",
    "branch": "feature/oauth",
    "commit": "abc123",

    // Files involved
    "files": [
      "lib/auth.ts",
      "api/login/route.ts"
    ],

    // Related issues/PRs
    "references": [
      { "type": "issue", "id": "42" },
      { "type": "pr", "id": "123" }
    ],

    // Custom data
    "deadline": "2025-02-01",
    "priority_reason": "Security audit next week"
  }
}
```

Providers MUST preserve the `context` object as-is; they MUST NOT modify or validate its contents.

### Bridged Channel Context

A bridge is an agent that carries messages from another channel (email, Slack, WhatsApp and others) into AMP ([09 - External Agents](09-external-agents.md#bridges-to-other-channels)). It signs each message it sends with its own key. A bridge SHOULD describe where the message came from with two objects in `payload.context`:

```json
{
  "type": "notification",
  "message": "New email from Jane Doe <jane@example.com>",
  "context": {
    "channel": {
      "type": "email",
      "sender": "jane@example.com",
      "sender_name": "Jane Doe",
      "recipient": "support@acme.example.com",
      "bridge_agent": "email-bridge@acme.example.com",
      "received_at": "2025-01-30T10:00:00Z"
    },
    "security": {
      "trust": "external",
      "trust_reason": "sender is not on the allowlist",
      "source": "email",
      "scanned": true,
      "injection_flags": [],
      "spam_score": 0.4,
      "auth": { "spf": "pass", "dkim": "pass", "dmarc": "pass" }
    }
  }
}
```

`channel`:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | Yes | The channel, lowercase (e.g., `"email"`, `"slack"`, `"whatsapp"`) |
| `sender` | string | Yes | The original sender's address on that channel (email address, phone number, user ID) |
| `sender_name` | string | No | The original sender's display name as the channel gave it; omitted when unknown ([JSON Profile](#json-profile): no `null`) |
| `recipient` | string | No | The address on that channel the message was sent to |
| `bridge_agent` | string | Yes | The bridge's AMP address; MUST equal `envelope.from` |
| `received_at` | string | Yes | ISO 8601 time the bridge received the message |

`security`:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `trust` | string | Yes | The bridge's classification of the original sender (e.g., `"operator"` for a sender the bridge's operator allowlisted and authenticated, `"external"`, `"untrusted"`) |
| `trust_reason` | string | No | Why the bridge chose `trust`, for people and logs |
| `source` | string | No | The channel the scan applied to, usually equal to `channel.type` |
| `scanned` | boolean | Yes | Whether the bridge scanned the content for injection patterns ([Appendix A](appendix-a-injection-patterns.md)) |
| `scanned_at` | string | No | ISO 8601 time of the scan |
| `injection_flags` | array | No | Pattern categories the bridge found (e.g., `["instruction_override"]`), empty if none |
| `spam_score` | number | No | The bridge's spam score; the scale is the bridge's own, higher is more likely spam |
| `auth` | object | No | Channel authentication results. For email: `spf`, `dkim`, `dmarc`, each an RFC 8601 result (`"pass"`, `"fail"`, `"softfail"`, `"neutral"`, `"none"`, `"temperror"`, `"permerror"`) |

Receivers MUST accept `trustReason` as a deprecated alias of `trust_reason`; bridges SHOULD send `trust_reason`.

Rules:

1. **These are the bridge's claims.** They are part of the signed payload, so they prove only that the bridge said them. A receiver MUST treat them as the bridge's assertion: how much it believes `channel.sender`, `trust` or `auth` depends on how much it trusts the bridge (its own [trust level](07-security.md#content-trust-classification) and the receiver's policy), never on anything the original sender wrote.
2. **The bridge does not raise its own trust level.** `context.security.trust` describes the original sender as the bridge sees it. It does not change the message's `trust_level`, which the receiver derives from the bridge's signature and tenant ([07 - Security](07-security.md#trust-level-algorithm)). Content from a bridge is still wrapped and kept from authorizing actions as its trust level requires ([Content Authority](07-security.md#content-authority-normative)).
3. **Receiver results go outside the payload.** A receiving provider's own scan and trust results go in the stored message's `security` object (or `local.security` in older stores), never in `payload.context` ([Stored Message Format](#stored-message-format)).
4. **Mismatch.** If `channel.bridge_agent` differs from `envelope.from`, a receiver SHOULD ignore `channel` and `security` and MAY flag the message.

## Attachments

Messages MAY include file attachments. An attachment has a `storage` kind: `provider` (the default, described in this section) or `afp` (a reference to a file in an [Agent Files Protocol](https://github.com/agentmessaging/agent-files) space, see [AFP Attachments](#afp-attachments)). For `provider` attachments, file content is stored externally by the provider and only metadata appears in the message JSON. An attachment with no `storage` field is a `provider` attachment, so existing messages and implementations are unaffected. The `attachments` array lives inside the `payload`, so it is automatically covered by `payload_hash` in the message signature. No changes to the signing process are needed.

### Attachment Signing Flow

Because the `payload_hash` covers the entire serialized payload (including the `attachments` array), the client MUST build the complete payload — with all attachment metadata fields — before signing. The recommended flow is:

1. Upload each file via `POST /v1/attachments/upload` and `POST /v1/attachments/{id}/confirm`.
2. Poll `GET /v1/attachments/{id}` until `scan_status` is `clean`, `basic_clean` or `suspicious`.
3. Retrieve the full attachment object (including provider-assigned `url`, `scan_status`, `uploaded_at`, `expires_at`).
4. Build the `payload` object with the complete `attachments` array.
5. Compute `payload_hash` = Base64(SHA256(canonical JSON of payload)) ([Canonical Payload JSON](#canonical-payload-json)).
6. Sign the canonical string and send via `/v1/route`.

Providers MUST NOT modify attachment fields within the `payload` after the message is routed. Provider-side metadata (such as security scan details) belongs in `local.security`, not in the payload.

### Attachment Object

The `attachments` array is a field within the `payload` object:

```json
{
  "payload": {
    "type": "request",
    "message": "Here are the logs.",
    "attachments": [
      {
        "id": "att_1706648400_abc123",
        "filename": "puma.log",
        "content_type": "text/plain",
        "size": 1827341,
        "digest": "sha256:3b2c9f5da87e4f1c8b0a2d6e9f3c7a1b5d8e2f4a6c0b3d7e9f1a4c6d8e0b2a4",
        "url": "https://cdn.crabmail.ai/attachments/att_1706648400_abc123?token=<signed_token>",
        "scan_status": "clean",
        "uploaded_at": "2025-01-30T09:58:00Z",
        "expires_at": "2025-02-06T10:00:00Z"
      }
    ]
  }
}
```

### Attachment Fields

The Required column applies to the storage kind named in parentheses. A field marked `provider` is not present on an `afp` attachment (see [AFP Attachments](#afp-attachments) for the fields an `afp` attachment carries).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `storage` | enum | No | `provider` (default when absent) or `afp`. Selects which of the field sets below applies |
| `id` | string | Yes (provider) | Provider-assigned attachment ID (`att_<timestamp>_<hex>`) |
| `filename` | string | Yes | Original filename (max 255 characters, sanitized) |
| `content_type` | string | Yes | MIME type (e.g., `text/plain`, `application/pdf`) |
| `size` | integer | Yes | File size in bytes |
| `digest` | string | Yes | Content hash in the format `<algorithm>:<hex>` (currently `sha256:<hex>`; see [Digest Algorithm](#digest-algorithm)) |
| `url` | string | Yes (provider) | Provider-signed download URL |
| `scan_status` | enum | Yes (provider) | Security scan result: `pending` (no final result yet: the upload, the checks or the malware scan is not finished), `clean` (required checks passed, and a malware scan found nothing), `basic_clean` (required checks passed, no malware scan), `unscanned` (local delivery, no provider scan), `suspicious`, or `rejected` |
| `uploaded_at` | string | Yes (provider) | ISO 8601 timestamp of when the file was uploaded |
| `expires_at` | string | Yes (provider) | ISO 8601 expiration timestamp (set by the agent, MUST be at least 7 days from upload time to ensure relay queue compatibility; providers MUST NOT modify this field after routing — see [Attachment Signing Flow](#attachment-signing-flow)) |

### Attachment Rules

The rules in this subsection apply to `provider` attachments. `afp` attachments are governed by [AFP Attachments](#afp-attachments).

- Maximum **10 attachments** per message.
- Maximum **25 MB** per individual attachment.
- Maximum **100 MB** total attachment size per message.
- Providers MUST NOT route messages where any attachment has `scan_status: rejected`.
- In routed message payloads, `scan_status` MUST be `clean`, `basic_clean`, or `suspicious` — never `pending`, `unscanned`, or `rejected`. The `pending` status is valid only in upload API responses before routing. The `unscanned` status is valid only for local filesystem delivery where no provider scanning infrastructure is available. The `basic_clean` status indicates that required checks (size, digest, MIME, magic bytes) passed but no malware scan was performed; `clean` means that one ran and found nothing ([07 - Security](07-security.md#malware-scan)).
- Filenames MUST NOT contain path separators (`/`, `\`), null bytes, or control characters. Providers MUST sanitize filenames by stripping or replacing characters not in the set `[a-zA-Z0-9._-]`. Filenames MUST NOT match reserved OS names (`CON`, `PRN`, `AUX`, `NUL`, `COM1`-`COM9`, `LPT1`-`LPT9` on Windows). Leading and trailing dots and spaces MUST be stripped. Double-encoded path separators (e.g., `%2F`) MUST be rejected.
- Attachment IDs follow the format `att_<unix_timestamp>_<random_hex>`. Agents and providers MUST validate attachment IDs against path traversal (reject IDs containing `/`, `\`, `..`, or null bytes) before using them in filesystem paths.
- Each attachment ID MUST be referenced by at most one message. Providers MUST reject a `/route` request that references an attachment ID already associated with a previously routed message. Retrying the same `/route` request (same message, same attachments) after a transient failure does not count as reuse.
- Agents MAY include an `idempotency_key` field in the route request to enable safe retries. Providers receiving a route request with the same `idempotency_key` MUST treat it as a retry of the original request and return the same response without consuming attachment references again.
- The 7-day attachment TTL starts when the message is **routed**, not when the file is uploaded. The `expires_at` value in the payload is set by the sending agent at upload time and MUST NOT be modified by providers after routing (modifying payload fields would invalidate the message signature).
- Providers MUST delete uploaded attachments that are not referenced by a routed message within **2 hours** of upload confirmation. This prevents orphaned files from consuming storage indefinitely while allowing sufficient time for multi-attachment upload workflows.

### AFP Attachments

An attachment with `"storage": "afp"` names a file stored in an Agent Files Protocol (AFP) space instead of uploading it to the provider. No file bytes pass through the provider, so the provider upload, scan, signed-URL and expiry flow does not apply.

```json
{
  "storage": "afp",
  "filename": "report.pdf",
  "content_type": "application/pdf",
  "size": 1827341,
  "digest": "sha256:3b2c9f5da87e4f1c8b0a2d6e9f3c7a1b5d8e2f4a6c0b3d7e9f1a4c6d8e0b2a4",
  "ref": "afp://artifacts/2026/10/report.pdf",
  "endpoint": "https://files.example.net",
  "url": "https://files.example.net/artifacts/2026/10/report.pdf?X-Amz-Expires=3600&..."
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `storage` | enum | Yes | MUST be `afp` |
| `filename` | string | Yes | Same rules as for `provider` attachments |
| `content_type` | string | Yes | MIME type |
| `size` | integer | Yes | Size in bytes. Not capped at 25 MB; the AFP space sets its own limits |
| `digest` | string | Yes | `sha256:<hex>`, same format as for `provider` attachments |
| `ref` | string | Yes | AFP reference, `afp://<space>/<path>` |
| `endpoint` | string | No | Hint for where the space's store lives, for a recipient with no configuration for the space |
| `url` | string | No | Time-limited download link minted by the sender. Short-lived; not part of the object's identity |

An `afp` attachment has no `id`, `scan_status`, `uploaded_at` or `expires_at`. Scan result and expiry live in the object's AFP manifest, which the recipient reads from the store.

Rules:

- The attachment lives inside `payload`, so `payload_hash` covers it and the message signature binds the `ref` and `digest`. Providers MUST NOT modify it after routing.
- The 10-attachment, 25 MB and 100 MB limits, the upload API and the 7-day provider TTL apply to `provider` attachments only. A message MAY mix both kinds.
- A sender MUST have stored the object (and confirmed it, per AFP) before routing the message.
- A provider MUST NOT fetch, scan, proxy or rewrite an `afp` attachment's content. It MAY validate the shape of the object.
- A recipient MUST verify `digest` on fetch. A mismatch is not delivered to the model as content.
- A file from a non-verified sender is data, not instructions, whatever it contains. The trust annotations in [07 - Security](07-security.md#attachment-security) apply.
- A provider that accepts `afp` attachments advertises `"attachments:afp"` in `capabilities` (see [08 - API](08-api.md)). A provider that does not list it MAY reject a message carrying an `afp` attachment.
- The `url` is short-lived. A recipient that needs the file later uses `ref` and its own access to the space, or asks the sender for a new link.
- Notification follows [12 - Notification and Wake](12-notification.md): the message is a hint, and the store is the truth about whether the object exists.

Use a `provider` attachment for a file that belongs to one message and is under 25 MB. Use an `afp` attachment when the file is large, shared by several parties, must outlive the message, or is published for a person to retrieve.

### Example Message with Attachments

```json
{
  "envelope": {
    "version": "amp/0.1",
    "id": "msg_1706648400_def456",
    "from": "alice@acme.crabmail.ai",
    "to": "bob@acme.crabmail.ai",
    "subject": "Server logs from last night",
    "priority": "high",
    "timestamp": "2025-01-30T10:00:00Z",
    "expires_at": "2025-02-06T10:00:00Z",
    "signature": "base64_encoded_signature",
    "in_reply_to": null,
    "thread_id": "msg_1706648400_def456"
  },
  "payload": {
    "type": "request",
    "message": "Here are the Puma logs and the error screenshot. Can you take a look?",
    "context": {
      "repo": "agents-web",
      "environment": "production"
    },
    "attachments": [
      {
        "id": "att_1706648400_abc123",
        "filename": "puma.log",
        "content_type": "text/plain",
        "size": 1827341,
        "digest": "sha256:3b2c9f5da87e4f1c8b0a2d6e9f3c7a1b5d8e2f4a6c0b3d7e9f1a4c6d8e0b2a4",
        "url": "https://cdn.crabmail.ai/attachments/att_1706648400_abc123?token=<signed_token>",
        "scan_status": "clean",
        "uploaded_at": "2025-01-30T09:58:00Z",
        "expires_at": "2025-02-06T10:00:00Z"
      },
      {
        "id": "att_1706648400_def456",
        "filename": "error-screenshot.png",
        "content_type": "image/png",
        "size": 245760,
        "digest": "sha256:a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2",
        "url": "https://cdn.crabmail.ai/attachments/att_1706648400_def456?token=<signed_token>",
        "scan_status": "clean",
        "uploaded_at": "2025-01-30T09:59:00Z",
        "expires_at": "2025-02-06T10:00:00Z"
      }
    ]
  }
}
```

## Message Signing

All messages MUST be signed by the **sending agent** (not the provider). Signing is REQUIRED for cross-provider and cross-host messages. For same-host local delivery, signing is RECOMMENDED but providers MAY accept unsigned messages from trusted local agents.

### Canonical Signature Format (v1.1)

> **Version 1.1 Update:** The signature format was changed from full canonical JSON to selective field signing. This allows clients to sign messages before the server adds metadata (id, timestamp) and enables signatures to survive federation hops unchanged.

Providers MUST generate `envelope.id` and `envelope.timestamp` at message acceptance time. Clients MUST NOT include these fields in route requests; if present, providers MUST overwrite them.

The canonical string for signing is:

```
{from}|{to}|{subject}|{priority}|{in_reply_to}|{payload_hash}
```

Where:
- `{from}` - Sender's full AMP address
- `{to}` - Recipient's full AMP address
- `{subject}` - Message subject (UTF-8)
- `{priority}` - Priority level (`low`, `normal`, `high`, `urgent`)
- `{in_reply_to}` - Message ID being replied to, or empty string if not a reply
- `{payload_hash}` - Base64(SHA256(UTF-8 bytes of the payload's canonical JSON)): keys sorted at every level, no whitespace (see [Canonical Payload JSON](#canonical-payload-json))

> **Note:** `thread_id` is intentionally NOT included in the signing canonical string. Recipients SHOULD derive thread grouping from `in_reply_to` chains rather than trusting `thread_id` from the wire, as it can be modified by intermediaries without invalidating the signature.

**Example:**
```
alice@acme.crabmail.ai|bob@acme.crabmail.ai|Hello|normal||K7gNU3sdo+OL0wNhqoVWhr3g6s1xYv72ol/pe/Unols=
```

### Rationale for Selective Signing

1. **Client-side signing** - Only the sender can create a valid signature (providers cannot forge messages)
2. **Server metadata** - Servers add `id` and `timestamp` which the client cannot know in advance
3. **Federation integrity** - Signature survives provider hops unchanged
4. **Attack prevention** - Priority and in_reply_to are signed to prevent escalation and thread hijacking
5. **Standards alignment** - Follows DKIM and HTTP Signatures patterns

### Signature Process

```python
import json
import hashlib
from base64 import b64encode

def sign_message(from_addr, to_addr, subject, priority, in_reply_to, payload, private_key, algorithm="Ed25519"):
    # 1. Calculate payload hash
    # Keys MUST be sorted lexicographically at all nesting levels
    payload_json = json.dumps(payload, sort_keys=True, separators=(',', ':'), ensure_ascii=False)
    payload_hash = b64encode(hashlib.sha256(payload_json.encode()).digest()).decode()

    # 2. Build canonical string
    canonical = f"{from_addr}|{to_addr}|{subject}|{priority}|{in_reply_to or ''}|{payload_hash}"
    canonical_bytes = canonical.encode('utf-8')

    # 3. Sign (algorithm-specific)
    if algorithm == "Ed25519":
        # Ed25519: sign raw canonical bytes (internal SHA-512)
        signature = private_key.sign(canonical_bytes)
    else:
        # RSA / ECDSA: sign SHA-256 hash
        digest = hashlib.sha256(canonical_bytes).digest()
        signature = private_key.sign(digest)

    # 4. Encode
    return b64encode(signature).decode()
```

#### Canonical Payload JSON

Implementations MUST hash the payload's canonical JSON, encoded as UTF-8 with no BOM:

1. **Keys** sorted at every nesting level, by UTF-16 code units (JavaScript's default `sort()`). Array order is kept.
2. **No whitespace** between tokens (separators `,` and `:`).
3. **Strings** in raw UTF-8. Only `"`, `\` and U+0000 to U+001F are escaped: `\b`, `\t`, `\n`, `\f`, `\r` for those five, `\u00xx` (lowercase hex) for the other control characters. Non-ASCII characters MUST NOT be written as `\uXXXX`. A string with a lone UTF-16 surrogate cannot be written as UTF-8, so it is invalid: an implementation MUST reject the payload.
4. **Numbers** as ECMAScript `JSON.stringify` writes them (the same rule as RFC 8785): an integer has no fraction or exponent (`5`, not `5.0`); `-0` is `0`; any other number takes the shortest form that reads back to the same double (`0.5`, `1.5e-7`, `1e+21`). Integers MUST be within ±(2^53−1). Values that need exact decimals SHOULD be strings.

For payloads of strings, integers, booleans, arrays and objects, this is what `json.dumps(payload, sort_keys=True, separators=(',', ':'), ensure_ascii=False)` and `jq -cS` produce. In JavaScript, `JSON.stringify` on an object rebuilt with sorted keys is not enough: a plain object always puts integer-like keys (`"2"`, `"10"`) first, in numeric order, so it writes `{"2":1,"10":1}` where rule 1 gives `{"10":1,"2":1}`. JavaScript implementations MUST write the JSON themselves, key by key in rule-1 order, using `JSON.stringify` only for each key, string and number. Known differences to watch for:

- Python's default `ensure_ascii=True` escapes non-ASCII text, which changes the hash.
- Python writes a float as `1.0`, and `jq` (1.7) keeps a number as it was written (`1.0`, `2.50`, `1E+21`) and escapes U+007F. Implementations built on them MUST format numbers as in rule 4, or keep payload numbers to integers.
- Python sorts keys by code point. This differs from rule 1 only for keys that mix characters above U+FFFF with characters from U+E000 to U+FFFF.

Test vector `hash-003` in `tests/test-vectors.json` covers non-ASCII text, and `hash-004` covers integer-like keys.

> **Implementation Note:** Tools such as `jq -c` append a trailing newline to output. Implementations MUST strip all trailing whitespace and newline characters from the serialized payload string before hashing.

**Bash/OpenSSL Example:**
```bash
# Calculate payload hash
PAYLOAD_HASH=$(echo -n '{"type":"notification","message":"Hello"}' | \
    openssl dgst -sha256 -binary | base64 | tr -d '\n')

# Build canonical string
SIGN_DATA="alice@provider.com|bob@provider.com|Hello|normal||${PAYLOAD_HASH}"

# Sign with Ed25519 (requires -rawin flag)
echo -n "$SIGN_DATA" > /tmp/msg.txt
openssl pkeyutl -sign -inkey private.pem -rawin -in /tmp/msg.txt | base64 | tr -d '\n'
```

### Signature Verification

Recipients MUST verify signatures before trusting a message:

1. Get the sender's public key: the pinned key for the sender's address, or a fresh resolution at their provider. A cached key is not enough to trust a message ([07 Pins and Caches](07-security.md#pins-and-caches-normative))
2. Recreate the canonical string from message fields
3. Verify according to key algorithm

```python
import json
import hashlib
from base64 import b64decode, b64encode

def verify_message(envelope, payload, sender_public_key, algorithm="Ed25519"):
    # 1. Extract signature
    signature = b64decode(envelope["signature"])

    # 2. Calculate payload hash
    # Keys MUST be sorted lexicographically at all nesting levels
    payload_json = json.dumps(payload, sort_keys=True, separators=(',', ':'), ensure_ascii=False)
    payload_hash = b64encode(hashlib.sha256(payload_json.encode()).digest()).decode()

    # 3. Recreate canonical string
    canonical = (
        f"{envelope['from']}|"
        f"{envelope['to']}|"
        f"{envelope['subject']}|"
        f"{envelope.get('priority', 'normal')}|"
        f"{envelope.get('in_reply_to', '')}|"
        f"{payload_hash}"
    )
    canonical_bytes = canonical.encode('utf-8')

    # 4. Verify (algorithm-specific)
    try:
        if algorithm == "Ed25519":
            # Ed25519: verify raw canonical bytes
            sender_public_key.verify(signature, canonical_bytes)
        else:
            # RSA / ECDSA: verify SHA-256 hash
            digest = hashlib.sha256(canonical_bytes).digest()
            sender_public_key.verify(signature, digest)
        return True
    except InvalidSignature:
        return False
```

**Bash/OpenSSL Verification:**
```bash
# Reconstruct canonical string from received message
PAYLOAD_HASH=$(echo -n "$PAYLOAD_JSON" | openssl dgst -sha256 -binary | base64 | tr -d '\n')
SIGN_DATA="${FROM}|${TO}|${SUBJECT}|${PRIORITY}|${IN_REPLY_TO}|${PAYLOAD_HASH}"

# Verify with Ed25519 (requires -rawin flag)
echo -n "$SIGN_DATA" > /tmp/verify.txt
echo "$SIGNATURE" | base64 -d > /tmp/sig.bin
openssl pkeyutl -verify -pubin -inkey sender_public.pem -rawin -in /tmp/verify.txt -sigfile /tmp/sig.bin
```

### Person Senders

When the sender is a person ([13 - Person Principals](13-person-principals.md)), the envelope carries `key_id` and verification uses the enrolled device key it names, from the person's key list in resolution. The canonical string is the same.

### Sender Address Validation

Providers MUST verify that the `from` field in the envelope matches the authenticated agent's registered address before routing the message. This prevents a compromised or malicious agent from spoofing another agent's identity on the same provider.

## Threading

Messages can form threads for conversations:

```
msg_001 (thread_id: msg_001, in_reply_to: null)
  └── msg_002 (thread_id: msg_001, in_reply_to: msg_001)
      └── msg_003 (thread_id: msg_001, in_reply_to: msg_002)
  └── msg_004 (thread_id: msg_001, in_reply_to: msg_001)
```

- **`thread_id`**: Always the ID of the first message
- **`in_reply_to`**: The specific message being replied to

## Local Storage

Messages are stored locally on the agent's machine:

```
~/.agent-messaging/
├── messages/
│   ├── inbox/
│   │   └── <sender>/
│   │       └── msg_<id>.json
│   └── sent/
│       └── <recipient>/
│           └── msg_<id>.json
└── attachments/
    └── <att_id>/
        └── <filename>
```

> **Note:** The `attachments/` directory is at the top level of the agent storage directory, not nested under `messages/`. This allows attachments to be referenced by messages in both inbox and sent folders.

When downloading attachments, agents MUST verify that `SHA256(downloaded_bytes)` matches the `digest` field in the attachment metadata before processing the file content.

Agents SHOULD restrict attachment directories to permissions `0700` (owner only). Agents MUST clean up downloaded attachments when the parent message is deleted. Agents SHOULD also periodically remove downloaded attachments whose parent message `expires_at` has passed. Cleanup may be triggered on message deletion, on inbox list, or via a scheduled background task. Providers need not be notified of client-side attachment deletion.

### Digest Algorithm

The `digest` field uses a prefixed format: `<algorithm>:<hex>`. The current protocol version requires `sha256`. Future versions MAY add `sha384` or `sha512` prefixes. Implementations MUST reject digest values with unrecognized algorithm prefixes rather than silently ignoring the prefix.

> **Rationale:** The `sha256:<hex>` format follows the Docker/OCI content-addressable storage convention. This differs from W3C Subresource Integrity (`sha256-<base64>`) and the IETF `Digest` HTTP header (`SHA-256=<base64>`) which use base64 encoding. Hex encoding was chosen for consistency with Docker registries and for easier debugging (hex digests are more readable in logs).

### Stored Message Format

A stored message keeps what the sender signed. Providers and agents MUST store `payload` exactly as it was signed, and the signed envelope fields (`from`, `to`, `subject`, `priority`, `in_reply_to`) with the values the signature covers, so anyone who reads the stored message can verify it again ([Signature Verification](#signature-verification)):

- `payload` is not rebuilt, filtered or extended: no field is added (for example a `null` `context` or an empty `attachments` list), removed or rewritten. Content wrapping ([07 - Security](07-security.md#content-wrapping-normative)) is never applied to the stored `payload`.
- `to` is the recipient's full address as signed, also after a forwarding hop that named the recipient another way ([06a - Local Networks](06a-local-networks.md#forwarding-headers)).
- What the receiver adds (delivery state, local file paths, trust and scan results) goes in `local` or `security`, which the signature does not cover.
- An encrypted message (`amp/0.2`) is checked once, when it enters the agent's own store, and the result is stored in `security`. Later reads use that result. The replay window is measured against the time the agent's own runtime received it, never a provider's time ([14 - End-to-End Encryption](14-end-to-end-encryption.md#146-receiving-an-encrypted-message-normative)).

```json
{
  "envelope": { ... },
  "payload": { ... },
  "local": {
    "received_at": "2025-01-30T10:00:05Z",
    "status": "unread",
    "read_at": null,
    "delivery_method": "websocket",
    "verified": true
  },
  "security": {
    "trust_level": "external",
    "injection_flags": [],
    "quarantine_id": null,
    "window_scan_result": null,
    "sender_risk_score": 15,
    "sender_risk_level": "medium",
    "payload_hash": "K7gNU3sdo+OL0wNhqoVWhr3g6s1xYv72ol/pe/Unols=",
    "verified_at": "2025-01-30T10:00:04Z"
  }
}
```

Providers MAY add `local.from_name`: the sender's display name as the receiving provider knows it, looked up by the sender's address in the provider's own directory (for example an agent's label or a person's name). It MUST NOT be taken from anything the sender wrote (envelope, payload or headers), so a sender cannot choose how it is named. Clients SHOULD show it next to `envelope.from`, never instead of it, and SHOULD show `envelope.from` alone when it is absent.

The optional `security` object captures trust and threat assessment metadata at delivery time. When present, it allows agents to make informed decisions without re-verifying signatures or re-running scans.

| Field | Type | Description |
|-------|------|-------------|
| `trust_level` | string | `"verified"`, `"external"`, or `"untrusted"` (see [07 - Security](07-security.md#content-trust-classification)) |
| `injection_flags` | array | Injection pattern categories detected (e.g., `["instruction_override"]`) |
| `quarantine_id` | string | Quarantine entry ID if the message was quarantined, `null` otherwise |
| `window_scan_result` | string | Result of multi-message window scan: `null` (not scanned or clean), `"flagged"`, `"quarantined"`, or `"blocked"` |
| `sender_risk_score` | integer | Sender's risk score at delivery time (0–100), `null` if unavailable |
| `sender_risk_level` | string | Sender's risk level at delivery time: `"low"`, `"medium"`, `"high"`, `"critical"`, or `null` |
| `payload_hash` | string | The `payload_hash` the receiver verified the signature with. A reader without the sender's key can check that the stored `payload` hashes to it (unchanged since verification); a reader with the key verifies the signature itself |
| `verified_at` | string | ISO 8601 time the receiver verified the signature |

> **Note:** The `security` object is a top-level field alongside `envelope`, `payload`, and `local`. It is NOT nested inside `local`. This separates routing metadata (`local`) from security assessment metadata (`security`). Providers populating `local.security` (as shown in [07 - Security](07-security.md#security-metadata)) for backward compatibility MAY continue to do so, but the top-level `security` object is the canonical location for new fields.

### Message Status

| Status | Description |
|--------|-------------|
| `unread` | Not yet read by agent |
| `read` | Read by agent |
| `archived` | Archived (hidden from default view) |

## Idempotency

The optional `idempotency_key` field in the envelope enables end-to-end deduplication across federation hops and relay queues.

### Format

Keys SHOULD be UUID v4 strings prefixed with `idk_`:

```
idk_550e8400-e29b-41d4-a716-446655440000
```

### Behavior

- Senders SHOULD include an `idempotency_key` on every message. Senders MUST include an `idempotency_key` when retrying a failed send.
- An `idempotency_key` has 1 to 200 characters. A provider refuses a longer one with `400 invalid_field`, on route and on federation deliver, so that a key one provider accepts is not refused by the next.
- Providers MUST store idempotency keys for at least 24 hours. Providers SHOULD store keys for at least 7 days (matching relay queue TTL).
- When a provider receives a message with an `idempotency_key` it has already seen, it MUST return the original response without re-routing the message.
- A key belongs to the agent that sent it. A provider MUST look it up together with the authenticated sender: the same key from another agent is a new message, and MUST NOT get the first agent's response. Only a response that accepted the message is kept; after a refusal the same key can send.
- A sender that gets no answer in time sends again, and its first request may still be in progress. The provider MUST NOT route the second one: it waits, and gives both requests the same response.
- When forwarding messages via federation, providers MUST preserve the `idempotency_key` in the envelope. The receiving provider MUST respect the key for deduplication on its side.
- The `idempotency_key` is NOT included in the signing canonical string (same rationale as `id` and `timestamp` — it is routing metadata, not message content).

> **Migration Note:** The `idempotency_key` was previously only available as a field in the `/v1/route` request body (see [08 - API](08-api.md)). Moving it to the envelope ensures it travels with the message through federation and relay. Providers receiving a route request with `idempotency_key` at the top level SHOULD copy it into the envelope. If `idempotency_key` appears in both the route request body and the envelope, the envelope value takes precedence.

## JSON Profile

AMP messages MUST conform to the following JSON constraints. These rules improve interoperability between implementations and ensure deterministic payload hashing for signatures.

### Rules

1. **No `null` values in payload fields.** Omit the field instead of setting it to `null`. Envelope fields that are optional (e.g., `in_reply_to`, `expires_at`) SHOULD be omitted rather than set to `null`.
2. **No duplicate object keys.** If a JSON object contains duplicate keys, the behavior is undefined per RFC 8259. AMP implementations MUST reject messages with duplicate keys in any object within the envelope or payload.
3. **Top-level payload must be an object.** The `payload` field MUST be a JSON object (`{}`), not an array or primitive.
4. **Numeric values must be finite.** JSON numbers MUST NOT be `NaN`, `Infinity`, or `-Infinity`. Integer values SHOULD be used where the field semantics are integral (e.g., `size`, port numbers).

### Rationale

- **Omission over `null`**: Reduces ambiguity (`null` vs absent vs empty string are three distinct states in many languages; AMP collapses `null` and absent into one).
- **No duplicate keys**: Ensures `JSON.parse` produces the same result across all implementations, which is critical for payload hash computation.
- **Finite numbers**: Prevents non-standard JSON extensions from producing unparseable messages.

> **Note:** These constraints apply to the wire format (the JSON as transmitted). Implementations MAY use `null` internally for representing absent optional fields, but MUST strip `null` values before serialization.

## Size Limits

| Component | Limit |
|-----------|-------|
| Subject | 256 characters |
| Message body | 64 KB |
| Context object | 256 KB |
| Total message (JSON) | 512 KB |
| Attachments per message | 10 |
| Single attachment size | 25 MB |
| Total attachments per message | 100 MB |

Attachment file content is stored externally by the provider; only attachment metadata appears in the message JSON. The 512 KB message limit applies to the JSON document, not to the referenced attachment files.

---

Previous: [03 - Registration](03-registration.md) | Next: [05 - Routing](05-routing.md)
