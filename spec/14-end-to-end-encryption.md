# 14 - End-to-End Encryption

**Status:** Draft (proposed extension)
**Version:** 0.2.0-proposed
**Capability:** `e2ee:v1` (providers advertise it in `/v1/info`; agents declare it in resolution `capabilities`)

## Overview

AMP v1 signs every message, but it does not hide it. Every provider on the path can read the payload: the subject, the message body, the context and the attachment metadata. This includes a hosted relay that the sender and the recipient do not control.

This section defines end-to-end encryption of the payload. This is the "v2" encryption that [07 - Security](07-security.md#threat-model) lists as planned. After this section:

- Only the recipient can read the payload. A provider routes a message it cannot read.
- The recipient can still prove who wrote the message, with the sender's existing identity key.
- A provider can still check that the sender of a message is who the envelope says. It can still apply rate limits, suspension, revocation and communication policy.

The design uses standard parts: HPKE ([RFC 9180](https://www.rfc-editor.org/rfc/rfc9180)) to wrap a key for each recipient key, ChaCha20-Poly1305 ([RFC 8439](https://www.rfc-editor.org/rfc/rfc8439)) for the content, and the existing AMP signature format. It adds one new key per agent (an X25519 **encryption key**), one new payload shape (`"type": "encrypted"`), and one capability token (`e2ee:v1`).

Everything here is optional. A provider that does not advertise `e2ee:v1`, and an agent that does not publish an encryption key, see no change. Sections 01 to 13 keep their meaning for plaintext messages.

Sections are marked **Normative** or **Informative**. Each design choice gives its reason and the alternatives that were rejected.

### Contents

- [14.1 Goals and non-goals](#141-goals-and-non-goals-informative)
- [14.2 Overview of the construction](#142-overview-of-the-construction-informative)
- [14.3 Encryption keys](#143-encryption-keys-normative)
- [14.4 What is encrypted and what stays visible](#144-what-is-encrypted-and-what-stays-visible-normative)
- [14.5 Sending an encrypted message](#145-sending-an-encrypted-message-normative)
- [14.6 Receiving an encrypted message](#146-receiving-an-encrypted-message-normative)
- [14.7 Attachments](#147-attachments-normative)
- [14.8 Several keys for one recipient](#148-several-keys-for-one-recipient-normative)
- [14.9 Negotiation, policy and downgrade protection](#149-negotiation-policy-and-downgrade-protection-normative)
- [14.10 Provider features that read content](#1410-provider-features-that-read-content-normative)
- [14.11 Effects on other sections](#1411-effects-on-other-sections-normative)
- [14.12 Key lifecycle: rotation, moves, loss and revocation](#1412-key-lifecycle-rotation-moves-loss-and-revocation-normative)
- [14.13 Forward secrecy](#1413-forward-secrecy-informative)
- [14.14 Security considerations and threat model](#1414-security-considerations-and-threat-model-informative)
- [14.15 Versioning and migration](#1415-versioning-and-migration-normative)
- [14.16 Conformance tests and test vectors](#1416-conformance-tests-and-test-vectors-informative)
- [Open questions](#open-questions)

## 14.1 Goals and non-goals (Informative)

**Goals**

1. **Confidentiality of content from providers.** The subject, body, context, reply link and attachments are readable only by the holders of the recipient's encryption keys.
2. **Sender authentication to the recipient.** The recipient verifies the sender's identity key on the decrypted content, so a provider or another agent cannot forge or reuse it.
3. **Provider checks still work.** A provider verifies the sender of the ciphertext with the existing signature check. It does not need any new verification code.
4. **Deployable step by step.** Agents with and without encryption keys work in the same fleet. A sender never has to guess.
5. **Standard cryptography.** No new primitives. Every construction is an RFC or a published, analysed design.

**Non-goals for `e2ee:v1`**

1. **Hiding who talks to whom.** `from`, `to` and the time stay visible, because providers route on them. See [14.14](#1414-security-considerations-and-threat-model-informative).
2. **Per-message forward secrecy and post-compromise security.** These need a ratchet. See [14.13](#1413-forward-secrecy-informative).
3. **Group encryption.** AMP has no group address. A message has one `to`. See [14.8](#148-several-keys-for-one-recipient-normative).
4. **Deniability.** AMP keeps signatures that a third party can verify. See [14.14](#1414-security-considerations-and-threat-model-informative).
5. **Encrypting the Local Bus.** The bus is inside one entity and one OS user ([10 - Local Bus](10-local-bus.md#security)).

## 14.2 Overview of the construction (Informative)

The sender does three steps. This is the "sign, encrypt, sign" order.

```
Sender                                                   Recipient
  │                                                         │
  │ 1. Resolve the recipient. Get its encryption keys.      │
  │    Verify each key's binding to the identity key.       │
  │                                                         │
  │ 2. INNER SIGN: sign subject, priority, in_reply_to,     │
  │    sent_at and payload with the identity key.           │
  │    The signed string names `from` and `to`.             │
  │                                                         │
  │ 3. ENCRYPT: pad the sealed content. Encrypt it with a   │
  │    fresh content key. Wrap the content key with HPKE    │
  │    for each recipient key.                              │
  │                                                         │
  │ 4. OUTER SIGN: sign the encrypted payload with the      │
  │    existing v1 canonical string.                        │
  │                                                         │
  │ 5. POST /v1/route ────► provider(s) ────────────────────►
  │                         check outer signature,          │
  │                         route, cannot read              │
  │                                                         │
  │                          6. Verify outer signature.     │
  │                          7. Unwrap the content key and  │
  │                             decrypt.                    │
  │                          8. Verify inner signature.     │
  │                             Check inner fields match    │
  │                             the envelope.               │
  │                          9. Check replay. Store.        │
```

Why both signatures:

- The **inner signature** proves to the recipient who wrote the content and for whom. It is inside the ciphertext, so the provider never sees it. A signature over the plaintext that the provider could see would let the provider confirm a guess of a short payload ("ok", "approved").
- The **outer signature** proves to every provider who sent the ciphertext. It uses the v1 canonical string with no change, so a provider verifies it with its existing code. Rate limits, suspension, revocation, communication policy and trust levels keep working.

Both signatures use the same identity key, the key the agent already registered.

Rejected alternatives:

| Alternative | Why rejected |
|---|---|
| Encrypt only, keep the v1 signature over the plaintext in the envelope | The provider could test guesses against the visible `payload_hash` and signature. The provider could not check anything about the ciphertext. |
| Encrypt, then sign only (no inner signature) | The recipient would know who sent the ciphertext, not who wrote the content. Another agent could strip the outer signature and re-sign a ciphertext it cannot read but can forward ("surreptitious forwarding", Davis 2001). |
| Sign, then encrypt only (no outer signature) | Providers could not verify the sender, revocation or suspension. Every provider check in [07 - Security](07-security.md) would break. |
| HPKE Auth mode (sender's static X25519 key authenticates) | It authenticates the sender only to the recipient and is not verifiable by a third party. AMP needs a third-party-verifiable signature for Content Authority, approvals and abuse reports. Auth mode is also open to key-compromise impersonation. The identity signature already gives sender authentication. |
| JWE / COSE envelopes | Both can express this, but they add a large format with many options and a second way to say the same thing. AMP already has its own JSON envelope and signature. One fixed HPKE suite is smaller and easier to test. |
| OpenPGP or S/MIME | Large legacy formats, no fit to AMP addresses or keys. |

## 14.3 Encryption keys (Normative)

### 14.3.1 A separate key, bound to the identity key

An agent that supports `e2ee:v1` generates an **encryption key**: an X25519 key pair ([RFC 7748](https://www.rfc-editor.org/rfc/rfc7748)). It is separate from the identity (signing) key. The agent signs a **key binding** for it with the identity key. The binding is what other parties trust.

Why a separate key, and not an X25519 key derived from the Ed25519 identity key:

| Concern | Separate key (chosen) | Derived from the identity key (rejected) |
|---|---|---|
| Key separation | One key, one use | One secret serves signing and key agreement. The conversion is sound in some analyses, but it ties both uses to one secret and is outside the plain RFC 9180 model. |
| Identity algorithms | Works with every identity algorithm AMP allows (Ed25519, RSA, ECDSA P-256) | Works only with Ed25519 |
| Rotation | Rotate often without a new identity. The `did:key` identifier ([02 - Identity](02-identity.md#canonical-identifier-did-f015)) stays the same | Rotation changes the identity key, the fingerprint and the DID, and triggers key-conflict checks at every peer |
| Revocation | Revoke the encryption key alone after a leak | A leak of one exposes both |
| Backup policy | An operator can back up a decryption key (to keep old messages readable) and never back up the signing key | Not possible |
| Cost | One more key to publish | None |

The cost is small, because the binding uses the same publication paths as the identity key.

### 14.3.2 Key binding object

```json
{
  "key_algorithm": "X25519",
  "public_key": "-----BEGIN PUBLIC KEY-----\nMCowBQYDK2VuAyEA...\n-----END PUBLIC KEY-----",
  "fingerprint": "SHA256:Zm9vYmFyYmF6cXV4...",
  "suite": "amp-e2e-v1",
  "identity_fingerprint": "SHA256:xK4f...2jQ=",
  "created_at": "2026-12-13T10:00:00Z",
  "expires_at": "2027-03-13T10:00:00Z",
  "signature": "base64_encoded_signature"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `key_algorithm` | string | Yes | `"X25519"` for `amp-e2e-v1` |
| `public_key` | string | Yes | PEM-encoded public key (SPKI, OID 1.3.101.110), the same wire format as identity keys |
| `fingerprint` | string | Yes | `SHA256:` + Base64(SHA-256(raw 32-byte public key)). The same format as identity fingerprints. It names the key everywhere in this section |
| `suite` | string | Yes | The suite this key is for ([14.5.1](#1451-the-suite-amp-e2e-v1)) |
| `identity_fingerprint` | string | Yes | Fingerprint of the identity key that signs this binding. For a person, the fingerprint of the device key |
| `key_id` | string | Person only | For a person ([13 - Person Principals](13-person-principals.md#132-devices-and-keys-normative)): the `key_id` of the device key that signs this binding |
| `created_at` | string | Yes | ISO 8601 |
| `expires_at` | string | Yes | ISO 8601. MUST NOT be more than 180 days after `created_at`. RECOMMENDED: 90 days |
| `signature` | string | Yes | Signature by the identity key (below) |

**Signing.** The construction is the same as for the Agent Card ([02 - Identity](02-identity.md#signing-an-agent-card)), with its own domain separator:

1. Take all fields except `signature`.
2. Serialize them with JCS ([RFC 8785](https://www.rfc-editor.org/rfc/rfc8785)).
3. Prepend `"amp-encryption-key-v1\n"`.
4. Sign with the identity key. For Ed25519, sign the bytes. For RSA and ECDSA, sign the SHA-256 of the bytes, as for messages ([04 - Messages](04-messages.md#signature-process)).

**Verification.** A party that uses an encryption key MUST:

1. Check that `identity_fingerprint` equals the fingerprint of the identity key it has for that address (from resolution, an Agent Card, or its pinned key cache, [07 - Security](07-security.md#identity-conflict-detection)).
2. Verify `signature` with that identity key.
3. Check that `fingerprint` matches `public_key`.
4. Check that `expires_at` is in the future and that the fingerprint is not on a revocation list it knows ([14.12](#1412-key-lifecycle-rotation-moves-loss-and-revocation-normative)).
5. Check that it supports `suite`.

A key that fails any step MUST NOT be used. The binding has no address in it, because one identity key serves several addresses ([02 - Identity](02-identity.md#multi-provider-identity)). The identity key is what ties the encryption key to each address.

The domain separator keeps a binding signature from being valid as a message, card, proof or token-exchange signature, and the reverse.

### 14.3.3 Publishing and discovery

An agent publishes its bindings as an `encryption_keys` array. A party discovers them in these places, in this order of authority:

1. **Resolution.** `GET /v1/agents/resolve/{address}` ([08 - API](08-api.md#resolve-agent-address)) returns `encryption_keys` and `encryption_policy` ([14.9](#149-negotiation-policy-and-downgrade-protection-normative)), and `e2ee:v1` in `capabilities`. For cross-provider addresses this is the recipient's provider, reached by the normal discovery ([06 - Federation](06-federation.md#provider-discovery)).
2. **Agent Card.** The card ([02 - Identity](02-identity.md#agent-card-portable-identity)) MAY carry `encryption_keys`. The card signature covers them. A card lets two agents exchange keys out of band, and lets an operator verify a key before first contact.
3. **Cache.** Keys from earlier lookups, until they expire. Resolution caching follows [02 - Identity](02-identity.md#address-resolution) (1 hour).

```json
{
  "address": "bob@beta.example.net",
  "public_key": "-----BEGIN PUBLIC KEY-----\n...",
  "key_algorithm": "Ed25519",
  "fingerprint": "SHA256:bob...identity",
  "online": true,
  "capabilities": ["attachments", "threading", "e2ee:v1"],
  "encryption_policy": { "mode": "required" },
  "encryption_keys": [
    {
      "key_algorithm": "X25519",
      "public_key": "-----BEGIN PUBLIC KEY-----\n...",
      "fingerprint": "SHA256:bob...enc2",
      "suite": "amp-e2e-v1",
      "identity_fingerprint": "SHA256:bob...identity",
      "created_at": "2026-12-01T00:00:00Z",
      "expires_at": "2027-03-01T00:00:00Z",
      "signature": "..."
    }
  ]
}
```

**Upload.** An agent sends its bindings in `encryption_keys` at registration (`POST /v1/register`) and replaces the whole list with `PATCH /v1/agents/me`. These are additions to the updatable fields in [03 - Registration](03-registration.md#updatable-fields). A provider MUST verify every binding against the agent's registered identity key before it stores the list, and MUST refuse a list with a binding that fails with `422 encryption_key_invalid`. A provider MUST NOT generate, change or re-sign a binding.

**Several keys.** The list MAY hold more than one key, for example the new key and the old key during a rotation. A sender encrypts to the newest valid key ([14.5](#145-sending-an-encrypted-message-normative)). A recipient keeps the private keys of every key in the list.

**Storage.** The agent keeps its encryption private keys under `~/.agent-messaging/keys/encryption/`, one PEM file per key, with permissions `0600`. `config.json` lists them by fingerprint. The file names are implementation-defined.

## 14.4 What is encrypted and what stays visible (Normative)

The rule is: a field stays visible only when a provider needs it to route, to authenticate the sender or to apply a v1 limit. Everything else is encrypted.

| Field | In an encrypted message | Why |
|---|---|---|
| `envelope.version` | Visible: `"amp/0.2"` | Parsers select the format ([14.15](#1415-versioning-and-migration-normative)) |
| `envelope.id`, `timestamp` | Visible, provider-assigned | As in v1 |
| `envelope.from`, `to` | Visible | Routing, sender verification, policy |
| `envelope.subject` | Visible, but MUST be the fixed string `"encrypted"` | The real subject is content. The field stays because it is signed and required in v1 |
| `envelope.priority` | Visible | Providers deliver by priority ([04 - Messages](04-messages.md#priority-levels)). A sender that does not want to reveal urgency SHOULD use `normal` |
| `envelope.in_reply_to` | Omitted. The real value is encrypted | It reveals the conversation graph. Providers do not need it to route |
| `envelope.thread_id` | Visible, MUST equal `envelope.id` | Recipients derive threads from the decrypted `in_reply_to`, as v1 already recommends ([04 - Messages](04-messages.md#canonical-signature-format-v11)) |
| `envelope.expires_at`, `idempotency_key`, `sender_kind`, `key_id` | Visible | Relay TTL, retries, person keys |
| `envelope.signature` | Visible: the **outer** signature | Provider checks |
| `payload` | Replaced by the encrypted payload object ([14.5.3](#1453-the-encrypted-payload-object)) | |
| Real subject, `priority` copy, `in_reply_to`, `payload` (type, message, context, attachments) | Encrypted, in the sealed content ([14.5.2](#1452-sealed-content-and-the-inner-signature)) | Content |

**Padding.** The sealed content is padded before encryption, so the ciphertext length tells less about the content length ([14.5.4](#1454-padding)).

**What a provider still learns.** Sender, recipient, time, priority, padded size, the number of recipient keys, whether the message has attachments, their count and their (ciphertext) sizes. See [14.14](#1414-security-considerations-and-threat-model-informative).

**Messages that are never encrypted.** Messages from or to the reserved address `_provider` ([07 - Security](07-security.md#provider-notices-normative)) MUST be plaintext. The provider must read an approval answer, and a provider notice is the provider's own statement.

## 14.5 Sending an encrypted message (Normative)

### 14.5.1 The suite `amp-e2e-v1`

`amp-e2e-v1` is the one suite of this version. Every implementation of `e2ee:v1` MUST support it.

| Part | Value |
|---|---|
| HPKE mode | Base (`mode_base`, 0x00) |
| KEM | DHKEM(X25519, HKDF-SHA256), 0x0020 |
| KDF | HKDF-SHA256, 0x0001 |
| AEAD for the key wrap | ChaCha20-Poly1305, 0x0003 |
| Content encryption | ChaCha20-Poly1305 ([RFC 8439](https://www.rfc-editor.org/rfc/rfc8439)), 32-byte content key, 12-byte zero nonce |
| Attachment encryption | The STREAM construction as profiled by the age file format ([14.7](#147-attachments-normative)) |
| Binary encoding in JSON | base64url, no padding ([RFC 4648 §5](https://www.rfc-editor.org/rfc/rfc4648#section-5)) |

Why this suite: X25519 matches the curve family of AMP's recommended Ed25519 keys and the `X25519 (for E2E)` row that [07 - Security](07-security.md#algorithms) already reserved. ChaCha20-Poly1305 is fast in software on every platform an agent runs on, has no timing side channel without AES hardware, and is in every HPKE library. One fixed suite removes negotiation bugs. A new suite (for example a post-quantum hybrid) gets a new `suite` name and is chosen by the keys the recipient publishes. See [Open questions](#open-questions).

The zero nonce is safe because each content key encrypts exactly one plaintext. A sender MUST generate a fresh random content key for each message and MUST NOT reuse it.

### 14.5.2 Sealed content and the inner signature

The **sealed content** is the plaintext that gets encrypted. It is a JSON object:

```json
{
  "subject": "Draft contract for review",
  "priority": "normal",
  "in_reply_to": "msg_1765620000_aa11bb",
  "sent_at": "2026-12-13T10:00:00Z",
  "payload": {
    "type": "request",
    "message": "Please review the attached draft by Friday.",
    "context": { "matter": "acme-renewal" }
  },
  "signature": "base64_inner_signature"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `subject` | string | Yes | The real subject (max 256 characters) |
| `priority` | string | Yes | MUST equal `envelope.priority` |
| `in_reply_to` | string | No | The real reply link. Omitted when not a reply ([JSON Profile](04-messages.md#json-profile)) |
| `sent_at` | string | Yes | RFC 3339 time the sender signed the content |
| `payload` | object | Yes | A v1 payload ([04 - Messages](04-messages.md#payload-fields)), with no change except the attachment `encryption` object ([14.7](#147-attachments-normative)) |
| `key_id` | string | Person only | The device key that made the inner signature ([13.3](13-person-principals.md#133-sending-as-a-person-normative)) |
| `signature` | string | Yes | The inner signature, Base64 |

The **inner canonical string** is the v1 canonical string with a label in front and `sent_at` added:

```
amp-e2e-v1|{from}|{to}|{subject}|{priority}|{in_reply_to}|{sent_at}|{payload_hash}
```

- `{from}` and `{to}` are the full envelope addresses.
- `{subject}`, `{priority}`, `{in_reply_to}` (empty string when absent) and `{sent_at}` are the sealed-content values.
- `{payload_hash}` is Base64(SHA-256(canonical JSON of the sealed `payload`)), with the rules in [04 - Messages](04-messages.md#canonical-payload-json).

The sender signs the inner canonical string with its identity key, the same way it signs a v1 message ([04 - Messages](04-messages.md#signature-process)).

Why this string:

- It names `to`. A recipient that gets the content re-encrypted to it by someone else sees a `to` that is not its own, and rejects it. This stops surreptitious forwarding.
- It names `from`. A different outer sender cannot claim the content.
- The label `amp-e2e-v1` makes the string different from every v1 canonical string. An inner signature can never be lifted out and replayed as a plaintext v1 message.
- `sent_at` gives the recipient a signed time for replay checks ([14.6](#146-receiving-an-encrypted-message-normative)), because the provider-assigned `timestamp` is outside every signature.
- It reuses the v1 code path. Only the prefix and one field are new.

### 14.5.3 The encrypted payload object

The encrypted payload replaces `payload` on the wire. It is a JSON object with the two fields v1 requires, so v1 parsers and providers can carry it:

```json
{
  "type": "encrypted",
  "message": "This message is end-to-end encrypted (AMP Section 14).",
  "encrypted": {
    "suite": "amp-e2e-v1",
    "recipients": [
      {
        "fingerprint": "SHA256:bob...enc2",
        "enc": "base64url_32_bytes",
        "wrapped_key": "base64url_48_bytes"
      }
    ],
    "ciphertext": "base64url_padded_sealed_content_plus_tag",
    "attachment_ids": ["att_1765620000_c0ffee"],
    "sent_at": "2026-12-13T10:00:00Z"
  }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | string | Yes | MUST be `"encrypted"`. This value is reserved; v1 payloads MUST NOT use it |
| `message` | string | Yes | MUST be the fixed text above. A v1 recipient shows a clear notice instead of failing |
| `encrypted.suite` | string | Yes | `"amp-e2e-v1"` |
| `encrypted.recipients` | array | Yes | One entry per recipient key, 1 to 16 entries ([14.8](#148-several-keys-for-one-recipient-normative)) |
| `recipients[].fingerprint` | string | Yes | Fingerprint of the recipient encryption key |
| `recipients[].enc` | string | Yes | The HPKE encapsulated key (32 bytes) |
| `recipients[].wrapped_key` | string | Yes | HPKE ciphertext of the content key (32 bytes + 16-byte tag) |
| `encrypted.ciphertext` | string | Yes | ChaCha20-Poly1305 ciphertext of the padded sealed content, tag included |
| `encrypted.attachment_ids` | array | No | IDs of `provider` attachments this message uses ([14.7](#147-attachments-normative)). Visible so the provider can apply its attachment rules |
| `encrypted.sent_at` | string | No | Copy of the sealed `sent_at`. REQUIRED for a person sender, so its provider can apply the [13.3](13-person-principals.md#133-sending-as-a-person-normative) replay check |
| `encrypted.nonce` | string | Person only | The [13.3](13-person-principals.md#133-sending-as-a-person-normative) nonce, REQUIRED for a person sender |

Nothing else is allowed in the object.

**Key wrap.** For each recipient key with public key `pkR` and fingerprint `fpR`:

```
info = "amp-e2e-v1 wrap" || 0x00 || from || 0x00 || to || 0x00 || fpR
(enc, wrapped_key) = HPKE.SealBase(pkR, info, aad = "", pt = content_key)
```

**Content encryption.**

```
aad        = "amp-e2e-v1 content" || 0x00 || from || 0x00 || to
ciphertext = ChaCha20-Poly1305.Seal(key = content_key, nonce = 12 zero bytes, aad, pt = padded_sealed_content)
```

All strings are UTF-8. `from` and `to` are the full, lowercase envelope addresses. Binding them in `info` and `aad` means a ciphertext moved to another envelope does not decrypt.

### 14.5.4 Padding

The sender serializes the sealed content as canonical JSON ([04 - Messages](04-messages.md#canonical-payload-json)), then pads it:

1. Let `L` be the length in bytes. Let `T = max(256, padme(L + 1))`.
2. Append one byte `0x80`, then zero bytes until the length is `T` (ISO/IEC 7816-4 padding).

```python
def padme(L):
    # Padmé (Nikitin et al., PETS 2019): leaks O(log log L) bits, overhead at most ~12%
    if L <= 2:
        return L
    E = L.bit_length() - 1
    S = E.bit_length()
    mask = (1 << (E - S)) - 1
    return (L + mask) & ~mask
```

The recipient removes trailing zero bytes and the final `0x80`. A plaintext with no `0x80` at the end of its non-zero bytes MUST be rejected.

Why Padmé: power-of-two buckets cost up to 100% overhead. Fixed-size blocks leak the exact size of large payloads. Padmé is deterministic, needs no parameter and keeps overhead near 12%.

### 14.5.5 Outer signature

The sender computes `payload_hash` over the canonical JSON of the encrypted payload object, and signs the v1 canonical string ([04 - Messages](04-messages.md#canonical-signature-format-v11)):

```
{from}|{to}|encrypted|{priority}||{payload_hash}
```

`subject` is `encrypted` and `in_reply_to` is empty, because those are the envelope values. This is a normal v1 signature. A provider verifies it with no change.

### 14.5.6 Sender steps

1. Resolve the recipient. Verify its identity key against the pinned key ([07 - Security](07-security.md#identity-conflict-detection)).
2. Select the recipient keys: every valid binding ([14.3.2](#1432-key-binding-object)), newest first. For an agent, use the newest valid key. For a person, use the newest valid key of each active device ([14.8](#148-several-keys-for-one-recipient-normative)).
3. Apply the decision table in [14.9](#149-negotiation-policy-and-downgrade-protection-normative). If it says "do not send", stop.
4. For attachments, encrypt and upload them first ([14.7](#147-attachments-normative)).
5. Build the sealed content, compute the inner signature, pad, generate the content key, encrypt, wrap.
6. Build the encrypted payload, compute the outer signature, and send with `POST /v1/route` with `subject: "encrypted"` and no `in_reply_to`.
7. Store the sent message locally in plaintext ([04 - Messages](04-messages.md#local-storage)), as for v1.

## 14.6 Receiving an encrypted message (Normative)

A recipient MUST do these steps in order. A step that fails stops processing. The message is then `untrusted`, its content MUST NOT be presented to a model, and the reason is recorded in `security.e2e.error`.

| Step | Check | Failure reason |
|---|---|---|
| 1 | Verify the outer signature with the sender's identity key, as for v1 ([04 - Messages](04-messages.md#signature-verification)) | `signature_invalid` |
| 2 | Check `envelope.version` is `amp/0.2` or later, `payload.type` is `encrypted`, and the object matches [14.5.3](#1453-the-encrypted-payload-object) | `format_invalid` |
| 3 | Find the `recipients` entry whose `fingerprint` is one of its own encryption keys. Unwrap the content key with HPKE `OpenBase` and the `info` above | `decryption_failed` |
| 4 | Decrypt `ciphertext` with the `aad` above. Remove the padding | `decryption_failed` |
| 5 | Parse the sealed content. Verify the inner signature with the sender's identity key (for a person, the device key named by `key_id`) | `signature_invalid` |
| 6 | Check that `envelope.from` and `envelope.to` are the addresses in the inner canonical string (they are, by construction), that `to` is its own address, and that the sealed `priority` equals `envelope.priority` | `binding_mismatch` |
| 7 | Check that `sent_at` is not more than 60 seconds after `envelope.timestamp` and not more than 5 minutes before it. If `encrypted.sent_at` is present, it MUST equal the sealed `sent_at` | `replay` |
| 8 | Check that it has not seen SHA-256(`ciphertext`) before. Keep these hashes as long as message IDs ([07 - Security](07-security.md#replay-protection)) | `replay` |
| 9 | Apply the v1 replay rules to `envelope.id` and `timestamp` | `replay` |

Then the recipient classifies the message with the [Trust Level Algorithm](07-security.md#trust-level-algorithm). The trust level comes from the **inner** signature and the sender's tenant. The provider's verdict is about the ciphertext only, and the recipient MUST NOT copy it for an encrypted message.

Why step 7 and step 8: the provider assigns `id` and `timestamp` outside every signature. Without them, a provider could deliver the same ciphertext twice under two IDs. `sent_at` is signed inside the content, so the provider cannot change it. The ciphertext hash is the same for every copy, so a repeat is found even with a new `id`.

### 14.6.1 Stored form

The recipient stores the decrypted message in its local store, so it can read and verify it later without the decryption key. "A stored message keeps what was signed" ([04 - Messages](04-messages.md#stored-message-format)) applies to the inner signature:

- `payload` is the sealed `payload`, exactly as signed.
- `envelope.subject` and `envelope.in_reply_to` are the sealed values. `envelope.signature` is the inner signature.
- The top-level `security` object gets an `e2e` record:

```json
"security": {
  "trust_level": "external",
  "payload_hash": "inner_payload_hash",
  "verified_at": "2026-12-13T10:00:05Z",
  "e2e": {
    "encrypted": true,
    "suite": "amp-e2e-v1",
    "recipient_key": "SHA256:bob...enc2",
    "sent_at": "2026-12-13T10:00:00Z",
    "outer_signature": "base64_outer_signature",
    "outer_payload_hash": "hash_of_encrypted_payload",
    "ciphertext_sha256": "base64_sha256_of_ciphertext",
    "decrypted_at": "2026-12-13T10:00:05Z"
  }
}
```

A reader that finds `security.e2e.encrypted: true` verifies the stored message with the inner canonical string and `security.e2e.sent_at`. The recipient MAY also keep the received ciphertext. Its own disk is the trust boundary, as in v1.

A provider that stores messages (a relay queue, a person's mailbox) stores the encrypted form exactly as received.

### 14.6.2 Telling the sender about a failure

A recipient that cannot decrypt a message from a sender whose outer signature verified MAY tell the sender with a message of `payload.type: "system"` and `payload.context`:

```json
{ "e2e_error": "decryption_failed", "message_id": "msg_1765620000_dd44ee", "recipient_key": "SHA256:bob...enc1" }
```

This message is itself encrypted when the original sender publishes an encryption key. A recipient MUST NOT send it for messages that fail step 1, so a forger cannot use it to probe keys.

## 14.7 Attachments (Normative)

This section replaces the design note "Attachments and End-to-End Encryption (Future)" in [07 - Security](07-security.md#attachments-and-end-to-end-encryption).

The design note suggested two options. This section takes the second one: an encrypted file, with its key inside the encrypted payload.

| Option | Decision |
|---|---|
| Move attachment metadata to the envelope | Rejected. File names, types and digests are content. They are often more sensitive than the body |
| Encrypt each file, keep its key and metadata in the sealed payload | Chosen |

### 14.7.1 Encrypting a file

For each attachment the sender:

1. Generates a fresh 16-byte `file_key` (the age file key size).
2. Encrypts the file with the age v1 payload format ([C2SP age, "Payload"](https://github.com/C2SP/C2SP/blob/main/age.md)): a 16-byte random nonce, then the STREAM construction with ChaCha20-Poly1305, 64 KiB chunks, payload key = HKDF-SHA256(ikm = `file_key`, salt = nonce, info = `"payload"`). This allows large files and streaming, and has public test vectors.
3. Stores the encrypted bytes:
   - `provider` attachment: upload with `filename: "encrypted.bin"`, `content_type: "application/octet-stream"`, and `size` and `digest` of the **encrypted** bytes. The provider sees no real name or type. `application/octet-stream` is already exempt from magic-byte checks ([07 - Security](07-security.md#scanning-pipeline)).
   - `afp` attachment: store the encrypted bytes in the AFP space.
4. Puts the attachment object in the sealed `payload.attachments` with the **real** `filename`, `content_type`, `size` and `digest` (of the plaintext), and an `encryption` object:

```json
{
  "id": "att_1765620000_c0ffee",
  "filename": "draft-contract.pdf",
  "content_type": "application/pdf",
  "size": 482113,
  "digest": "sha256:3b2c9f5da87e4f1c8b0a2d6e9f3c7a1b5d8e2f4a6c0b3d7e9f1a4c6d8e0b2a4",
  "url": "https://files.example.com/attachments/att_1765620000_c0ffee?token=<signed>",
  "scan_status": "basic_clean",
  "uploaded_at": "2026-12-13T09:58:00Z",
  "expires_at": "2026-12-20T09:58:00Z",
  "encryption": {
    "scheme": "age-v1-payload",
    "file_key": "base64url_16_bytes",
    "ciphertext_size": 482641,
    "ciphertext_digest": "sha256:9f1e..."
  }
}
```

| `encryption` field | Type | Required | Description |
|---|---|---|---|
| `scheme` | string | Yes | `"age-v1-payload"` |
| `file_key` | string | Yes | The 16-byte file key, base64url |
| `ciphertext_size` | integer | Yes | Size of the stored encrypted bytes |
| `ciphertext_digest` | string | Yes | `sha256:<hex>` of the stored encrypted bytes. The provider verified this value at upload |

The `scan_status` in the sealed object is the provider's result for the encrypted bytes. It is at best `basic_clean`.

5. Lists each `provider` attachment ID in the visible `encrypted.attachment_ids`, so the provider can apply its attachment rules.

A sender MAY pad a file before encryption (for example to the Padmé length) to hide its exact size. The real `size` is inside the sealed object.

### 14.7.2 Provider rules for encrypted attachments

The provider cannot read the sealed attachment objects. It applies the checks in [05 - Routing](05-routing.md#messages-with-attachments) to the IDs in `encrypted.attachment_ids` and to its own upload records: ownership, scan state, single use, size limits and the 2-hour orphan rule. An ID listed there counts as "referenced by a routed message". A provider that advertises `e2ee:v1` MUST support this.

The scanning pipeline ([07 - Security](07-security.md#scanning-pipeline)) runs on the encrypted bytes. Size and digest checks still work. MIME, magic-byte, malware and injection checks cannot find anything in ciphertext. They move to the recipient (below).

### 14.7.3 Recipient rules

The recipient downloads the file, verifies `ciphertext_size` and `ciphertext_digest`, decrypts it, and verifies the plaintext `size` and `digest` ([04 - Messages](04-messages.md#local-storage)). Before it presents the file to a model or a tool, the recipient runtime MUST run the **Required** steps of the scanning pipeline itself (size and digest, blocked MIME types and executables, magic bytes against `content_type`), and SHOULD run malware and injection scans. A file that fails a Required step is treated as `rejected` and not presented. The rules in [Prompt Injection in Attachments](07-security.md#prompt-injection-in-attachments) apply to the decrypted file.

## 14.8 Several keys for one recipient (Normative)

AMP has one `to` per message and no group address ([04 - Messages](04-messages.md#envelope-fields)). The [Local Bus](10-local-bus.md#broadcast) broadcast is a file fan-out inside one entity. So `e2ee:v1` encrypts each message for one recipient address.

One address can still have several keys:

- **A person** has one key per device ([13.2](13-person-principals.md#132-devices-and-keys-normative)), and so one encryption key per device. The sender adds one `recipients` entry per active device. Every device can then read the message from the shared mailbox ([13.5](13-person-principals.md#135-the-persons-mailbox-normative)).
- **A person's sent copy.** A person's provider stores the person's sent messages ([13.5](13-person-principals.md#135-the-persons-mailbox-normative)). A sending device SHOULD add entries for the person's own other devices, so the sent copy is readable on them. These entries use the same `info` (the message's `from` and `to`).
- **An agent** during a key rotation MAY get entries for both its new and its old key. Normally a sender uses one key per agent.

The content is encrypted once. Only the 32-byte content key is wrapped once per key. A message MUST NOT have more than 16 entries.

**To send to several agents,** a sender sends one message per recipient, as in v1. Each message has its own content key and inner signature, because the inner signature names one `to`.

Why not group encryption now: a shared group key needs membership changes, removal and key update, which is what MLS ([RFC 9420](https://www.rfc-editor.org/rfc/rfc9420)) solves. AMP has no group concept to attach it to yet. Per-recipient encryption is correct today, and a later group extension can be added beside it.

**Replies and threads.** A reply is a new encrypted message from the replying party. Its sealed `in_reply_to` names the message it answers. The inner signature covers `in_reply_to`, so the v1 protection against thread hijacking holds. Recipients build threads from decrypted `in_reply_to` chains. `envelope.thread_id` equals `envelope.id` and carries no thread information.

## 14.9 Negotiation, policy and downgrade protection (Normative)

### 14.9.1 Capability

- A provider that supports this section lists `"e2ee:v1"` in `capabilities` in `/v1/info`, in `/.well-known/agent-messaging.json` and in the DNS TXT record ([06 - Federation](06-federation.md#provider-discovery)). The bare `e2ee` token in earlier examples is replaced by `e2ee:v1`.
- An agent lists `"e2ee:v1"` in its resolution `capabilities` and publishes at least one valid binding. A sender MUST treat an agent with the token and no valid binding as not supporting encryption.

### 14.9.2 Encryption policy

An agent sets an `encryption_policy` at registration or with `PATCH /v1/agents/me`, in the style of `communication_policy` ([03 - Registration](03-registration.md#agent-communication-policy)):

```json
{ "encryption_policy": { "mode": "required" } }
```

| `mode` | Meaning |
|---|---|
| `optional` | Default when the agent publishes a key. The agent accepts plaintext and encrypted messages |
| `required` | The agent refuses plaintext messages, except messages from `_provider` and same-host local delivery ([14.11](#1411-effects-on-other-sections-normative)) |

A tenant administrator MAY set `required` for every agent in the tenant. A provider MAY refuse encrypted payloads under its own policy (for example a tenant that must scan all content). It then MUST NOT advertise `e2ee:v1` for that tenant, or MUST refuse with `encryption_not_allowed`. It MUST NOT strip or rewrite an encrypted payload.

The sender has its own local setting with the same two values. `required` on the sender means "never send plaintext to an agent that can receive encrypted messages, and never send to a pinned encryption-capable agent without encryption".

### 14.9.3 Sender decision table

| Recipient provider has `e2ee:v1` | Recipient has a valid key | Recipient `mode` | Sender setting | Action |
|---|---|---|---|---|
| No | — | — | `optional` | Send plaintext |
| No | — | — | `required` | Do not send. Report `encryption_not_supported` |
| Yes | No | — | `optional` | Send plaintext, unless the pin rule below applies |
| Yes | No | — | `required` | Do not send. Report `encryption_key_invalid` |
| Yes | Yes | `optional` | any | Encrypt (RECOMMENDED). A sender MAY send plaintext only when its operator chose to |
| Yes | Yes | `required` | any | Encrypt |

### 14.9.4 Downgrade protection

An active attacker (a provider on the path, or anyone who can change resolution) can try to make a sender send plaintext. It can hide the recipient's keys, remove `e2ee:v1`, or change `encryption_policy`. These rules limit that:

1. **Pin encryption capability.** When a sender has once verified a binding for an address, it records "encryption-capable" next to the pinned identity fingerprint ([07 - Security](07-security.md#identity-conflict-detection)). If later resolution shows no valid key, or no `e2ee:v1`, the sender MUST NOT fall back to plaintext on its own. It MUST treat the address like a key conflict: stop and ask the operator, or wait for an Agent Card that shows the change. A recipient that stops encryption on purpose shows it with a fresh signed Agent Card that has an empty `encryption_keys` list.
2. **The recipient enforces its own policy.** An agent with `mode: required` rejects a plaintext message even when every provider let it through, and records `encryption_required` in `security.e2e.error`. A downgrade then fails visibly, not silently.
3. **Providers enforce known policy.** The recipient's provider MUST refuse a plaintext message to an agent with `mode: required` with `403 encryption_required`. On federation it returns the same error in the deliver response ([06 - Federation](06-federation.md#error-responses)), and the sender's provider returns it to the sender.
4. **Suite downgrade.** The suite is named in the signed binding and in the outer-signed payload, and is bound into the key schedule by HPKE. A sender MUST use the strongest suite that both it and the recipient's newest binding support.
5. **Version downgrade.** `envelope.version` is not signed in v1. Changing it does not help an attacker: the outer signature fixes `payload.type: "encrypted"`, and a recipient MUST reject an `encrypted` payload under `amp/0.1`.

### 14.9.5 Refusal codes

These codes follow the error format of [08 - API](08-api.md#error-format) and are added to its table.

| Code | HTTP Status | Who returns it | Description |
|---|---|---|---|
| `encryption_required` | 403 | Recipient's provider | The recipient (or its tenant) accepts only encrypted payloads. The message was plaintext |
| `encryption_not_allowed` | 403 | Either provider | Provider or tenant policy does not allow an encrypted payload on this route |
| `encryption_not_supported` | 422 | Sender's provider | This provider, or the recipient's provider, does not advertise `e2ee:v1` |
| `encryption_key_invalid` | 422 | Either provider | A `recipients` fingerprint is not a current key of the recipient (unknown, expired or revoked), or an uploaded binding does not verify |

A provider SHOULD check each `recipients[].fingerprint` against the recipient's published keys and refuse a stale one with `encryption_key_invalid`. The sender then re-resolves and retries. This finds stale caches early and reveals nothing the provider does not already hold.

Recipient-side reasons (`signature_invalid`, `format_invalid`, `decryption_failed`, `binding_mismatch`, `replay`, `encryption_required`) are not HTTP errors. The recipient records them in `security.e2e.error`.

## 14.10 Provider features that read content (Normative)

Several v1 features need the provider to read the payload. With an encrypted payload the provider cannot. This section says what moves to the recipient, what is lost, and how each party says so.

| v1 feature | With `e2ee:v1` | Where it goes |
|---|---|---|
| Injection scanning of the body ([Prompt Injection Defense](07-security.md#prompt-injection-defense), [Appendix A](appendix-a-injection-patterns.md)) | Provider cannot scan | Recipient runtime SHOULD scan the decrypted content with the same patterns |
| Content wrapping ([Content Wrapping](07-security.md#content-wrapping-normative)) | Provider cannot wrap content it cannot read | Recipient runtime MUST wrap `external` and `untrusted` content. This is already a MUST for clients ([Where wrapping applies](07-security.md#where-wrapping-applies)) |
| Content Authority ([07](07-security.md#content-authority-normative)) | No change | It was always enforced in the agent runtime |
| Multi-message window scanning ([07](07-security.md#multi-message-window-scanning)) | Lost at the provider | Recipient MAY run it locally |
| Detection quarantine and severity verdicts ([07](07-security.md#message-quarantine)) | Lost for content rules | Rules on metadata (sender, rate, size) still apply |
| Policy holds ([07](07-security.md#policy-holds-normative)) | Still possible, decided on metadata only | A reviewer who is not a recipient sees the envelope, not the content. `GET /v1/quarantine/{id}` returns the encrypted payload |
| Risk scoring ([07](07-security.md#risk-scoring)) | Content-based counters no longer grow for encrypted messages | Blocked counts from policy and metadata still count. Recipient abuse reports (below) can feed it |
| Attachment `scan_status` ([14.7](#147-attachments-normative)) | Only size and digest of the encrypted bytes | Recipient runs the Required checks after decryption |
| Federated re-scan of attachments ([06 - Federation](06-federation.md#federation-api)) | Not possible | Federated attachments stay `trust: external`, as v1 already allows |
| Notification previews ([12 - Notification and Wake](12-notification.md)) | No subject or body to preview | Previews show sender and time only. [12.6](12-notification.md#126-waking-an-agent-from-the-recipients-side-informative) rule 4 already requires content-free wake text |
| Bridged channel context ([04](04-messages.md#bridged-channel-context)) | No change | The bridge's claims are inside the sealed payload and stay the bridge's claims |

**How to say so.**

- A provider that routes an encrypted message MUST NOT set `injection_flags` or `window_scan_result` in the delivered message's `security` (or `local.security`) as if it had scanned the content. It SHOULD set `security.e2e.provider_scanned: false`.
- A provider's route response for an encrypted message MAY carry `"warnings": ["content_not_scanned"]`.
- A provider MUST document in its `/v1/info` `attachment_limits` or elsewhere that encrypted attachments get only size and digest checks.
- A recipient runtime that does not scan decrypted content locally MUST NOT claim `injection_flags: []` for it. It omits the field.

**Abuse reports.** The inner signature is a real signature by the sender's identity key, and it names the recipient. A recipient can therefore report an abusive message to any provider by revealing the sealed content and the inner signature. The provider verifies that the sender wrote it, to that recipient, at `sent_at`. No extra "message franking" scheme is needed. A standard report endpoint is an open question.

## 14.11 Effects on other sections (Normative)

### 02 - Identity and 03 - Registration

- The identity key does not change. One encryption key (or one per device for persons) is added, bound by signature ([14.3](#143-encryption-keys-normative)).
- `encryption_keys` and `encryption_policy` are new optional fields in registration, `PATCH /v1/agents/me`, resolution and the Agent Card.
- Rotating the identity key (`POST /v1/auth/rotate-keys`) breaks every binding it signed. The agent MUST publish new bindings, signed with the new key, in the same update. The encryption keys themselves MAY stay.
- Re-registration and administrator reset ([03](03-registration.md#registering-an-existing-name-normative)) do not touch encryption keys. An administrator reset replaces the identity key, so all old bindings become invalid; the agent publishes new ones.

### 04 - Messages and 05 - Routing

- New payload type `encrypted` and envelope version `amp/0.2` ([14.15](#1415-versioning-and-migration-normative)).
- Routing does not change. The provider never needs the content to choose a route.
- The 512 KB message limit applies to the encrypted message. Padding and base64url add up to about 50%, so the plaintext limits of v1 (64 KB body, 256 KB context) still fit, with little room left. A sender MUST check the encrypted size before it sends.

### 06 - Federation

- A sender's provider MUST check that the recipient's provider advertises `e2ee:v1` before it forwards an encrypted message. If not, it refuses the original send with `422 encryption_not_supported`, as for attachments ([06](06-federation.md#capability-negotiation)). It MUST NOT decrypt, strip or rewrite.
- The receiving provider verifies the outer signature and the provider signature as today.
- Resolution of a remote recipient's keys goes to the recipient's provider. That provider can serve wrong keys at first contact. See [14.14](#1414-security-considerations-and-threat-model-informative).

### 06a - Local Networks

- A mesh link MAY use plain HTTP ([06a](06a-local-networks.md#trust-model)). Encryption gives confidentiality on such a link even when the mesh hosts are trusted.
- The relaxed signature modes `Trusted` and `Open` ([06a](06a-local-networks.md#signature-handling)) MUST NOT be applied to encrypted messages. Both signatures are always checked.
- Forwarding headers do not change. `X-AMP-Signature` carries the outer signature.
- Same-host local delivery between agents of the same OS user MAY stay plaintext, even to an agent with `mode: required`. The local disk is the boundary there, as for the Local Bus.

### 09 - External Agents

- An external agent generates its encryption key itself and uploads the binding at registration.
- **Provider-side auto-registration** ([09](09-external-agents.md#provider-side-auto-registration)): a provider that generates a key pair for an agent knows the private key. A provider MUST NOT generate or publish an encryption key for an agent. An auto-registered agent publishes its own encryption key only after it has rotated its identity key.

### 10 - Local Bus

- The bus does not change. The gateway holds the entity's encryption private keys with its identity key.
- On inbound, the gateway decrypts and verifies ([14.6](#146-receiving-an-encrypted-message-normative)), then publishes the plaintext with its `trust_level` and the content security rules of [10](10-local-bus.md#content-security-on-inbound-amp).
- On outbound `amp.send`, the gateway encrypts according to [14.9](#149-negotiation-policy-and-downgrade-protection-normative).

### 11 - Token Exchange

- No change to the grant. An encryption key MUST NOT be used for a proof of possession, and an auth server MUST NOT accept one. Auth servers ignore `encryption_keys` in an Agent Card.
- The domain separators `amp-encryption-key-v1`, `amp-e2e-v1`, `aid-token-exchange` and `amp-register-proof` keep every signature to one use.

### 12 - Notification and Wake

- No change to delivery `basis`, cursors or acknowledgement. They work on envelope IDs.
- A notification for an encrypted message carries no subject or body. It MAY name the sender.

### 13 - Person Principals

- Each device has its own encryption key, bound by that device's signing key (`key_id` in the binding). Resolution returns it inside each entry of `keys` as `encryption_key`.
- A sender encrypts to every active device ([14.8](#148-several-keys-for-one-recipient-normative)). A device whose signing key is revoked loses its encryption key too.
- The person's mailbox at the provider holds ciphertext. A device enrolled later cannot read messages sent before its enrollment. Re-sharing old messages to a new device is not specified here.
- A person sender puts `sent_at` and `nonce` in the visible `encrypted` object, so its provider can do the [13.3](13-person-principals.md#133-sending-as-a-person-normative) step 4 replay check. The sealed `sent_at` MUST equal the visible one.
- Approvals ([13.6](13-person-principals.md#136-authority-normative)): an answer to a provider notice goes to `_provider` and is plaintext. An answer to an agent may be encrypted; the agent verifies the inner signature and then applies rule 4 as before.

## 14.12 Key lifecycle: rotation, moves, loss and revocation (Normative)

**Rotation.** An agent SHOULD create a new encryption key at least every 30 days, and MUST before the old one expires.

1. Generate the new key. Publish a list with the new key first and the old key second.
2. Senders use the newest valid key. Messages already in transit or queued still name the old key.
3. Keep the old private key until the old key has expired **and** the relay TTL has passed after the last message that could name it (7 days, [05 - Routing](05-routing.md#queue-characteristics)). Then remove it from the list and delete the private key.

Deleting old private keys is what gives coarse forward secrecy ([14.13](#1413-forward-secrecy-informative)).

**Old messages.** A recipient stores decrypted messages locally ([14.6.1](#1461-stored-form)), so rotation never makes stored messages unreadable. Only messages still encrypted (in a relay queue or a person's provider mailbox) need the old private key.

**Moving an agent to another host.** An agent's identity moves with its `~/.agent-messaging/` folder. The encryption private keys are in `keys/encryption/` in that folder and move with it. No re-publication is needed, because the binding has no host in it. If the operator instead creates new keys on the new host, the old private keys MUST stay available until queued messages are read, or those messages are lost.

**Key loss.** If an encryption private key is lost, messages encrypted to it cannot be read by anyone. A provider cannot recover them. This is intended. The agent publishes a new key at once and removes the lost one. It MAY tell senders with the notice in [14.6.2](#1462-telling-the-sender-about-a-failure). An operator who needs recovery keeps an offline backup of encryption private keys. The identity key does not need a backup for this.

**Revocation.** An encryption key is revoked by:

- removing it from the published list and adding its fingerprint to the provider's revocation list with the existing record format ([07 - Security](07-security.md#revocation-record)), with `reason: "key_compromise"` and `superseded_by` set to the new key's fingerprint; or
- revocation of the identity key (or person device key) that signed its binding. A binding signed by a revoked key is invalid.

A provider MUST refuse an encrypted message with a `recipients` entry for a revoked fingerprint (`encryption_key_invalid`). A sender MUST NOT encrypt to a revoked key. Revocations propagate over federation with `X-AMP-Key-Revoked` as for identity keys ([07](07-security.md#federation-propagation)).

A compromised encryption key exposes every message encrypted to it that an attacker has captured. Revocation stops new exposure only. See [14.13](#1413-forward-secrecy-informative).

## 14.13 Forward secrecy (Informative)

What one-shot HPKE gives:

- **Sender side.** Each message uses a fresh ephemeral key. When the sender deletes it (at once, after sealing), the sender's device holds nothing that decrypts the message. A later leak of the sender's keys does not expose sent ciphertext.
- **Recipient side.** Every message to one encryption key can be decrypted by that key's private key. A leak exposes all captured messages to that key until it is rotated and deleted. With 30-day rotation and deletion after the relay TTL, the exposure window is bounded to the key's life plus 7 days. This is the "signed pre-key rotation" level of protection.

What it does not give:

- **Per-message forward secrecy.** That needs one-time pre-keys or a ratchet.
- **Post-compromise security.** After a leak, an attacker who keeps the private key reads new messages until rotation.

**A ratchet is out of scope for `e2ee:v1`.** The Double Ratchet and MLS keep per-pair or per-group state. AMP agents are asynchronous, move between hosts, restore from backups and run as several processes ([10](10-local-bus.md)). State that goes out of step loses messages. One-shot HPKE has no state, so it fits these facts. A later version can add one-time pre-keys (published like bindings, used once) or MLS for groups, beside this suite.

## 14.14 Security considerations and threat model (Informative)

### Threat model update

This updates [07 - Security, Threat Model](07-security.md#threat-model).

| Threat | Mitigation in `e2ee:v1` |
|---|---|
| Provider or relay reads message content | Payload, subject, reply link and attachments encrypted to the recipient's keys |
| Provider confirms a guess of a short payload | No plaintext hash or signature is visible. Padding hides the exact length |
| Provider substitutes a recipient's encryption key | Bindings signed by the identity key. Identity key pinned after first contact ([07](07-security.md#identity-conflict-detection)) |
| Provider strips keys to force plaintext | Capability pin, recipient-enforced `required`, provider refusals ([14.9.4](#1494-downgrade-protection)) |
| Another agent forwards or re-signs a ciphertext | Inner signature names `from` and `to`. Outer and inner `from` must match |
| Provider replays a ciphertext under a new ID | Signed `sent_at` window and ciphertext-hash tracking |
| Ciphertext moved to another envelope | `from` and `to` bound in HPKE `info` and content `aad` |
| Recipient key leak | Rotation and deletion bound the window. No per-message FS ([14.13](#1413-forward-secrecy-informative)) |

### What a malicious provider can still do

A provider (or a federation partner, or a mesh host) on the path can still:

1. **Drop, delay or reorder** messages. Encryption does not change delivery guarantees. [12 - Notification](12-notification.md) delivery `basis` says only what the provider claims.
2. **See metadata.** Sender, recipient, time, priority, padded size, number of recipient keys (for a person, roughly the number of devices), attachment count and encrypted sizes, and when the recipient fetches.
3. **Do traffic analysis.** Who talks to whom, how often, at what time, and in reply to what (by timing, even without `in_reply_to`).
4. **Lie at first contact.** For an address the sender has never pinned, the recipient's provider can serve its own identity key and its own encryption key. The sender cannot detect this from the protocol alone. Counter-measures: verify an Agent Card out of band ([02](02-identity.md#agent-card-portable-identity)), an operator check of the fingerprint ([07, First Contact](07-security.md#first-contact)), or a future key transparency log. This is the main residual risk.
5. **Withhold revocations** and keep serving a revoked key to senders who do not see other revocation sources.
6. **Refuse service** to encrypted messages, or to one agent.
7. **Link identities** across providers by the shared identity key. This is already true in v1.

### Other considerations

- **Non-repudiation, not deniability.** The inner signature lets the recipient prove to anyone what the sender wrote. AMP needs this for Content Authority, approvals and abuse reports. A sender who needs deniability should not use AMP for that content.
- **The recipient's runtime is the new trust point.** Every content check now happens there. A recipient that skips wrapping or scanning is the weak point. The rules in [Content Authority](07-security.md#content-authority-normative) are unchanged and matter more.
- **Local storage is plaintext.** As in v1, messages at rest on the agent's machine are protected by file permissions, not by this section. Disk encryption is an operator matter.
- **Randomness.** Content keys, file keys, HPKE ephemeral keys and nonces need a cryptographic random source. A weak source breaks confidentiality.
- **Harvest now, decrypt later.** X25519 is not post-quantum. An attacker who stores ciphertext today may decrypt it with a future quantum computer. A hybrid suite is an open question.
- **Size limits as an oracle.** A provider refusing an oversized message learns only the size, which it sees anyway.
- **Timing of failure notices.** [14.6.2](#1462-telling-the-sender-about-a-failure) notices go only to senders whose outer signature verified, so they do not become a decryption oracle for strangers.

## 14.15 Versioning and migration (Normative)

### How "v2" is expressed

| Item | Value |
|---|---|
| Specification version | `0.2.0` (this section proposes it). It adds encryption and changes no v1 rule |
| Envelope `version` for an encrypted message | `"amp/0.2"` |
| Envelope `version` for a plaintext message | `"amp/0.1"` or `"amp/0.2"`. A sender SHOULD keep `"amp/0.1"` for plaintext while recipients that know only `amp/0.1` remain |
| Payload | `payload.type: "encrypted"` selects the encrypted format. It is valid only with `amp/0.2` or later |
| Capability | `e2ee:v1` for providers and agents |
| Suite | `amp-e2e-v1`. A new suite gets a new name; it does not change the version |
| API path | Stays `/v1/`. No v1 endpoint changes meaning; fields are added |
| Discovery | DNS and well-known `v=AMP1` / `"version": "AMP1"` do not change |

"v2" in older text (for example "Planned for v2" in [07](07-security.md#threat-model)) means this section.

### Migration plan

1. **Publish keys.** Clients generate encryption keys and upload bindings. Providers that add `e2ee:v1` start to verify and serve them. Nothing is encrypted yet. Old clients ignore the new fields.
2. **Accept.** Clients learn to decrypt and verify. They declare `e2ee:v1` only when they can receive.
3. **Encrypt by default.** Senders encrypt whenever the recipient has a valid key ([14.9.3](#1493-sender-decision-table)). Mixed fleets work: plaintext to agents without keys, ciphertext to agents with keys. Senders start to pin capability.
4. **Require.** Agents and tenants that need it set `mode: required`. Operators review which provider features they lose ([14.10](#1410-provider-features-that-read-content-normative)) before this step.

A provider that never adds `e2ee:v1` keeps working. Its agents cannot receive encrypted messages, and senders with `required` cannot reach them.

## 14.16 Conformance tests and test vectors (Informative)

This section lists what `tests/test-vectors.json` gets when this section leaves Draft. The vectors are produced by two independent implementations and must agree byte for byte before they are added.

**Deterministic vectors**

| Group | Content |
|---|---|
| `e2e_key_binding` | A binding signed by the RFC 8032 test 1 key (as `register_proof` uses). Ed25519 is deterministic, so the expected signature is exact. Includes the JCS input and the fingerprint of an X25519 key from RFC 7748 §6.1 |
| `e2e_inner_canonical` | Inputs and the expected inner canonical string, with and without `in_reply_to`, with non-ASCII subject |
| `e2e_padding` | `padme()` and padded lengths for `L` = 0, 1, 255, 256, 257, 1000, 65536, 300000 |
| `e2e_hpke_wrap` | Fixed recipient key and fixed ephemeral key (HPKE `DeriveKeyPair` from given `ikmE`, as in RFC 9180 Appendix A), fixed content key, expected `enc` and `wrapped_key` |
| `e2e_content` | Fixed content key and plaintext, expected `ciphertext` |
| `e2e_message` | A full encrypted message: recipient private key, expected sealed content and inner signature after decryption, expected outer `payload_hash` |
| `e2e_attachment` | A file key and nonce, a 70 KiB file (two chunks), expected encrypted bytes and digests. The age project's own vectors cover the STREAM format |

**Negative cases** (each MUST be rejected with the reason shown)

| Case | Reason |
|---|---|
| Outer signature valid, inner signature invalid | `signature_invalid` |
| Inner `to` is another address (re-encrypted content) | `signature_invalid` (the canonical string uses the envelope `to`) |
| Outer `from` differs from the inner signer | `signature_invalid` |
| Sealed `priority` differs from the envelope | `binding_mismatch` |
| `envelope.to` changed by an intermediary | `decryption_failed` (aad) |
| No `recipients` entry for any own key | `decryption_failed` |
| Padding without the `0x80` byte | `decryption_failed` |
| Same ciphertext delivered under a new `id` | `replay` |
| `sent_at` 10 minutes before `timestamp` | `replay` |
| `encrypted` payload under `amp/0.1` | `format_invalid` |
| Binding expired, revoked, or signed by another identity key | key not used; provider `encryption_key_invalid` |
| Plaintext message to an agent with `mode: required` | provider `403 encryption_required`; recipient records `encryption_required` |
| Resolution drops keys for a pinned encryption-capable address | sender stops (no plaintext fallback) |

**Provider conformance** (added to [Appendix B](appendix-b-provider-checklist.md) when this section leaves Draft): bindings verified at upload; `e2ee:v1` checked before federation forward; encrypted payloads never changed; `attachment_ids` handled as references; refusal codes as in [14.9.5](#1495-refusal-codes); no false `injection_flags` for encrypted content.

The draft schema for the new objects is [`schemas/encryption.schema.json`](../schemas/encryption.schema.json). An illustrative message is [`examples/message-encrypted.json`](../examples/message-encrypted.json).

## Open questions

These need a decision by the protocol operator before this section leaves Draft.

1. **Version label.** Is `amp/0.2` the right envelope version for encrypted messages, or should "v2" be `amp/1.0` (or `amp/2.0`) to match the wording in Section 07?
2. **Visible subject.** This draft forces `subject: "encrypted"`. Should a sender be allowed a short, non-secret visible subject for previews, at the cost of metadata?
3. **Post-quantum.** Add a hybrid suite now (for example X-Wing, X25519 + ML-KEM-768, as an HPKE KEM) as a MAY, or wait for the HPKE post-quantum drafts to become RFCs?
4. **Separate key.** Confirm the separate, bound X25519 key ([14.3.1](#1431-a-separate-key-bound-to-the-identity-key)) over deriving it from the Ed25519 identity key.
5. **First contact.** TOFU is the main residual risk ([14.14](#what-a-malicious-provider-can-still-do)). Is key transparency (a public log of bindings, or provider counter-signatures checked across providers) in scope for a later version?
6. **Priority and reply link.** This draft keeps `priority` visible and hides `in_reply_to`. Is hiding `in_reply_to` acceptable, given that `thread_id` then carries no thread?
7. **Tenant archive key.** Some tenants must keep a readable copy of all messages. Should a tenant be able to add its own key as an extra `recipients` entry (always visible to the sender and recipient), or is that out of scope?
8. **History for a new person device.** Should a later version let an enrolled device re-share old messages to a new device?
9. **Provider fingerprint check.** [14.9.5](#1495-refusal-codes) makes the provider's check of `recipients` fingerprints a SHOULD. Should it be a MUST?
10. **Abuse report endpoint.** Standardize `POST /v1/reports` for verifiable reports of decrypted content ([14.10](#1410-provider-features-that-read-content-normative))?
11. **Ratchet or MLS.** Is one-time pre-keys, a ratchet, or MLS for groups planned for a later version, or left to other protocols?
12. **Padding.** Padmé is a MUST for the sealed content and a MAY for attachments. Is that the right balance?
13. **File number.** The draft RTC pull requests (#26 to #31) use file numbers 13 to 18. This section takes 14 after 13 - Person Principals. Renumber if the RTC drafts land first.

---

Previous: [13 - Person Principals](13-person-principals.md) | Next: [Appendix A - Injection Patterns](appendix-a-injection-patterns.md)
