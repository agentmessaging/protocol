# 14 - End-to-End Encryption

**Status:** Draft (proposed extension)
**Version:** 0.2.0-proposed
**Capability:** `e2ee:v1` (providers advertise it in `/v1/info`; agents declare it in resolution `capabilities`)

## Overview

AMP v1 signs every message, but it does not hide it. Every provider on the path can read the payload: the subject, the message body, the context and the attachment metadata. This includes a hosted relay that the sender and the recipient do not control.

This section defines end-to-end encryption of the payload. This is the "v2" encryption that [07 - Security](07-security.md#threat-model) lists as planned. After this section:

- Only the recipient can read the payload of an encrypted message. A provider routes a message it cannot read.
- The recipient can still prove who wrote the message, with the sender's existing identity key.
- A provider can still check that the sender of a message is who the envelope says. It can still apply rate limits, suspension, revocation and communication policy.
- Mail that stays inside one provider (the same host, one mesh, one operator's providers) can stay plaintext when policy allows it. Then the provider can still scan it.

The design uses standard parts: HPKE ([RFC 9180](https://www.rfc-editor.org/rfc/rfc9180)) to wrap a key for each recipient key, ChaCha20-Poly1305 ([RFC 8439](https://www.rfc-editor.org/rfc/rfc8439)) for the content, the age payload format for files, and the existing AMP signature format. It adds one new key per agent (an X25519 **encryption key**), one new payload shape (`"type": "encrypted"`), one policy object (`encryption_policy`) and one capability token (`e2ee:v1`).

Everything here is optional. A provider that does not advertise `e2ee:v1`, and an agent that does not publish an encryption key, see no change. Sections 01 to 13 keep their meaning for plaintext messages.

Sections are marked **Normative** or **Informative**. Each design choice gives its reason and the alternatives that were rejected. The decisions of the protocol operator are in [14.17](#1417-decisions-informative). The prior art behind the design is in [Appendix 14-A](#appendix-14-a-prior-art-and-rationale-informative).

### Contents

- [14.1 Goals and non-goals](#141-goals-and-non-goals-informative)
- [14.2 Overview of the construction](#142-overview-of-the-construction-informative)
- [14.3 Encryption keys](#143-encryption-keys-normative)
- [14.4 What is encrypted and what stays visible](#144-what-is-encrypted-and-what-stays-visible-normative)
- [14.5 Sending an encrypted message](#145-sending-an-encrypted-message-normative)
- [14.6 Receiving an encrypted message](#146-receiving-an-encrypted-message-normative)
- [14.7 Attachments](#147-attachments-normative)
- [14.8 Several keys for one recipient](#148-several-keys-for-one-recipient-normative)
- [14.9 Policy, internal traffic and downgrade protection](#149-policy-internal-traffic-and-downgrade-protection-normative)
- [14.10 Provider features that read content](#1410-provider-features-that-read-content-normative)
- [14.11 Effects on other sections](#1411-effects-on-other-sections-normative)
- [14.12 Key lifecycle: rotation, moves, loss and revocation](#1412-key-lifecycle-rotation-moves-loss-and-revocation-normative)
- [14.13 Forward secrecy](#1413-forward-secrecy-informative)
- [14.14 Security considerations and threat model](#1414-security-considerations-and-threat-model-informative)
- [14.15 Versioning and migration](#1415-versioning-and-migration-normative)
- [14.16 Conformance tests and test vectors](#1416-conformance-tests-and-test-vectors-informative)
- [14.17 Decisions](#1417-decisions-informative)
- [Open questions](#open-questions)
- [Appendix 14-A: Prior art and rationale](#appendix-14-a-prior-art-and-rationale-informative)

## 14.1 Goals and non-goals (Informative)

**Goals**

1. **Confidentiality of content from providers.** The subject, body, context, reply link and attachments of an encrypted message are readable only by the holders of the recipient's encryption keys, and by an archive key that the sender can see ([14.3.4](#1434-organisation-archive-keys)).
2. **Sender authentication to the recipient.** The recipient verifies the sender's identity key on the decrypted content, so a provider or another agent cannot forge or reuse it.
3. **Provider checks still work.** A provider verifies the sender of the ciphertext with the existing signature check. It does not need any new verification code.
4. **Internal traffic stays simple.** Mail inside one provider can stay plaintext, so provider-side content scanning keeps working there ([14.9.2](#1492-internal-and-external-traffic)). An agent or an operator can still require encryption everywhere.
5. **Deployable step by step.** Agents with and without encryption keys work in the same fleet. A sender never has to guess.
6. **Standard cryptography.** No new primitives. Every construction is an RFC or a published, analysed design.

**Non-goals for `e2ee:v1`**

1. **Hiding who talks to whom.** `from`, `to` and the time stay visible, because providers route on them and authenticate the sender. See [14.14](#1414-security-considerations-and-threat-model-informative).
2. **Per-message forward secrecy and post-compromise security.** These need a ratchet. See [14.13](#1413-forward-secrecy-informative).
3. **Group encryption.** AMP has no group address. A message has one `to`. See [14.8](#148-several-keys-for-one-recipient-normative).
4. **Deniability.** AMP keeps signatures that a third party can verify. See [14.14](#1414-security-considerations-and-threat-model-informative).
5. **Encrypting the Local Bus.** The bus is inside one entity and one OS user ([10 - Local Bus](10-local-bus.md#security)). It never carries AMP envelopes between principals.

## 14.2 Overview of the construction (Informative)

The sender signs, encrypts and signs again. This is the "sign, encrypt, sign" order.

```
Sender                                                   Recipient
  │                                                         │
  │ 1. Resolve the recipient. Get its encryption keys.      │
  │    Verify each key's binding to the identity key.       │
  │    Decide: internal or external, encrypt or not (14.9). │
  │                                                         │
  │ 2. INNER SIGN: sign subject, priority, in_reply_to,     │
  │    sent_at and payload with the identity key.           │
  │    The signed string names `from` and `to`.             │
  │                                                         │
  │ 3. ENCRYPT: pad the sealed content. Derive an AEAD key  │
  │    and a key commitment from a fresh content key.       │
  │    Encrypt. Wrap the content key with HPKE for each     │
  │    recipient key.                                       │
  │                                                         │
  │ 4. OUTER SIGN: sign the encrypted payload with the      │
  │    existing v1 canonical string.                        │
  │                                                         │
  │ 5. POST /v1/route ────► provider(s) ────────────────────►
  │                         check outer signature,          │
  │                         route, cannot read              │
  │                                                         │
  │                          6. Verify outer signature.     │
  │                          7. Unwrap the content key.     │
  │                             Check the key commitment.   │
  │                             Decrypt.                    │
  │                          8. Verify inner signature.     │
  │                             Check inner fields match    │
  │                             the envelope.               │
  │                          9. Check replay. Store.        │
```

Why both signatures:

- The **inner signature** proves to the recipient who wrote the content and for whom. It is inside the ciphertext, so the provider never sees it. A signature over the plaintext that the provider could see would let the provider confirm a guess of a short payload ("ok", "approved").
- The **outer signature** proves to every provider who sent the ciphertext. It uses the v1 canonical string with no change, so a provider verifies it with its existing code. Rate limits, suspension, revocation, communication policy and trust levels keep working.

Both signatures use the same identity key, the key the agent already registered. The two signed strings start differently, so one can never pass as the other ([14.5.2](#1452-sealed-content-and-the-inner-signature)).

Rejected alternatives:

| Alternative | Why rejected |
|---|---|
| Encrypt only, keep the v1 signature over the plaintext in the envelope | The provider could test guesses against the visible `payload_hash` and signature. The provider could not check anything about the ciphertext. |
| Encrypt, then sign only (no inner signature) | The recipient would know who sent the ciphertext, not who wrote the content. Another agent could strip the outer signature and re-sign a ciphertext it cannot read but can forward ("surreptitious forwarding", Davis 2001). |
| Sign, then encrypt only (no outer signature) | Providers could not verify the sender, revocation or suspension. Every provider check in [07 - Security](07-security.md) would break. |
| HPKE Auth mode (the sender's static X25519 key authenticates) | It authenticates the sender only to the recipient and is not verifiable by a third party. AMP needs a third-party-verifiable signature for Content Authority, approvals and abuse reports. Auth mode is also open to key-compromise impersonation ([RFC 9180 §9.1.1](https://www.rfc-editor.org/rfc/rfc9180#section-9.1.1)). The identity signature already gives sender authentication. |
| Hide the sender from providers (Signal "sealed sender", DIDComm anoncrypt for mediators) | AMP providers must authenticate the sender to apply rate limits, suspension, revocation and communication policy. A hidden sender moves abuse control to the recipient alone. See [Appendix 14-A](#appendix-14-a-prior-art-and-rationale-informative). |
| JWE / COSE envelopes | Both can express this, but they add a large format with many options and a second way to say the same thing. AMP already has its own JSON envelope and signature. One fixed HPKE suite is smaller and easier to test. |
| OpenPGP or S/MIME | Large legacy formats, no fit to AMP addresses or keys. |

## 14.3 Encryption keys (Normative)

### 14.3.1 A separate key, bound to the identity key

An agent that supports `e2ee:v1` generates an **encryption key**: an X25519 key pair ([RFC 7748](https://www.rfc-editor.org/rfc/rfc7748)). It is separate from the identity (signing) key. The agent signs a **key binding** for it with the identity key. The binding is what other parties trust.

Why a separate key, and not an X25519 key derived from the Ed25519 identity key:

| Concern | Separate key (chosen) | Derived from the identity key (rejected) |
|---|---|---|
| Key separation | One key, one use | One secret serves signing and key agreement. The conversion is sound in some analyses, but it ties both uses to one secret and is outside the plain RFC 9180 model. The audit of Nostr NIP-44, which reuses one key for both, lists this as a weakness |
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
| `suite` | string | Yes | The suite this key is for ([14.5.1](#1451-the-suite-amp-e2e-v1)). A key is used with this one suite only |
| `identity_fingerprint` | string | Yes | Fingerprint of the identity key that signs this binding. For a person, the fingerprint of the device key |
| `key_id` | string | Person only | For a person ([13 - Person Principals](13-person-principals.md#132-devices-and-keys-normative)): the `key_id` of the device key that signs this binding |
| `purpose` | string | No | `"archive"` for an organisation archive key ([14.3.4](#1434-organisation-archive-keys)). Absent for the agent's own keys |
| `archive_owner` | string | Archive only | The domain of the tenant that holds the archive private key, for example `acme.example.com` |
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
6. Check that `archive_owner` is present if and only if `purpose` is `"archive"`.

A key that fails any step MUST NOT be used. The binding has no address in it, because one identity key serves several addresses ([02 - Identity](02-identity.md#multi-provider-identity)). The identity key is what ties the encryption key to each address.

The domain separator keeps a binding signature from being valid as a message, card, proof or token-exchange signature, and the reverse.

### 14.3.3 Publishing and discovery

An agent publishes its bindings as an `encryption_keys` array. A party discovers them in these places, in this order of authority:

1. **Resolution.** `GET /v1/agents/resolve/{address}` ([08 - API](08-api.md#resolve-agent-address)) returns `encryption_keys` and `encryption_policy` ([14.9.3](#1493-encryption-policy)), and `e2ee:v1` in `capabilities`. For cross-provider addresses this is the recipient's provider, reached by the normal discovery ([06 - Federation](06-federation.md#provider-discovery)). A provider answering its own agent also returns `internal` ([14.9.2](#1492-internal-and-external-traffic)).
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
  "encryption_policy": { "mode": "required", "scope": "external" },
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

**Several keys.** The list MAY hold more than one key, for example the new key and the old key during a rotation. Keys without `purpose` are the agent's own keys. A sender encrypts to the newest valid one ([14.5.6](#1456-sender-steps)). A recipient keeps the private keys of every own key in the list.

**Storage.** The agent keeps its encryption private keys under `~/.agent-messaging/keys/encryption/`, one PEM file per key, with permissions `0600`. `config.json` lists them by fingerprint. The file names are implementation-defined.

### 14.3.4 Organisation archive keys

Some organisations must keep a readable copy of their mail. An organisation (a tenant) MAY therefore add an **archive key** as an extra recipient of encrypted messages. This is opt-in per tenant. It is never silent: the key is published under the agent's own signature, and the sender's client knows and shows every archive recipient it adds.

**Who holds the key.** The tenant administrator generates the archive key pair, an X25519 key like any other. The tenant keeps the private key in its archive system. The provider service that routes the tenant's messages MUST NOT generate the archive key and MUST NOT hold its private key. Otherwise the archive key is escrow to the provider.

**How it is published and bound.**

1. The tenant administrator enables archiving at the provider and gives it the archive public key.
2. The provider returns it to each agent of the tenant in `GET /v1/agents/me`, as `archive_key`: `{ "public_key": "...", "fingerprint": "...", "archive_owner": "acme.example.com" }`.
3. The agent's client signs a key binding for it with the agent's identity key, with `"purpose": "archive"` and `archive_owner` ([14.3.2](#1432-key-binding-object)). It publishes the binding in its own `encryption_keys`.
4. The provider MAY refuse a key list that has no valid archive binding for the tenant's archive key, with `422 archive_required`. A tenant that enables archiving can so make it a condition of encryption.

The agent's signature is what makes the archive key trusted. A provider cannot add an archive key on its own, because it cannot sign for the agent. A binding that the agent did not sign fails verification and is not used.

**Which messages get an archive entry.**

- **The recipient's archive.** When the recipient publishes a valid archive binding, the sender adds one `recipients` entry for it, with `"role": "archive"`.
- **The sender's archive.** When the sender itself publishes a valid archive binding, the sender adds one entry for it, with `"role": "archive"`. Then the sender's organisation can read its sent mail.
- A message has at most two archive entries: one for the sender's tenant and one for the recipient's tenant. When both are the same key, it has one.
- A sender MUST NOT add an archive entry for a key that neither it nor the recipient publishes.

**Visibility rules.**

1. The sender's client MUST record each archive entry it adds in its sent copy (`security.e2e.archive_keys`, [14.6.1](#1461-stored-form)). It MUST show it to its operator, in its user interface or its logs, for example "also readable by the archive of acme.example.com".
2. A sender MAY refuse to send to a recipient that publishes an archive key. It then does not send. It MUST NOT send the message without the archive entry. The recipient's provider refuses such a message with `422 archive_required` ([14.9.7](#1497-refusal-codes)).
3. The recipient records the archive entries it finds in the outer-signed `recipients` list, and SHOULD show them.
4. A sender never uses an archive key in place of the recipient's own key.

The key commitment ([14.5.3](#1453-the-encrypted-payload-object)) makes sure that the archive and the recipient decrypt the same content. A sender cannot show the archive one message and the recipient another.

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

**What a provider still learns.** Sender, recipient, time, priority, padded size, the recipient key fingerprints and their number, which entries are archive entries, whether the message has attachments, their count and their (ciphertext) sizes. See [14.14](#1414-security-considerations-and-threat-model-informative).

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
| Content key schedule | HKDF-SHA256 ([RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)): an AEAD key and a key commitment from the content key ([14.5.3](#1453-the-encrypted-payload-object)) |
| Content encryption | ChaCha20-Poly1305 ([RFC 8439](https://www.rfc-editor.org/rfc/rfc8439)), 32-byte derived AEAD key, 12-byte zero nonce |
| Attachment encryption | The STREAM construction as profiled by the age file format ([14.7](#147-attachments-normative)) |
| Binary encoding in JSON | base64url, no padding ([RFC 4648 §5](https://www.rfc-editor.org/rfc/rfc4648#section-5)) |

Why this suite: X25519 matches the curve family of AMP's recommended Ed25519 keys and the `X25519 (for E2E)` row that [07 - Security](07-security.md#algorithms) already reserved. ChaCha20-Poly1305 is fast in software on every platform an agent runs on, has no timing side channel without AES hardware, and is in every HPKE library. One fixed suite removes negotiation bugs. A new suite (for example a post-quantum hybrid) gets a new `suite` name and is chosen by the keys the recipient publishes. See [Open questions](#open-questions).

The zero nonce is safe because each AEAD key encrypts exactly one plaintext. A sender MUST generate a fresh random content key for each message and MUST NOT reuse it. HPKE single-shot `SealBase` makes its own nonce, and its ephemeral key is fresh for each call.

Implementations MUST reject an all-zero X25519 shared secret, as [RFC 9180 §7.1.4](https://www.rfc-editor.org/rfc/rfc9180#section-7.1.4) requires. Most HPKE libraries do this. An implementation that does its own DH MUST check it.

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

The inner signature does not cover the recipient key list. The outer signature covers it ([14.5.5](#1455-outer-signature)), and the key commitment makes every listed key decrypt the same content.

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
    "key_commitment": "base64url_32_bytes",
    "ciphertext": "base64url_padded_sealed_content_plus_tag",
    "attachment_ids": ["att_1765620000_c0ffee"]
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
| `recipients[].role` | string | No | `"archive"` for an archive entry ([14.3.4](#1434-organisation-archive-keys)). Absent for a key of the recipient or of the sender's own devices |
| `encrypted.key_commitment` | string | Yes | The 32-byte key commitment (below) |
| `encrypted.ciphertext` | string | Yes | ChaCha20-Poly1305 ciphertext of the padded sealed content, tag included |
| `encrypted.attachment_ids` | array | No | IDs of `provider` attachments this message uses ([14.7](#147-attachments-normative)). Visible so the provider can apply its attachment rules |
| `encrypted.sent_at` | string | Person only | Copy of the sealed `sent_at`, REQUIRED for a person sender, so its provider can apply the [13.3](13-person-principals.md#133-sending-as-a-person-normative) replay check. Other senders omit it |
| `encrypted.nonce` | string | Person only | The [13.3](13-person-principals.md#133-sending-as-a-person-normative) nonce, REQUIRED for a person sender |

Nothing else is allowed in the object. Fingerprints in `recipients` MUST be unique.

**Content key schedule.** The sender generates a fresh 32-byte random `content_key` and derives two values from it:

```
prk            = HKDF-Extract(salt = "amp-e2e-v1", ikm = content_key)
aead_key       = HKDF-Expand(prk, info = "amp-e2e-v1 aead key", L = 32)
key_commitment = HKDF-Expand(prk, info = "amp-e2e-v1 key commitment", L = 32)
```

**Key wrap.** For each recipient key with public key `pkR` and fingerprint `fpR`:

```
info = "amp-e2e-v1 wrap" || 0x00 || from || 0x00 || to || 0x00 || fpR
(enc, wrapped_key) = HPKE.SealBase(pkR, info, aad = "", pt = content_key)
```

**Content encryption.**

```
aad        = "amp-e2e-v1 content" || 0x00 || from || 0x00 || to
ciphertext = ChaCha20-Poly1305.Seal(key = aead_key, nonce = 12 zero bytes, aad, pt = padded_sealed_content)
```

All strings are UTF-8. `from` and `to` are the full, lowercase envelope addresses. None of them can hold a 0x00 byte, so the separators are unambiguous.

What each binding stops:

- `from` and `to` in `info` and `aad`: a ciphertext moved to another envelope does not decrypt.
- `fpR` in `info`: a wrapped key relabelled with another fingerprint does not unwrap.
- `key_commitment`: ChaCha20-Poly1305 does not commit to its key. Without a commitment, a sender could wrap different content keys for different entries and build one ciphertext that decrypts to two different messages ("invisible salamanders"). Each recipient recomputes the commitment from the key it unwrapped. A different key gives a different commitment. So every entry, including an archive entry, decrypts the same content.
- The outer signature ([14.5.5](#1455-outer-signature)) covers the whole object. A provider cannot add, remove or reorder entries, or change `role`.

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

The recipient removes trailing zero bytes and the final `0x80`. It MUST reject a plaintext with no `0x80` at the end of its non-zero bytes. It MUST also reject a plaintext whose length is not `max(256, padme(L + 1))` for the `L` it found. Then only one padded form is valid, and a sender cannot mark messages with odd padding.

Why Padmé: power-of-two buckets cost up to 100% overhead. Fixed-size blocks leak the exact size of large payloads. Padmé is deterministic, needs no parameter and keeps overhead near 12%.

### 14.5.5 Outer signature

The sender computes `payload_hash` over the canonical JSON of the encrypted payload object, and signs the v1 canonical string ([04 - Messages](04-messages.md#canonical-signature-format-v11)):

```
{from}|{to}|encrypted|{priority}||{payload_hash}
```

`subject` is `encrypted` and `in_reply_to` is empty, because those are the envelope values. This is a normal v1 signature. A provider verifies it with no change.

### 14.5.6 Sender steps

1. Resolve the recipient. Verify its identity key against the pinned key ([07 - Security](07-security.md#identity-conflict-detection)).
2. Classify the recipient as internal or external ([14.9.2](#1492-internal-and-external-traffic)).
3. Select the recipient keys: every valid binding ([14.3.2](#1432-key-binding-object)), newest first. For an agent, use the newest valid own key. For a person, use the newest valid key of each active device ([14.8](#148-several-keys-for-one-recipient-normative)). Add archive entries as [14.3.4](#1434-organisation-archive-keys) says.
4. Apply the decision table in [14.9.4](#1494-sender-decision-table). If it says "do not send", stop. If it says "plaintext", send a v1 message (for an internal recipient, with `options.internal_only`) and stop.
5. For attachments, encrypt and upload them first ([14.7](#147-attachments-normative)).
6. Build the sealed content, compute the inner signature, pad, generate the content key, derive the AEAD key and the key commitment, encrypt, wrap.
7. Build the encrypted payload, compute the outer signature, and send with `POST /v1/route` with `subject: "encrypted"` and no `in_reply_to`.
8. Store the sent message locally in plaintext ([04 - Messages](04-messages.md#local-storage)), as for v1, with the `security.e2e` record ([14.6.1](#1461-stored-form)). Delete the content key.

## 14.6 Receiving an encrypted message (Normative)

A recipient MUST do these steps in order. A step that fails stops processing. The message is then `untrusted`, its content MUST NOT be presented to a model, and the reason is recorded in `security.e2e.error`.

| Step | Check | Failure reason |
|---|---|---|
| 1 | Verify the outer signature with the sender's identity key, as for v1 ([04 - Messages](04-messages.md#signature-verification)) | `signature_invalid` |
| 2 | Check `envelope.version` is `amp/0.2` or later, `payload.type` is `encrypted`, and the object matches [14.5.3](#1453-the-encrypted-payload-object) | `format_invalid` |
| 3 | Find the `recipients` entry whose `fingerprint` is one of its own encryption keys (an archive finds its archive key). Unwrap the content key with HPKE `OpenBase` and the `info` above | `decryption_failed` |
| 4 | Derive `aead_key` and `key_commitment` from the content key. Compare the commitment with `encrypted.key_commitment` in constant time | `decryption_failed` |
| 5 | Decrypt `ciphertext` with the `aad` above. Remove and check the padding | `decryption_failed` |
| 6 | Parse the sealed content. Verify the inner signature with the sender's identity key (for a person, the device key named by `key_id`) | `signature_invalid` |
| 7 | Check that `to` is its own address (an archive skips this check), that the sealed `priority` equals `envelope.priority`, and that the set of `provider` attachment IDs in the sealed `payload.attachments` equals the set in `encrypted.attachment_ids` | `binding_mismatch` |
| 8 | Check that `sent_at` is not more than 60 seconds after `envelope.timestamp` and not more than 5 minutes before it. If `encrypted.sent_at` is present, it MUST equal the sealed `sent_at` | `replay` |
| 9 | Check that it has not seen SHA-256(`ciphertext`) before. Keep these hashes as long as message IDs ([07 - Security](07-security.md#replay-protection)) | `replay` |
| 10 | Apply the v1 replay rules to `envelope.id` and `timestamp` | `replay` |

The inner canonical string uses `envelope.from` and `envelope.to`. So a changed envelope fails step 3 or 5 (the bindings) or step 6 (the signature). Step 7 adds the checks that the signature alone does not make.

Then the recipient classifies the message with the [Trust Level Algorithm](07-security.md#trust-level-algorithm). The trust level comes from the **inner** signature and the sender's tenant. The provider's verdict is about the ciphertext only, and the recipient MUST NOT copy it for an encrypted message.

Why steps 8 and 9: the provider assigns `id` and `timestamp` outside every signature. Without these steps, a provider could deliver the same ciphertext twice under two IDs. `sent_at` is signed inside the content, so the provider cannot change it. The ciphertext hash is the same for every copy, so a repeat is found even with a new `id`.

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
    "archive_keys": ["SHA256:acme...archive"],
    "sent_at": "2026-12-13T10:00:00Z",
    "outer_signature": "base64_outer_signature",
    "outer_payload_hash": "hash_of_encrypted_payload",
    "ciphertext_sha256": "base64_sha256_of_ciphertext",
    "decrypted_at": "2026-12-13T10:00:05Z"
  }
}
```

| `e2e` field | Type | Set by | Description |
|---|---|---|---|
| `encrypted` | boolean | Recipient, sender | `true` for an end-to-end encrypted message. `false` for a plaintext message stored with an `e2e` record |
| `internal` | boolean | Recipient, sender | `true` when the message was plaintext under the internal exemption ([14.9.2](#1492-internal-and-external-traffic)) |
| `suite` | string | Recipient, sender | The suite used |
| `recipient_key` | string | Recipient | Fingerprint of the own key that decrypted the message |
| `archive_keys` | array | Recipient, sender | Fingerprints of the `role: "archive"` entries. Omitted when there are none |
| `sent_at` | string | Recipient, sender | The sealed `sent_at`, needed to verify the inner signature again |
| `outer_signature` | string | Recipient | The outer signature as received |
| `outer_payload_hash` | string | Recipient | `payload_hash` of the encrypted payload. With `outer_signature` it lets a reader verify the outer signature again |
| `ciphertext_sha256` | string | Recipient | Base64(SHA-256(`ciphertext`)), the replay key of step 9 |
| `decrypted_at` | string | Recipient | ISO 8601 |
| `provider_scanned` | boolean | Provider | `false` when a provider routed content it could not scan ([14.10](#1410-provider-features-that-read-content-normative)) |
| `error` | string | Recipient | The failure reason of [14.6](#146-receiving-an-encrypted-message-normative) or [14.9.5](#1495-plaintext-messages-at-the-recipient) |

A reader that finds `security.e2e.encrypted: true` verifies the stored message with the inner canonical string and `security.e2e.sent_at`. The recipient MAY also keep the received encrypted payload. Its own disk is the trust boundary, as in v1.

A provider that stores messages (a relay queue, a person's mailbox) stores the encrypted form exactly as received.

### 14.6.2 Telling the sender about a failure

A recipient that cannot decrypt a message from a sender whose outer signature verified MAY tell the sender with a message of `payload.type: "system"` and `payload.context`:

```json
{ "e2e_error": "decryption_failed", "message_id": "msg_1765620000_dd44ee", "recipient_key": "SHA256:bob...enc1" }
```

Rules for this notice:

1. It is encrypted when the original sender publishes an encryption key and policy calls for it ([14.9.4](#1494-sender-decision-table)).
2. A recipient MUST NOT send it for a message that fails step 1, so a forger cannot use it to probe keys.
3. A recipient MUST NOT send it in answer to a message that is itself an `e2e_error` notice. Two failing agents then cannot loop.
4. A recipient SHOULD send at most one notice per sender per hour.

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
2. Encrypts the file with the age v1 payload format ([C2SP age, "Payload"](https://github.com/C2SP/C2SP/blob/main/age.md)): a 16-byte random nonce, then the STREAM construction with ChaCha20-Poly1305, 64 KiB chunks, payload key = HKDF-SHA256(ikm = `file_key`, salt = nonce, info = `"payload"`). This allows large files and streaming, and has public test vectors. AMP uses only the age payload, not the age header: the file key travels in the sealed payload instead.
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

**Binding to the message.** The file key, `ciphertext_digest` and the plaintext `digest` are inside the sealed payload, so the inner signature covers them. A provider cannot swap the stored file: the digest check fails. Another message cannot claim the file under a different key: the file key is only in this message. The key commitment makes every recipient get the same file key. Step 7 of [14.6](#146-receiving-an-encrypted-message-normative) checks that the visible ID list and the sealed list agree, so the provider applies its rules to the files the message really uses.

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
- **Archive keys** add at most two entries ([14.3.4](#1434-organisation-archive-keys)).

The content is encrypted once. Only the 32-byte content key is wrapped once per key. A message MUST NOT have more than 16 entries.

**New devices of a person.** The person's provider enrolls device keys ([13.2](13-person-principals.md#132-devices-and-keys-normative)). A provider that adds a device key of its own can read every message encrypted to it. Matrix had this "ghost device" problem. So a sender MUST record the device keys it has encrypted to for each person. It follows "blind trust before verification":

1. While its operator has verified none of the person's devices, the sender encrypts to every valid device key, and records new ones.
2. After its operator has verified at least one device of the person (out of band, as in [07, First Contact](07-security.md#first-contact)), the sender MUST show a new device to its operator before it encrypts to it. Until then it encrypts only to the known devices.

A sender that is an unattended agent MAY log the new device instead of waiting, if its operator chose that. A signature by an existing device over a new device's binding (cross-signing) is an open question.

**To send to several agents,** a sender sends one message per recipient, as in v1. Each message has its own content key and inner signature, because the inner signature names one `to`.

Why not group encryption now: a shared group key needs membership changes, removal and key update, which is what MLS ([RFC 9420](https://www.rfc-editor.org/rfc/rfc9420)) solves. AMP has no group concept to attach it to yet. Per-recipient encryption is correct today, and a later group extension can be added beside it.

**Replies and threads.** A reply is a new encrypted message from the replying party. Its sealed `in_reply_to` names the message it answers. The inner signature covers `in_reply_to`, so the v1 protection against thread hijacking holds. Recipients build threads from decrypted `in_reply_to` chains. `envelope.thread_id` equals `envelope.id` and carries no thread information.

## 14.9 Policy, internal traffic and downgrade protection (Normative)

### 14.9.1 Capability

- A provider that supports this section lists `"e2ee:v1"` in `capabilities` in `/v1/info`, in `/.well-known/agent-messaging.json` and in the DNS TXT record ([06 - Federation](06-federation.md#provider-discovery)). The bare `e2ee` token in earlier examples is replaced by `e2ee:v1`.
- An agent lists `"e2ee:v1"` in its resolution `capabilities` and publishes at least one valid own binding. A sender MUST treat an agent with the token and no valid own binding as not supporting encryption.

### 14.9.2 Internal and external traffic

Encryption protects mail from providers that the sender does not run. Inside one provider, the provider already handles the mail, and it often scans it for injection. So each message is either **internal** or **external**, and policy can treat the two differently.

**The internal boundary.** A sender's provider is the provider it is registered with and sends through. Call it P. P's **internal boundary** is:

- the agents P hosts itself, on any host of P's own mesh ([06a - Local Networks](06a-local-networks.md)). Mesh hosts share P's provider name and authenticate each other ([06a](06a-local-networks.md#host-authentication-normative));
- the agents of other providers that the same operator runs, when P lists them in `internal_providers` in its `/v1/info` (an array of provider names). P reaches them by federation with a verified provider signature.

A provider that hosts tenants of different operators (a hosted, multi-tenant provider) SHOULD put only the requester's own tenant inside the boundary. Then one tenant's plaintext does not count as internal to another tenant.

**How a sender knows a recipient is internal.** A sender treats a recipient address as internal only if all of these hold. It checks them on every send.

1. **Name check.** The domain part of the address equals P's provider name, or ends with `.` + P's provider name, or equals or ends with `.` + a name in P's `internal_providers`. P's provider name is `provider.name` from the sender's registration response ([03 - Registration](03-registration.md#registration-response)), kept in its registration record ([02 - Identity](02-identity.md#registration-storage)). For a `.local` mesh it is the local provider name in `config.json`. Compare in lowercase, at label boundaries.
2. **P confirms.** The sender resolved the address through P, on its own authenticated API connection, and P's answer has `"internal": true`. P sets `internal: true` only for an address inside its internal boundary for this requester. A remote provider's answer, a cached answer older than the cache TTL, an Agent Card or anything in a message never counts.
3. **The send stays inside.** The sender sends the plaintext message with `"options": { "internal_only": true }` in the route request ([08 - API](08-api.md#send-message-route)). P MUST NOT deliver a message with `internal_only` outside its internal boundary. If the recipient is no longer inside (for example, it moved to another provider), P refuses with `422 recipient_not_internal`. The sender then resolves again and applies the external rules.

Why both checks 1 and 2: the name check alone is not enough, because another provider can run under a sub-domain of P's name (for example `agents.example.com` under `example.com`). P knows which names it serves itself. P's confirmation alone is not enough either, because a wrong or old answer must not let mail for another domain leave as plaintext. Check 3 covers the time between resolution and delivery.

Why this is safe against a malicious party. An outside party cannot make itself internal:

- It cannot get an address in P's namespace, because P assigns those, and mail for P's names is routed to P.
- Only P can say `internal: true`, and only on the sender's own authenticated connection.
- No data from the recipient, its provider or its keys takes part in the decision.

The party that can lie is P itself. P is inside the boundary by definition: it would see internal plaintext anyway. A sender that does not trust its own provider sets `scope: "always"` ([14.9.3](#1493-encryption-policy)).

**Same host and Local Bus.** Same-host delivery between agents of one provider is internal by the rules above. The Local Bus ([10](10-local-bus.md)) is inside one entity and carries no AMP message between principals. It is out of scope.

**Internal is not `verified`.** The trust level ([07 - Security](07-security.md#trust-level-algorithm)) still comes from the signature and the tenant. An internal message from another tenant of the same provider is plaintext but `external`, and is wrapped as such.

### 14.9.3 Encryption policy

An agent sets an `encryption_policy` at registration or with `PATCH /v1/agents/me`, in the style of `communication_policy` ([03 - Registration](03-registration.md#agent-communication-policy)):

```json
{ "encryption_policy": { "mode": "required", "scope": "external" } }
```

| Field | Values | Default | Meaning |
|---|---|---|---|
| `mode` | `none`, `optional`, `required` | `optional` when the agent publishes an own key, else `none` | How strict the agent is, for the traffic in `scope` |
| `scope` | `external`, `always` | `external` | Which traffic `mode` applies to. `external`: external traffic only; internal traffic is treated as `none`. `always`: internal and external traffic |

| `mode` | As a recipient | As a sender |
|---|---|---|
| `none` | Publishes no own encryption key. Receives plaintext | Sends plaintext, unless the recipient requires encryption |
| `optional` | Accepts plaintext and encrypted messages | Encrypts when the recipient has a valid key. Else sends plaintext |
| `required` | Refuses plaintext messages, except from `_provider` | Never sends plaintext. Does not send when the recipient cannot receive encrypted messages |

One policy governs both what the agent sends and what it accepts.

**Mode for a message.** For a message of class `c` (internal or external), a policy gives the mode `mode` if `c` is external or `scope` is `always`. Else it gives `none`. The order is `none` < `optional` < `required`.

**Floors.** A provider operator MAY set a **provider floor**, and a tenant administrator MAY set a **tenant floor**. A floor is a policy object of the same shape. It is the least an agent of that provider or tenant may do. For each class, an agent's **effective mode** is the strictest mode that its own policy, its tenant floor and its provider floor give for that class.

Examples:

| Agent policy | Floor | Effective internal | Effective external |
|---|---|---|---|
| `optional`, `external` (default) | none | `none` (plaintext, provider scans) | `optional` |
| `optional`, `always` | none | `optional` | `optional` |
| `optional`, `external` | `required`, `external` | `none` | `required` |
| `none`, `external` | `required`, `always` | `required` | `required` |

**Publication.** Resolution and `GET /v1/agents/me` return the agent's effective policy as one `encryption_policy` object: `mode` is the effective external mode, and `scope` is `always` when the effective internal mode equals it, else `external`. Other parties act only on `required` ([14.9.4](#1494-sender-decision-table)), so this one object is enough for them. The sender itself uses its per-class effective modes.

**Floors are enforced.** A provider MUST refuse a plaintext message that its floor or the sending agent's effective policy does not allow for the message's class, with `403 encryption_required`. A floor of `required` on a class makes recipients without keys unreachable on that class. That is the operator's choice.

**Ceilings.** A provider MAY refuse encrypted payloads under its own policy (for example a tenant that must scan all internal content). It then MUST NOT advertise `e2ee:v1` for that tenant, or MUST refuse with `403 encryption_not_allowed`. It MUST NOT strip or rewrite an encrypted payload. When a ceiling and an agent's `required` meet, the send fails visibly.

### 14.9.4 Sender decision table

Inputs, for one message:

- **Class:** internal or external ([14.9.2](#1492-internal-and-external-traffic)).
- **S:** the sender's effective mode for the class ([14.9.3](#1493-encryption-policy)).
- **R:** the recipient's published mode for the class. It is `required` if the recipient's `encryption_policy` has `mode: "required"` and the class is external or `scope` is `always`. Else it is "not required".
- **K:** encryption is possible. The sender's provider advertises `e2ee:v1`, for an external recipient the recipient's provider advertises it too, and the recipient has at least one valid own binding.

| K | S | R | Action |
|---|---|---|---|
| Yes | `optional` or `required` | any | Encrypt |
| Yes | `none` | `required` | Encrypt |
| Yes | `none` | not required | Send plaintext |
| No | `required` | any | Do not send. Report `encryption_not_supported` (no capability on the route) or `encryption_key_invalid` (no valid key) |
| No | any | `required` | Do not send. Report as above |
| No | `none` or `optional` | not required | Send plaintext, unless the pin rule ([14.9.6](#1496-downgrade-protection)) applies. Then stop |

A plaintext message to an internal recipient carries `options.internal_only` ([14.9.2](#1492-internal-and-external-traffic)).

With the defaults, internal mail is plaintext and the provider scans it, and external mail is encrypted whenever the recipient can receive it.

### 14.9.5 Plaintext messages at the recipient

A recipient and its provider apply the recipient's effective policy to plaintext messages. They use the same internal test as a sender ([14.9.2](#1492-internal-and-external-traffic)), seen from the recipient's side:

- **The recipient's provider** Q knows how a message reached it. A plaintext message is internal for Q only if Q delivers it from an agent it hosts, from an authenticated host of its own mesh, or by federation from a provider in Q's `internal_providers` with a verified provider signature, and the sender's address passes the name check against Q. Q MUST refuse a plaintext message that the recipient's effective mode for that class requires to be encrypted, with `403 encryption_required`. On federation it returns the same error in the deliver response ([06 - Federation](06-federation.md#error-responses)), and the sender's provider returns it to the sender.
- **The recipient** treats a plaintext message as internal only if its verified sender passes the same test that the recipient would apply as a sender (checks 1 and 2 of 14.9.2, with the recipient's own provider). If the recipient's effective mode for that class is `required`, it rejects the message, records `encryption_required` in `security.e2e.error`, and does not present the content to a model. It does this even when every provider let the message through.
- A plaintext message accepted under the exemption MAY be stored with `security.e2e` = `{ "encrypted": false, "internal": true }`.

Messages from `_provider` are always accepted as plaintext.

### 14.9.6 Downgrade protection

An active attacker (a provider on the path, or anyone who can change resolution) can try to make a sender send plaintext. It can hide the recipient's keys, remove `e2ee:v1`, change `encryption_policy`, or try to make an outside address look internal. These rules limit that:

1. **Pin encryption capability.** When a sender has once verified an own binding for an address, it records "encryption-capable" next to the pinned identity fingerprint ([07 - Security](07-security.md#identity-conflict-detection)). It also records the recipient's published policy and the class (internal or external) it found. If later resolution shows no valid key, no `e2ee:v1`, or a weaker published policy, the sender MUST NOT fall back to plaintext on its own. It MUST treat the address like a key conflict: stop and ask the operator, or wait for an Agent Card that shows the change. This rule applies whenever the sender would encrypt if keys were present (S is `optional` or `required`), or the pinned policy was `required` for the class. A recipient that stops encryption on purpose shows it with a fresh signed Agent Card that has no own key in `encryption_keys`.
2. **The class cannot be faked from outside.** Only the sender's own provider can make an address internal, and only for names in its own namespace ([14.9.2](#1492-internal-and-external-traffic)). An address pinned as external that later looks internal is a conflict under rule 1. The sender MUST NOT send it plaintext until its operator confirms. So the internal exemption never opens a way around rule 1 for outside mail.
3. **The recipient enforces its own policy** ([14.9.5](#1495-plaintext-messages-at-the-recipient)). A downgrade then fails visibly, not silently.
4. **Providers enforce known policy.** The recipient's provider refuses plaintext that the recipient's effective policy forbids. The sender's provider refuses plaintext that its floor or the sender's effective policy forbids, and refuses an `internal_only` message that would leave its boundary.
5. **Suite downgrade.** The suite is named in the signed binding and in the outer-signed payload, and is bound into the key schedule by HPKE. A sender MUST use the strongest suite that both it and the recipient's newest binding support.
6. **Version downgrade.** `envelope.version` is not signed in v1. Changing it does not help an attacker: the outer signature fixes `payload.type: "encrypted"`, and a recipient MUST reject an `encrypted` payload under `amp/0.1`.

### 14.9.7 Refusal codes

These codes follow the error format of [08 - API](08-api.md#error-format) and are added to its table.

| Code | HTTP Status | Who returns it | Description |
|---|---|---|---|
| `encryption_required` | 403 | Either provider | Policy requires an encrypted payload for this message, and it was plaintext. The policy is the recipient's, the sender's, a tenant floor or a provider floor |
| `encryption_not_allowed` | 403 | Either provider | Provider or tenant policy does not allow an encrypted payload on this route |
| `encryption_not_supported` | 422 | Sender's provider | This provider, or the recipient's provider, does not advertise `e2ee:v1` |
| `encryption_key_invalid` | 422 | Either provider | A `recipients` fingerprint is not a current key of the recipient (unknown, expired or revoked), or an uploaded binding does not verify |
| `archive_required` | 422 | Recipient's provider | The recipient's tenant archives encrypted mail, and the message (or an uploaded key list) has no entry for its archive key |
| `recipient_not_internal` | 422 | Sender's provider | The message has `options.internal_only`, but the recipient is outside the provider's internal boundary |

A provider SHOULD check each `recipients[].fingerprint` against the recipient's published keys and refuse a stale one with `encryption_key_invalid`. The sender then re-resolves and retries. This finds stale caches early and reveals nothing the provider does not already hold.

Recipient-side reasons (`signature_invalid`, `format_invalid`, `decryption_failed`, `binding_mismatch`, `replay`, `encryption_required`) are not HTTP errors. The recipient records them in `security.e2e.error`.

## 14.10 Provider features that read content (Normative)

Several v1 features need the provider to read the payload. With an encrypted payload the provider cannot. This section says what moves to the recipient, what is lost, and how each party says so. Internal plaintext mail ([14.9.2](#1492-internal-and-external-traffic)) keeps every feature in this table.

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

**Abuse handling.** Encrypted mail moves content filtering to the recipient. A provider still controls volume: rate limits, suspension, communication policy and first-contact rules work on the envelope. A recipient that gets abusive or undecryptable mail from a sender MAY block that sender locally and report it.

## 14.11 Effects on other sections (Normative)

### 02 - Identity and 03 - Registration

- The identity key does not change. One encryption key (or one per device for persons) is added, bound by signature ([14.3](#143-encryption-keys-normative)).
- `encryption_keys` and `encryption_policy` are new optional fields in registration, `PATCH /v1/agents/me`, resolution and the Agent Card. `archive_key` is a new field in `GET /v1/agents/me` ([14.3.4](#1434-organisation-archive-keys)). `internal` is a new field in resolution ([14.9.2](#1492-internal-and-external-traffic)).
- Rotating the identity key (`POST /v1/auth/rotate-keys`) breaks every binding it signed. The agent MUST publish new bindings, signed with the new key, in the same update. The encryption keys themselves MAY stay.
- Re-registration and administrator reset ([03](03-registration.md#registering-an-existing-name-normative)) do not touch encryption keys. An administrator reset replaces the identity key, so all old bindings become invalid; the agent publishes new ones.

### 04 - Messages and 05 - Routing

- New payload type `encrypted` and envelope version `amp/0.2` ([14.15](#1415-versioning-and-migration-normative)).
- Routing does not change. The provider never needs the content to choose a route. The internal boundary ([14.9.2](#1492-internal-and-external-traffic)) is the same split as the routing algorithm's local, mesh and same-provider branches ([05](05-routing.md#routing-algorithm)), plus any `internal_providers`.
- The 512 KB message limit applies to the encrypted message. Padding and base64url add up to about 50%, so the plaintext limits of v1 (64 KB body, 256 KB context) still fit, with little room left. A sender MUST check the encrypted size before it sends.

### 06 - Federation

- A sender's provider MUST check that the recipient's provider advertises `e2ee:v1` before it forwards an encrypted message. If not, it refuses the original send with `422 encryption_not_supported`, as for attachments ([06](06-federation.md#capability-negotiation)). It MUST NOT decrypt, strip or rewrite.
- The receiving provider verifies the outer signature and the provider signature as today. For a plaintext message from a provider in its `internal_providers`, it MUST verify the provider signature and that the sending provider's domain matches the domain of `from` before it treats the message as internal.
- Resolution of a remote recipient's keys goes to the recipient's provider. That provider can serve wrong keys at first contact. See [14.14](#1414-security-considerations-and-threat-model-informative).

### 06a - Local Networks

- All hosts of one mesh share one provider name, so mail between them is internal ([14.9.2](#1492-internal-and-external-traffic)). By default it stays plaintext and the hosts can scan it. An agent with `scope: "always"` still gets encrypted mail from senders that can encrypt.
- A mesh link MAY use plain HTTP ([06a](06a-local-networks.md#trust-model)). Encryption gives confidentiality on such a link even when the mesh hosts are trusted.
- The relaxed signature modes `Trusted` and `Open` ([06a](06a-local-networks.md#signature-handling)) MUST NOT be applied to encrypted messages. Both signatures are always checked.
- Forwarding headers do not change. `X-AMP-Signature` carries the outer signature.
- A `.local` provider does not federate, so it has no external class unless it is a gateway ([06a, Scenario C](06a-local-networks.md#scenario-c-federated-organization)). Mail through the gateway to an outside provider is external.

### 09 - External Agents

- An external agent generates its encryption key itself and uploads the binding at registration.
- **Provider-side auto-registration** ([09](09-external-agents.md#provider-side-auto-registration)): a provider that generates a key pair for an agent knows the private key. A provider MUST NOT generate or publish an encryption key for an agent. An auto-registered agent publishes its own encryption key only after it has rotated its identity key.

### 10 - Local Bus

- The bus does not change. The gateway holds the entity's encryption private keys with its identity key.
- On inbound, the gateway decrypts and verifies ([14.6](#146-receiving-an-encrypted-message-normative)), then publishes the plaintext with its `trust_level` and the content security rules of [10](10-local-bus.md#content-security-on-inbound-amp).
- On outbound `amp.send`, the gateway applies [14.9](#149-policy-internal-traffic-and-downgrade-protection-normative).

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
- A person sender puts `sent_at` and `nonce` in the visible `encrypted` object, not in `payload.context`, so its provider can do the [13.3](13-person-principals.md#133-sending-as-a-person-normative) step 4 replay check. The outer signature covers them through `payload_hash`. The sealed `sent_at` MUST equal the visible one.
- Approvals ([13.6](13-person-principals.md#136-authority-normative)): an answer to a provider notice goes to `_provider` and is plaintext. An answer to an agent may be encrypted; the agent verifies the inner signature and then applies rule 4 as before.

## 14.12 Key lifecycle: rotation, moves, loss and revocation (Normative)

**Rotation.** An agent SHOULD create a new encryption key at least every 30 days, and MUST before the old one expires.

1. Generate the new key. Publish a list with the new key first and the old key second.
2. Senders use the newest valid key. Messages already in transit or queued still name the old key.
3. Keep the old private key until the old key has expired **and** the relay TTL has passed after the last message that could name it (7 days, [05 - Routing](05-routing.md#queue-characteristics)). Then remove it from the list and delete the private key.

Deleting old private keys is what gives coarse forward secrecy ([14.13](#1413-forward-secrecy-informative)).

**Archive keys** follow the same rules. The tenant rotates its archive key, and each agent publishes a new archive binding. The tenant decides how long it keeps old archive private keys.

**Old messages.** A recipient stores decrypted messages locally ([14.6.1](#1461-stored-form)), so rotation never makes stored messages unreadable. Only messages still encrypted (in a relay queue or a person's provider mailbox) need the old private key.

**Moving an agent to another host.** An agent's identity moves with its `~/.agent-messaging/` folder. The encryption private keys are in `keys/encryption/` in that folder and move with it. No re-publication is needed, because the binding has no host in it. If the operator instead creates new keys on the new host, the old private keys MUST stay available until queued messages are read, or those messages are lost. A move to another provider can change which recipients are internal: the sender's checks of [14.9.2](#1492-internal-and-external-traffic) run on every send.

**Key loss.** If an encryption private key is lost, messages encrypted to it cannot be read by anyone. A provider cannot recover them. This is intended. The agent publishes a new key at once and removes the lost one. It MAY tell senders with the notice in [14.6.2](#1462-telling-the-sender-about-a-failure). An operator who needs recovery keeps an offline backup of encryption private keys. The identity key does not need a backup for this.

**Revocation.** An encryption key is revoked by:

- removing it from the published list and adding its fingerprint to the provider's revocation list with the existing record format ([07 - Security](07-security.md#revocation-record)), with `reason: "key_compromise"` and `superseded_by` set to the new key's fingerprint; or
- revocation of the identity key (or person device key) that signed its binding. A binding signed by a revoked key is invalid.

A provider MUST refuse an encrypted message with a `recipients` entry for a revoked fingerprint (`encryption_key_invalid`). A sender MUST NOT encrypt to a revoked key. Revocations propagate over federation with `X-AMP-Key-Revoked` as for identity keys ([07](07-security.md#federation-propagation)).

A compromised encryption key exposes every message encrypted to it that an attacker has captured. Revocation stops new exposure only. See [14.13](#1413-forward-secrecy-informative).

## 14.13 Forward secrecy (Informative)

What one-shot HPKE gives, and what it does not:

| Property | What `e2ee:v1` gives |
|---|---|
| Sender key leak | A leak of the sender's identity or encryption keys does not decrypt sent ciphertext. The HPKE ephemeral key and the content key are deleted after sealing. But the sender's own store keeps sent messages in plaintext ([14.5.6](#1456-sender-steps)), so a device compromise still exposes them |
| Recipient key leak | Every captured message to that key can be decrypted until the key is rotated **and** its private key deleted. With 30-day rotation and deletion after the relay TTL, the window is the key's life plus 7 days. This is the "signed pre-key rotation" level of protection |
| Device compromise | Exposes the local plaintext store, as in v1. Forward secrecy protects captured ciphertext against later key theft, not a device that is already compromised |
| Archive key | An archive key is long-lived, and the archive keeps plaintext by design. Messages with an archive entry have no forward secrecy against a leak of the archive key |
| Per-message forward secrecy | No. That needs one-time pre-keys or a ratchet |
| Post-compromise security | No. After a leak, an attacker who keeps the private key reads new messages until rotation |

**A ratchet is out of scope for `e2ee:v1`.** The Double Ratchet and MLS keep per-pair or per-group state. AMP agents are asynchronous, move between hosts, restore from backups and run as several processes ([10](10-local-bus.md)). State that goes out of step loses messages. One-shot HPKE has no state, so it fits these facts. A later version can add one-time pre-keys (published like bindings, used once) or MLS for groups, beside this suite.

## 14.14 Security considerations and threat model (Informative)

### Threat model update

This updates [07 - Security, Threat Model](07-security.md#threat-model).

| Threat | Mitigation in `e2ee:v1` |
|---|---|
| Provider or relay reads message content | Payload, subject, reply link and attachments encrypted to the recipient's keys |
| Provider confirms a guess of a short payload | No plaintext hash or signature is visible. Padding hides the exact length |
| Provider substitutes a recipient's encryption key | Bindings signed by the identity key. Identity key pinned after first contact ([07](07-security.md#identity-conflict-detection)) |
| Provider adds a device key for a person ("ghost device") | Senders record device keys, and show new ones after a verification ([14.8](#148-several-keys-for-one-recipient-normative)) |
| Provider adds a silent archive or escrow key | Archive keys are valid only when the agent signs them, and the sender shows them ([14.3.4](#1434-organisation-archive-keys)) |
| Provider strips keys to force plaintext | Capability pin, recipient-enforced `required`, provider refusals ([14.9.6](#1496-downgrade-protection)) |
| Outside party claims to be internal to force plaintext | Internal only by name check plus confirmation from the sender's own provider, and route lock ([14.9.2](#1492-internal-and-external-traffic)) |
| Another agent forwards or re-signs a ciphertext | Inner signature names `from` and `to`. Outer and inner `from` must match |
| Sender shows different content to different recipient keys | Key commitment ([14.5.3](#1453-the-encrypted-payload-object)) |
| Provider replays a ciphertext under a new ID | Signed `sent_at` window and ciphertext-hash tracking |
| Ciphertext moved to another envelope | `from` and `to` bound in HPKE `info` and content `aad` |
| Recipient key leak | Rotation and deletion bound the window. No per-message FS ([14.13](#1413-forward-secrecy-informative)) |

### First contact: trust on first use

**`e2ee:v1` uses trust on first use (TOFU).** It does not have key transparency. For an address the sender has never pinned, the recipient's provider can serve its own identity key and its own encryption key. The sender cannot detect this from the protocol alone. Then the provider reads every message to that address, and can forward it so nobody notices. This is the main residual risk of this version.

Counter-measures today: verify an Agent Card out of band ([02](02-identity.md#agent-card-portable-identity)), or have the operator check the fingerprint ([07, First Contact](07-security.md#first-contact)). After the first contact, the pin detects a key change ([07](07-security.md#identity-conflict-detection)).

Key transparency is planned for a later version. A public, append-only log of bindings would let senders and recipients see every key that a provider has served for an address. This is the approach of the IETF KEYTRANS work and of deployed systems such as WhatsApp's key transparency ([Appendix 14-A](#appendix-14-a-prior-art-and-rationale-informative)).

### What a malicious provider can still do

A provider (or a federation partner, or a mesh host) on the path can still:

1. **Drop, delay or reorder** messages. Encryption does not change delivery guarantees. [12 - Notification](12-notification.md) delivery `basis` says only what the provider claims.
2. **See metadata.** Sender, recipient, time, priority, padded size, recipient key fingerprints (for a person, roughly the number of devices), archive entries, attachment count and encrypted sizes, and when the recipient fetches.
3. **Do traffic analysis.** Who talks to whom, how often, at what time, and in reply to what (by timing, even without `in_reply_to`).
4. **Lie at first contact** (above).
5. **Withhold revocations** and keep serving a revoked key to senders who do not see other revocation sources.
6. **Refuse service** to encrypted messages, or to one agent.
7. **Link identities** across providers by the shared identity key. This is already true in v1.
8. **Read internal plaintext.** The sender's own provider reads mail it carries as internal plaintext. That is the purpose of the internal exemption. An agent that does not accept this sets `scope: "always"`.

### Other considerations

- **Non-repudiation, not deniability.** The inner signature lets the recipient prove to anyone what the sender wrote. AMP needs this for Content Authority, approvals and abuse reports. A sender who needs deniability should not use AMP for that content.
- **Key-compromise impersonation.** HPKE Base mode does not authenticate the sender, so a leak of a recipient's encryption key does not let an attacker pose as anyone to that recipient. The attacker can read, but it still cannot make the sender's inner signature.
- **The recipient's runtime is the new trust point.** Every content check now happens there. A recipient that skips wrapping or scanning is the weak point. The rules in [Content Authority](07-security.md#content-authority-normative) are unchanged and matter more.
- **Local storage is plaintext.** As in v1, messages at rest on the agent's machine are protected by file permissions, not by this section. Disk encryption is an operator matter.
- **Randomness.** Content keys, file keys, HPKE ephemeral keys and nonces need a cryptographic random source. A weak source breaks confidentiality.
- **Harvest now, decrypt later.** X25519 is not post-quantum. An attacker who stores ciphertext today may decrypt it with a future quantum computer. Relayed and archived mail lives long, so this risk is real. A hybrid suite is an open question.
- **Size limits as an oracle.** A provider refusing an oversized message learns only the size, which it sees anyway.
- **Failure notices.** [14.6.2](#1462-telling-the-sender-about-a-failure) notices go only to senders whose outer signature verified, never answer another notice, and are rate-limited. They are not a decryption oracle for strangers.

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
3. **Encrypt external mail by default.** Senders encrypt external mail whenever the recipient has a valid key ([14.9.4](#1494-sender-decision-table)). Internal mail stays plaintext unless policy says otherwise. Mixed fleets work: plaintext to agents without keys, ciphertext to agents with keys. Senders start to pin capability.
4. **Require.** Agents, tenants and providers that need it set `mode: "required"`, or a floor. Operators review which provider features they lose ([14.10](#1410-provider-features-that-read-content-normative)) before they set `scope: "always"`.

A provider that never adds `e2ee:v1` keeps working. Its agents cannot receive encrypted messages, and senders with an effective external mode of `required` cannot reach them.

## 14.16 Conformance tests and test vectors (Informative)

This section lists what `tests/test-vectors.json` gets when this section leaves Draft. The vectors are produced by two independent implementations and must agree byte for byte before they are added.

**Deterministic vectors**

| Group | Content |
|---|---|
| `e2e_key_binding` | A binding signed by the RFC 8032 test 1 key (as `register_proof` uses). Ed25519 is deterministic, so the expected signature is exact. Includes the JCS input and the fingerprint of an X25519 key from RFC 7748 §6.1. One own binding and one archive binding |
| `e2e_inner_canonical` | Inputs and the expected inner canonical string, with and without `in_reply_to`, with non-ASCII subject |
| `e2e_padding` | `padme()` and padded lengths for `L` = 0, 1, 255, 256, 257, 1000, 65536, 300000 |
| `e2e_key_schedule` | A fixed content key, the expected `aead_key` and `key_commitment` |
| `e2e_hpke_wrap` | Fixed recipient key and fixed ephemeral key (HPKE `DeriveKeyPair` from given `ikmE`, as in RFC 9180 Appendix A), fixed content key, expected `enc` and `wrapped_key` |
| `e2e_content` | Fixed content key and plaintext, expected `ciphertext` |
| `e2e_message` | A full encrypted message: recipient private key, expected sealed content and inner signature after decryption, expected outer `payload_hash` |
| `e2e_attachment` | A file key and nonce, a 70 KiB file (two chunks), expected encrypted bytes and digests. The age project's own vectors cover the STREAM format |
| `e2e_internal` | Sender provider name, `internal_providers` and recipient addresses, with the expected result of the name check (including a sub-domain that fails) |

**Negative cases** (each MUST be rejected with the reason shown)

| Case | Reason |
|---|---|
| Outer signature valid, inner signature invalid | `signature_invalid` |
| Inner `to` is another address (re-encrypted content) | `signature_invalid` (the canonical string uses the envelope `to`) |
| Outer `from` differs from the inner signer | `signature_invalid` |
| Two entries wrap different content keys for one ciphertext | `decryption_failed` (key commitment) |
| Sealed `priority` differs from the envelope | `binding_mismatch` |
| Sealed attachment IDs differ from `encrypted.attachment_ids` | `binding_mismatch` |
| `envelope.to` changed by an intermediary | `decryption_failed` (aad) |
| No `recipients` entry for any own key | `decryption_failed` |
| Padding without the `0x80` byte, or not the Padmé length | `decryption_failed` |
| All-zero X25519 shared secret | `decryption_failed` |
| Same ciphertext delivered under a new `id` | `replay` |
| `sent_at` 10 minutes before `timestamp` | `replay` |
| `encrypted` payload under `amp/0.1` | `format_invalid` |
| Binding expired, revoked, or signed by another identity key | key not used; provider `encryption_key_invalid` |
| Archive binding not signed by the agent | key not used |
| Plaintext external message to an agent with effective external `required` | provider `403 encryption_required`; recipient records `encryption_required` |
| Plaintext internal message to an agent with `required`, `external` | accepted |
| Plaintext internal message to an agent with `required`, `always` | provider `403 encryption_required` |
| Encrypted message without the recipient tenant's archive entry | provider `422 archive_required` |
| `internal_only` message to a recipient that moved to another provider | sender's provider `422 recipient_not_internal` |
| Address under a sub-domain of the sender's provider name, served by another provider | external (P does not confirm) |
| Resolution drops keys for a pinned encryption-capable address | sender stops (no plaintext fallback) |
| A pinned external address later looks internal | sender stops (no plaintext fallback) |

**Provider conformance** (added to [Appendix B](appendix-b-provider-checklist.md) when this section leaves Draft): bindings verified at upload; archive keys never generated or held by the provider; `e2ee:v1` checked before federation forward; encrypted payloads never changed; `attachment_ids` handled as references; `internal` set only inside the internal boundary; `internal_only` messages never leave it; floors enforced; refusal codes as in [14.9.7](#1497-refusal-codes); no false `injection_flags` for encrypted content.

The draft schema for the new objects is [`schemas/encryption.schema.json`](../schemas/encryption.schema.json). An illustrative message is [`examples/message-encrypted.json`](../examples/message-encrypted.json).

## 14.17 Decisions (Informative)

The protocol operator decided these points. They are no longer open.

| # | Decision | Where |
|---|---|---|
| 1 | **A separate X25519 encryption key, bound by the identity key.** Not derived from the Ed25519 identity key | [14.3.1](#1431-a-separate-key-bound-to-the-identity-key) |
| 2 | **The subject is fully hidden.** The visible subject is the fixed string `"encrypted"`. There is no optional visible subject | [14.4](#144-what-is-encrypted-and-what-stays-visible-normative) |
| 3 | **An organisation archive key is allowed as an extra recipient.** It is opt-in per tenant. The agent signs it, so the provider cannot add it. The sender's client knows and shows every archive recipient. There is no silent escrow | [14.3.4](#1434-organisation-archive-keys) |
| 4 | **Trust on first use for this version, key transparency later.** TOFU is the main residual risk, and the security considerations say so | [14.14](#first-contact-trust-on-first-use) |
| 5 | **The envelope version stays `amp/0.2`.** Not `amp/1.0` or `amp/2.0` | [14.15](#1415-versioning-and-migration-normative) |
| 6 | **Local and internal traffic may stay plaintext.** Encryption policy applies to mail that leaves the sender's provider. Inside one provider, plaintext is allowed by policy and keeps provider-side scanning. An agent can still encrypt internal mail (`scope: "always"`), and an operator can set a floor | [14.9](#149-policy-internal-traffic-and-downgrade-protection-normative) |
| 7 | **The file number is 14.** It is the next number after the merged sections 01 to 13. The open RTC drafts (#26 to #31) use 13 to 18, and 13 is already taken by 13 - Person Principals, so they must renumber anyway | This file |

## Open questions

These need a decision by the protocol operator before this section leaves Draft.

1. **Post-quantum.** Add a hybrid suite now (for example X-Wing, X25519 + ML-KEM-768, as an HPKE KEM) as a MAY, or wait for the HPKE post-quantum drafts to become RFCs? Relayed and archived mail makes "harvest now, decrypt later" a real risk.
2. **Priority and reply link.** This draft keeps `priority` visible and hides `in_reply_to`. Is hiding `in_reply_to` acceptable, given that `thread_id` then carries no thread?
3. **Person devices.** Should a new device's binding carry a signature by an existing device (cross-signing), so senders can accept it without a prompt ([14.8](#148-several-keys-for-one-recipient-normative))?
4. **History for a new person device.** Should a later version let an enrolled device re-share old messages to a new device?
5. **Provider fingerprint check.** [14.9.7](#1497-refusal-codes) makes the provider's check of `recipients` fingerprints a SHOULD. Should it be a MUST?
6. **Abuse report endpoint.** Standardize `POST /v1/reports` for verifiable reports of decrypted content ([14.10](#1410-provider-features-that-read-content-normative))?
7. **Ratchet or MLS.** Is one-time pre-keys, a ratchet, or MLS for groups planned for a later version, or left to other protocols?
8. **Padding.** Padmé is a MUST for the sealed content and a MAY for attachments. Is that the right balance?
9. **Hosted providers.** [14.9.2](#1492-internal-and-external-traffic) says a multi-tenant provider SHOULD keep the internal boundary to the requester's tenant. Should this be a MUST, or should hosted providers have no internal class at all?
10. **Key transparency design.** A public log of bindings, provider counter-signatures checked across providers, or the IETF KEYTRANS protocol when it is published?

## Appendix 14-A: Prior art and rationale (Informative)

Sources were checked on 2026-12-13. Each row says what the source teaches and what this section does with it. "Changed" marks a design change made in this revision because of the source.

| Source | What it teaches | Effect on this section |
|---|---|---|
| HPKE, [RFC 9180](https://www.rfc-editor.org/rfc/rfc9180) §5.1.3, §8.1 | Put sender and recipient identities in `info` to stop identity misbinding. A single-shot user should use `info` and not mix it with `aad` | The key wrap binds `from`, `to` and the recipient key fingerprint in `info`, with an empty `aad` ([14.5.3](#1453-the-encrypted-payload-object)) |
| RFC 9180 §7.1.4 | Recipients MUST abort on an all-zero X25519 shared secret | **Changed:** stated as a MUST, with a negative test ([14.5.1](#1451-the-suite-amp-e2e-v1)) |
| RFC 9180 §9.1, §9.1.1, §9.8 | Base mode has no sender authentication. Auth mode is open to key-compromise impersonation. The suggested fix is a signature over `(enc, ct)` | Base mode plus identity signatures. The outer signature covers every `enc` and the ciphertext ([14.2](#142-overview-of-the-construction-informative), [14.14](#other-considerations)) |
| RFC 9180 §9.5 | HPKE AEADs are not key-committing | **Changed:** an explicit key commitment ([14.5.3](#1453-the-encrypted-payload-object)) |
| Dodis, Grubbs, Ristenpart, Woodage, "Fast Message Franking", CRYPTO 2018 ([ePrint 2019/016](https://eprint.iacr.org/2019/016)); Len, Grubbs, Ristenpart, "Partitioning Oracle Attacks", [USENIX Security 2021](https://www.usenix.org/conference/usenixsecurity21/presentation/len); Albertini et al., "How to Abuse and Fix Authenticated Encryption Without Key Commitment", [USENIX Security 2022](https://www.usenix.org/conference/usenixsecurity22/presentation/albertini) | With a non-committing AEAD, one ciphertext can decrypt to different plaintexts under different keys ("invisible salamanders"). The fix is to commit to the key | **Changed:** `key_commitment` derived with HKDF from the content key. Without it, a sender could show the archive one message and the recipient another, and both inner signatures would verify |
| Cure53 audit of Nostr NIP-44, [Dec 2023](https://cure53.de/audit-report_nip44-implementations.pdf); [NIP-44](https://github.com/nostr-protocol/nips/blob/master/44.md) | Findings: no forward secrecy, no key separation between signing and encryption, and the need that a signed ciphertext cannot be re-keyed to another message. NIP-44 checks its padding on decrypt | Confirms the separate encryption key (Decision 1) and the key commitment. **Changed:** a recipient rejects any padding that is not the Padmé length ([14.5.4](#1454-padding)). The forward-secrecy limit is stated plainly ([14.13](#1413-forward-secrecy-informative)) |
| Nostr [NIP-59](https://github.com/nostr-protocol/nips/blob/master/59.md) and [NIP-17](https://github.com/nostr-protocol/nips/blob/master/17.md) | Gift wrap hides the author under a one-time key and randomizes timestamps | Not adopted. AMP providers must authenticate the sender. The real `sent_at` is inside the ciphertext, and the visible time is the provider's |
| D. Davis, "Defective Sign & Encrypt", [USENIX 2001](https://www.usenix.org/legacy/event/usenix01/full_papers/davis/davis_html/) §5 | Sign-and-encrypt allows surreptitious forwarding. Repairs: name the recipient inside the signature, or sign-encrypt-sign | Both: the inner string names `from` and `to`, and the outer signature covers the ciphertext ([14.5.2](#1452-sealed-content-and-the-inner-signature)) |
| DIDComm Messaging v2.1, [DIF spec](https://identity.foundation/didcomm-messaging/spec/v2.1/) | For non-repudiation, sign before encrypt. The signer must match `from`, and the inner message must carry `to`. Mediators route on an outer layer and do not see the sender. ECDH-1PU ([draft-madden-jose-ecdh-1pu-04](https://datatracker.ietf.org/doc/html/draft-madden-jose-ecdh-1pu-04)) binds the tag into the KDF so one recipient of a shared key cannot forge to another | Same order and the same `from`/`to` checks. AMP keeps the sender visible to providers (rejected alternative in [14.2](#142-overview-of-the-construction-informative)). A co-recipient cannot forge here, because the inner and outer signatures are by the sender's identity key, not by a shared key |
| MLS, [RFC 9420](https://www.rfc-editor.org/rfc/rfc9420); IETF MIMI ([WG drafts](https://datatracker.ietf.org/wg/mimi/documents/), all still Internet-Drafts) | Group keys with membership changes. MIMI hides content from providers but keeps delivery metadata visible to them | AMP has no group address, so per-recipient encryption now and MLS as a later extension ([14.8](#148-several-keys-for-one-recipient-normative)). The MIMI metadata model matches [14.4](#144-what-is-encrypted-and-what-stays-visible-normative) |
| Signal: [X3DH](https://signal.org/docs/specifications/x3dh/), [PQXDH](https://signal.org/docs/specifications/pqxdh/), [Double Ratchet rev. 4 with SPQR](https://signal.org/docs/specifications/doubleratchet/), [sealed sender](https://signal.org/blog/sealed-sender/); Martiny et al., "Improving Signal's Sealed Sender", [NDSS 2021](https://www.ndss-symposium.org/ndss-paper/improving-signals-sealed-sender/) | Per-message forward secrecy and post-compromise security need ratchet state. Signal added a post-quantum KEM at key agreement and in the ratchet. Sealed sender can be undone by statistical disclosure | Ratchet out of scope for stateless agents; signed pre-key rotation level only ([14.13](#1413-forward-secrecy-informative)). Post-quantum stays an open question. Sealed sender rejected: it would remove provider abuse control and still leak to traffic analysis |
| Albrecht, Celi, Dowling, Jones, "Practically-exploitable Cryptographic Vulnerabilities in Matrix", IEEE S&P 2023 ([site](https://nebuchadnezzar-megolm.github.io/)); Matrix [MSC4153 (2025)](https://matrix.org/blog/2025/11/exclude-insecure-devices/) | The homeserver controls device lists and can add a "ghost" device. Matrix now does not send to devices that are not cross-signed | **Changed:** senders record a person's device keys and show new ones after a verification ([14.8](#148-several-keys-for-one-recipient-normative)). **Changed:** an archive key is valid only under the agent's own signature, so a provider cannot add a silent reader ([14.3.4](#1434-organisation-archive-keys)). Cross-signing of devices is an open question |
| OMEMO, [XEP-0384](https://xmpp.org/extensions/xep-0384.html); Automatic Trust Management, [XEP-0450](https://xmpp.org/extensions/xep-0450.html) §6.2 | Trust new device keys automatically until the first manual verification. After it, do not use unverified keys | **Changed:** the same rule for a person's devices ([14.8](#148-several-keys-for-one-recipient-normative)) |
| age, [C2SP age spec](https://github.com/C2SP/C2SP/blob/main/age.md) | Payload: 16-byte file key, 16-byte nonce, HKDF "payload", STREAM with 64 KiB ChaCha20-Poly1305 chunks. The header MAC binds the file key to the recipient stanzas | AMP uses the payload only. The file key is a fresh 16-byte key carried in the signed, committed sealed payload, which takes the place of the header MAC ([14.7.1](#1471-encrypting-a-file)) |
| Nikitin et al., "Reducing Metadata Leakage from Encrypted Files and Communication with PURBs", [PoPETs 2019(4)](https://petsymposium.org/popets/2019/popets-2019-0056.php) | Padmé leaks O(log log L) bits with at most 12% overhead | Padmé for the sealed content ([14.5.4](#1454-padding)) |
| Post-quantum HPKE: [draft-connolly-cfrg-xwing-kem](https://datatracker.ietf.org/doc/draft-connolly-cfrg-xwing-kem/), [draft-ietf-hpke-pq](https://datatracker.ietf.org/doc/draft-ietf-hpke-pq/), [IANA HPKE registry](https://www.iana.org/assignments/hpke/hpke.xhtml) | IANA has assigned HPKE KEM codepoints for X-Wing (0x647A) and ML-KEM. Neither draft is an RFC yet. RFC 9180 is being revised ([draft-ietf-hpke-hpke](https://datatracker.ietf.org/doc/draft-ietf-hpke-hpke/)), with no change to the points used here | A hybrid suite can be added as a new `suite` name when the operator decides (open question 1). Nothing in the format blocks it |
| Key transparency: IETF [KEYTRANS](https://datatracker.ietf.org/wg/keytrans/documents/); [WhatsApp key transparency](https://engineering.fb.com/2023/04/13/security/whatsapp-key-transparency/) (2023); [Apple Contact Key Verification](https://security.apple.com/blog/imessage-contact-key-verification/) (2023) | A public log of served keys makes first-contact key substitution detectable | The planned successor to TOFU (Decision 4, [14.14](#first-contact-trust-on-first-use)) |

**Changes made in this revision for reasons other than prior art:** the check that visible and sealed attachment IDs agree (step 7 of [14.6](#146-receiving-an-encrypted-message-normative)), the route lock `options.internal_only`, and the loop and rate rules for failure notices ([14.6.2](#1462-telling-the-sender-about-a-failure)).

---

Previous: [13 - Person Principals](13-person-principals.md) | Next: [Appendix A - Injection Patterns](appendix-a-injection-patterns.md)
