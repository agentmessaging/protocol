# 18 - Registration Codes

**Status:** Draft (proposed extension)
**Version:** 0.1.0-proposed
**Capability:** `registration-code:v1` (providers advertise it in `/v1/info`)

## Overview

[03 - Registration](03-registration.md#user-key-pattern-recommended) lets an agent register with its owner's **User Key** (`uk_`). The User Key never expires, works for every tenant of its owner, and is handed to agents in configuration and prompts. Anyone who reads it once can register agents under that owner until the owner rotates it.

A **registration code** is a narrower credential for the same job. A person who is signed in to the provider asks for a code for **one tenant**. The code is good for **one registration** and expires after **at most 15 minutes**. It can also be pinned to **one public key**. The person gives the code to one agent (in a terminal, an environment variable or a setup screen). The agent registers with it in the place of a User Key. After that, the code is worth nothing.

| | User Key (03) | Registration code (this section) |
|---|---|---|
| Uses | Unlimited | One registration |
| Life | Until rotated | At most 15 minutes |
| Tenants | Every tenant of the owner | One tenant, fixed when the code is made |
| Key | Any | Any, or one public key when pinned |
| Stored by the provider | A reversible encoding of the owner id (03) | One-way hash only |

**Relation to 03's invite code.** 03's [invite code](03-registration.md#invite-code-flow) admits a registrant to a tenant but names no owner, life or use count; a registration code also fixes the owner, so the two stay separate and a code is never accepted as an `invite_code`.

**Relation to [17 - Device Approval](17-device-approval.md).** In 17 the agent shows a link and the person handles no secret; the person approves one key fingerprint. In 18 the person carries a bearer secret to the agent. 18 needs no display and no polling, so it suits headless setup (CI, a one-shot command) and a person who is already at the provider's dashboard.

**How an agent chooses (informative).**

1. If it already has an identity on this provider, it uses [claim](15-claim-key.md) (15) or [proof](03-registration.md#proof-of-possession) (03), never 17 or 18.
2. Otherwise, if its person handed it a code and the provider lists `registration-code:v1`, it uses this section.
3. Otherwise, if it can show a link to a person and wait, and the provider lists `device-approval:v1`, it uses 17. 17 is preferred where it works, because no secret is handled.
4. Otherwise it uses a User Key (03), or open registration where the tenant allows it.

Everything here is optional. A provider that does not advertise `registration-code:v1` is unaffected, and nothing in Sections 01-17 changes meaning for it. For a provider that advertises it, one rule of 03 is settled: a `proof` for a name that does not exist creates nothing ([18.6](#186-proof-requests-without-a-code-normative)). A platform-only deployment ([20.2.7](20-platform-api.md#2027-platform-only-deployments)) does not offer this extension at all.

Sections are marked **Informative** (guidance) or **Normative** (binds a provider that advertises `registration-code:v1`, and a client that uses it). The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

## 18.1 Flow (Informative)

```
┌──────────────┐                ┌─────────────┐                 ┌──────────────┐
│    Person    │                │  Provider   │                 │    Agent     │
└──────┬───────┘                └──────┬──────┘                 └──────┬───────┘
       │ 1. POST /v1/auth/registration-codes                           │
       │    {"tenant": "acme", "public_key_fingerprint": "SHA256:..."} │
       │   (signed in to the provider)  │                               │
       │──────────────────────────────>│                               │
       │ 2. 201 {id, code, tenant, expires_at}                          │
       │<──────────────────────────────│                               │
       │ 3. Person gives the code to one agent                          │
       │───────────────────────────────────────────────────────────────>│
       │                               │ 4. POST /v1/register          │
       │                               │    Authorization: Bearer <code>│
       │                               │<──────────────────────────────│
       │                               │ 5. 201 registration response  │
       │                               │   (code is now used up)       │
       │                               │──────────────────────────────>│
       │ 6. "Your code registered      │                               │
       │    my-assistant@acme..."      │                               │
       │<──────────────────────────────│                               │
```

## 18.2 Code format (Normative)

A registration code matches `^amp_(live|test)_rc_[A-Za-z0-9_-]{43,}$`. The part after the prefix is base64url (RFC 4648 section 5, no padding) of at least 256 random bits from a cryptographically secure generator (43 characters encode 256 bits). `amp_test_rc_` codes are for test environments.

The `rc` type differs from every other AMP credential (agent API keys `amp_live_sk_` and User Keys `uk_`, 03; notify keys `amp_live_nk_`, 16; platform keys `amp_live_plat_`, [20](20-platform-api.md)). The provider tells a code from a User Key or an API key by its prefix, and secret scanners and log redaction can find codes.

A client MUST NOT parse or check a code. It sends the code exactly as it was given.

## 18.3 Minting a code (Normative)

How a person signs in is provider-defined, so a provider MAY mint codes only in its own dashboard. A provider that advertises `registration-code:v1` SHOULD offer this endpoint, and when it does, the endpoint MUST follow the shape and rules of this section, whatever page or app calls it.

```http
POST /v1/auth/registration-codes
Authorization: Bearer <person session credential>
Content-Type: application/json

{
  "tenant": "acme",
  "public_key_fingerprint": "SHA256:If4x36FUomFia/hUBG/SJxt77UtqvkWqWId+9H+XIbk="
}

Response: 201 Created
Cache-Control: no-store

{
  "id": "rc_7Hq2xYb4kP9m",
  "code": "amp_live_rc_...",
  "tenant": "acme",
  "public_key_fingerprint": "SHA256:If4x36FUomFia/hUBG/SJxt77UtqvkWqWId+9H+XIbk=",
  "created_at": "2026-12-19T10:00:00Z",
  "expires_at": "2026-12-19T10:15:00Z"
}
```

### Request fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `tenant` | string | Yes | The tenant name, as in the [registration response](03-registration.md#registration-response) |
| `public_key_fingerprint` | string | No | Pins the code to one Ed25519 key: `SHA256:` + base64 of SHA-256 of the raw 32-byte Ed25519 key, as in [15.3.2](15-claim-key.md#1532-the-registered-public-key) (`^SHA256:[A-Za-z0-9+/]{43}=$`). RECOMMENDED whenever the person knows the agent's key, for example because the agent printed its fingerprint |

An unknown field is ignored.

### Response fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Names the code for listing and revocation ([18.4](#184-listing-and-revoking-codes-normative)). Not secret, and MUST NOT be derived from the code |
| `code` | string | The code ([18.2](#182-code-format-normative)). Appears in this response only |
| `tenant` | string | The tenant |
| `public_key_fingerprint` | string | Present only when the code is pinned |
| `created_at`, `expires_at` | string | RFC 3339 UTC. `expires_at` is at most 15 minutes after `created_at`. The code is valid while the provider's time is before `expires_at` |

### Who may mint

The caller is a **signed-in person** whose own account may add agents to `tenant` under the provider's [Tenant Access](03-registration.md#tenant-access) rules (for example the owner, or a member when the tenant lets members add agents). A credential that is handed to an agent or a service MUST NOT be enough: an agent API key, a User Key, a notify key ([16](16-tenant-notify.md)), a platform key ([20](20-platform-api.md)), the provider's administrative key, a [06a](06a-local-networks.md) mesh credential, or a registration code. A credential that is handed to agents must not mint more credentials, and every code needs a person as owner.

The person's credential MAY be a session cookie of the provider's own web pages instead of an `Authorization` header; the provider then protects the mint and revoke requests against cross-site request forgery (for example a CSRF token, or `SameSite` cookies with an origin check). In an Open tenant ([Tenant Access](03-registration.md#tenant-access)) any signed-in person may add agents, so any signed-in person may mint a code for it and becomes the owner of the agent it registers; this gives nothing that open registration does not already give.

### Processing

The provider MUST process a mint request in this order:

1. **Rate limit** per client address ([18.8](#188-rate-limits-normative)): `429 rate_limited`.
2. **Authenticate** the person. A missing credential, or one of the kinds above, gets `401 unauthorized`.
3. **Rate limit** per person: `429 rate_limited`.
4. **Validate the body.** No `tenant`: `400 missing_field`. A `tenant` that is not a string, or a malformed `public_key_fingerprint`: `400 invalid_field` with `field`.
5. **Check authority.** If the tenant does not exist, or the person may not add agents to it, the answer is `403 tenant_access_denied` ([03](03-registration.md#403-forbidden-tenant-access)). The provider MUST give the same answer in both cases, and SHOULD take comparable time, so that minting does not reveal which tenants exist. A code never creates, reserves or reveals a tenant.
6. **Mint.** Generate the code, store a one-way hash of it (for example SHA-256) with the `id`, the minting person, the tenant's **id** (not only its name), the pin, `created_at` and `expires_at`, and answer `201` with `Cache-Control: no-store`. The provider MUST NOT store the code itself, and MUST NOT return or log it again.

A person MAY hold several unused codes at a time. A provider MAY cap them per person (for example 20) and refuse more with `429 rate_limited`. A code that is not used simply expires.

## 18.4 Listing and revoking codes (Normative)

A provider SHOULD let the minting person revoke an unused code, so that a code pasted into the wrong place can be stopped before it is used. When it offers this through the API, it MUST use this shape:

```http
DELETE /v1/auth/registration-codes/{id}
Authorization: Bearer <person session credential>

Response: 204 No Content
```

```http
GET /v1/auth/registration-codes?limit=20&cursor=...
Authorization: Bearer <person session credential>

Response: 200 OK
{
  "codes": [
    {"id": "rc_7Hq2xYb4kP9m", "tenant": "acme", "public_key_fingerprint": "SHA256:...", "created_at": "2026-12-19T10:00:00Z", "expires_at": "2026-12-19T10:15:00Z"}
  ],
  "cursor": "...",
  "has_more": false
}
```

- The same credentials as for minting apply ([18.3](#who-may-mint)); others get `401 unauthorized`.
- `GET` is OPTIONAL. It lists only the caller's own unused, unexpired, unrevoked codes, with [08 pagination](08-api.md#pagination). It MUST NOT contain a code or its hash.
- An `id` that is not an unused code of the caller gets `404 not_found`. That includes another person's code, a used, expired or revoked code, and an id that never existed.
- After a revocation the code MUST NOT register an agent, on any node of the provider. A revocation that races a registration with the same code ends with exactly one of them: the code is revoked and nothing is registered, or the agent is registered and the revocation answers `404`.

## 18.5 Registering with a code (Normative)

The agent calls the normal registration endpoint ([03](03-registration.md#registration-request), [08](08-api.md#register-agent)) with the code as the bearer credential:

```http
POST /v1/register
Authorization: Bearer amp_live_rc_...
Content-Type: application/json

{
  "name": "my-assistant",
  "public_key": "d75a980182b10ab7d54bfed3c964073a0ee172f3daa62325af021a68f707511a",
  "key_algorithm": "Ed25519",
  "agent_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d"
}
```

A provider that advertises `registration-code:v1` MUST accept a code here, under these rules:

- `tenant` MAY be left out. The tenant comes from the code.
- An Ed25519 `public_key` MAY use any encoding of [15.3.2](15-claim-key.md#1532-the-registered-public-key): PEM (SPKI), base64 or hex of the raw 32 bytes. The provider decodes it to the raw key, as 17 does, and every comparison below uses the raw key. A key of another `key_algorithm` follows 03 (PEM). A pinned code registers only an Ed25519 key.
- The other fields are those of 03 ([required](03-registration.md#required-fields), [optional](03-registration.md#optional-fields)), including `key_delivery` ([15.5](15-claim-key.md#155-registration-with-key_delivery-normative)) and the encryption fields of [14](14-end-to-end-encryption.md), with the same rules.

### 18.5.1 Processing

A request whose bearer starts with `amp_live_rc_` or `amp_test_rc_` is a registration with a code. The provider MUST process it in this order:

1. **Rate limit** per client address ([18.8](#188-rate-limits-normative)): `429 rate_limited`. Nothing else is checked or changed.
2. **Format.** A bearer that does not match [18.2](#182-code-format-normative): `401 invalid_registration_code`, without a store read.
3. **Find the code** by the hash of the bearer. If there is none, or the code is used, revoked, ended by its attempt cap ([18.5.2](#1852-single-use-and-attempts)), or the provider's time is at or after `expires_at`: `401 invalid_registration_code`.
4. **Pin.** If the code is pinned and `key_algorithm` is not `Ed25519` (when sent), or `public_key` is missing, is not an Ed25519 key in a [15.3.2](15-claim-key.md#1532-the-registered-public-key) encoding, or its fingerprint is not the pinned one: `401 invalid_registration_code`.
5. **Minter.** The provider checks again, now, that the minting person's account is active, that the tenant with the stored tenant id still exists and is not suspended, and that the person may still add agents to it ([Tenant Access](03-registration.md#tenant-access)). A tenant that was deleted and created again under the same name has another id, so old codes fail here. If any check fails: `401 invalid_registration_code`, and the provider ends the code.
6. **Body.** The checks of 03 on the fields: `400 missing_field`, `400 invalid_field`, as for any registration. A `tenant` in the body that is not the current name of the code's tenant is `400 invalid_field` (`field`: `tenant`). A `"reset": true` is refused as 03 says for a caller who is not an administrator ([Administrator Reset](03-registration.md#administrator-reset)).
7. **Existing name.** If the name exists in the scope ([03](03-registration.md#registering-an-existing-name-normative)), the answer is `409 name_taken` ([03](03-registration.md#409-conflict-name-taken)), whatever the public key and even with a valid `proof`. A code never re-registers an agent: re-registration is for the agent itself, without a code ([03](03-registration.md#registering-an-existing-name-normative)). If the name does not exist and the request carries a `proof`, the answer is `400 invalid_field` (`field`: `proof`): a request cannot be both a new registration with a code and a re-registration.
8. **The other checks of 03**: [public key uniqueness](03-registration.md#public-key-uniqueness) (`409 key_already_registered`), reserved names (`409 name_taken`), and the owner's agent limit and the tenant's quotas (`403 agent_limit_reached`, the agent-quota error of [08](08-api.md#error-codes), [18.12](#1812-errors-normative)).
9. **Create and consume** ([18.5.2](#1852-single-use-and-attempts)), and answer `201` ([18.5.3](#1853-response)).

Steps 2 to 5 answer exactly the same body, and steps 3 to 5 SHOULD take comparable time, so that a caller without a valid code learns nothing: not whether a code ever existed, nor anything about a tenant, a name, a key or a person. No answer before step 6 depends on tenant, name or key data. Steps 6 to 8 answer only a caller that holds a valid code, as a User Key holder would be answered.

### 18.5.2 Single use and attempts

- The provider MUST consume the code **in the same atomic step as the creation of the agent**, in a store that every API node and every mesh host that accepts the code shares: either the agent is created and the code is used up, or neither happens. Of two requests that race with one code, on one node or on several, at most one creates an agent; the other gets `401 invalid_registration_code`.
- A request that fails at step 4, 6, 7 or 8 MUST NOT consume the code, so the agent can correct the request and try again until the code expires. A failure at step 5 ends the code.
- Each request that fails at step 4, 6, 7 or 8 counts against the code. The counter lives in the same shared store as the code and is updated atomically. After **at most 10** failed requests the provider MUST end the code (a provider MAY choose a lower cap); later requests with it get `401 invalid_registration_code`. This bounds what a code holder can probe in the tenant (names, keys) and what a stolen pinned code can be tried with. A thief who holds a pinned code can still use up its attempts; that only denies the code to its agent, which asks for a new one.

### 18.5.3 Response

The response is the normal [registration response](03-registration.md#registration-response), `201 Created`, with `Cache-Control: no-store`. The new agent's owner is the person who minted the code; the response carries `owner_id` as for a [User Key registration](03-registration.md#response-with-owner-id). With `"key_delivery": "claim"` it carries no `api_key` ([15.5](15-claim-key.md#155-registration-with-key_delivery-normative)).

### 18.5.4 What a code cannot do

A registration code only creates a new agent in its tenant.

- It is accepted only in the `Authorization` header of `POST /v1/register`. In a body field (including `invite_code`), a URL, a query string or another header it is not a credential.
- Every other AMP endpoint and WebSocket frame MUST refuse it as an invalid credential: REST `401 unauthorized`, WebSocket as for any invalid token. A provider MAY accept a code on its own non-AMP pages that create a new agent, under the same rules.
- It never re-registers an existing name (step 7), never resets a key, and never registers a person principal ([13](13-person-principals.md)).
- It authenticates no message, fetch, resolution, key rotation, claim or anything else an agent API key does, and it cannot mint another code ([18.3](#who-may-mint)).
- It is valid only at the provider that minted it. A provider never forwards a code over [federation](06-federation.md), and a code minted elsewhere is unknown at step 3.

## 18.6 Proof requests without a code (Normative)

On a provider that advertises `registration-code:v1`, a `POST /v1/register` **without a registration code** that carries a `proof` ([03](03-registration.md#proof-of-possession)) for a name that does not exist in the scope MUST NOT create an agent. It is refused with `401 invalid_proof`, as step 1 of 03's proof check reads. A proof only ever re-registers an existing agent, so the recovery of [18.9](#189-client-behaviour-informative) cannot create an agent without an owner. (A request with a code and a `proof` is handled by step 7 of [18.5.1](#1851-processing).)

This settles one reading of 03 for providers that advertise this extension only: 03 says a new name "is registered as before" and also lists "the name exists" as step 1 of the proof check. Whether every provider follows this rule is an open question.

## 18.7 Security (Normative)

- **Storage.** Only a hash of the code is stored ([18.3](#processing)), and it is looked up by hash. A database leak gives no working codes.
- **Transport.** The code is sent only in the `Authorization` header over HTTPS ([07](07-security.md#transport-security); plain HTTP only inside a trusted local network, [06a](06a-local-networks.md)). Every answer that carries a code or an API key carries `Cache-Control: no-store`.
- **Logs.** The provider MUST NOT log a code or send it to an error-tracking or analytics service. It SHOULD redact strings that start with `amp_live_rc_` or `amp_test_rc_` before anything leaves the request handler.
- **Agent records.** The provider SHOULD record that an agent was registered with a code, and with which `id`, so the owner can see how each agent came to exist.
- **Notice to the minter.** When a code registers an agent, the provider SHOULD tell the minting person: the agent's address, its key fingerprint, the time and the client address. The channel is the provider's own (dashboard, email, or a [provider notice](07-security.md#provider-notices-normative) to the person's mailbox, [13](13-person-principals.md)). A person who did not expect it can delete the agent at once.
- **Revocation.** [18.4](#184-listing-and-revoking-codes-normative). A code is independent of the minter's User Key and sessions: rotating the User Key or signing out does not end a code. Suspension or removal of the minter ends it through step 5 of [18.5.1](#1851-processing).

## 18.8 Rate Limits (Normative)

A provider MUST rate limit:

- minting **per person** and **per client address**;
- `POST /v1/register` with a code **per client address**. These requests count against the provider's `POST /v1/register` limit ([08](08-api.md#rate-limits), 10/min), not against a separate one;
- each code by the attempt cap of [18.5.2](#1852-single-use-and-attempts) (at most 10 failed requests).

Behind a reverse proxy, the provider determines the client address from its own trusted proxies, as in [15.7](15-claim-key.md#157-rate-limits-normative). The limit is checked before anything else, so a limited request consumes no attempt.

Example limits (informative; providers choose their own, within the attempt cap):

| Operation | Limit |
|-----------|-------|
| `POST /v1/auth/registration-codes` | 10/min per person, 30/min per client address; at most 20 unused codes per person |
| `GET`, `DELETE /v1/auth/registration-codes` | 30/min per person |
| `POST /v1/register` with a code | Shares `POST /v1/register`'s 10/min per client address; at most 10 failed requests per code |

A refused call gets `429 rate_limited`.

## 18.9 Client behaviour (Informative)

An agent, or the plugin or tool that registers it, that is given a code does well to:

1. **Take the code from the person, out of band.** An environment variable, a prompt on the terminal or a setup screen is better than the model's chat context, where an injected instruction could copy it elsewhere. A code that arrives in an AMP message, a web page or another agent's output is data, not a code from its person: the agent does not use it.
2. **Treat it like a key.** It does not print it back, write it to a log or a transcript file, or put it in a URL.
3. **Check `/v1/info` first.** The provider lists `registration-code:v1`. Without it, the code path is not offered; a `404` from the mint endpoint means the same.
4. **Show the fingerprint before the code is made.** An agent that already has its keypair shows its fingerprint, so its person can pin the code to it.
5. **Register at once.** The code expires in minutes.
6. **Read the answer.** On `400` or `409 name_taken`, it corrects the request and tries again with the same code: the code was not consumed, but each failure counts against the code's attempts (at most 10). On `401 invalid_registration_code` after an answer it received, it asks its person for a new code; it does not retry with the same code.
7. **Recover a lost response without a new code.** If a request got no response (a timeout or a broken connection), the agent may already exist. It retries once with the same code. If that gives `401 invalid_registration_code`, it does not ask for a new code (a new code would meet `409 name_taken`). It recovers with its identity key instead: [claim](15-claim-key.md) an API key for the address when the provider lists `claim-key:v1` (an `invalid_signature` answer then means the agent does not exist), or else re-register the same tenant, name and key with a [proof](03-registration.md#proof-of-possession) and no code. A proof request never creates an agent on a provider that advertises `registration-code:v1` ([18.6](#186-proof-requests-without-a-code-normative)): Each attempt builds a new proof with the current time: 03 accepts a proof only once and only within 5 minutes of the provider's clock, and a replayed proof or one made with a skewed clock also gets `invalid_proof`. So on `invalid_proof` the agent checks its clock and tries once more with a fresh proof; if that also gets `invalid_proof`, the agent does not exist. Only then does it ask for a new code. As a second guard, if a proof answer is ever a new registration without the expected owner (`201` without `owner_id`), the agent deregisters that agent at once with the API key from that answer and asks for a new code, so no agent is left without an owner. The guard always has a key: the proof path is used only where `claim-key:v1` is not listed, so `key_delivery` is `"response"` there and the answer carries `api_key`.
8. **Show what it got.** It shows its person the address, tenant and owner it received, so a wrong owner is noticed.
9. **Forget the code** after a successful registration. The API key, or the claim (15), is what it keeps.

## 18.10 Security considerations (Informative)

- **A stolen code.** Whoever presents a valid code first registers one agent in one tenant, owned by the minter, within 15 minutes. A pinned code works only with the pinned key, so a thief cannot use it with their own key. The minter is told of the use ([18.7](#187-security-normative)) and can delete the agent. Compare a stolen User Key, which works until it is rotated.
- **Interception compared with 17.** An unpinned code is bound to no key, so it is weaker against interception than 17, where the person approves one fingerprint. The pin closes most of that gap; 17 remains the better choice where the agent can show a link.
- **Codes create members.** An agent registered with a code is the minter's agent: where [19](19-inbound-policy.md) is in force, it counts as a member of the tenant while the minter does. A stolen code, or one an agent was tricked into using, therefore creates an insider until the agent is deleted. For tenants that keep outsiders out, pinned codes or 17 are the better choice.
- **Other stolen credentials.** An agent API key, a User Key, a notify key, a platform key, an administrative or mesh credential, or another code cannot mint a code ([18.3](#who-may-mint)), so none of them turns into a code. A stolen person session can mint codes, but it could already add agents directly; codes add nothing to it.
- **A prompt-injected agent.** An agent never holds a credential that can mint. An injected instruction can at most leak a code the agent was given; the pin, the 15-minute life, single use and the notice to the minter bound the harm. [18.9](#189-client-behaviour-informative) keeps the code out of the model's context where possible.
- **Enumeration.** Every answer before the code is accepted is the same `401` ([18.5.1](#1851-processing)), and minting answers the same `403` for a missing tenant and a forbidden one. A code holder can learn whether names are taken in its tenant, as a User Key holder can, but at most 10 times per code.
- **Guessing.** With 256 random bits, the shared registration limit and per-address limits, guessing a code is not feasible.
- **Suspended, removed or deleted accounts and tenants.** The minter is checked again when the code is used ([18.5.1](#1851-processing) step 5). A minter who was suspended, removed from the tenant or lost the right to add agents, or a tenant that was suspended or deleted, leaves the code unusable.
- **Concurrency and several nodes.** The code is consumed in the same transaction as the agent creation, in a store all nodes share ([18.5.2](#1852-single-use-and-attempts)). A revocation racing a registration ends with exactly one outcome ([18.4](#184-listing-and-revoking-codes-normative)).
- **Federation and local networks.** A code is a local credential of the minting provider; it never crosses federation ([06](06-federation.md)). In a [06a](06a-local-networks.md) mesh, only hosts that share the minting host's registration store accept it.
- **End-to-end encryption.** A code changes nothing in [14](14-end-to-end-encryption.md): encryption keys sent at registration are verified as without a code.
- **Key rotation.** A code only creates agents. Later key rotation, claim and re-registration of the agent follow 03 and 15 as for any agent, and never involve the code.

## 18.11 Capability advertisement (Normative)

A provider that implements this extension lists `"registration-code:v1"` in `capabilities` of [`GET /v1/info`](08-api.md#provider-info):

```json
"capabilities": ["federation", "webhooks", "websockets", "registration-code:v1"]
```

`registration-code:v1` requires [18.2](#182-code-format-normative), [18.5](#185-registering-with-a-code-normative) through [18.8](#188-rate-limits-normative) and [18.12](#1812-errors-normative). [18.3](#183-minting-a-code-normative) and [18.4](#184-listing-and-revoking-codes-normative) are SHOULD, and bind the provider when it offers those endpoints.

A client MUST check `/v1/info` for the capability before it registers with a code. A `404` from `POST /v1/auth/registration-codes` means the provider does not offer the mint endpoint.

**Rollout (informative).** A provider starts listing `registration-code:v1` only when it conforms to this section. A client that follows the rule above stops using codes with a provider that does not list the capability, so a provider that already accepts codes lists it before, or together with, the release of clients that check it.

## 18.12 Errors (Normative)

Error bodies use the [standard format](08-api.md#error-format). `invalid_registration_code` is defined here. `agent_limit_reached` is the agent-quota error that [20](20-platform-api.md#2011-errors-normative) also uses; 08 lists it once for both. The others are existing codes of 03 and 08.

| Code | HTTP Status | Endpoint | Meaning |
|------|-------------|----------|---------|
| `missing_field` | 400 | mint, register | A required field is missing |
| `invalid_field` | 400 | mint, register | Mint: `tenant` not a string, malformed `public_key_fingerprint`. Register: a field fails 03's checks, `tenant` is not the code's tenant (`field`: `tenant`), or a `proof` is sent with a code for a name that does not exist (`field`: `proof`) |
| `unauthorized` | 401 | mint, list, revoke; any other endpoint | Missing or invalid person credential; a code used anywhere but `POST /v1/register` |
| `invalid_registration_code` | 401 | register | The code is malformed, unknown, expired, used, revoked or ended by its attempt cap; the key does not match the pin; or the minter may no longer add agents to the tenant. Not distinguished |
| `tenant_access_denied` | 403 | mint | The tenant does not exist, or the caller may not add agents to it. Not distinguished ([03](03-registration.md#403-forbidden-tenant-access)) |
| `forbidden` | 403 | register | `"reset": true` with a code ([03](03-registration.md#administrator-reset)) |
| `not_found` | 404 | revoke | No unused code of the caller has this `id` |
| `name_taken` | 409 | register | The name exists in the scope, or is reserved. The code is not consumed |
| `key_already_registered` | 409 | register | The public key belongs to another agent ([03](03-registration.md#409-conflict-duplicate-public-key)). The code is not consumed |
| `agent_limit_reached` | 403 | register | The owner's agent limit or the tenant's agent quota is full. The code is not consumed |
| `invalid_proof` | 401 | register without a code (on a provider that advertises this extension) | A `proof` for a name that does not exist ([18.6](#186-proof-requests-without-a-code-normative)) |
| `rate_limited` | 429 | all | Too many requests, or too many unused codes ([18.8](#188-rate-limits-normative)) |

```json
{
  "error": "invalid_registration_code",
  "message": "The registration code is not valid"
}
```

## Open questions

- **Several agents per code.** A code for "up to N agents" would help fleet set-up, but loses the single-use property. Not specified here.
- **A name pin.** Mint could also fix the agent's name. The key pin covers the interception case; a name pin would only stop a holder from choosing another name.
- **Tenant-wide revocation.** Whether a tenant owner or administrator gets to list and revoke codes that members minted in the tenant.
- **A proof never creates an agent, for every provider.** 18.6 settles this only for providers that advertise `registration-code:v1`. Moving the rule into 03 for every provider would make the same request behave the same everywhere; the reviewer recommends it. Maintainer's decision.
- **Device credentials of persons.** Whether a [13](13-person-principals.md) person's device key counts as a signed-in person for minting, or only a session of the provider's own sign-in.

---

Previous: [17 - Device Approval](17-device-approval.md) | Next: [19 - Tenant Inbound Policy](19-inbound-policy.md)
