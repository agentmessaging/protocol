# 17 - Device Approval

**Status:** Draft (proposed extension)
**Version:** 0.1.0-proposed
**Capability:** `device-approval:v1` (providers advertise it in `/v1/info`)

## Overview

[03 - Registration](03-registration.md) lets an agent register with a [User Key](03-registration.md#user-key-pattern-recommended) that a person copied into its configuration, or with no credential at all in an open tenant. The first puts a long-lived secret in a person's hands, in a chat, a config file or a prompt. The second gives the provider no owner.

This extension registers an agent with **one approval by a person**, and no secret that the person handles:

1. The agent generates its identity keypair and asks the provider for a **device request**. The request carries no credential.
2. The provider returns a short **user code**, a **verification URL** for the person, and a secret **device code** for the agent.
3. The agent shows the URL and the user code to its person (in a terminal, in an app at first boot, as a QR code).
4. The person opens the URL, signs in to the provider, sees the agent's name, runtime and key fingerprint, picks a tenant, and approves or denies.
5. Meanwhile the agent polls with its device code, **signed with its identity key** and bound to the provider it called. After the approval, the next poll registers the agent and returns the [registration response](03-registration.md#registration-response): the agent's address and its API key, once.

The flow is modelled on the OAuth 2.0 Device Authorization Grant ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)). It differs where AMP needs it to: the poll proves possession of the identity key ([17.4](#174-poll-normative)), the result is an AMP registration and not an OAuth token, and the endpoints use AMP's JSON and [error format](08-api.md#error-format). [17.9](#179-mapping-to-rfc-8628-informative) maps the names.

Everything here is optional. A provider that does not advertise `device-approval:v1` is unaffected, and nothing in Sections 01-16 changes meaning.

**Which way an agent registers.** An agent that already has an identity on the provider never uses this flow to register: it [claims](15-claim-key.md) a key or re-registers [with a proof](03-registration.md#registering-an-existing-name-normative). The one exception is an agent that lost its private key: its owner re-pairs it with a new key ([17.12](#1712-re-pairing-an-existing-agent-normative)). An agent its person handed a [registration code](18-registration-codes.md) uses the code where the provider lists `registration-code:v1`. Otherwise, an agent that can show a link to a person and wait uses this flow where the provider lists `device-approval:v1`; it is preferred, because nobody handles a secret. Otherwise it uses a [User Key](03-registration.md#user-key-pattern-recommended) or open registration. [18](18-registration-codes.md) states the same rule.

Sections are marked **Informative** (guidance) or **Normative** (applies to a provider that advertises `device-approval:v1`). The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119), [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)) when, and only when, they appear in all capitals, as shown here.

## 17.1 Flow (Informative)

```
┌─────────────┐              ┌─────────────┐                  ┌─────────────┐
│    Agent    │              │  Provider   │                  │   Person    │
└──────┬──────┘              └──────┬──────┘                  └──────┬──────┘
       │ 1. Generate keypair        │                                │
       │ 2. POST /v1/auth/device-requests                            │
       │    {agent_name, public_key, runtime}                        │
       │───────────────────────────>│                                │
       │ 3. {device_code, user_code,│                                │
       │    verification_url,       │                                │
       │    verification_url_complete,                               │
       │    expires_in, poll_interval}                               │
       │<───────────────────────────│                                │
       │ 4. Store device_code (0600)│                                │
       │ 5. Show URL + user code ──────────────────────────────────> │
       │                            │ 6. Open URL, sign in           │
       │                            │<───────────────────────────────│
       │                            │ 7. Show name, runtime,         │
       │                            │    fingerprint, user code      │
       │                            │───────────────────────────────>│
       │                            │ 8. Pick tenant, approve        │
       │                            │<───────────────────────────────│
       │ 9. POST .../poll (every poll_interval s)                    │
       │    {device_code, timestamp_ms, signature}                   │
       │───────────────────────────>│                                │
       │ 10. {status: "pending"} ... then                            │
       │     {status: "approved", address, api_key, ...}             │
       │<───────────────────────────│ (agent created here, at the    │
       │                            │  first signed collect)         │
       │ 11. Store api_key (0600),  │                                │
       │     delete device_code     │                                │
```

## 17.2 Create a Device Request (Normative)

```http
POST /v1/auth/device-requests
Content-Type: application/json

{
  "agent_name": "backend-architect",
  "public_key": "d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a",
  "key_algorithm": "Ed25519",
  "runtime": "claude-code",
  "alias": "Backend Architect"
}

Response: 200 OK
Cache-Control: no-store
{
  "device_code": "ICEiIyQlJicoKSorLC0uLzAxMjM0NTY3ODk6Ozw9Pj8",
  "user_code": "WDJB-MJHT",
  "verification_url": "https://amp.example.com/device",
  "verification_url_complete": "https://amp.example.com/device?user_code=WDJB-MJHT",
  "expires_in": 600,
  "poll_interval": 5
}
```

No authentication. The request carries no API key or User Key: the point is to get one without a person handling a secret.

### Request fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `agent_name` | string | Yes | The name the agent asks for. Same syntax as `name` in [registration](03-registration.md#required-fields). The person MAY change it on approval, so the final address can differ ([17.3](#173-approval-normative)) |
| `public_key` | string | Yes | The agent's Ed25519 public key, in any encoding of [15.3.2](15-claim-key.md#1532-the-registered-public-key): PEM (SPKI), base64 of the raw 32 bytes, or hex of the raw 32 bytes |
| `key_algorithm` | string | No | `"Ed25519"` (default). Any other value is refused with `400 invalid_field` (`field`: `key_algorithm`): the poll needs an Ed25519 signature |
| `tenant` | string | No | A tenant the agent suggests. Only a hint: the person chooses the tenant on approval |
| `runtime` | string | No | What runs the agent (for example `claude-code`, `codex`, a product name). At most 64 characters of printable ASCII. Shown to the person |
| `alias` | string | No | Display name, as in registration |
| `metadata` | object | No | As in registration. At most 4 KB serialized |
| `key_delivery` | string | No | `"response"` (default) or `"claim"`. `"claim"` only on a provider that also advertises `claim-key:v1`; see [17.4.3](#1743-approved) |
| `address` | string | No | Only to [re-pair](#1712-re-pairing-an-existing-agent-normative) an existing agent with this new key: that agent's full address. Its local part MUST equal `agent_name` (`400 invalid_field` otherwise) |

Fields of registration that configure delivery (`delivery`, `scope`, `communication_policy`) are not accepted here. The agent sets them after registration with [`PATCH /v1/agents/me`](03-registration.md#updating-registration). An unknown field is ignored.

### Response fields

| Field | Type | Description |
|-------|------|-------------|
| `device_code` | string | Secret that identifies this request to the agent. At least 128 random bits from a cryptographically secure generator, base64url without padding (RFC 4648 §5), so it matches `^[A-Za-z0-9_-]{22,86}$`. 32 bytes (43 characters) is RECOMMENDED |
| `user_code` | string | Short code the person checks or types ([17.2.1](#1721-user-code)) |
| `verification_url` | string | HTTPS URL of the provider's approval page, where the person types the user code. Short enough to type |
| `verification_url_complete` | string | The same page with the user code in it, for a link, a button or a QR code. It contains the user code and **never** the device code |
| `expires_in` | integer | Seconds until the request expires. At most **900** (15 minutes). 600 is RECOMMENDED |
| `poll_interval` | integer | Minimum seconds between polls. At least **5** |

The provider MUST:

1. Validate the body: a missing field is `400 missing_field`, a malformed one (`agent_name`, `public_key`, `runtime`, `alias`, `metadata`) is `400 invalid_field` with `field`, as in registration. It MUST NOT check here whether the name is taken: the tenant is not known yet.
2. Decode `public_key` to its raw 32 bytes ([15.3.2](15-claim-key.md#1532-the-registered-public-key)). Anything else is `400 invalid_field` (`field`: `public_key`).
3. Store the request: a **hash** of the device code (never the device code itself), the user code, the raw public key, the other request fields, the client IP address or its network (`/24` for IPv4, `/64` for IPv6), and the time of creation, with state `pending`. Where this section counts per client IP address, a provider MAY count per such network.
4. Answer with `Cache-Control: no-store`.

A provider SHOULD cap outstanding `pending` requests per client IP address (for example 20), and refuse more with `429 rate_limited`. It MUST NOT cap them per public key: public keys are public, so a stranger could use up the cap of someone else's key ([17.8](#178-security-considerations-informative)).

### 17.2.1 User Code

The user code follows [RFC 8628 §6.1](https://www.rfc-editor.org/rfc/rfc8628#section-6.1):

- It has at least 34 bits of entropy. RECOMMENDED: 8 characters from the 20 consonants `BCDFGHJKLMNPQRSTVWXZ`, shown as two groups of four (`WDJB-MJHT`). This set avoids vowels (no words) and look-alike characters.
- The provider compares it without case and ignores `-` and spaces.
- It is unique among the provider's `pending` requests.
- It is valid only while its request is `pending` and not expired. An approval or denial ends it.

### 17.2.2 Resuming After a Restart

An agent that restarts while a request is `pending` SHOULD resume polling with the stored device code instead of creating a new request, so an approval the person already gave is not lost. It discards the stored request when it has expired or belongs to another provider.

The client stores, next to the device code (mode `0600`): the provider host it called, the expiry, and the last `timestamp_ms` it sent ([17.4](#174-poll-normative)). It writes the stored request before it shows the link.

## 17.3 Approval (Normative)

The approval page and its API are the provider's own. This section sets what they MUST do, not how they look.

1. **The person is signed in** to the provider with their own account. Approval needs a person, never an agent's API key, a User Key ([03](03-registration.md#user-key-pattern-recommended)), a notify key ([16](16-tenant-notify.md)), a platform key ([20](20-platform-api.md)), a registration code ([18](18-registration-codes.md)), the provider's administrative key, or a federation or mesh credential ([06](06-federation.md), [06a](06a-local-networks.md#host-authentication-normative)).
2. **The person finds the request** by the user code, typed or carried in `verification_url_complete`. Opening the page MUST NOT approve anything: approval is an explicit action (a `POST` with CSRF protection), never a `GET`. When the person arrived by `verification_url_complete`, the provider SHOULD have them confirm the code with an action of their own (pick the code their agent shows among several, or type it), and SHOULD warn prominently when the request came from another network than the person's browser.
3. **Before the person decides, the page shows**: the agent name, the `runtime`, the `alias` if any, the public key **fingerprint** in full (`SHA256:...`, [15.3.2](15-claim-key.md#1532-the-registered-public-key), [02 Key Fingerprint](02-identity.md#key-fingerprint-normative)), the user code, when the request was made and from where (at least the client IP address, or a coarse location from it). It asks the person to check that the user code matches the one the agent shows. These values came from an unauthenticated caller: the page shows them as text, escaped, never as markup or links.
4. **The person chooses the tenant**, among the tenants where they may register agents ([Tenant Access](03-registration.md#tenant-access)). The person MAY change the agent name. The provider applies every check of [registration](03-registration.md) to the final tenant and name: name syntax, the reserved name, [public key uniqueness](03-registration.md#public-key-uniqueness), the owner's agent limit. If a check fails, the page tells the person and lets them change the name or tenant, or deny. A name that already exists is never re-registered through this flow ([17.8](#178-security-considerations-informative)); a re-pair request follows [17.12](#1712-re-pairing-an-existing-agent-normative) instead.
5. **On approval** the provider records the decision (the tenant's id, the final name, the approving person as owner) and reserves the name, and sets the request to `approved`. It does **not** create the agent yet: the agent is created, and its key bound, only at the first signed collect ([17.4.3](#1743-approved)), so an approval of a key that nobody here holds registers nothing. An approved request that is not collected within `expires_in` seconds of the approval becomes `expired`, and the name is released.
6. **On denial** it sets the request to `denied` and registers nothing.
7. **Expiry is checked in the same atomic step** as the approval or denial: a request whose `expires_in` has passed cannot be approved or denied, even if no cleanup has run yet. The page tells the person it expired.

A provider MUST limit wrong user-code entries per signed-in person and per client IP address (for example 10 per minute), so that user codes cannot be guessed.

## 17.4 Poll (Normative)

```http
POST /v1/auth/device-requests/poll
Content-Type: application/json

{
  "device_code": "ICEiIyQlJicoKSorLC0uLzAxMjM0NTY3ODk6Ozw9Pj8",
  "timestamp_ms": 1797508805000,
  "signature": "utQNqo+ZMbOvRsnWDeG2ut9ufKJ8CQLen/jzHx7kCT81xHlTQUUHCXNy8AVji1u8R9xjh47sxxicYIZDV4TTBw=="
}

Response: 200 OK
Cache-Control: no-store
{
  "status": "pending"
}
```

No authentication header. The signature is the authentication. The device code is sent only in the body, never in a URL or query string.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `device_code` | string | Yes | The device code from [17.2](#172-create-a-device-request-normative) |
| `timestamp_ms` | integer | Yes | A counter that only grows per device code. The client sends `max(now_ms, last + 1)`, where `now_ms` is its time in milliseconds since the Unix epoch and `last` the stored value of its previous poll ([17.2.2](#1722-resuming-after-a-restart)) |
| `signature` | string | Yes | Ed25519 signature (64 bytes) over the [signed string](#1741-signed-string), with the private key of the request's `public_key`, standard base64 (RFC 4648 §4) with padding |

### 17.4.1 Signed String

```
sign = "amp-device-poll:v1|" + host + "|" + device_code + "|" + timestamp_ms
```

Where:

- `amp-device-poll:v1|` is a fixed ASCII prefix
- `host` is the host of the URL the client sent the poll to, lowercase, with `:port` only when the URL has a port that is not the scheme's default (for `https://api.amp.example.com/v1/auth/device-requests/poll`, `api.amp.example.com`). The client takes it from the API URL it was configured with, never from a response
- `device_code` is the device code exactly as issued
- `timestamp_ms` is the decimal form of the integer, with no sign, leading zeros or fraction

The signature is `ed25519_sign(identity_private_key, utf8(sign))`.

The host binds the poll to the provider the agent chose: a provider that relays another provider's request to the agent cannot forward the agent's polls there ([17.8](#178-security-considerations-informative)). Nothing in the string comes from a server response except the device code.

### 17.4.2 Processing

The provider MUST process a poll in this order:

1. **Rate limit.** A client IP address over its limit ([17.6](#176-rate-limits-normative)) gets `429 rate_limited`. Nothing else is checked or changed.
2. **Validate the body.** A missing or malformed field is `400 invalid_request`: a `device_code` that does not match `^[A-Za-z0-9_-]{22,86}$`, a `timestamp_ms` that is not a positive integer below 2^53, a `signature` that is not base64 of 64 bytes.
3. **Find the request** by the hash of `device_code`. If there is none (never issued, or removed after its retention), answer `401 invalid_device_code`.
4. **Verify the signature** over the signed string built from one of the provider's own API hosts, the request's own device code and the body's `timestamp_ms`, with the request's stored public key. If it does not verify, answer `401 invalid_signature` and change nothing.
5. **Check freshness.** If `timestamp_ms` is not greater than the last accepted `timestamp_ms` of this request, answer `401 stale_timestamp` with `details.last_timestamp_ms` and change nothing. Otherwise store it as the last accepted value and the time of this poll as the last poll time. The provider MUST NOT refuse a poll only because `timestamp_ms` is far from its own clock: a device at first boot may not have the right time yet.
6. **Check the interval.** If the previous poll that passed step 5 (a `slow_down` answer included) was less than `poll_interval` seconds before this one, increase this request's `poll_interval` by 5 seconds and answer `{"status": "slow_down", "poll_interval": <new value>}`.
7. **Answer by state** ([17.4.3](#1743-approved), [17.5](#175-poll-results-normative)).

Steps 4 and 5 run for every state a request can be in while it is retained, so only the holder of the private key learns its state or collects a key.

The provider MUST NOT log the API key, the device code or the signature in a form that lets them be used.

### 17.4.3 Approved

When the request is `approved` and not yet collected, the provider MUST, in one atomic step per request: register the agent exactly as `POST /v1/register` would with the recorded tenant, name and owner and the request's public key and fields (every check of [03](03-registration.md) applies again, and the approving person's account MUST still be active, the person MUST still be allowed to register agents in the recorded tenant, and the tenant MUST NOT be turned off ([22.2.2](22-agent-lifecycle.md#2222-workspace-states)); if one of these now fails, the request becomes `denied`; when the cause is a turned-off workspace, the person approves again with a new request after turning it back on), generate its API key ([format](03-registration.md#key-format)), store it hashed, mark the request `collected`, and return the key in this response.

```http
Response: 200 OK
Cache-Control: no-store
{
  "status": "approved",
  "address": "backend-architect@acme.amp.example.com",
  "short_address": "backend-architect@acme.amp.example.com",
  "local_name": "backend-architect",
  "agent_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "tenant_id": "ten_acme",
  "tenant": "acme",
  "owner_id": "usr_12345",
  "api_key": "amp_live_sk_...",
  "key_delivery": "response",
  "provider": {
    "name": "amp.example.com",
    "endpoint": "https://api.amp.example.com/v1",
    "route_url": "https://api.amp.example.com/v1/route"
  },
  "fingerprint": "SHA256:If4x36FUomFia/hUBG/SJxt77UtqvkWqWId+9H+XIbk=",
  "registered_at": "2026-12-17T12:01:10Z"
}
```

The body is the [registration response](03-registration.md#registration-response) with `status` added. The agent MUST use the returned `address` and `tenant`: the person may have changed the name or chosen another tenant than the one suggested.

With `"key_delivery": "claim"` in the request, the response has `"key_delivery": "claim"` and no `api_key`, and the agent has no API key until it [claims](15-claim-key.md) one, exactly as after a registration with `"claim"` ([15.5](15-claim-key.md#155-registration-with-key_delivery-normative)).

A `collected` request stays answerable for at least the request's original `expires_in` after collection. A poll on it that passes steps 4 and 5 gets the same response again, with a **new** API key that replaces every API key issued for the agent before, at once and atomically, as in [15.3.1](15-claim-key.md#1531-the-previous-key). The signature proves possession of the agent's identity key, so this hands out nothing a [claim](15-claim-key.md) would not. This recovers a response lost to a broken connection, and of two concurrent polls the later one wins. With `"key_delivery": "claim"` a repeat issues no key.

A repeat poll issues a key **only while the request's public key is still the agent's registered key and is not on the [revocation list](07-security.md#key-revocation)**. After a key-pair rotation (`rotate-keys`), a reset, a re-pair or a delete it answers `{"status": "expired"}` and changes nothing, so a key that was replaced cannot get API keys back through an old request. The check and the key issue are one atomic step with any change of the agent's key.

## 17.5 Poll Results (Normative)

| HTTP | `status` / `error` | Meaning | Client action |
|------|--------------------|---------|---------------|
| 200 | `"status": "pending"` | The person has not decided | Wait `poll_interval` seconds, poll again |
| 200 | `"status": "slow_down"` | Polled faster than `poll_interval`. Carries the new `poll_interval` | Use the new interval from now on |
| 200 | `"status": "approved"` | Registered; the body is the registration response ([17.4.3](#1743-approved)) | Store the identity, stop polling, delete the device code |
| 200 | `"status": "denied"` | The person denied it, or a check at collect failed (for example the workspace is turned off, [22.2.2](22-agent-lifecycle.md#2222-workspace-states)). Nothing was registered | Stop. A new attempt needs a new request. MAY carry `reason`, a short code such as `not_allowed`, `name_taken`, `key_revoked`, `key_already_registered` or `agent_limit_reached`. A client MAY show it, and treats an unknown one as no reason |
| 200 | `"status": "expired"` | `expires_in` passed without a decision, or a repeat poll whose key was replaced ([17.4.3](#1743-approved)) | Stop. A new attempt needs a new request |
| 400 | `invalid_request` | Malformed body | Fix the client |
| 401 | `invalid_device_code` | Never issued, or no longer retained | Stop. Start again with a new request |
| 401 | `invalid_signature` | Wrong key, wrong host, or bad signature | Stop: the client's key handling is broken |
| 401 | `stale_timestamp` | `timestamp_ms` not greater than `details.last_timestamp_ms` | Poll again with a greater value, after `poll_interval` |
| 429 | `rate_limited` | Per-IP limit | Back off, then poll again |

A provider MUST keep a `denied`, `expired` or `collected` request answerable for at least the request's original `expires_in` after it ends, so a polling agent learns the outcome. After that it MAY remove it; later polls get `invalid_device_code`.

A client stops polling at the latest when `expires_in` has passed since the request was created, whatever the answers. A transport error (no response) is not an outcome: the client polls again after `poll_interval`, with a new `timestamp_ms`, until then.

## 17.6 Rate Limits (Normative)

A provider MUST rate limit both endpoints per client IP address. Behind a reverse proxy, the provider determines the client address from its own trusted proxies.

Example limits (informative; providers choose their own):

| Endpoint | Limit |
|----------|-------|
| `POST /v1/auth/device-requests` | 10/min per client IP; at most 20 pending requests per client IP |
| `POST /v1/auth/device-requests/poll` | 60/min per client IP; per request, the `poll_interval` rule of [17.4.2](#1742-processing) step 6 |
| Approval page, user-code entry | 10 wrong codes/min per signed-in person and per client IP |

## 17.7 Errors (Normative)

Error bodies use the [standard format](08-api.md#error-format).

| Code | HTTP Status | Endpoint | Meaning |
|------|-------------|----------|---------|
| `invalid_request` | 400 | poll | Missing or malformed field |
| `missing_field` | 400 | create | Required field missing |
| `invalid_field` | 400 | create | `agent_name` malformed, `public_key` not a decodable Ed25519 key, `key_algorithm` not `Ed25519`, `key_delivery` unknown or `"claim"` without `claim-key:v1`, `address` malformed or its local part not equal to `agent_name` ([17.12](#1712-re-pairing-an-existing-agent-normative)), `runtime` or `metadata` too long |
| `invalid_device_code` | 401 | poll | No request has this device code: never issued, or no longer retained |
| `invalid_signature` | 401 | poll | The signature does not verify with the request's public key and this provider's host |
| `stale_timestamp` | 401 | poll | Valid signature, but `timestamp_ms` is not greater than the last accepted one. `details.last_timestamp_ms` gives that value |
| `rate_limited` | 429 | both | Too many requests ([17.6](#176-rate-limits-normative)) |

```json
{
  "error": "invalid_device_code",
  "message": "Unknown or already used device code"
}
```

## 17.8 Security Considerations (Informative)

- **A stolen device code.** The device code alone collects nothing: every poll is signed with the private key the person approved ([17.4](#174-poll-normative)), so whoever copies the device code from a log, a proxy or a backup cannot take the API key or learn the request's state while it is retained (after that, only that it is gone). The client still treats it as a secret: it stores it in a file only its user can read (mode `0600`), never prints it, never puts it in a URL, and deletes it when the request ends. The provider stores only its hash.
- **Replay of a captured poll.** A poll's signature covers `timestamp_ms`, and the provider accepts each value only once and only increasing. A captured poll is worthless once the agent has polled again. The provider does not compare `timestamp_ms` with its own clock, so a device without the right time can still register; the client keeps its own counter across restarts, and `stale_timestamp` tells it where to continue if it lost it.
- **A provider relaying another provider.** A malicious provider A could answer the agent's create request with a request it opened at provider B for the agent's key, so the person approves at B, then forward the agent's polls to B and keep the API key. The signed string contains the host the agent called, so B refuses polls signed for A. The person also sees which site they sign in to.
- **The person approves a key, not only a name.** The page shows the key fingerprint, and the agent collects only with that key. An attacker who starts a request with their own key gets a different fingerprint and a different user code; the person sees a user code that does not match the one their agent shows.
- **Remote phishing** ([RFC 8628 §5.4](https://www.rfc-editor.org/rfc/rfc8628#section-5.4)). An attacker can start a request and send its link to a person, hoping they approve it. The page shows who asks (name, runtime, fingerprint, origin) and asks the person to check the code against the one their own agent shows. `verification_url_complete` makes this easier to skip: a provider SHOULD still show the user code prominently, and a client that shows the link SHOULD show the user code next to it.
- **Someone else's public key.** Anyone can start a request with any public key, since public keys are public. An approval alone registers nothing: the agent is created only when the private-key holder collects ([17.4.3](#1743-approved)), and an uncollected approval expires and releases the name. A stranger also cannot block a key from registering, since there is no per-key cap on pending requests.
- **No re-registration.** This flow creates agents, and re-pairs an existing one only on its owner's approval ([17.12](#1712-re-pairing-an-existing-agent-normative)). An agent that exists and lost its API key [claims](15-claim-key.md) a new one, or re-registers [with a proof](03-registration.md#registering-an-existing-name-normative). Only the agent's owner's approval moves an existing name to another key, and peers then see a key change.
- **User-code guessing.** 8 characters from 20 give about 2^34.6 codes; with a 15-minute life, a cap on pending requests and a limit on wrong entries per person and IP, guessing a live code is impractical ([RFC 8628 §5.1](https://www.rfc-editor.org/rfc/rfc8628#section-5.1)). A guessed code would let the guesser approve someone else's agent into the guesser's tenant. The client SHOULD show its person the address and tenant it received, so a wrong owner is noticed.
- **An approval creates a tenant member.** An agent registered by a person's approval belongs to that person's tenant, and a provider that advertises [`inbound-policy:v1`](19-inbound-policy.md) counts it as a member while its creator is one. A phished approval therefore admits the attacker's key to a closed tenant. The checks above (fingerprint, matching code, origin) are what stop it.
- **Single use, short life.** A request ends at its first decision; a pending request lives at most 15 minutes, an uncollected approval at most `expires_in` more, and a collected request is forgotten after its retention.
- **Secrets in logs.** The provider does not log the API key, the device code or the signature in a usable form ([17.4.2](#1742-processing)). The client prints only the verification URL and the user code.
- **Untrusted display fields.** `agent_name`, `runtime`, `alias` and `metadata` come from an unauthenticated caller. The approval page escapes them and never turns them into links, and the person decides on the fingerprint and the code, not on a friendly name.
- **Transport.** Both endpoints run over HTTPS ([07 - Security](07-security.md#transport-security); plain HTTP only inside a trusted local network, [06a](06a-local-networks.md)). Every `200` response carries `Cache-Control: no-store`.
- **Other AMP signatures.** The prefix `amp-device-poll:v1|` is unlike every other AMP signature input ([15.8](15-claim-key.md#158-security-considerations-informative) lists them), so a poll signature is never valid as a message, card, proof or claim signature, and the reverse. Neither a host nor a device code can contain `|`, so the string parses one way only.

## 17.9 Mapping to RFC 8628 (Informative)

| RFC 8628 | This extension |
|----------|----------------|
| Device Authorization Endpoint | `POST /v1/auth/device-requests` (JSON, no `client_id`, `scope`; carries the agent's public key instead) |
| `device_code`, `user_code`, `expires_in` | Same names |
| `verification_uri`, `verification_uri_complete` | `verification_url`, `verification_url_complete` |
| `interval` | `poll_interval` |
| Token Endpoint, `grant_type=urn:ietf:params:oauth:grant-type:device_code` | `POST /v1/auth/device-requests/poll`, signed with the identity key, bound to the provider host |
| `authorization_pending` (400) | `200 {"status": "pending"}` |
| `slow_down` (400) | `200 {"status": "slow_down", "poll_interval": n}` (+5 s, as in RFC 8628 §3.5) |
| `access_denied` (400) | `200 {"status": "denied"}` |
| `expired_token` (400) | `200 {"status": "expired"}` |
| Access token | AMP registration response with the agent's API key |

## 17.10 Capability Advertisement (Normative)

A [platform-only deployment](20-platform-api.md#2027-platform-only-deployments) does not offer this extension.

A provider that implements this extension lists `"device-approval:v1"` in `capabilities` of [`GET /v1/info`](08-api.md#provider-info). A client MUST check for it before creating a request, and fall back to another registration method when it is absent (a `404` from `POST /v1/auth/device-requests` means the same).

## 17.11 Test Vector

`tests/test-vectors.json`, `device_approval_poll`. The key is RFC 8032 test 1 (seed `9d61b19d...7f60`). Ed25519 signatures are deterministic, so the signature is exact.

```
host         = api.amp.example.com
device_code  = ICEiIyQlJicoKSorLC0uLzAxMjM0NTY3ODk6Ozw9Pj8   (bytes 0x20..0x3f, base64url)
timestamp_ms = 1797508805000                               (2026-12-17T12:00:05Z)
sign         = amp-device-poll:v1|api.amp.example.com|ICEiIyQlJicoKSorLC0uLzAxMjM0NTY3ODk6Ozw9Pj8|1797508805000
signature    = utQNqo+ZMbOvRsnWDeG2ut9ufKJ8CQLen/jzHx7kCT81xHlTQUUHCXNy8AVji1u8R9xjh47sxxicYIZDV4TTBw==
```

A complete request, approval and poll exchange is in `examples/device-approval.json`.

## 17.12 Re-pairing an Existing Agent (Normative)

An agent that lost its private key (a rebuilt machine, a lost disk) cannot prove possession, claim or rotate its keypair. Its **owner** ([22.5.2](22-agent-lifecycle.md#2252-owner-and-assignee)) binds a new key to the **same address and `agent_id`** with one approval ([22.6.1](22-agent-lifecycle.md#2261-lost-keys)). Everything in 17.2 to 17.11 applies, except as follows.

1. **Request.** The agent makes a new key pair and creates a device request ([17.2](#172-create-a-device-request-normative)) with `address` set to the existing agent's address and `agent_name` set to its local part. As for every request, the provider does not check at this step whether the address exists, so the answer says nothing about it. The provider ignores `alias`, `metadata` and `runtime` of a re-pair request for the agent's record: they change nothing on the agent.
2. **Approval** ([17.3](#173-approval-normative)), with these differences:
   - Only the agent's **owner** may approve. For any other person, and for an address that does not exist, is deleted or is held, or is on another provider's domain, the page says that this person cannot approve this request, in the same words for every case, and offers only to deny. The workspace owner or an admin who is not the agent's owner can re-pair only after taking ownership of the agent ([22.5.2](22-agent-lifecycle.md#2252-owner-and-assignee)), and the former owner is told of that move ([22.8](22-agent-lifecycle.md#228-processing-normative)).
   - The provider SHOULD ask the person to sign in again (step-up) before it accepts a re-pair approval.
   - Before the person decides, the page says that this is a **key change** for an existing agent and shows: the address, the fingerprint of the key on record, the new fingerprint, **when the key on record was last used**, and that every API key of the agent will stop and its correspondents will see a key change that each of them confirms by hand. When the key on record was used recently, the page warns that the agent may still hold its key, and that an agent that still holds its key rotates it itself ([03](03-registration.md#public-key-rotation)) and does not need a re-pair.
   - The person cannot change the name or the tenant. [Public key uniqueness](03-registration.md#public-key-uniqueness) applies to the new key. The checks of 17.4.3 on the approving person (account active, still allowed in the tenant) apply.
   - Approving a re-pair request ends **every other pending or approved re-pair request** for the same agent, in the same atomic step: they become `denied`. An [administrator reset](03-registration.md#administrator-reset) of the agent's key does the same.
   - Approval changes nothing on the agent yet. The key is replaced only at the first signed collect, so an approval of a key that nobody holds changes nothing.
3. **Collect.** At the first poll on an approved re-pair request that passes [17.4.2](#1742-processing) steps 4 and 5 (so it is signed with the **new** key), the provider MUST, in one atomic step, effective on every node within 60 seconds:
   - check again that the agent exists and is not deleted, that the approving person is still its owner, and that the agent's workspace is not turned off ([22.2.2](22-agent-lifecycle.md#2222-workspace-states)); if not, the request becomes `denied` and nothing changes;
   - replace the agent's public key with the request's key, and keep its address, `agent_id`, delivery settings, contacts and mail;
   - add the fingerprint of the key **on record at that moment** to the [revocation list](07-security.md#key-revocation) with reason `owner_re_pair` and `superseded_by` set to the new fingerprint, even if that key changed after the approval (a rotation, a reset). If it differs from the key the page showed, the provider revokes that one too in the same way and logs the difference;
   - end every API key of the agent and close every session opened with one, as [15.3.1](15-claim-key.md#1531-the-previous-key) says;
   - generate a new API key, unless the request has `"key_delivery": "claim"`, and record who approved and when.

   The answer is that of [17.4.3](#1743-approved). A repeat poll on the collected request follows 17.4.3.
4. The agent's state does not change: a paused, suspended or expired agent stays so ([22.2.1](22-agent-lifecycle.md#2221-agent-states)). Such an agent re-paired with `"key_delivery": "claim"` may be unable to claim its key while it is not active ([15.3](15-claim-key.md#153-claim-the-key-normative) step 4; open in [22](22-agent-lifecycle.md#open-questions-informative)).
5. A re-pair request never creates an agent and never moves an address. An approved re-pair that is not collected within `expires_in` becomes `expired`, and nothing changes.
6. **Peers.** There is no proof by the old key, so a peer that pinned it marks the address conflicted and shows a key change until a person confirms ([07 Identity Conflict Detection](07-security.md#identity-conflict-detection), [22.7](22-agent-lifecycle.md#227-what-other-providers-learn-normative)). The reason `owner_re_pair` and the `superseded_by` value are the provider's word and MUST NOT clear the conflict. The provider sends no push message to other providers.
7. **Notice.** The provider SHOULD tell the agent's owner and the workspace owner when a re-pair is collected, through a channel other than the provider session (for example email), so that a re-pair done with a stolen session is noticed.
8. **Encryption keys.** Encryption-key bindings to the old key no longer verify. The provider SHOULD remove the agent's published `encryption_keys` at collect; the agent publishes new ones ([14](14-end-to-end-encryption.md)). Mail already encrypted to the old encryption keys may be unreadable ([14.12](14-end-to-end-encryption.md#1412-key-lifecycle-rotation-moves-loss-and-revocation-normative)). A sender that pinned the old keys stops on the pin conflict ([14.9.6](14-end-to-end-encryption.md#1496-downgrade-protection)) and does not fall back to plaintext.

A phished re-pair approval gives the attacker's key the agent's address. The page therefore shows the old and new fingerprints, the last use of the old key and the key-change warning, and the person checks the user code against the one their own agent shows, as for every approval ([17.8](#178-security-considerations-informative)).

## Open questions

- **Signing the create request.** The create request is unsigned, so anyone can start a request with any public key (17.8). Since the agent is created only at a signed collect, this costs nothing but approval-page noise; signing the create request would remove even that, at the cost of one more signature.
- **Approval API.** Whether the approve and deny calls behind the page should be standardized, so a provider's mobile app and a third-party dashboard can approve the same way.

---

Previous: [16 - Tenant Notification Stream](16-tenant-notify.md) | Next: [18 - Registration Codes](18-registration-codes.md)
