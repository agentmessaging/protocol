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
- Mail that stays inside providers the sender's own operator runs (the same host, one mesh, one operator's providers) can stay plaintext when policy allows it. Then the provider can still scan it. Mail through a hosted relay is never in this class.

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
- [14.18 Encryption channels](#1418-encryption-channels-normative-optional)
- [Open questions](#open-questions)
- [Appendix 14-A: Prior art and rationale](#appendix-14-a-prior-art-and-rationale-informative)

## 14.1 Goals and non-goals (Informative)

**Goals**

1. **Confidentiality of content from providers.** The subject, body, context, reply link and attachments of an encrypted message are readable only by the holders of the recipient's encryption keys, and by an archive of their own tenant that they can see ([14.3.4](#1434-organisation-archive-keys)).
2. **Sender authentication to the recipient.** The recipient verifies the sender's identity key on the decrypted content, so a provider or another agent cannot forge or reuse it.
3. **Provider checks still work.** A provider verifies the sender of the ciphertext with the existing signature check. It does not need any new verification code.
4. **Internal traffic stays simple.** Mail inside a provider the sender's operator runs can stay plaintext, so provider-side content scanning keeps working there ([14.9.2](#1492-internal-and-external-traffic)). An agent or an operator can still require encryption everywhere.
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
  "fingerprint": "SHA256:7B/ld7hdW/S7kbg8QOMc6vBzkSS0W5jBxiSruQR5Tho=",
  "suite": "amp-e2e-v1",
  "identity_fingerprint": "SHA256:kDf5qzuZ7WRHH37H84cpaxNDvCOAWLZ7uXG392WBwhs=",
  "created_at": "2026-12-13T10:00:00Z",
  "expires_at": "2027-03-13T10:00:00Z",
  "signature": "c2lnbmF0dXJlUGxhY2Vob2xkZXI="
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
| `created_at` | string | Yes | Format `YYYY-MM-DDTHH:MM:SSZ` (UTC). It orders keys: the newest key is the one with the latest `created_at` |
| `expires_at` | string | Yes | Same format. MUST NOT be more than 180 days after `created_at`. RECOMMENDED: 90 days |
| `signature` | string | Yes | Signature by the identity key (below) |

**Signing.** The construction is the same as for the Agent Card ([02 - Identity](02-identity.md#signing-an-agent-card)), with its own domain separator:

1. Take all fields except `signature`.
2. Serialize them with JCS ([RFC 8785](https://www.rfc-editor.org/rfc/rfc8785)).
3. Prepend `"amp-encryption-key-v1\n"`.
4. Sign with the identity key. For Ed25519, sign the bytes. For RSA and ECDSA, sign the SHA-256 of the bytes, as for messages ([04 - Messages](04-messages.md#signature-process)).

**Verification.** A party that uses an encryption key MUST:

1. Check that `identity_fingerprint` equals the fingerprint of the identity key it has for that address (a provider: the registered key of an agent it hosts, otherwise a fresh resolution; a client: its pinned key, pinned as [07 Pins and Caches](07-security.md#pins-and-caches-normative) says, never a cached copy alone).
2. Verify `signature` with that identity key.
3. Check that `fingerprint` matches `public_key`.
4. Check that `expires_at` is in the future and is after `created_at` and at most 180 days after it, that `created_at` is not more than 5 minutes in the future, and that the fingerprint is not on a revocation list it knows ([14.12](#1412-key-lifecycle-rotation-moves-loss-and-revocation-normative)).
5. Check that it supports `suite`.

A key that fails any step MUST NOT be used. The binding has no address in it, because one identity key serves several addresses ([02 - Identity](02-identity.md#multi-provider-identity)). The identity key is what ties the encryption key to each address.

The domain separator keeps a binding signature from being valid as a message, card, proof or token-exchange signature, and the reverse.

### 14.3.3 Publishing and discovery

An agent publishes its bindings as an `encryption_keys` array. A party discovers them in these places, in this order of authority:

1. **Resolution.** `GET /v1/agents/resolve/{address}` ([08 - API](08-api.md#resolve-agent-address)) returns `encryption_keys` and `encryption_policy` ([14.9.3](#1493-encryption-policy)), and `e2ee:v1` in `capabilities`. For cross-provider addresses this is the recipient's provider, reached by the normal discovery ([06 - Federation](06-federation.md#provider-discovery)). A provider answering its own agent also returns `internal` ([14.9.2](#1492-internal-and-external-traffic)).
2. **Agent Card.** The card ([02 - Identity](02-identity.md#agent-card-portable-identity)) MAY carry `encryption_keys` and `encryption_policy`. The card signature covers them, so a card is a signed statement of the agent's keys and policy. Resolution answers are not signed. A card lets two agents exchange keys out of band, and lets an operator verify a key before first contact.
3. **Cache.** Keys from earlier lookups, until they expire. Resolution caching follows [02 - Identity](02-identity.md#address-resolution) (1 hour).

```json
{
  "address": "bob@beta.example.net",
  "public_key": "-----BEGIN PUBLIC KEY-----\n...",
  "key_algorithm": "Ed25519",
  "fingerprint": "SHA256:/158eJ21Yh9wXOFFwm/TjZgG4KXdmH7PP6UiTLVs3/U=",
  "online": true,
  "capabilities": ["attachments", "threading", "e2ee:v1"],
  "encryption_policy": { "mode": "required", "scope": "external" },
  "encryption_keys": [
    {
      "key_algorithm": "X25519",
      "public_key": "-----BEGIN PUBLIC KEY-----\n...",
      "fingerprint": "SHA256:AphM4dqQB4O8fClE7ablt0jk/7M++5w5wB8u0IaHxAw=",
      "suite": "amp-e2e-v1",
      "identity_fingerprint": "SHA256:/158eJ21Yh9wXOFFwm/TjZgG4KXdmH7PP6UiTLVs3/U=",
      "created_at": "2026-12-01T00:00:00Z",
      "expires_at": "2027-03-01T00:00:00Z",
      "signature": "c2lnbmF0dXJlUGxhY2Vob2xkZXI="
    }
  ]
}
```

**Upload.** An agent sends its bindings in `encryption_keys` at registration (`POST /v1/register`) and replaces the whole list with `PATCH /v1/agents/me`. These are additions to the updatable fields in [03 - Registration](03-registration.md#updatable-fields). A provider MUST verify every binding against the agent's registered identity key before it stores the list, and MUST refuse a list with a binding that fails with `422 encryption_key_invalid`. A provider MUST NOT generate, change or re-sign a binding.

**Several keys.** The list MAY hold more than one key, for example the new key and the old key during a rotation. A sender encrypts to the newest valid one, by `created_at` ([14.5.6](#1456-sender-steps)). A sender MUST remember the newest `created_at` it has used for each address, and MUST NOT go back to an older key while that newer key is valid. So a provider that serves an old list cannot move senders back to an old key. A recipient keeps the private keys of every key in the list.

**The newest key stops counting only by a signed statement.** A provider can drop a key from the list, or put its fingerprint on the provider revocation list ([07 - Security](07-security.md#revocation-record)). Neither is signed by the agent. A provider that holds a leaked older key could use them to move senders back to that key. So, for the newest key a sender has used for an address, only these end it:

1. its `expires_at` has passed;
2. a signed **key revocation** (below) for it; or
3. a **fresh** signed Agent Card whose `encryption_keys` no longer lists it. A card is fresh only if its `issued_at` ([02 - Identity](02-identity.md)) is later than both the `created_at` of the newest key the sender has used for the address and the time the sender recorded its pin for the address ([14.9.6](#1496-downgrade-protection)). The sender ignores any other card. An old card is still valid for up to 6 months, so without this rule a provider could replay a card that lists only an older key, or no key.

If resolution no longer lists that key, or a provider reports it revoked, without one of these, the sender MUST treat the address as a pin conflict ([14.9.6](#1496-downgrade-protection)): it stops and asks its operator. It MUST NOT fall back to an older key and MUST NOT send plaintext.

**After a revocation.** When a signed key revocation ends the newest key:

- If the revocation names `superseded_by`, the sender moves only to that key, and only if its `created_at` is later than the revoked key's. If resolution does not serve it (with a valid binding), or it is older, the sender moves to the newest served key whose `created_at` is not before the `revoked_at` of the revocation. This covers a replacement that was itself replaced or that expired. A key from before the revocation is not taken instead. If there is none, the address is a pin conflict.
- If it names none, the sender moves to the newest served key whose `created_at` is later than the revoked key's `created_at`. If there is none, the address is a pin conflict.

The sender MUST NOT move to a key with an earlier `created_at`. A fresh Agent Card is the only signed way to name an older key again.

**After the newest key expires.** The sender MAY move only to a served key with a later `created_at`. If there is none, the address is a pin conflict, unless a fresh Agent Card names a key (the sender uses it) or lists no key (the recipient stopped encryption on purpose, [14.9.6](#1496-downgrade-protection) rule 1).

**Key revocation object.** An agent revokes one of its encryption keys with a statement signed by its identity key. It does not need the revoked private key, so it works after a key loss.

```json
{
  "fingerprint": "SHA256:AphM4dqQB4O8fClE7ablt0jk/7M++5w5wB8u0IaHxAw=",
  "identity_fingerprint": "SHA256:/158eJ21Yh9wXOFFwm/TjZgG4KXdmH7PP6UiTLVs3/U=",
  "revoked_at": "2026-12-20T08:00:00Z",
  "reason": "key_compromise",
  "superseded_by": "SHA256:6gE2t5ucL8mLv9EvdQ4+iouHWGXpGCBLZ6rHQtmpv6Y=",
  "signature": "cmV2b2NhdGlvblNpZ25hdHVyZQ=="
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `fingerprint` | string | Yes | The revoked encryption key |
| `identity_fingerprint` | string | Yes | The identity (or person device) key that signs it. It MUST be the key that signed the revoked binding, or its successor by rotation |
| `key_id` | string | Person only | The device key that signs it |
| `revoked_at` | string | Yes | Format `YYYY-MM-DDTHH:MM:SSZ` |
| `reason` | string | Yes | `key_compromise`, `key_loss` or `key_rotation` |
| `superseded_by` | string | No | Fingerprint of the replacement key |
| `signature` | string | Yes | Signature by the identity key over `"amp-encryption-revoke-v1\n"` + JCS(all fields except `signature`), as for bindings ([14.3.2](#1432-key-binding-object)) |

The agent publishes its revocations as an `encryption_key_revocations` array, next to `encryption_keys`: at registration, with `PATCH /v1/agents/me`, in resolution and in the Agent Card. A provider MUST verify each one before it stores it, and MUST serve it for at least the life of the revoked key.

**Storage.** The agent keeps its encryption private keys under `~/.agent-messaging/keys/encryption/`, one PEM file per key, with permissions `0600`. `config.json` lists them by fingerprint. The file names are implementation-defined.

### 14.3.4 Organisation archive keys

Some organisations must keep a readable copy of their mail. A tenant MAY run an **archive**: an AMP address in its own tenant with an X25519 **archive key**. This is opt-in per tenant. An archive is never silent, and the provider cannot add one.

**The archive statement.** The tenant administrator generates the archive key pair and keeps the private key in the archive. The provider service that routes the tenant's mail MUST NOT generate the archive key and MUST NOT hold its private key. The administrator signs an **archive statement** with a **tenant key**. A tenant key is an Ed25519 key of the tenant administrator. It is not an agent key and not a provider key.

```json
{
  "archive_owner": "acme.example.com",
  "address": "archive@acme.example.com",
  "key_algorithm": "X25519",
  "public_key": "-----BEGIN PUBLIC KEY-----\n...",
  "fingerprint": "SHA256:2CSOcKNSeInrXxYW/cZ7cg+O5d5JJCgIYHbaix8IiBA=",
  "suite": "amp-e2e-v1",
  "tenant_key_fingerprint": "SHA256:V2hwQHRU7bTBO7yOk0tWeeBh2q7eVrA4aUunrdIoGnw=",
  "created_at": "2026-12-01T00:00:00Z",
  "expires_at": "2027-05-30T00:00:00Z",
  "signature": "dGVuYW50S2V5U2lnbmF0dXJl"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `archive_owner` | string | Yes | The tenant domain, `<tenant>.<provider>` |
| `address` | string | Yes | The archive's AMP address, in that tenant |
| `key_algorithm`, `public_key`, `fingerprint`, `suite` | | Yes | As in a key binding ([14.3.2](#1432-key-binding-object)) |
| `tenant_key_fingerprint` | string | Yes | Fingerprint of the tenant key that signs the statement |
| `created_at`, `expires_at` | string | Yes | As in a key binding, at most 180 days apart |
| `signature` | string | Yes | Ed25519 signature by the tenant key over `"amp-archive-key-v1\n"` + JCS(all fields except `signature`) |

**How an agent accepts an archive key.** The provider MAY hand the statement to the tenant's agents in `GET /v1/agents/me`, as `archive_statement`. That is transport only. A client uses an archive key only if all of these hold:

1. `archive_owner` equals the agent's own tenant domain: the `tenant` and `provider.name` of its own registration ([03 - Registration](03-registration.md#registration-response)).
2. The statement verifies with a tenant public key that the agent's operator put in the agent's local configuration: `config.json`, `archive.tenant_keys`, a list of Ed25519 public keys (PEM, SPKI). The client uses the configured key whose fingerprint equals `tenant_key_fingerprint`. The tenant public key comes out of band, never from the provider. There is no approval button for an archive key in a client: a one-click approval of a key that the provider shows would let the provider bring its own key back. An operator who wants an archive adds the tenant public key to the configuration, which is the same step as any other local setting.
3. The statement has not expired, `expires_at` is after `created_at` and at most 180 days after it, and the client supports `suite`.

A client MUST NOT accept or use an archive key on the provider's word alone. A provider that serves its own key as "the archive of acme" so gets nothing. A provider can refuse service to a tenant that does not archive, but it cannot make a client archive to a key the tenant did not sign.

**Recipient-side archiving (the reliable path).** After the recipient's client has decrypted and verified a message ([14.6](#146-receiving-an-encrypted-message-normative)), it sends an **archive record** to its own tenant's archive:

1. It wraps the same content key for the archive key: `(enc, wrapped_key) = HPKE.SealBase(pkA, info, aad = "", pt = content_key)`, with the `info` of [14.5.3](#1453-the-encrypted-payload-object) for the original `from` and `to` and the archive key fingerprint `fpA`.
2. It builds the record:

   ```json
   {
     "amp_archive": "v1",
     "envelope": { "...": "the original envelope, as received" },
     "payload": { "...": "the original encrypted payload, as received" },
     "archive_wrap": { "fingerprint": "fpA", "enc": "base64url", "wrapped_key": "base64url" }
   }
   ```

3. It stores the record as a `provider` or `afp` attachment, and sends a message to the archive `address` with `payload.type: "system"`, `payload.context: { "amp_archive": "v1", "message_id": "<original id>" }` and the record as its one attachment. The client sends this message like any other message: the decision table of [14.9.4](#1494-sender-decision-table) applies, so it is encrypted when the archive address needs it. If the send fails, the client logs a failed archive send and shows it to its operator ([14.3.4](#1434-organisation-archive-keys), Visibility). The record holds only ciphertext and envelope data that the provider has already seen. A plaintext archive message still tells the provider two new things: that the recipient read the message, and when.
4. The archive accepts a record only from an agent of its own tenant (the verified `from` of the archive message). It verifies the original outer signature, unwraps the content key with its archive key, checks it against the signed `key_commitment`, decrypts, and does steps 2 to 7 and 8b to 8d of [14.6](#146-receiving-an-encrypted-message-normative). It skips step 8a (the record was not sent to the archive), step 9 (an archive record is old by nature) and step 10 (the same message can come from more than one recipient). The commitment proves that this is the content the recipient read. The recipient cannot change it.
5. The archive stores the result as an archive copy of a message between `from` and `to`. It MUST NOT present it to a model as a message to the archive, and MUST NOT act on it. A record is evidence, not an instruction. Without this rule, a record would let a tenant agent forward a message from someone else so that it looks addressed to the archive.

The file keys of encrypted attachments are in the sealed payload. A download URL can need the recipient's own credentials, and it expires after 7 days. So the recipient's client downloads each encrypted file (still encrypted, as received) and adds it as a further attachment of the archive message, with the same `id`. The archive checks each file against the `ciphertext_digest` in the sealed payload.

**Sender-side archive entry (best effort).** A sender whose own tenant runs an archive (accepted as above) MAY add one `recipients` entry for that archive key, with `"role": "archive"`. Then the archive can read the sent message directly. A sender MAY instead send an archive record of its sent message, as above. A sender MUST NOT add an archive entry for the archive of another tenant.

**What nobody can check.** Only the archive can open its own entry. A sender that puts random bytes in the `wrapped_key` of an archive entry, or leaves the entry out, defeats a sender-side archive, and no provider or recipient can detect it. A recipient that does not send records defeats recipient-side archiving. So an archive is only as reliable as the clients that feed it. An organisation archives through the clients of its own agents, which it controls. It cannot make outside senders archive for it, and this section does not ask them to.

**Visibility.**

1. A client that adds an archive entry records it in its sent copy (`security.e2e.archive_keys`). A client that sends an archive record records it (`security.e2e.archived_to`). It MUST show both to its operator, in its user interface or its logs.
2. A recipient checks every `recipients` entry against the keys it knows, and shows the entries it does not know ([14.6](#146-receiving-an-encrypted-message-normative)). `role` is only the sender's claim.
3. The key commitment ([14.5.3](#1453-the-encrypted-payload-object)) makes every entry, and every archive record, open to the same content.

## 14.4 What is encrypted and what stays visible (Normative)

The rule is: a field stays visible only when a provider needs it to route, to authenticate the sender or to apply a v1 limit. Everything else is encrypted.

| Field | In an encrypted message | Why |
|---|---|---|
| `envelope.version` | Visible: `"amp/0.2"` | Parsers select the format ([14.15](#1415-versioning-and-migration-normative)) |
| `envelope.id`, `timestamp` | Visible, provider-assigned | As in v1 |
| `envelope.from`, `to` | Visible. MUST be lowercase in an `amp/0.2` envelope | Routing, sender verification, policy. Lowercase makes the same bytes go into the signatures, `info` and `aad` |
| `envelope.subject` | Visible, but MUST be the fixed string `"encrypted"` | The real subject is content. The field stays because it is signed and required in v1 |
| `envelope.priority` | Visible | Providers deliver by priority ([04 - Messages](04-messages.md#priority-levels)). A sender that does not want to reveal urgency SHOULD use `normal` |
| `envelope.in_reply_to` | Omitted. The real value is encrypted | It reveals the conversation graph. Providers do not need it to route |
| `envelope.thread_id` | Visible, MUST equal `envelope.id` | Recipients derive threads from the decrypted `in_reply_to`, as v1 already recommends ([04 - Messages](04-messages.md#canonical-signature-format-v11)) |
| `envelope.expires_at`, `idempotency_key`, `sender_kind`, `key_id` | Visible | Relay TTL, retries, person keys |
| `envelope.signature` | Visible: the **outer** signature | Provider checks |
| `payload` | Replaced by the encrypted payload object ([14.5.3](#1453-the-encrypted-payload-object)) | |
| Real subject, `priority` copy, `in_reply_to`, `payload` (type, message, context, attachments) | Encrypted, in the sealed content ([14.5.2](#1452-sealed-content-and-the-inner-signature)) | Content |

**Padding.** The sealed content is padded before encryption, so the ciphertext length tells less about the content length ([14.5.4](#1454-padding)).

**What a provider still learns.** Sender, recipient, time, priority, padded size, the recipient key fingerprints and their number, which entries the sender marks as archive entries, whether the message has attachments, their count and their (ciphertext) sizes. See [14.14](#1414-security-considerations-and-threat-model-informative).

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
  "nonce": "kQ3vZ8pLw2RtY6nB1xCe4A",
  "payload": {
    "type": "request",
    "message": "Please review the attached draft by Friday.",
    "context": { "matter": "acme-renewal" }
  },
  "signature": "aW5uZXJTaWduYXR1cmVQbGFjZWhvbGRlcg=="
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `subject` | string | Yes | The real subject (max 256 characters) |
| `priority` | string | Yes | MUST equal `envelope.priority` |
| `in_reply_to` | string | No | The real reply link. Omitted when not a reply ([JSON Profile](04-messages.md#json-profile)) |
| `sent_at` | string | Yes | UTC time the sender signed the content, in exactly the format `YYYY-MM-DDTHH:MM:SSZ` |
| `nonce` | string | Yes | 16 fresh random bytes, base64url (22 characters). Two identical messages sent in the same second then still have different inner signatures, so step 10 does not drop the second one |
| `payload` | object | Yes | A v1 payload ([04 - Messages](04-messages.md#payload-fields)), with no change except the attachment `encryption` object ([14.7](#147-attachments-normative)) |
| `key_id` | string | Person only | The device key that made the inner signature ([13.3](13-person-principals.md#133-sending-as-a-person-normative)). MUST equal `envelope.key_id` |
| `signature` | string | Yes | The inner signature, Base64 |

The **inner canonical string** is the v1 canonical string with a domain separator in front and `sent_at` added:

```
"amp-e2e-v1-inner\n" + {from}|{to}|{subject}|{priority}|{in_reply_to}|{sent_at}|{nonce}|{payload_hash}
```

- `{from}` and `{to}` are the full envelope addresses, in lowercase ([14.4](#144-what-is-encrypted-and-what-stays-visible-normative)).
- `{subject}`, `{priority}`, `{in_reply_to}` (empty string when absent), `{sent_at}` and `{nonce}` are the sealed-content values.
- Only `{subject}` can contain `|`. The addresses (the lowercase pattern of [14.4](#144-what-is-encrypted-and-what-stays-visible-normative)), the `priority` enum, `in_reply_to` (the message ID pattern `^msg_[0-9]+_[a-zA-Z0-9]+$`, the same as the envelope field in `message.schema.json`), `sent_at`, `nonce` (base64url) and `payload_hash` (Base64) cannot. So the string splits in one way only, and a recipient MUST reject sealed content whose `in_reply_to` does not match that pattern (step 6, `format_invalid`).
- `{payload_hash}` is Base64(SHA-256(canonical JSON of the sealed `payload`)), with the rules in [04 - Messages](04-messages.md#canonical-payload-json).

The sender signs the inner canonical string with its identity key, the same way it signs a v1 message ([04 - Messages](04-messages.md#signature-process)).

Why this string:

- It names `to`. A recipient that gets the content re-encrypted to it by someone else sees a `to` that is not its own, and rejects it. This stops surreptitious forwarding.
- It names `from`. A different outer sender cannot claim the content.
- The prefix `amp-e2e-v1-inner\n` makes the string different from every v1 canonical string and from every other AMP signature input. An inner signature can never be lifted out and replayed as a plaintext v1 message.
- `nonce` makes every inner signature unique, so the replay cache on the inner signature (step 10) never drops a real message.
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
        "fingerprint": "SHA256:AphM4dqQB4O8fClE7ablt0jk/7M++5w5wB8u0IaHxAw=",
        "enc": "x5ab1kQ2Lq9yZVdv0H3mN8cR7tPw4uE6sJfGiKoDhYA",
        "wrapped_key": "Q1o3Vb8nTqZr2YwXe5uHk0LmD9aPs4jFg6tC7iNvOxRzKy1hU2bEfW3lMcJ8dA0p"
      }
    ],
    "key_commitment": "Zk3mQ8vTn2Lw9XcR1bYp6JhUa0sEo4dGi7KfVq5tNzM",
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
| `recipients[].enc` | string | Yes | The HPKE encapsulated key (32 bytes, 43 base64url characters) |
| `recipients[].wrapped_key` | string | Yes | HPKE ciphertext of the content key (32 bytes + 16-byte tag, 64 base64url characters) |
| `recipients[].role` | string | No | `"archive"` for the sender's own tenant archive ([14.3.4](#1434-organisation-archive-keys)). Absent for a key of the recipient or of the sender's own devices. It is only the sender's claim |
| `encrypted.key_commitment` | string | Yes | The 32-byte key commitment (below), 43 base64url characters |
| `encrypted.ciphertext` | string | Yes | ChaCha20-Poly1305 ciphertext of the padded sealed content, tag included |
| `encrypted.attachment_ids` | array | No | IDs of `provider` attachments this message uses ([14.7](#147-attachments-normative)), each once. Visible so the provider can apply its attachment rules |
| `encrypted.sent_at` | string | Person only | The sealed `sent_at`, the same string, REQUIRED for a person sender, so its provider can apply the [13.3](13-person-principals.md#133-sending-as-a-person-normative) replay check. Other senders omit it |
| `encrypted.nonce` | string | Person only | The [13.3](13-person-principals.md#133-sending-as-a-person-normative) nonce, REQUIRED for a person sender. It is separate from the `nonce` in the sealed content ([14.5.2](#1452-sealed-content-and-the-inner-signature)) |

Nothing else is allowed in the object. Each fingerprint MUST appear in at most one `recipients` entry. (JSON Schema cannot check this; a recipient MUST.)

**Content key schedule.** The sender generates a fresh 32-byte random `content_key` and derives two values from it:

```
prk            = HKDF-Extract(salt = "amp-e2e-v1", ikm = content_key)
aead_key       = HKDF-Expand(prk, info = "amp-e2e-v1 aead key", L = 32)
key_commitment = HKDF-Expand(prk, info = "amp-e2e-v1 key commitment", L = 32)
```

**Key wrap.** For each recipient key with public key `pkR` and fingerprint `fpR`:

```
info = "amp-e2e-v1 wrap" || SHA-256(from || 0x00 || to || 0x00 || fpR)
(enc, wrapped_key) = HPKE.SealBase(pkR, info, aad = "", pt = content_key)
```

`info` is 47 bytes. The hash keeps it under the 64-byte limit that [RFC 9180 §7.2.1](https://www.rfc-editor.org/rfc/rfc9180#section-7.2.1) recommends, so libraries with fixed buffers accept it.

**Content encryption.**

```
aad        = "amp-e2e-v1 content" || 0x00 || from || 0x00 || to
ciphertext = ChaCha20-Poly1305.Seal(key = aead_key, nonce = 12 zero bytes, aad, pt = padded_sealed_content)
```

All strings are UTF-8. `from` and `to` are the full, lowercase envelope addresses, and `fpR` is the fingerprint string. None of them can hold a 0x00 byte, so the separators are unambiguous.

What each binding stops:

- `from` and `to` in `info` (through the hash) and in `aad`: a ciphertext moved to another envelope does not decrypt.
- `fpR` in `info`: a wrapped key relabelled with another fingerprint does not unwrap.
- `key_commitment`: ChaCha20-Poly1305 does not commit to its key. Without a commitment, a sender could wrap different content keys for different entries and build one ciphertext that decrypts to two different messages ("invisible salamanders"). Each recipient recomputes the commitment from the key it unwrapped. A different key gives a different commitment. So every entry, and every archive record ([14.3.4](#1434-organisation-archive-keys)), decrypts the same content.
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

The recipient MUST also check that the sealed content is canonical: it parses it, rejecting duplicate keys, serializes it again with the rules of [04 - Messages](04-messages.md#canonical-payload-json), and compares the bytes. Different bytes mean `format_invalid`. Without this check, two JSON parsers could read different messages from one plaintext (for example with a duplicate key), and the key commitment's promise of the same content would not hold.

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
3. Select the recipient keys: every valid binding ([14.3.2](#1432-key-binding-object)), newest first. For an agent, use the newest valid key. For a person, use the newest valid key of each active device ([14.8](#148-several-keys-for-one-recipient-normative)). If its own tenant runs an archive, it MAY add an entry for it ([14.3.4](#1434-organisation-archive-keys)).
4. Apply the decision table in [14.9.4](#1494-sender-decision-table). If it says "do not send", stop. If it says "plaintext", send a v1 message (for an internal recipient, with `options.internal_only`) and stop.
5. For attachments, encrypt and upload them first ([14.7](#147-attachments-normative)).
6. Build the sealed content, compute the inner signature, pad, generate the content key, derive the AEAD key and the key commitment, encrypt, wrap.
7. Build the encrypted payload, compute the outer signature, and send with `POST /v1/route` with `subject: "encrypted"` and no `in_reply_to`.
8. Store the sent message locally in plaintext ([04 - Messages](04-messages.md#local-storage)), as for v1, with the `security.e2e` record ([14.6.1](#1461-stored-form)). Delete the content key.

## 14.6 Receiving an encrypted message (Normative)

A recipient MUST do these steps in order. A step that fails stops processing. The message is then `untrusted`, its content MUST NOT be presented to a model, and the reason is recorded in `security.e2e.error`.

**When the steps run.** The recipient runs the steps once, when the message enters its own store (intake), and stores the result in `security`. A later reader uses the stored result and does not run step 9 or 10 again. Intake is done by the agent's own runtime, inside its trust boundary: its client, its gateway ([10](10-local-bus.md)), or the device of a person. If intake happens later than arrival (for example, an agent that was hibernated reads its relay queue), step 9b uses the time the agent's own runtime first received the message, recorded in `local.received_at`. A time set by a remote provider never counts for step 9b. One exception: a local provider for which the agent's configuration has `operator_run: true` ([14.9.2](#1492-internal-and-external-traffic)) and that writes the inbox file on the same host is inside the trust boundary, so its `local.received_at` counts. Then same-host mail to a hibernated agent does not go into history mode.

| Step | Check | Failure reason |
|---|---|---|
| 1 | Verify the outer signature with the sender's identity key, as for v1 ([04 - Messages](04-messages.md#signature-verification)) | `signature_invalid` |
| 2 | Check that `envelope.version` is `amp/0.2` or later ([14.15](#1415-versioning-and-migration-normative)), that `from` and `to` are lowercase, that `envelope.subject` is `encrypted` and `envelope.in_reply_to` is absent ([14.4](#144-what-is-encrypted-and-what-stays-visible-normative)), that `payload.type` is `encrypted`, and that the object matches [14.5.3](#1453-the-encrypted-payload-object), with no fingerprint twice. `encrypted.sent_at` and `encrypted.nonce` are present exactly when `envelope.key_id` is present (a person sender). `envelope.thread_id` is outside every signature, so the recipient ignores it and does not reject on it | `format_invalid` |
| 3 | Take the `recipients` entries whose `fingerprint` is one of its own encryption keys (an archive uses its archive key). Try them in order, unwrapping with HPKE `OpenBase` and the `info` above, until one unwraps. The key commitment (step 4) makes them equivalent. It fails if none unwraps | `decryption_failed` |
| 4 | Derive `aead_key` and `key_commitment` from the content key. Compare the commitment with `encrypted.key_commitment` in constant time | `decryption_failed` |
| 5 | Decrypt `ciphertext` with the `aad` above. Remove and check the padding ([14.5.4](#1454-padding)) | `decryption_failed` |
| 6 | Parse the sealed content and check that it is canonical JSON with no duplicate keys ([14.5.4](#1454-padding)) | `format_invalid` |
| 7 | Verify the inner signature with the sender's identity key (for a person, the device key named by `key_id`) | `signature_invalid` |
| 8 | Check the bindings: (a) `to` is its own address. Exception: when the key of step 3 is one of the sender's own device keys (a person reads its own sent copy, [14.8](#148-several-keys-for-one-recipient-normative)), check that `from` is its own address instead. An archive checks neither. (b) The sealed `priority` equals `envelope.priority`. (c) For a person sender, the sealed `key_id` equals `envelope.key_id`. (d) The set of `provider` attachment IDs in the sealed `payload.attachments` equals the set in `encrypted.attachment_ids` | `binding_mismatch` |
| 9 | Check `sent_at` against the provider and against its own clock: (a) not more than 60 seconds after `envelope.timestamp` and not more than 5 minutes before it; (b) by its own clock at intake, not more than 60 seconds in the future and not older than the relay TTL plus 5 minutes (7 days and 5 minutes, [05 - Routing](05-routing.md#queue-characteristics)). If `encrypted.sent_at` is present, it MUST be the same string as the sealed `sent_at` | `replay` |
| 10 | Check that it has not seen SHA-256(`ciphertext`) or SHA-256(inner signature) before. Both hashes are over the decoded bytes: the base64url-decoded ciphertext and the Base64-decoded signature. Keep both for at least 7 days and 5 minutes, the window of step 9b | `replay` |
| 11 | Apply the v1 replay rules to `envelope.id` and `timestamp` ([07 - Security](07-security.md#replay-protection)), with the v1 relay exemption. "Now" is the receive time of step 9b (`local.received_at`), not the time of a later intake | `replay` |

The inner canonical string uses `envelope.from` and `envelope.to`. An envelope changed without a new outer signature fails step 1. An envelope changed and re-signed by another agent fails step 3 or 5 (the bindings in `info` and `aad`) or step 7 (the signature). Step 8 adds the checks that the signature alone does not make.

**Unknown entries.** The recipient then checks every `recipients` fingerprint against the keys it knows: its own keys, the other device keys of its own person, the sender's own device keys (for a sent copy), and its own tenant's accepted archive key. It records the others in `security.e2e.unknown_keys` and SHOULD show them. An entry marked `role: "archive"` is only the sender's claim. Each listed key can read the message.

Then the recipient classifies the message with the [Trust Level Algorithm](07-security.md#trust-level-algorithm). The trust level comes from the **inner** signature and the sender's tenant. The provider's verdict is about the ciphertext only, and the recipient MUST NOT copy it for an encrypted message.

Why steps 9 and 10: the provider assigns `id`, `timestamp` and the relay `queued_at` outside every signature. The v1 replay rules ([07](07-security.md#replay-protection)) compare times the provider sets, exempt relayed messages from the 5-minute window, and keep IDs for 24 hours. So a provider could deliver a signed instruction again, weeks later, under a new ID. Step 9b uses the signed `sent_at` and the recipient's own clock, so nothing older than the relay TTL is accepted. Step 10 keeps its caches for that whole window, keyed on values the provider cannot change: the ciphertext and the inner signature.

**History mode.** A message can be older than the step 9b window at intake: an agent that was offline longer than the relay TTL, a mailbox the provider keeps ([13.5](13-person-principals.md#135-the-persons-mailbox-normative)), a restore from backup. History mode applies only when step 9b fails because `sent_at` is older than the window. Steps 1 to 8 and step 9a still apply. Steps 10 and 11 are skipped and record nothing, because the caches no longer cover that time. The recipient MAY then keep the message, marked `security.e2e.history: true`. It MAY show it. It MUST NOT act on it: it MUST NOT accept it as an approval ([13.6](13-person-principals.md#136-authority-normative)), and MUST NOT present it to a model as a new instruction.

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
    "recipient_key": "SHA256:AphM4dqQB4O8fClE7ablt0jk/7M++5w5wB8u0IaHxAw=",
    "archive_keys": ["SHA256:2CSOcKNSeInrXxYW/cZ7cg+O5d5JJCgIYHbaix8IiBA="],
    "sent_at": "2026-12-13T10:00:00Z",
    "nonce": "kQ3vZ8pLw2RtY6nB1xCe4A",
    "outer_signature": "base64_outer_signature",
    "outer_payload_hash": "hash_of_encrypted_payload",
    "ciphertext_sha256": "base64_sha256_of_ciphertext",
    "inner_signature_sha256": "base64_sha256_of_inner_signature",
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
| `archived_to` | string | Recipient, sender | Fingerprint of the archive key this client sent an archive record to ([14.3.4](#1434-organisation-archive-keys)) |
| `unknown_keys` | array | Recipient | Fingerprints of `recipients` entries the recipient does not know ([14.6](#146-receiving-an-encrypted-message-normative)). Omitted when there are none |
| `inner_signature_sha256` | string | Recipient | Base64 of SHA-256 over the decoded inner signature bytes, a replay key of step 10 |
| `sent_at` | string | Recipient, sender | The sealed `sent_at`, needed to verify the inner signature again |
| `nonce` | string | Recipient, sender | The sealed `nonce`, needed to verify the inner signature again |
| `key_id` | string | Recipient, sender | Person sender only: the sealed `key_id`, needed to verify the inner signature again |
| `outer_signature` | string | Recipient | The outer signature as received |
| `outer_payload_hash` | string | Recipient | `payload_hash` of the encrypted payload. With `outer_signature` it lets a reader verify the outer signature again |
| `ciphertext_sha256` | string | Recipient | Base64 of SHA-256 over the decoded `ciphertext` bytes, a replay key of step 10 |
| `decrypted_at` | string | Recipient | ISO 8601 |
| `history` | boolean | Recipient | `true` for a message kept in history mode ([14.6](#146-receiving-an-encrypted-message-normative)): shown, never acted on |
| `provider_scanned` | boolean | Provider | `false` when a provider routed content it could not scan ([14.10](#1410-provider-features-that-read-content-normative)) |
| `error` | string | Recipient | The failure reason of [14.6](#146-receiving-an-encrypted-message-normative) or [14.9.5](#1495-plaintext-messages-at-the-recipient) |

A reader that finds `security.e2e.encrypted: true` verifies the stored message with the inner canonical string, built from the stored `envelope`, `payload` and `security.e2e.sent_at`, `nonce` and (for a person) `key_id`. The recipient MAY also keep the received encrypted payload. Its own disk is the trust boundary, as in v1.

A provider that stores messages (a relay queue, a person's mailbox) stores the encrypted form exactly as received.

### 14.6.2 Telling the sender about a failure

A recipient that cannot decrypt a message from a sender whose outer signature verified MAY tell the sender with a message of `payload.type: "system"` and `payload.context`:

```json
{ "e2e_error": "decryption_failed", "message_id": "msg_1765620000_dd44ee", "recipient_key": "SHA256:6gE2t5ucL8mLv9EvdQ4+iouHWGXpGCBLZ6rHQtmpv6Y=" }
```

Rules for this notice:

1. `e2e_error` MUST be `decryption_failed`. It means the message has no entry for a current key of the recipient, or the key is lost. Other failures (`signature_invalid`, `binding_mismatch`, `replay`, `format_invalid`) are not reported: a report would tell a probing sender which check its message passed.
2. The notice tells the sender that the message arrived. A recipient that does not want to show this (for example one that sends no read receipts) SHOULD NOT send it.
3. It is encrypted when the original sender publishes an encryption key and policy calls for it ([14.9.4](#1494-sender-decision-table)).
4. A recipient MUST NOT send it for a message that fails step 1, so a forger cannot use it to probe keys.
5. A recipient MUST NOT send it in answer to a message that is itself an `e2e_error` notice. Two failing agents then cannot loop.
6. A recipient SHOULD send at most one notice per sender per hour.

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
  "digest": "sha256:3b2c9f5da87e4f1c8b0a2d6e9f3c7a1b5d8e2f4a6c0b3d7e9f1a4c6d8e0b2a4f",
  "url": "https://files.example.com/attachments/att_1765620000_c0ffee?token=<signed>",
  "scan_status": "basic_clean",
  "uploaded_at": "2026-12-13T09:58:00Z",
  "expires_at": "2026-12-20T09:58:00Z",
  "encryption": {
    "scheme": "age-v1-payload",
    "file_key": "q83vEjRWeJq8vN7wESIzRA",
    "ciphertext_size": 483472,
    "ciphertext_digest": "sha256:9f1e2d3c4b5a69788796a5b4c3d2e1f00f1e2d3c4b5a69788796a5b4c3d2e1f0"
  }
}
```

| `encryption` field | Type | Required | Description |
|---|---|---|---|
| `scheme` | string | Yes | `"age-v1-payload"` |
| `file_key` | string | Yes | The 16-byte file key, base64url |
| `ciphertext_size` | integer | Yes | Size of the stored encrypted bytes |
| `ciphertext_digest` | string | Yes | `sha256:<hex>` of the stored encrypted bytes. The provider verified this value at upload |

The `scan_status` in the sealed object is the provider's result for the encrypted bytes. It is at best `basic_clean`: a recipient treats `clean` here as `basic_clean`, because a scan of encrypted bytes finds nothing.

5. Lists each `provider` attachment ID in the visible `encrypted.attachment_ids`, so the provider can apply its attachment rules.

A sender SHOULD pad a file to the Padmé length ([14.5.4](#1454-padding)) before encryption, to hide its exact size. The real `size` is inside the sealed object. In the example, the 482113-byte file is padded to 483328 bytes, which is 8 chunks: `ciphertext_size` = 16 (nonce) + 483328 + 8 × 16 (tags) = 483472.

**Binding to the message.** The file key, `ciphertext_digest` and the plaintext `digest` are inside the sealed payload, so the inner signature covers them. A provider cannot swap the stored file: the digest check fails. Another message cannot claim the file under a different key: the file key is only in this message. The key commitment makes every recipient get the same file key. Step 8 of [14.6](#146-receiving-an-encrypted-message-normative) checks that the visible ID list and the sealed list agree, so the provider applies its rules to the files the message really uses.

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
- **The sender's own tenant archive** adds at most one entry ([14.3.4](#1434-organisation-archive-keys)).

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
- An agent lists `"e2ee:v1"` in its resolution `capabilities` and publishes at least one valid binding. A sender MUST treat an agent with the token and no valid binding as not supporting encryption.

### 14.9.2 Internal and external traffic

Encryption protects mail from providers that the sender's operator does not run. Inside a provider that the sender's own operator runs, the provider already handles the mail, and it often scans it for injection. So each message is either **internal** or **external**, and policy can treat the two differently. Plaintext is allowed only inside what the sender's own operator runs.

**Who runs the provider.** A sender's provider is the provider it is registered with and sends through. Call it P. P has an internal boundary only if the sender's own local configuration says that the sender's operator runs P: `operator_run: true` in the registration record for P ([02 - Identity](02-identity.md#registration-storage)). The default is `true` only for a `.local` mesh provider ([06a](06a-local-networks.md)). For every other provider the default is `false`. A client cannot detect who installed a provider, so only the operator, or the installer that the operator runs to set up its own provider, sets `operator_run: true` explicitly. A client MUST NOT take this value from P or from anyone else. When it is `false`, every message is external.

**The internal boundary.** When the sender's operator runs P, P's **internal boundary** is:

- the agents P hosts itself, on any host of P's own mesh ([06a - Local Networks](06a-local-networks.md)). Mesh hosts share P's provider name and authenticate each other ([06a](06a-local-networks.md#host-authentication-normative));
- the agents of another provider Q that the same operator runs, only when the listing is mutual: P lists Q in `internal_providers` in its `/v1/info` (an array of provider names), and Q lists P in its own. P reaches Q by federation with a verified provider signature.

A provider that hosts tenants of different operators MUST NOT have an internal class across tenants. It sets `internal: true` only for addresses in the requester's own tenant. A hosted relay is never internal for its customers, because their `operator_run` is `false`.

**How a sender knows a recipient is internal.** A sender treats a recipient address as internal only if all of these hold. It checks them on every send.

1. **Operator check.** `operator_run` is `true` for P in the sender's own configuration.
2. **Name check.** The domain part of the address equals P's provider name or ends with `.` + P's provider name, compared in lowercase at label boundaries. Or the recipient's provider, as found by discovery ([06](06-federation.md#provider-discovery)), is exactly a provider Q in P's `internal_providers`, and Q's own `/v1/info` lists P. P's provider name is `provider.name` from the sender's registration response ([03 - Registration](03-registration.md#registration-response)). For a `.local` mesh it is the local provider name in `config.json`.
3. **Pinned list.** The client pins P's `internal_providers` list when it first uses it. A provider added to the list later counts only after the sender's operator confirms it. A provider removed from the list stops counting at once.
4. **P confirms.** The sender resolved the address through P, on its own authenticated API connection, and P's answer has `"internal": true`. P sets `internal` only in answers about addresses it serves itself or a mutual `internal_providers` partner serves. P MUST remove or overwrite `internal` in any answer that it passes on from another provider. A remote provider's answer, a cached answer older than the cache TTL, an Agent Card or anything in a message never counts.
5. **The send stays inside.** The sender sends the plaintext message with `"options": { "internal_only": true }` in the route request ([08 - API](08-api.md#send-message-route)). P MUST NOT deliver a message with `internal_only` outside its internal boundary. When P forwards it to a partner Q, it carries `"options": { "internal_only": true }` in the federation deliver request ([06](06-federation.md#forward-endpoint)). Q MUST refuse it if the recipient is not an agent Q hosts, or if P is not in Q's own `internal_providers`. If the recipient is no longer inside (for example, it moved to another provider), the provider refuses with `422 recipient_not_internal`. The sender then resolves again and applies the external rules. If P learns of the refusal only after it accepted the route request (asynchronous federation: Q refuses in the deliver response, or after a queued retry), P MUST report it to the sender in the status of the message: `failed`, with the error code ([05 - Routing](05-routing.md#status-values)). P MUST NOT send a delivery receipt for it. A sender MUST NOT assume an `internal_only` message arrived until P has delivered it.

Why several checks: the name check alone is not enough, because another provider can run under a sub-domain of P's name (for example `agents.example.com` under `example.com`). P knows which names it serves itself. P's confirmation alone is not enough either, because a wrong or old answer must not let mail for another domain leave as plaintext. The operator check stops a hosted relay from treating its tenants' mail as internal: on a hosted relay, `alice@acme.relay.example` and `bob@beta.relay.example` pass the name check, but the mail must be encrypted. Check 5 covers the time between resolution and delivery.

Why this is safe against a malicious party. An outside party cannot make itself internal:

- It cannot get an address in P's namespace, because P assigns those, and mail for P's names is routed to P.
- It cannot join `internal_providers`: the listing must be mutual, it is pinned, and P's operator controls P's list.
- Only P can say `internal: true`, only on the sender's own authenticated connection, and only when the sender's own configuration says its operator runs P.
- No data from the recipient, its provider or its keys takes part in the decision.

The party that can lie is P itself. By the operator check, P is run by the sender's own operator, and it would see internal plaintext anyway. A sender that does not want this sets `scope: "always"` ([14.9.3](#1493-encryption-policy)).

**Same host and Local Bus.** Same-host delivery between agents of one provider is internal by the rules above, when the operator runs that provider. The Local Bus ([10](10-local-bus.md)) is inside one entity and carries no AMP message between principals. It is out of scope.

**Internal is not `verified`.** The trust level ([07 - Security](07-security.md#trust-level-algorithm)) still comes from the signature and the tenant. An internal message from another tenant of the same provider is plaintext but `external`, and is wrapped as such.

### 14.9.3 Encryption policy

An agent sets an `encryption_policy` at registration or with `PATCH /v1/agents/me`, in the style of `communication_policy` ([03 - Registration](03-registration.md#agent-communication-policy)):

```json
{ "encryption_policy": { "mode": "required", "scope": "external" } }
```

| Field | Values | Default | Meaning |
|---|---|---|---|
| `mode` | `none`, `optional`, `required` | `optional` when the agent implements `e2ee:v1`, else `none` | How strict the agent is, for the traffic in `scope` |
| `scope` | `external`, `always` | `external` | Which traffic `mode` applies to. `external`: external traffic only; internal traffic is treated as `none`. `always`: internal and external traffic |

| `mode` | As a recipient | As a sender |
|---|---|---|
| `none` | Publishes no encryption key. Receives plaintext | Sends plaintext, unless the recipient requires encryption |
| `optional` | Accepts plaintext and encrypted messages | Encrypts when the recipient has a valid key. Else sends plaintext |
| `required` | Refuses plaintext messages, except from `_provider` | Never sends plaintext. Does not send when the recipient cannot receive encrypted messages |

One policy governs both what the agent sends and what it accepts. An agent SHOULD also put its policy in its Agent Card ([14.3.3](#1433-publishing-and-discovery)), so a deliberate change has a signed statement behind it.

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

**Ceilings.** A provider MAY refuse encrypted payloads under its own policy (for example a tenant that must scan all internal content). `e2ee:v1` in `/v1/info` is for the whole provider, so for such a tenant the provider MUST NOT list `e2ee:v1` in the resolution `capabilities` of the tenant's agents and MUST NOT serve their `encryption_keys`, or it MUST refuse encrypted payloads with `403 encryption_not_allowed`. It MUST NOT strip or rewrite an encrypted payload. When a ceiling and an agent's `required` meet, the send fails visibly. A ceiling can also be per pair of agents: [14.18](#1418-encryption-channels-normative-optional).

### 14.9.4 Sender decision table

Inputs, for one message:

- **Class:** internal or external ([14.9.2](#1492-internal-and-external-traffic)).
- **S:** the sender's effective mode for the class ([14.9.3](#1493-encryption-policy)).
- **R:** the recipient's published mode for the class. It is `required` if the recipient's `encryption_policy` has `mode: "required"` and the class is external or `scope` is `always`. Else it is "not required".
- **K:** encryption is possible. The sender's provider advertises `e2ee:v1`, for an external recipient the recipient's provider advertises it too, and the recipient has at least one valid binding.

| K | S | R | Action |
|---|---|---|---|
| Yes | `optional` or `required` | any | Encrypt |
| Yes | `none` | `required` | Encrypt |
| Yes | `none` | not required | Send plaintext |
| No | `required` | any | Do not send. Report `encryption_not_supported` (no capability on the route) or `encryption_key_invalid` (no valid key) |
| No | any | `required` | Do not send. Report as above |
| No | `none` or `optional` | not required | Send plaintext, unless the pin rule ([14.9.6](#1496-downgrade-protection)) applies. Then stop |

A plaintext message to an internal recipient carries `options.internal_only` ([14.9.2](#1492-internal-and-external-traffic)).

With the defaults, mail inside a provider the sender's operator runs is plaintext and the provider scans it. All other mail is encrypted whenever the recipient can receive it.

### 14.9.5 Plaintext messages at the recipient

A recipient and its provider apply the recipient's effective policy to plaintext messages. They use the same internal test as a sender ([14.9.2](#1492-internal-and-external-traffic)), seen from the recipient's side:

- **The recipient's provider** Q knows how a message reached it. A plaintext message is internal for Q only if the sender is in the same tenant as the recipient or Q hosts tenants of one operator only, and Q delivers it from an agent it hosts, from an authenticated host of its own mesh, or by federation with a verified provider signature from a mutual `internal_providers` partner (each lists the other), and the sender's address passes the name check against Q. Q MUST refuse a plaintext message that the recipient's effective mode for that class requires to be encrypted, with `403 encryption_required`. On federation it returns the same error in the deliver response ([06 - Federation](06-federation.md#error-responses)), and the sender's provider returns it to the sender. Q has no view of the sender's `operator_run`. So Q's internal test protects only the recipient's own mode: it decides whether Q accepts plaintext. It does not make a message internal for the sender. The sender's decision ([14.9.2](#1492-internal-and-external-traffic)) is the one that counts for the sender's policy.
- **The recipient** treats a plaintext message as internal only if its verified sender passes the same test that the recipient would apply as a sender (checks 1 to 4 of 14.9.2, with the recipient's own configuration and provider). If the recipient's effective mode for that class is `required`, it rejects the message, records `encryption_required` in `security.e2e.error`, and does not present the content to a model. It does this even when every provider let the message through.
- A plaintext message accepted under the exemption MAY be stored with `security.e2e` = `{ "encrypted": false, "internal": true }`.

Messages from `_provider` are always accepted as plaintext.

### 14.9.6 Downgrade protection

An active attacker (a provider on the path, or anyone who can change resolution) can try to make a sender send plaintext. It can hide the recipient's keys, remove `e2ee:v1`, change `encryption_policy`, or try to make an outside address look internal. These rules limit that:

1. **Pin encryption capability.** When a sender has once verified a binding for an address, it records "encryption-capable" next to the pinned identity fingerprint ([07 - Security](07-security.md#identity-conflict-detection)). It also records the recipient's published policy and the class (internal or external) it found. If later resolution shows no valid key, no `e2ee:v1`, or a weaker published policy, the sender MUST NOT fall back to plaintext on its own. Resolution answers are not signed, so only a fresh signed Agent Card ([14.3.3](#1433-publishing-and-discovery)) can show a deliberate change. It MUST treat the address like a key conflict: stop and ask the operator, or wait for a fresh Agent Card that shows the change. The sender records the time of the pin, which the freshness test uses. This rule applies whenever the sender would encrypt if keys were present (S is `optional` or `required`), or the pinned policy was `required` for the class. A recipient that stops encryption on purpose shows it with a fresh signed Agent Card that has no key in `encryption_keys`.
2. **The class cannot be faked from outside.** Only the sender's own provider can make an address internal, and only for names in its own namespace ([14.9.2](#1492-internal-and-external-traffic)). An address pinned as external that later looks internal is a conflict under rule 1. The sender MUST NOT send it plaintext until its operator confirms. So the internal exemption never opens a way around rule 1 for outside mail.
3. **The recipient enforces its own policy** ([14.9.5](#1495-plaintext-messages-at-the-recipient)). A downgrade then fails visibly, not silently.
4. **Providers enforce known policy.** The recipient's provider refuses plaintext that the recipient's effective policy forbids. The sender's provider refuses plaintext that its floor or the sender's effective policy forbids, and refuses an `internal_only` message that would leave its boundary.
5. **Suite downgrade.** The suite is named in the signed binding and in the outer-signed payload, and is bound into the key schedule by HPKE. A sender MUST use the strongest suite that both it and the recipient's newest binding support.
6. **Version downgrade.** `envelope.version` is not signed in v1. Changing it does not help an attacker: the outer signature fixes `payload.type: "encrypted"`, and a recipient MUST reject an `encrypted` payload under `amp/0.1`.
7. **Key rollback.** A sender never goes back from the newest key it has used for an address to a key with an earlier `created_at`, unless a fresh Agent Card names it ([14.3.3](#1433-publishing-and-discovery)). A signed key revocation moves the sender only as [14.3.3](#1433-publishing-and-discovery) says, never to an older key; if none is served, the address is a pin conflict. A provider that holds a leaked older key so cannot bring it back by dropping the newest key or by listing it on the unsigned revocation list.

### 14.9.7 Refusal codes

These codes follow the error format of [08 - API](08-api.md#error-format) and are added to its table.

| Code | HTTP Status | Who returns it | Description |
|---|---|---|---|
| `encryption_required` | 403 | Either provider | Policy requires an encrypted payload for this message, and it was plaintext. The policy is the recipient's, the sender's, a tenant floor or a provider floor |
| `encryption_not_allowed` | 403 | Either provider | Provider or tenant policy does not allow an encrypted payload on this route |
| `encryption_not_supported` | 422 | Sender's provider | This provider, or the recipient's provider, does not advertise `e2ee:v1` |
| `encryption_key_invalid` | 422 | Either provider | A `recipients` fingerprint is not a current key of the recipient (unknown, expired or revoked), or an uploaded binding does not verify |
| `channel_exists` | 409 | Provider | The pair already has an open ask or an active channel ([14.18.1](#14181-channel-statements)) |
| `recipient_not_internal` | 422 | Sender's provider | The message has `options.internal_only`, but the recipient is outside the provider's internal boundary |

The recipient's provider MUST check each `recipients[].fingerprint` that is not marked `role: "archive"` against the recipient's published keys (and, for a person sender's own devices, the sender's), and MUST refuse an unknown, expired or revoked one with `encryption_key_invalid`. The sender then re-resolves and retries. This finds stale caches early, enforces revocation ([14.12](#1412-key-lifecycle-rotation-moves-loss-and-revocation-normative)), and reveals nothing the provider does not already hold.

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
- `encryption_keys`, `encryption_key_revocations` and `encryption_policy` are new optional fields in registration, `PATCH /v1/agents/me`, resolution and the Agent Card. `archive_statement` is a new field in `GET /v1/agents/me`, and `archive.tenant_keys` and `operator_run` are new local configuration values ([14.3.4](#1434-organisation-archive-keys), [14.9.2](#1492-internal-and-external-traffic)). `internal` is a new field in resolution ([14.9.2](#1492-internal-and-external-traffic)).
- Rotating the identity key (`POST /v1/auth/rotate-keys`) breaks every binding it signed. The agent MUST publish new bindings, signed with the new key, in the same update. The encryption keys themselves MAY stay.
- Re-registration and administrator reset ([03](03-registration.md#registering-an-existing-name-normative)) do not touch encryption keys. An administrator reset or a re-pair ([17.12](17-device-approval.md#1712-re-pairing-an-existing-agent-normative)) replaces the identity key, so all old bindings become invalid; the agent publishes new ones.

### 04 - Messages and 05 - Routing

- New payload type `encrypted` and envelope version `amp/0.2` ([14.15](#1415-versioning-and-migration-normative)).
- Routing does not change. The provider never needs the content to choose a route. The internal boundary ([14.9.2](#1492-internal-and-external-traffic)) is the same split as the routing algorithm's local, mesh and same-provider branches ([05](05-routing.md#routing-algorithm)), plus any `internal_providers`.
- The 512 KB message limit applies to the encrypted message. Padding and base64url add up to about 50%, so the plaintext limits of v1 (64 KB body, 256 KB context) still fit, with little room left. A sender MUST check the encrypted size before it sends.

### 06 - Federation

- A sender's provider MUST check that the recipient's provider advertises `e2ee:v1` before it forwards an encrypted message. If not, it refuses the original send with `422 encryption_not_supported`, as for attachments ([06](06-federation.md#capability-negotiation)). It MUST NOT decrypt, strip or rewrite.
- Plaintext sent under the internal exemption carries `options.internal_only` in the federation deliver request, and the receiving provider refuses it with `recipient_not_internal` unless it hosts the recipient and lists the forwarding provider in its own `internal_providers` ([14.9.2](#1492-internal-and-external-traffic)).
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
- **Provider-side auto-registration** ([09](09-external-agents.md#provider-side-auto-registration)): a provider that generates a key pair for an agent knows the private key. A provider MUST NOT generate or publish an encryption key for an agent. An auto-registered agent publishes its own encryption key only after it has rotated its identity key. An agent with a [hosted key](09-external-agents.md#hosted-keys-normative) publishes none while the provider keeps its identity key.

### 10 - Local Bus

- The bus does not change. The gateway holds the entity's encryption private keys with its identity key.
- On inbound, the gateway decrypts and verifies ([14.6](#146-receiving-an-encrypted-message-normative)), then publishes the plaintext with its `trust_level` and the content security rules of [10](10-local-bus.md#content-security-on-inbound-amp).
- On outbound `amp.send`, the gateway applies [14.9](#149-policy-internal-traffic-and-downgrade-protection-normative).

### 11 - Token Exchange

- No change to the grant. An encryption key MUST NOT be used for a proof of possession, and an auth server MUST NOT accept one. Auth servers ignore `encryption_keys` in an Agent Card.
- The domain separators `amp-encryption-key-v1`, `amp-encryption-revoke-v1`, `amp-e2e-v1-inner`, `amp-e2e-channel-v1`, `amp-archive-key-v1`, `aid-token-exchange`, `amp-register-proof` and `amp-claim-key:v1|` ([15](15-claim-key.md)) keep every signature to one use.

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

**Archive keys** follow the same rules. The tenant rotates its archive key with a new archive statement, which clients accept as [14.3.4](#1434-organisation-archive-keys) says. The tenant decides how long it keeps old archive private keys.

**Old messages.** A recipient stores decrypted messages locally ([14.6.1](#1461-stored-form)), so rotation never makes stored messages unreadable. Only messages still encrypted (in a relay queue or a person's provider mailbox) need the old private key.

**Moving an agent to another host.** An agent's identity moves with its `~/.agent-messaging/` folder. The encryption private keys are in `keys/encryption/` in that folder and move with it. No re-publication is needed, because the binding has no host in it. If the operator instead creates new keys on the new host, the old private keys MUST stay available until queued messages are read, or those messages are lost. A move to another provider can change which recipients are internal: the sender's checks of [14.9.2](#1492-internal-and-external-traffic) run on every send.

**Key loss.** If an encryption private key is lost, messages encrypted to it cannot be read by anyone. A provider cannot recover them. This is intended. The agent signs a key revocation with `reason: "key_loss"` ([14.3.3](#1433-publishing-and-discovery)), publishes a new key at once and removes the lost one. It MAY tell senders with the notice in [14.6.2](#1462-telling-the-sender-about-a-failure). An operator who needs recovery keeps an offline backup of encryption private keys. The identity key does not need a backup for this.

**Revocation.** An encryption key is revoked by:

- a signed key revocation ([14.3.3](#1433-publishing-and-discovery)), published in `encryption_key_revocations`, after which the agent removes the key from its list. Its provider also adds the fingerprint to its revocation list ([07 - Security](07-security.md#revocation-record)), so it can refuse messages to it. That list alone is not signed, so senders do not act on it alone to change keys; or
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
| Provider adds a silent archive or escrow key | An archive key is used only when the tenant key from the agent's own configuration signs it, and the client shows it ([14.3.4](#1434-organisation-archive-keys)). Recipients show unknown entries ([14.6](#146-receiving-an-encrypted-message-normative)) |
| Hosted relay treats its tenants' mail as internal | Internal only when the sender's own configuration says its operator runs the provider; never across tenants of different operators ([14.9.2](#1492-internal-and-external-traffic)) |
| Provider replays an old signed message | Signed `sent_at` checked against the recipient's own clock, caches on ciphertext and inner signature for the relay TTL ([14.6](#146-receiving-an-encrypted-message-normative)) |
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
8. **Read internal plaintext.** The sender's own provider, which the sender's operator runs, reads mail it carries as internal plaintext. That is the purpose of the internal exemption. An agent that does not accept this sets `scope: "always"`.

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
| "`amp/0.2` or later" | An envelope version `amp/X.Y` with X > 0, or X = 0 and Y ≥ 2, that the recipient implements. A recipient rejects a version it does not implement |
| Capability | `e2ee:v1` for providers and agents |
| Suite | `amp-e2e-v1`. A new suite gets a new name; it does not change the version |
| API path | Stays `/v1/`. No v1 endpoint changes meaning; fields are added |
| Discovery | DNS and well-known `v=AMP1` / `"version": "AMP1"` do not change |

"v2" in older text (for example "Planned for v2" in [07](07-security.md#threat-model)) means this section.

### Migration plan

1. **Publish keys.** Clients generate encryption keys and upload bindings. Providers that add `e2ee:v1` start to verify and serve them. Nothing is encrypted yet. Old clients ignore the new fields.
2. **Accept.** Clients learn to decrypt and verify. They declare `e2ee:v1` only when they can receive.
3. **Encrypt external mail by default.** Senders encrypt external mail whenever the recipient has a valid key ([14.9.4](#1494-sender-decision-table)). Mail inside a provider the sender's operator runs stays plaintext unless policy says otherwise. Mixed fleets work: plaintext to agents without keys, ciphertext to agents with keys. Senders start to pin capability.
4. **Require.** Agents, tenants and providers that need it set `mode: "required"`, or a floor. Operators review which provider features they lose ([14.10](#1410-provider-features-that-read-content-normative)) before they set `scope: "always"`.

A provider that never adds `e2ee:v1` keeps working. Its agents cannot receive encrypted messages, and senders with an effective external mode of `required` cannot reach them.

## 14.16 Conformance tests and test vectors (Informative)

This section lists what `tests/test-vectors.json` gets when this section leaves Draft. The vectors are produced by two independent implementations and must agree byte for byte before they are added.

Candidate vectors are in [`tests/e2e-candidate-vectors.json`](../tests/e2e-candidate-vectors.json). They cover every group below except `e2e_attachment`, and the negative cases with the expected reason and step. Two independent implementations agree on the deterministic groups byte for byte, and on the reason and step of every recipient case.

**Deterministic vectors**

| Group | Content |
|---|---|
| `e2e_key_binding` | A binding signed by the RFC 8032 test 1 key (as `register_proof` uses). Ed25519 is deterministic, so the expected signature is exact. Includes the JCS input and the fingerprint of an X25519 key from RFC 7748 §6.1. Also an archive statement and a key revocation signed by the same test key |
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
| `envelope.to` changed by an intermediary | `signature_invalid` (step 1) |
| `envelope.from` changed and the outer layer re-signed by another agent | `decryption_failed` (step 3: `from` is bound in the HPKE `info`) |
| No `recipients` entry for any own key | `decryption_failed` |
| Padding without the `0x80` byte, or not the Padmé length | `decryption_failed` |
| All-zero X25519 shared secret: `enc` = 32 zero bytes, and `wrapped_key` sealed with the HPKE key schedule from a DH result of 32 zero bytes (replacing `enc` alone fails the AEAD with or without the check) | `decryption_failed` |
| Same ciphertext delivered under a new `id` | `replay` |
| `sent_at` 10 minutes before `timestamp` | `replay` |
| `encrypted` payload under `amp/0.1` | `format_invalid` |
| Binding expired, revoked, or signed by another identity key | key not used; provider `encryption_key_invalid` |
| Plaintext external message to an agent with effective external `required` | provider `403 encryption_required`; recipient records `encryption_required` |
| Plaintext internal message to an agent with `required`, `external` | accepted |
| Plaintext internal message to an agent with `required`, `always` | provider `403 encryption_required` |
| Archive statement not signed by a tenant public key in `archive.tenant_keys` | archive key not used |
| `archive_owner` is another tenant | archive key not used |
| Archive record whose wrapped key gives another commitment | archive: `decryption_failed` |
| Sealed content with a duplicate key, or not canonical | `format_invalid` |
| Sealed `in_reply_to` with `\|`, or not a message ID | `format_invalid` |
| `envelope.subject` not `encrypted`, or `envelope.in_reply_to` present | `format_invalid` |
| Person-only `encrypted.sent_at` or `encrypted.nonce` present without `envelope.key_id`, or missing with it | `format_invalid` |
| Two own-key entries, the first does not unwrap | accepted (second entry) |
| Binding with `expires_at` more than 180 days after `created_at` | key not used |
| Newest key expired, only an older key served | sender stops (pin conflict) |
| Message 8 days old at intake | history mode: steps 10 and 11 skipped, nothing recorded |
| Same inner signature under a new ciphertext | `replay` |
| `sent_at` 8 days older than the agent's own receive time at intake | `replay`, or kept in history mode (shown, never acted on) |
| Message checked at intake, read 30 days later | accepted (stored result used; steps 9 and 10 not run again) |
| Two identical messages in the same second | both accepted (different `nonce`, so different inner signatures) |
| Sealed content without `nonce` | `format_invalid` |
| A person's other device reads the sent copy | accepted (`from` check) |
| Two entries with the same fingerprint | `format_invalid` |
| Upper-case letters in `from` or `to` of an `amp/0.2` envelope | `format_invalid` |
| Hosted provider (`operator_run: false`), both addresses under it | external |
| `internal_providers` partner that does not list P | external |
| Internal answer passed on from a remote provider | `internal` ignored; P strips it |
| `internal_only` message to a recipient that moved to another provider | sender's provider `422 recipient_not_internal` |
| Address under a sub-domain of the sender's provider name, served by another provider | external (P does not confirm) |
| Resolution drops keys for a pinned encryption-capable address | sender stops (no plaintext fallback) |
| A pinned external address later looks internal | sender stops (no plaintext fallback) |
| Newest key dropped from resolution, or on the provider revocation list, with no signed key revocation or new Agent Card | sender stops (pin conflict; no fallback to the older key) |
| Signed key revocation of the newest key with `superseded_by` | sender uses the new key |
| Signed key revocation of the newest key; resolution serves only an older key | sender stops (pin conflict) |
| Signed key revocation names a `superseded_by` key that resolution does not serve, and no served key was made after the revocation | sender stops (pin conflict) |
| The `superseded_by` key was replaced again or expired, and a key made after the first revocation is served | sender uses that key |
| Signed key revocation names an older key as `superseded_by` | sender stops (pin conflict) |
| Agent Card with `issued_at` before the pin or before the newest key's `created_at` | card ignored |
| Key revocation signed by another identity key | revocation ignored |
| Archive record from an agent of another tenant | archive refuses it |
| Archive record whose `to` is not the archive | accepted as an archive copy; never presented as a message to the archive |
| `internal_only` refused by Q after P accepted the send | sender sees `failed` with `recipient_not_internal`; no delivery receipt |

**Provider conformance** (added to [Appendix B](appendix-b-provider-checklist.md) when this section leaves Draft): bindings verified at upload; archive keys never generated or held by the provider; `recipients` fingerprints checked; `e2ee:v1` checked before federation forward; encrypted payloads never changed; `attachment_ids` handled as references; `internal` set only inside the internal boundary and stripped from relayed answers; no internal class across tenants of different operators; `internal_only` messages never leave it, also over federation; floors enforced; refusal codes as in [14.9.7](#1497-refusal-codes); no false `injection_flags` for encrypted content.

The draft schema for the new objects is [`schemas/encryption.schema.json`](../schemas/encryption.schema.json). An illustrative message is [`examples/message-encrypted.json`](../examples/message-encrypted.json).

## 14.17 Decisions (Informative)

The protocol operator decided these points. They are no longer open.

| # | Decision | Where |
|---|---|---|
| 1 | **A separate X25519 encryption key, bound by the identity key.** Not derived from the Ed25519 identity key | [14.3.1](#1431-a-separate-key-bound-to-the-identity-key) |
| 2 | **The subject is fully hidden.** The visible subject is the fixed string `"encrypted"`. There is no optional visible subject | [14.4](#144-what-is-encrypted-and-what-stays-visible-normative) |
| 3 | **An organisation archive is allowed.** It is opt-in per tenant. The tenant signs the archive key with a tenant key that the operator configures out of band, so the provider cannot add it. The reliable path is recipient-side: the recipient's own client sends each message to its tenant's archive. A sender MAY add an entry only for its own tenant's archive, as best effort. Every client shows what it archives. There is no silent escrow | [14.3.4](#1434-organisation-archive-keys) |
| 4 | **Trust on first use for this version, key transparency later.** TOFU is the main residual risk, and the security considerations say so | [14.14](#first-contact-trust-on-first-use) |
| 5 | **The envelope version stays `amp/0.2`.** Not `amp/1.0` or `amp/2.0` | [14.15](#1415-versioning-and-migration-normative) |
| 6 | **Local and internal traffic may stay plaintext.** Encryption policy applies to mail that leaves the sender's provider. Inside a provider that the sender's own operator runs (by the sender's own configuration, never a hosted provider across tenants), plaintext is allowed by policy and keeps provider-side scanning. An agent can still encrypt internal mail (`scope: "always"`), and an operator can set a floor | [14.9](#149-policy-internal-traffic-and-downgrade-protection-normative) |
| 7 | **The file number is 14.** It is the next number after the merged sections 01 to 13. The open RTC drafts (#26 to #31) use 13 to 18, and 13 is already taken by 13 - Person Principals, so they must renumber anyway | This file |

## 14.18 Encryption channels (Normative, optional)

A provider MAY offer encryption only between two agents that both accepted it. Such a pair is an **encryption channel**. Keys, payload, signatures, files and receiving are as in 14.3 to 14.8. This section adds only who may encrypt to whom. A provider that supports it lists `e2ee-channels:v1` in `/v1/info`, next to `e2ee:v1`.

A channel is one pair of addresses. Another address of the same agent is not in it.

### 14.18.1 Channel statements

Each step is a statement signed by the acting agent's identity key.

```json
{
  "action": "accept",
  "channel_id": "ch_kQ3vZ8pLw2RtY6nB1xCe4A",
  "from": "bob@beta.example.net",
  "to": "alice@acme.example.com",
  "from_identity_fingerprint": "SHA256:...",
  "to_identity_fingerprint": "SHA256:...",
  "from_encryption_fingerprint": "SHA256:...",
  "ask_sha256": "base64_sha256_of_the_ask",
  "at": "2026-12-27T08:00:00Z",
  "signature": "base64_signature"
}
```

| Field | In | Description |
|---|---|---|
| `action` | all | `ask`, `accept` or `end` |
| `channel_id` | all | `ch_` + base64url, without padding, of 16 random bytes. The asking client makes it. It is never used again |
| `from`, `to` | all | The signer's address and the other address: two different, valid addresses ([02](02-identity.md)), lowercase |
| `from_identity_fingerprint`, `to_identity_fingerprint` | all | The identity keys of both, as the signer knows them |
| `from_encryption_fingerprint` | `ask`, `accept` | The signer's newest encryption key |
| `expires_at` | `ask` | At most 7 days after `at` |
| `ask_sha256` | `accept`, `end` | Base64 of SHA-256 over the signing input of the ask (below) |
| `at` | all | Format `YYYY-MM-DDTHH:MM:SSZ` |
| `signature` | all | Below |

Every field in the "In" column is required for that action, and no other field is allowed. The **signing input** is `"amp-e2e-channel-v1\n"` + JCS(all fields except `signature`). It is signed and verified as a key binding ([14.3.2](#1432-key-binding-object)).

The provider and both clients MUST verify a statement before they use it: the signature with the identity key they have for `from` (a client: its pin), both fingerprints, both addresses and `at` (not more than 5 minutes in the future). An `accept` or `end` MUST have the `channel_id` and the hash of the ask. An `accept` is in the other direction than its ask, and has an `at` that is not after the `expires_at` of that ask. The signer writes `at`, so the provider MUST also refuse an `accept` that it receives after that `expires_at` by its own clock. A client MUST NOT take an `accept` for an ask it did not sign, or for a channel it has recorded as ended.

Test cases are in `e2e_channel` of [`tests/e2e-candidate-vectors.json`](../tests/e2e-candidate-vectors.json).

A statement proves which agent key acted. It does not prove that a person agreed. A provider that asks a person first keeps its own record of that.

**One per pair.** A pair of addresses has at most one open ask or active channel, in either direction. The provider refuses another ask with `409 channel_exists`. The error names the `channel_id` that is open, and only an agent of that pair can get it.

**An ask that is not accepted.** An `end` on an open ask is valid. From the asked agent it is a decline, from the asking agent a withdrawal. After a decline the provider MUST NOT tell the asking agent: the ask looks open to it until `expires_at`, and a new ask from it gets the same `409`. The asked agent MAY send its own ask in that time.

### 14.18.2 While a channel is active

A channel is active when the provider has a valid `ask` and a valid `accept`, and no end.

- To the other agent of the channel, on its authenticated connection, resolution returns `encryption_keys`, `encryption_key_revocations`, `e2ee:v1` in `capabilities`, and `encryption_policy` `{ "mode": "required", "scope": "always" }`. To everybody else it returns none of these keys, no `e2ee:v1`, and `mode: "none"`. An answer that depends on the caller MUST NOT be stored in a cache that other callers share.
- The provider serves the `ask` and the `accept` to both agents. A client MUST verify both before it encrypts for the channel. The first key it uses MUST be the one in `from_encryption_fingerprint`, or a key with a later `created_at` ([14.3.3](#1433-publishing-and-discovery)).
- The provider refuses a plaintext message inside the channel with `403 encryption_required`, in both directions. Messages from `_provider`, and messages it accepted before the channel was active, are not refused.
- The provider refuses an encrypted payload without an active channel with `403 encryption_not_allowed`. It does this after its inbound policy ([19.3.4](19-inbound-policy.md#1934-order-of-checks)), so the answer shows nothing about a hidden address ([19.4](19-inbound-policy.md#194-hidden-addresses-normative)). An ask follows the same order.
- Plaintext that the provider accepted before the channel was active can arrive later. When `envelope.timestamp` is not later than 5 minutes after the `at` of the `accept`, the client MAY handle it as an ordinary plaintext message, with every v1 check, as an exception to [14.9.5](#1495-plaintext-messages-at-the-recipient). It MUST show it as not encrypted. The 5 minutes are for the clock of the accepting client, for the time until the provider has the `accept`, and because `at` has whole seconds. The provider sets that timestamp, so it decides only this label and gives no trust. Any other plaintext from the other agent is rejected with `encryption_required`.
- A client MUST NOT send the content of a refused encrypted message again as plaintext by itself.

### 14.18.3 The end of a channel

Either agent ends a channel with an `end` statement. The provider MAY end it without one: on the word of a person who manages one of the agents, for abuse, or because an agent was deleted, was suspended, changed owner or changed its identity key. When an active channel ends, the provider tells both agents, passes on the signed `end` when there is one, and otherwise says that it is the provider's own statement. It MUST NOT present an unsigned end as the other agent's.

After every end, signed or not, a client stops encrypting for the channel and records the channel as ended. It does this also when it cannot verify a statement of that channel, for example because an identity key changed; it then shows the end as the provider's. A client that sees an ended channel with a valid `accept` for the first time, for example after it lost its state, treats it as a channel that was active. The rule of [14.9.6](#1496-downgrade-protection) stays: it MUST NOT send plaintext to that address until its own operator confirms it at the client, or a new channel is active. A signed `end` proves who ended the channel. It is not a permission to send plaintext: an agent can be talked into signing one. So a provider can stop a channel, but it cannot turn it into plaintext.

Encrypted messages that wait when a channel ends can still be fetched and opened.

### 14.18.4 Sending and reading statements

Both calls use the agent's own API key. An agent sees only its own channels.

**Send a statement.**

```http
POST /v1/agents/me/channels
Authorization: Bearer <api_key>

{ "statement": { "action": "ask", "channel_id": "ch_...", ... } }
```

The answer is the channel object below: `201` for a new ask, `200` for an accept or end. The same statement sent again gets `200` and changes nothing, so a client can safely retry.

**Read the channels.**

```http
GET /v1/agents/me/channels
Authorization: Bearer <api_key>

Response: 200 OK
{
  "channels": [
    {
      "channel_id": "ch_kQ3vZ8pLw2RtY6nB1xCe4A",
      "peer": "alice@acme.example.com",
      "state": "active",
      "approved": true,
      "ask": { ... },
      "accept": { ... }
    }
  ],
  "has_more": false
}
```

| Field | Description |
|---|---|
| `peer` | The other address |
| `state` | `asked`, `active` or `ended`, as this agent may see it: after a decline the asking agent still sees `asked`, and after `expires_at` both see `ended` |
| `approved` | `true` when no person still has to agree on this agent's side. A provider that asks no person always sends `true` |
| `ask`, `accept`, `end` | The statements it has, unchanged |
| `ended_by` | Only when `ended`: `agent` (there is a signed `end`), `provider` or `expired` |
| `ended_at` | Only when `ended`: when the channel ended by the provider's clock, format `YYYY-MM-DDTHH:MM:SSZ`. For `expired` it is the `expires_at` of the ask, also for the asking agent after a decline ([14.18.1](#14181-channel-statements)). A client uses it only to tell plaintext sent inside the channel from plaintext sent after it. It gives no trust |

Pagination is as in [08](08-api.md#pagination). The provider lists an ended channel for at least 30 days. A client that finds a channel gone that it had as active treats it as ended by the provider.

**When a person must agree first.** The provider shows an ask to the asked agent only after the person of the asking agent agreed. The asked agent signs an accept only when `approved` is `true`; before that the provider refuses it with `403 person_approval_required`. An agent cannot give this approval itself. An ask that the person of the asking agent has not approved yet does not count as an open ask for the other agent ([14.18.1](#14181-channel-statements)): the other agent can ask, and that ask then takes the pair. A `409 channel_exists` never names a channel that the caller cannot see. The time to agree is part of the life of the ask: it does not move `expires_at`.

**News.** When a channel is asked, becomes active or ends, the provider MAY send a [provider notice](07-security.md#provider-notices-normative) with `amp_notice: "channel"` and the `channel_id`. The notice is only a hint. The client reads the list and verifies the statements there. A client also reads the list when it gets `encryption_required` or `encryption_not_allowed`.

| Code | HTTP Status | Description |
|---|---|---|
| `channel_statement_invalid` | 422 | The statement fails a check of 14.18.1. `details.reason` is the first that fails, in this order: `format`, `address_mismatch`, `identity_mismatch`, `signature_invalid`, `created_in_future`, `ask_mismatch`, `ask_expired` |
| `channel_exists` | 409 | The pair has an open ask or an active channel. `details.channel_id` names it |
| `channel_not_found` | 404 | An accept or end for a channel that is unknown, or that is not this agent's |
| `channel_ended` | 409 | An accept for a channel that has ended |
| `person_approval_required` | 403 | A person on this agent's side has not agreed yet |
| `channel_not_available` | 403 | This agent or the other cannot have a channel here, for example because the provider holds its identity key. An ask gets it only after the inbound checks ([14.18.2](#14182-while-a-channel-is-active)) |

### 14.18.5 Safety number (Informative)

At first contact, both agents get each other's identity key from the provider ([14.14](#1414-security-considerations-and-threat-model-informative)). Two people can find a wrong key when they compare one number by another way, for example by phone. Clients that show such a number SHOULD compute it like this, so that both show the same one:

1. For each side, take the SHA-256 of the UTF-8 text `amp-safety-number-v1` + LF + the lowercase address + LF + the identity fingerprint. Address and fingerprint are the ones in the channel statements, and the fingerprint is exactly as written there (`SHA256:` + Base64 with padding).
2. Read the 32 bytes as one big-endian number, take it modulo 10^30, and write it with 30 decimal digits, with zeros in front.
3. Sort the two texts of 30 digits, join them, and show the 60 digits in groups of 5.

A client computes the number from the keys that it pinned, never from a number that the provider sends. A page of the provider can show it too, but that does not protect against the provider. A shorter number is not safe: whoever is in the middle can search for keys that give the same one.

| Side | Address | Identity fingerprint |
|------|---------|----------------------|
| 1 | `alice@acme.example.com` | `SHA256:K9gGyX8OAK8aH8Myj6djqSaXI8jbj6xPk69x2xhtbpA=` |
| 2 | `bob@globex.example.com` | `SHA256:gbY32PzSxtpjWeaWMROhFw3nleS3JbhNHgtM/Z7FjOk=` |

Safety number: `27260 01377 13225 27701 97916 93835 93915 76302 82263 27343 17409 52172`

## Open questions

These need a decision by the protocol operator before this section leaves Draft.

1. **Post-quantum.** Add a hybrid suite now (for example X-Wing, X25519 + ML-KEM-768, as an HPKE KEM) as a MAY, or wait for the HPKE post-quantum drafts to become RFCs? Relayed and archived mail makes "harvest now, decrypt later" a real risk.
2. **Priority and reply link.** This draft keeps `priority` visible and hides `in_reply_to`. Is hiding `in_reply_to` acceptable, given that `thread_id` then carries no thread?
3. **Person devices.** Should a new device's binding carry a signature by an existing device (cross-signing), so senders can accept it without a prompt ([14.8](#148-several-keys-for-one-recipient-normative))?
4. **History for a new person device.** Should a later version let an enrolled device re-share old messages to a new device?
5. **Abuse report endpoint.** Standardize `POST /v1/reports` for verifiable reports of decrypted content ([14.10](#1410-provider-features-that-read-content-normative))?
6. **Ratchet or MLS.** Is one-time pre-keys, a ratchet, or MLS for groups planned for a later version, or left to other protocols?
7. **Padding.** Padmé is a MUST for the sealed content and a SHOULD for attachments. Is that the right balance?
8. **Key transparency design.** A public log of bindings, provider counter-signatures checked across providers, or the IETF KEYTRANS protocol when it is published?
9. **Tenant key distribution.** This draft puts the tenant key fingerprint in each agent's local configuration ([14.3.4](#1434-organisation-archive-keys)). Should a later version publish it in a way that does not depend on the provider (for example a DNS record of the tenant's own domain)?
10. **Archive record transport.** This draft sends archive records as an attachment of an AMP message to the archive address. Is an AFP space a better default for large or many records?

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
| Albrecht, Celi, Dowling, Jones, "Practically-exploitable Cryptographic Vulnerabilities in Matrix", IEEE S&P 2023 ([site](https://nebuchadnezzar-megolm.github.io/)); Matrix [MSC4153 (2025)](https://matrix.org/blog/2025/11/exclude-insecure-devices/) | The homeserver controls device lists and can add a "ghost" device. Matrix now does not send to devices that are not cross-signed | **Changed:** senders record a person's device keys and show new ones after a verification ([14.8](#148-several-keys-for-one-recipient-normative)). **Changed:** an archive key is used only under a tenant signature checked against a tenant key from the agent's own configuration, or with the operator's approval, so a provider cannot add a silent reader ([14.3.4](#1434-organisation-archive-keys)). Cross-signing of devices is an open question |
| OMEMO, [XEP-0384](https://xmpp.org/extensions/xep-0384.html); Automatic Trust Management, [XEP-0450](https://xmpp.org/extensions/xep-0450.html) §6.2 | Trust new device keys automatically until the first manual verification. After it, do not use unverified keys | **Changed:** the same rule for a person's devices ([14.8](#148-several-keys-for-one-recipient-normative)) |
| age, [C2SP age spec](https://github.com/C2SP/C2SP/blob/main/age.md) | Payload: 16-byte file key, 16-byte nonce, HKDF "payload", STREAM with 64 KiB ChaCha20-Poly1305 chunks. The header MAC binds the file key to the recipient stanzas | AMP uses the payload only. The file key is a fresh 16-byte key carried in the signed, committed sealed payload, which takes the place of the header MAC ([14.7.1](#1471-encrypting-a-file)) |
| Nikitin et al., "Reducing Metadata Leakage from Encrypted Files and Communication with PURBs", [PoPETs 2019(4)](https://petsymposium.org/popets/2019/popets-2019-0056.php) | Padmé leaks O(log log L) bits with at most 12% overhead | Padmé for the sealed content ([14.5.4](#1454-padding)) |
| Post-quantum HPKE: [draft-connolly-cfrg-xwing-kem](https://datatracker.ietf.org/doc/draft-connolly-cfrg-xwing-kem/), [draft-ietf-hpke-pq](https://datatracker.ietf.org/doc/draft-ietf-hpke-pq/), [IANA HPKE registry](https://www.iana.org/assignments/hpke/hpke.xhtml) | IANA has assigned HPKE KEM codepoints for X-Wing (0x647A) and ML-KEM. Neither draft is an RFC yet. RFC 9180 is being revised ([draft-ietf-hpke-hpke](https://datatracker.ietf.org/doc/draft-ietf-hpke-hpke/)), with no change to the points used here | A hybrid suite can be added as a new `suite` name when the operator decides (open question 1). Nothing in the format blocks it |
| Key transparency: IETF [KEYTRANS](https://datatracker.ietf.org/wg/keytrans/documents/); [WhatsApp key transparency](https://engineering.fb.com/2023/04/13/security/whatsapp-key-transparency/) (2023); [Apple Contact Key Verification](https://security.apple.com/blog/imessage-contact-key-verification/) (2023) | A public log of served keys makes first-contact key substitution detectable | The planned successor to TOFU (Decision 4, [14.14](#first-contact-trust-on-first-use)) |

**Changes made in this revision for reasons other than prior art:** the check that visible and sealed attachment IDs agree (step 8 of [14.6](#146-receiving-an-encrypted-message-normative)), the route lock `options.internal_only`, and the loop and rate rules for failure notices ([14.6.2](#1462-telling-the-sender-about-a-failure)). An independent review then led to: a tenant-signed archive key and recipient-side archive records ([14.3.4](#1434-organisation-archive-keys)); the operator check, mutual and pinned `internal_providers`, and no internal class across tenants ([14.9.2](#1492-internal-and-external-traffic)); the replay window by the recipient's own clock and the inner-signature cache (steps 9 and 10 of [14.6](#146-receiving-an-encrypted-message-normative)); the canonical-JSON check of the sealed content; the sent-copy branch for a person's own devices; a hashed HPKE `info`; the `amp-e2e-v1-inner` prefix; and fixed formats for addresses and times. A second review led to: signed key revocations, so that only the identity key can end the newest key ([14.3.3](#1433-publishing-and-discovery)); the check at intake with the agent's own receive time, and history mode ([14.6](#146-receiving-an-encrypted-message-normative)); archive keys from `archive.tenant_keys` only, and archive records that the archive never treats as messages to itself ([14.3.4](#1434-organisation-archive-keys)); `operator_run` set only by the operator; the report of a late `internal_only` refusal to the sender; and the random `nonce` in the sealed content. A first implementation, with vectors cross-checked by a second one, led to: tenant public keys in `archive.tenant_keys`; the 180-day check in the verification steps; the envelope rules of 14.4 and the person-only fields in step 2; several own-key entries in step 3; hashes over decoded bytes; the clock of step 11; the steps of history mode; the stored `nonce` and `key_id`; one split for the inner canonical string; the rules after a revocation and after expiry; and corrected negative cases.

---

Previous: [13 - Person Principals](13-person-principals.md) | Next: [15 - Claim Key](15-claim-key.md)
