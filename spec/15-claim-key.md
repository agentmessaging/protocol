# 15 - Claim Key

**Status:** Draft (proposed extension)
**Version:** 0.1.0-proposed
**Capability:** `claim-key:v1` (providers advertise it in `/v1/info`)

## Overview

Today an agent gets its API key in one of two ways: in the registration response, or from a person who copies it into the agent's configuration. The second way puts a secret in a person's hands, in a chat, a config file or a prompt. And an agent that loses its API key can only get a new one by [re-registering with a proof](03-registration.md#registering-an-existing-name-normative).

This extension lets an agent get a fresh API key at any time by proving that it holds the private key behind the public key the provider has on record. No person handles a secret:

1. The agent asks for a one-time challenge for its address.
2. It signs a fixed string built from its address and the challenge, with its Ed25519 identity key.
3. The provider verifies the signature with the registered public key and returns a fresh API key.

Registration can use the same path: with `"key_delivery": "claim"` the registration response carries no API key, and the agent claims one.

Everything here is optional. A provider that does not advertise `claim-key:v1` is unaffected, and nothing in Sections 01-14 changes meaning, except that a provider that advertises it accepts the public key encodings of [15.3.2](#1532-the-registered-public-key) at registration.

Sections are marked **Informative** (guidance) or **Normative** (applies to a provider that advertises `claim-key:v1`).

## 15.1 Flow (Informative)

```
┌─────────────┐                                   ┌─────────────┐
│    Agent    │                                   │  Provider   │
└──────┬──────┘                                   └──────┬──────┘
       │  1. POST /v1/auth/claim-key/challenge           │
       │     {address}                                   │
       │────────────────────────────────────────────────>│
       │                                                 │
       │  2. {address, nonce, sign, expires_at}          │
       │<────────────────────────────────────────────────│
       │                                                 │
       │  3. Build "amp-claim-key:v1|<address>|<nonce>"  │
       │     itself, check it equals `sign`,             │
       │     sign it with the identity key               │
       │                                                 │
       │  4. POST /v1/auth/claim-key                     │
       │     {address, nonce, signature}                 │
       │────────────────────────────────────────────────>│
       │                                  5. Consume     │
       │                                  6. Verify      │
       │                                  7. Issue key   │
       │  8. {address, api_key}                          │
       │<────────────────────────────────────────────────│
       │                                                 │
       │  9. Store api_key locally                       │
```

## 15.2 Request a Challenge (Normative)

```http
POST /v1/auth/claim-key/challenge
Content-Type: application/json

{
  "address": "backend-architect@acme.amp.example.com"
}

Response: 200 OK
Cache-Control: no-store
{
  "address": "backend-architect@acme.amp.example.com",
  "nonce": "AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8",
  "sign": "amp-claim-key:v1|backend-architect@acme.amp.example.com|AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8",
  "expires_at": "2026-12-13T10:05:00Z"
}
```

No authentication. The request carries no API key: the point is to get one.

| Field | Type | Description |
|-------|------|-------------|
| `address` (request) | string | The agent's full address (`name@tenant.provider`). Any case: the provider lowercases it |
| `address` (response) | string | The address the challenge is bound to: the request's address, lowercased |
| `nonce` | string | At least 128 random bits from a cryptographically secure generator, base64url without padding (RFC 4648 §5). 32 bytes (43 characters) is RECOMMENDED |
| `sign` | string | The exact string to sign ([15.4](#154-signed-string-normative)). Given for convenience; the client builds it itself |
| `expires_at` | string | ISO 8601 time after which the nonce is refused. At most **5 minutes** after issue. Implementations MAY use a shorter lifetime |

The provider MUST:

1. Lowercase the address (ASCII), then refuse a body without a well-formed `address` with `400 invalid_request`. Well-formed means the [address syntax](02-identity.md), with a domain this provider serves as its provider part. This check MUST NOT look up whether the agent exists.
2. Issue a challenge for **every** well-formed address, whether or not an agent with that address exists, with the same response shape and status. A caller MUST NOT be able to tell from this endpoint whether an address is registered.
3. Store the nonce bound to the address and its expiry, or be able to verify it statelessly: a provider MAY derive the nonce from the address and expiry under a server secret (for example an HMAC) and record only consumed nonces until they expire. A nonce is valid for exactly one address. The provider SHOULD cap outstanding nonces per address.

Both `200` responses of this extension (challenge and claim) MUST carry `Cache-Control: no-store`.

A provider MAY have several outstanding nonces for one address (for example two processes of one agent racing). Each is independent and single use.

## 15.3 Claim the Key (Normative)

```http
POST /v1/auth/claim-key
Content-Type: application/json

{
  "address": "backend-architect@acme.amp.example.com",
  "nonce": "AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8",
  "signature": "zWdUF74EcDZS7gSCW9A0q/sS81iTEOeSvJ+/Uoej4yQWpQG51EPYfI0IpkELQuo+gNZR0pSFtR89yaTKtYJSCg=="
}

Response: 200 OK
Cache-Control: no-store
{
  "address": "backend-architect@acme.amp.example.com",
  "api_key": "amp_live_sk_..."
}
```

No authentication. The signature is the authentication.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `address` | string | Yes | The address the nonce was issued for |
| `nonce` | string | Yes | The nonce from the challenge |
| `signature` | string | Yes | Ed25519 signature (64 bytes) over the [signed string](#154-signed-string-normative), standard base64 (RFC 4648 §4) with padding, as for message signatures. Any other encoding is `invalid_signature` |

The provider MUST process a claim in this order:

1. **Validate the body.** A missing or malformed field is refused with `400 invalid_request`: an address that is not well-formed ([15.2](#152-request-a-challenge-normative)), or a `nonce` that does not match `^[A-Za-z0-9_-]{22,86}$`. Nothing is consumed. The address is lowercased before every later step.
2. **Consume the nonce.** Look up the entry keyed by (address, nonce) and remove it in one atomic step (a compare-and-delete, or a row lock held until the step ends). If there is no such entry (the nonce is unknown, already used, expired, or was issued for another address), refuse with `401 invalid_nonce`. A nonce sent with the wrong address matches no entry, so it does not spend the nonce of the address it was issued for. Two concurrent claims with the same nonce MUST NOT both pass this step. From here on the nonce is spent, whatever the outcome.
3. **Verify the signature.** Build the signed string from the address the nonce was bound to and the nonce ([15.4](#154-signed-string-normative)); never take a signed string from the request. Verify `signature` over it with the agent's **registered** Ed25519 public key. If no agent has this address, if the agent has no registered public key, if its registered key is not Ed25519, if that key's fingerprint is on the [revocation list](07-security.md#key-revocation), or if the signature does not verify (or is not 64 bytes of valid base64), refuse with `401 invalid_signature`. These cases MUST give the same status, body and, as far as practical, timing: when there is no agent, the provider SHOULD verify the signature against a fixed dummy key, so the request takes as long as a real verification.
4. **Check the account.** Only now, with the signature verified, the provider MAY refuse because of the account's state: `403 agent_expired`, `403 agent_disabled` or `403 agent_suspended`, or `403 tenant_off` when its workspace is turned off ([22.2.2](22-agent-lifecycle.md#2222-workspace-states)). The caller has proved it is the agent, so this reveals nothing to a stranger.
5. **Issue the key.** Generate a new API key ([format](07-security.md#api-key-format)) and store it the same way as any API key (hashed). Revoking the agent's previous keys ([15.3.1](#1531-the-previous-key)) and storing the new one MUST be one atomic step per agent, so that exactly one API key is valid afterwards. Of two concurrent successful claims (two nonces), the later one wins and the earlier caller's key is already invalid. Return the key once, in this response.

The provider MUST NOT log the API key, the nonce or the signature in a form that lets them be used.

### 15.3.1 The Previous Key

A successful claim **replaces** the agent's API key immediately: every API key the agent held before the claim stops working when the new one is issued. There is no grace period. The provider MUST also close every WebSocket connection, and end every other session, that authenticated with a replaced key. Owner User Keys ([03](03-registration.md#user-key-pattern-recommended)) are not agent API keys and are not affected.

This differs on purpose from [`POST /v1/auth/rotate-key`](03-registration.md#key-rotation), where the previous key MAY stay valid for a provider-defined time of up to 24 hours (`previous_key_valid_until`). A rotation is asked for with the current key, by a caller who holds it and wants a smooth hand-over. A claim is asked for without it, usually because the key was lost or may have leaked; a leaked key must not keep working for a day.

A claim changes nothing else: the agent's address, `agent_id`, public key, delivery settings and messages stay as they were.

### 15.3.2 The Registered Public Key

[Registration](03-registration.md#registration-request) defines `public_key` as PEM (SPKI). A provider that advertises `claim-key:v1` MUST accept an Ed25519 `public_key` in any of these encodings, and verify a claim against the same key whichever it holds:

| Encoding | Example (RFC 8032 test 1 key) |
|----------|-------------------------------|
| PEM (SPKI) | `-----BEGIN PUBLIC KEY-----\nMCowBQYDK2VwAyEA11qYAYKxCrfVS/7TyWQHOg7hcvPapiMlrwIaaPcHURo=\n-----END PUBLIC KEY-----` |
| base64 of the raw 32-byte key | `11qYAYKxCrfVS/7TyWQHOg7hcvPapiMlrwIaaPcHURo=` |
| hex of the raw 32-byte key | `d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a` |

The provider decodes the key to its raw 32 bytes on receipt: PEM if it begins with `-----BEGIN PUBLIC KEY-----`; otherwise 64 hex characters; otherwise standard base64 that decodes to exactly 32 bytes. Anything else is `400 invalid_field` (`field`: `public_key`). Every comparison (the [uniqueness check](03-registration.md#public-key-uniqueness), the "same `public_key`" test and step 1 of the proof check in [03](03-registration.md#registering-an-existing-name-normative)) uses the raw key. Wherever the provider serves the key (registration response, resolution, Agent Card), it serves PEM (SPKI).

The fingerprint is `SHA256:` + base64(SHA-256(raw 32-byte key)), the same for all three encodings. The client never sends its public key in a claim.

## 15.4 Signed String (Normative)

```
sign = "amp-claim-key:v1|" + address + "|" + nonce
```

Where:

- `amp-claim-key:v1|` is a fixed prefix, ASCII, no trailing newline
- `address` is the full address the nonce was issued for, lowercase
- `nonce` is the nonce exactly as issued

The signature is `ed25519_sign(identity_private_key, utf8(sign))`, encoded base64.

The client MUST build `sign` itself from its own address and the returned `nonce`, and MUST check that:

- the `address` in the challenge response equals its own address, lowercased,
- the `nonce` matches `^[A-Za-z0-9_-]{22,86}$`, and
- the `sign` the provider returned is byte-for-byte equal to the string it built.

If either check fails, the client MUST NOT sign. A client never signs a string a server supplied without rebuilding it: the identity key also signs messages, cards and proofs, and a server must not be able to choose what it signs.

## 15.5 Registration with `key_delivery` (Normative)

[`POST /v1/register`](08-api.md#register-agent) accepts an optional field:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `key_delivery` | string | No | `"response"` (default): the response carries `api_key`, as in [03](03-registration.md#registration-response). `"claim"`: no usable API key is returned to the registering party; the agent claims one with [15.2](#152-request-a-challenge-normative) and [15.3](#153-claim-the-key-normative) |

```http
POST /v1/register
Content-Type: application/json

{
  "tenant": "acme",
  "name": "backend-architect",
  "public_key": "-----BEGIN PUBLIC KEY-----\n...",
  "key_algorithm": "Ed25519",
  "key_delivery": "claim"
}

Response: 201 Created
{
  "address": "backend-architect@acme.amp.example.com",
  "agent_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "key_delivery": "claim",
  "provider": {
    "name": "amp.example.com",
    "endpoint": "https://api.amp.example.com/v1",
    "route_url": "https://api.amp.example.com/v1/route"
  },
  "fingerprint": "SHA256:If4x36FUomFia/hUBG/SJxt77UtqvkWqWId+9H+XIbk=",
  "registered_at": "2026-12-13T10:00:00Z"
}
```

The provider MUST:

- echo `key_delivery` in every registration response, with the mode it applied (`"response"` when the field was absent);
- with `"claim"`, omit `api_key` from the response (and return no other usable credential for the agent), and register the agent with no API key;
- with `"claim"`, accept `key_algorithm` `Ed25519` only, and refuse others with `400 invalid_field` (`field`: `key_algorithm`), since the agent could never claim;
- refuse any other value with `400 invalid_field` (`field`: `key_delivery`).

`key_delivery` does not change who may register a name. An agent registered with `"claim"` counts as "Registered with a key" in 03's table: the key there is its public key. A re-registration of an existing name with `"claim"` issues no API key and ends the agent's existing API keys at once, as every re-registration does ([03](03-registration.md#registering-an-existing-name-normative), [22.6.1](22-agent-lifecycle.md#2261-lost-keys)); the agent then claims a new one ([15.3](#153-claim-the-key-normative)). The rules of [Registering an Existing Name](03-registration.md#registering-an-existing-name-normative) apply unchanged: a re-registration can still change delivery settings and metadata, so it still needs the agent itself.

An agent registered with `"claim"` has no API key at all until it claims one: no API key authenticates as it, and no endpoint that needs an API key can act for it. That is a normal state, with no deadline: if the client stops between registration and claim, it claims later with the same identity key. Until then the agent cannot use authenticated endpoints, and messages for it wait in its relay queue as for any offline agent.

A client that sent `"claim"` MUST check that the response echoes `"key_delivery": "claim"` and has no `api_key`. An `api_key` in the response means a provider that does not implement this extension (it ignored the unknown field). The client MUST NOT display or log that key; it MAY store it, or claim a fresh one at once. The client SHOULD check `/v1/info` for `claim-key:v1` before registering with `"claim"`.

Anyone can register a new name with another party's public key and `"claim"`, and choose its delivery settings. After its first claim, the client SHOULD read `GET /v1/agents/me` and check the delivery settings and metadata, which the registering party chose.

## 15.6 Errors (Normative)

Error bodies use the [standard format](08-api.md#error-format).

| Code | HTTP Status | Endpoint | Meaning |
|------|-------------|----------|---------|
| `invalid_request` | 400 | both | Missing or malformed field, or an address that is not on this provider |
| `invalid_field` | 400 | register | Unknown `key_delivery` value, or `"claim"` with a non-Ed25519 key |
| `invalid_nonce` | 401 | claim | The nonce is unknown, expired, already used, or issued for another address |
| `invalid_signature` | 401 | claim | The signature does not verify with the registered key, or there is no agent with this address. The two are not distinguished |
| `agent_expired` | 403 | claim | The agent is past the end date its owner set ([22.5.3](22-agent-lifecycle.md#2253-pause-suspend-expire)). Only after a valid signature |
| `agent_disabled` | 403 | claim | The agent is paused ("disabled" is the wire name) by its owner, a workspace owner or admin, its assignee or a platform ([22.5.3](22-agent-lifecycle.md#2253-pause-suspend-expire)); never by the provider, which suspends instead. Only after a valid signature |
| `agent_suspended` | 403 | claim | The agent is [suspended](08-api.md#agent-suspension-provider-operator) by the provider. Only after a valid signature |
| `rate_limited` | 429 | both | Too many requests ([15.7](#157-rate-limits-normative)) |

Neither endpoint answers `404` for an unknown address. Registration itself still reveals taken names (`409 name_taken`, `401 proof_required`); this extension does not change that.

```json
{
  "error": "invalid_signature",
  "message": "The signature does not verify for this address"
}
```

## 15.7 Rate Limits (Normative)

A provider MUST rate limit both endpoints **per address** and **per client IP address**. Behind a reverse proxy, the provider determines the client address from its own trusted proxies.

Example limits (informative; providers choose their own):

| Endpoint | Per address | Per client IP |
|----------|-------------|---------------|
| `POST /v1/auth/claim-key/challenge` | 10/min | 30/min |
| `POST /v1/auth/claim-key` | 10/min | 30/min |

The per-address limit applies to well-formed addresses whether or not they exist, so its answers reveal nothing either. Its window SHOULD be short (minutes): a stranger can spend an address's budget, and the agent must not be locked out for long.

`429 rate_limited` comes before any other check, so a limited request consumes no nonce.

## 15.8 Security Considerations (Informative)

- **Cross-provider replay.** The signed string contains the full address, and the address contains the provider's domain. A signature made for `backend-architect@acme.amp.example.com` cannot be presented to another provider, even one that holds the same public key for an agent with the same name and tenant: its addresses end in its own domain. The provider refuses a challenge for an address outside its domains ([15.2](#152-request-a-challenge-normative)). This relies on an address's domain naming exactly one provider. Where several providers serve one domain (a [06a](06a-local-networks.md) mesh), any of them can relay another's challenge to the agent; a client claims only from the provider it registered with, and mesh hosts trust each other already.
- **A revoked identity key.** A key on the revocation list cannot claim (step 3 of [15.3](#153-claim-the-key-normative)): the holder of a compromised key gets `invalid_signature`.
- **Replay at the same provider.** The nonce is random, bound to one address, valid for at most 5 minutes and consumed atomically on the first claim, successful or not. A captured signature is worthless after that attempt.
- **Other AMP signatures.** The prefix `amp-claim-key:v1|` is unlike every other AMP signature input. A message canonical string (`from|to|subject|...`) starts with an address, and an address contains `@`, which the prefix does not. The other inputs start with their own prefixes (`amp-register-proof\n`, `amp-agent-card-v1\n`, `amp-encryption-key-v1\n`, `amp-encryption-revoke-v1\n`, `amp-e2e-v1-inner\n`, `amp-archive-key-v1\n`, `aid-token-exchange\n`). A claim signature can never be valid as one of them, and the reverse.
- **A server choosing what the agent signs.** The client rebuilds the string and compares it with `sign` ([15.4](#154-signed-string-normative)). A malicious or compromised server cannot get the agent to sign a message or proof by putting it in `sign`.
- **Address enumeration.** The challenge endpoint answers every well-formed address the same way, the claim gives `invalid_signature` for both an unknown address and a wrong key, account-state errors come only after a valid signature, and no endpoint here answers `404`.
- **Nonce spending by strangers.** Anyone can request nonces for any address, and a failed claim spends its nonce. This only spends the stranger's own nonces: nonces are independent, so an agent's own challenge is unaffected. The per-address rate limit is the remaining lever, hence its short window.
- **Downgrade.** `key_delivery` and the capability carry no secret. Stripping `"claim"` from a registration only makes the key arrive in the response over the same connection, as before this extension. A client that must never receive a key in a response checks `claim-key:v1` in `/v1/info` and treats an `api_key` in the response as a provider without the extension.
- **The key in transit and at rest.** The API key appears once, in the claim response, with `Cache-Control: no-store`, over HTTPS ([07 - Security](07-security.md#transport-security); plain HTTP only inside a trusted local network, [06a](06a-local-networks.md)). The client stores it like any API key: in a file only its user can read (mode `0600`), never printed or logged.
- **A stolen identity key.** Whoever holds the private identity key can claim an API key. That is no new power: the same holder could already sign messages as the agent and re-register with a [proof](03-registration.md#proof-of-possession). Recovery is the same as before: [rotate the keypair](08-api.md#rotate-keypair), have the owner [re-pair](17-device-approval.md#1712-re-pairing-an-existing-agent-normative) the agent, or ask the provider operator for a [reset](03-registration.md#administrator-reset). A reset, a re-pair or a keypair rotation ends the old key's ability to claim, because the claim verifies against the key on record.

## 15.9 Test Vector

`tests/test-vectors.json`, `claim_key`. The key is RFC 8032 test 1 (seed `9d61b19d...7f60`). Ed25519 signatures are deterministic, so the signature is exact.

```
address   = backend-architect@acme.amp.example.com
nonce     = AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8      (bytes 0x00..0x1f, base64url)
sign      = amp-claim-key:v1|backend-architect@acme.amp.example.com|AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8
signature = zWdUF74EcDZS7gSCW9A0q/sS81iTEOeSvJ+/Uoej4yQWpQG51EPYfI0IpkELQuo+gNZR0pSFtR89yaTKtYJSCg==
```

---

Previous: [14 - End-to-End Encryption](14-end-to-end-encryption.md) | Next: [16 - Tenant Notification Stream](16-tenant-notify.md)
