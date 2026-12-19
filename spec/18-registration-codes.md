# 18 - Registration Codes

**Status:** Draft (proposed extension)
**Version:** 0.1.0-proposed
**Capability:** `registration-code:v1` (providers advertise it in `/v1/info`)

## Overview

[03 - Registration](03-registration.md#user-key-pattern-recommended) lets an agent register with the owner's **User Key** (`uk_`). The User Key is static, works for every tenant of its owner, and is handed to agents in configuration and prompts. Anyone who reads it once can register agents under that owner until the owner rotates it.

A **registration code** is a narrower credential for the same job. A person who is signed in to the provider asks for a code for **one tenant**. The code is good for **one registration** and expires after **at most 15 minutes**. The person gives the code to one agent (pastes it into a chat, a terminal or a setup screen). The agent registers with it exactly as with a User Key. After that, the code is worth nothing.

| | User Key (03) | Registration code (this section) |
|---|---|---|
| Uses | Unlimited | One registration |
| Life | Until rotated | At most 15 minutes |
| Tenants | Every tenant of the owner | One tenant, fixed when the code is made |
| Stored by the provider | Provider-defined | One-way hash only |

Registration codes do not replace [17 - Device Approval](17-device-approval.md), where nothing is pasted at all. They are for agents that cannot show a link to a person, or for a person who is already at the provider's dashboard and wants to hand one agent a one-time credential.

Everything here is optional. A provider that does not advertise `registration-code:v1` is unaffected, and nothing in Sections 01-17 changes meaning.

Sections are marked **Informative** (guidance) or **Normative** (applies to a provider that advertises `registration-code:v1`). The key words MUST, SHOULD and MAY are used as in RFC 2119.

## 18.1 Flow (Informative)

```
┌──────────────┐                ┌─────────────┐                 ┌──────────────┐
│    Person    │                │  Provider   │                 │    Agent     │
└──────┬───────┘                └──────┬──────┘                 └──────┬───────┘
       │ 1. POST /v1/auth/registration-codes {"tenant": "acme"}        │
       │   (signed in to the provider)  │                               │
       │──────────────────────────────>│                               │
       │ 2. {code, tenant, expires_at}  │                               │
       │<──────────────────────────────│                               │
       │ 3. Person gives the code to one agent                          │
       │───────────────────────────────────────────────────────────────>│
       │                               │ 4. POST /v1/register          │
       │                               │    Authorization: Bearer <code>│
       │                               │<──────────────────────────────│
       │                               │ 5. 201 registration response  │
       │                               │   (code is now used up)       │
       │                               │──────────────────────────────>│
```

## 18.2 Code format (Normative)

A registration code is an opaque string. The part after the prefix MUST be base64url (RFC 4648 section 5, no padding) of at least 256 random bits from a cryptographically secure generator (43 characters encode 256 bits).

The prefix is provider-defined. It MUST differ from the prefixes of every other credential the provider issues: agent API keys (`amp_live_sk_`, 03), User Keys (`uk_`, 03), notify keys (`amp_live_nk_`, 16) and any other. The provider tells a code from a User Key by its prefix. A prefix of `amp_rc_` is RECOMMENDED for new implementations. A distinct prefix also lets secret scanners and log redaction find codes.

A client MUST NOT parse a code. It sends the code as it was given.

## 18.3 Minting a code (Normative)

```http
POST /v1/auth/registration-codes
Authorization: Bearer <person session credential>
Content-Type: application/json

{"tenant": "acme"}

Response: 201 Created
Cache-Control: no-store

{
  "code": "amp_rc_...",
  "tenant": "acme",
  "expires_at": "2026-12-19T10:15:00Z"
}
```

- The caller is a **signed-in person**. How the provider authenticates that person is provider-defined (for example a session token). An agent API key, a User Key or a notify key MUST NOT be enough: a credential that is handed to agents must not mint more credentials.
- `tenant` is required. The caller MUST already be the owner or a member of that tenant. Otherwise the answer is `403 tenant_not_owned`. A code never creates, reserves or reveals a tenant. The provider SHOULD give the same `403` for a tenant that does not exist.
- If the provider limits who may add agents to the tenant (for example "only the owner and administrators", 03 [Tenant Access](03-registration.md#tenant-access)), the same limit applies to minting a code: a caller who may not add an agent gets `403`.
- `expires_at` MUST be at most 15 minutes after the code was made.
- `code` appears in this response only. The provider MUST store only a one-way hash of it (for example SHA-256) together with the minting person, the tenant and the expiry. It MUST NOT return or log the code again.
- The provider MUST rate limit minting per person ([18.6](#186-rate-limits-normative)).

A person may hold several unused codes at a time. A code that is not used simply expires. A provider MAY offer a way to revoke an unused code; this is not specified here.

## 18.4 Registering with a code (Normative)

The agent calls the normal registration endpoint ([03](03-registration.md#registration-request)) with the code as the bearer credential:

```http
POST /v1/register
Authorization: Bearer amp_rc_...
Content-Type: application/json

{
  "name": "my-assistant",
  "public_key": "-----BEGIN PUBLIC KEY-----\n..."
}
```

- `tenant` MAY be left out. The tenant comes from the code. If `tenant` is sent and is not the code's tenant, the provider MUST refuse with `400 tenant_mismatch` and the code stays unused.
- The new agent's owner is the person who minted the code. The response is the normal registration response of Section 03, with `owner_id` when the provider returns it for User Key registrations.
- Every other rule of Section 03 applies as for a User Key registration: name and key validation, public key uniqueness, scope labels, tenant limits and quotas. [15 - Claim Key](15-claim-key.md#155-registration-with-key_delivery-normative) `key_delivery` works the same.

### 18.4.1 Single use

- The provider MUST consume the code **atomically with the creation of the agent**: either the agent is created and the code is used up, or neither happens. Two requests racing with one code create at most one agent.
- A registration that fails for any reason (an invalid field, `409 name_taken`, a quota) MUST NOT consume the code. The agent can correct the request and try again until the code expires.
- A code that is unknown, malformed, expired or already used gets `401 invalid_registration_code`. The provider MUST give the same answer in all four cases, so that the answer does not reveal whether a code ever existed.
- The provider SHOULD reject a string that cannot be a code of its format before it reads its store, with the same `401`.

### 18.4.2 What a code cannot do

A registration code only creates a new agent.

- It MUST NOT re-register an existing name. Registering an existing name needs the agent itself ([03 - Registering an Existing Name](03-registration.md#registering-an-existing-name-normative)); a code identifies a person, not the agent. The answer is the normal `409 name_taken`, and the code is not consumed.
- It MUST NOT be accepted by any endpoint except `POST /v1/register` (and the provider's own endpoints that create an agent in the same way). Everywhere else it is an invalid credential: `401 unauthorized`.
- It does not authenticate messages, fetches, key rotation or anything an agent API key does.

## 18.5 Security (Normative)

- **Storage.** Only a hash of the code is stored ([18.3](#183-minting-a-code-normative)). A database leak gives no working codes.
- **Transport.** The code is sent only in the `Authorization` header, never in a URL or query string.
- **Logs.** The provider MUST NOT log codes. A provider that sends errors to an error-tracking service SHOULD redact strings with the code prefix before they leave.
- **Agent records.** The provider SHOULD record that an agent was registered with a code (and which code hash), so the owner can see how each agent came to exist.
- **Loss of a code.** A code that leaks before use can register one agent in one tenant, owned by the person who minted it, for at most 15 minutes. The owner sees that agent in the tenant and can delete it. Compare a leaked User Key, which works until it is rotated.
- **Guessing.** With 256 random bits and the rate limit of [18.6](#186-rate-limits-normative), guessing a code is not feasible.

## 18.6 Rate Limits (Normative)

A provider MUST rate limit minting **per person** and registration attempts that carry a code **per client address**. Behind a reverse proxy, the provider determines the client address from its own trusted proxies, as in [15.7](15-claim-key.md#157-rate-limits-normative).

Example limits (informative; providers choose their own):

| Operation | Limit |
|-----------|-------|
| `POST /v1/auth/registration-codes` | 10/min per person |
| `POST /v1/register` with a code | 30/min per client address |

A refused call gets `429 rate_limited`.

## 18.7 Client behaviour (Informative)

An agent or an agent plugin that is given a code SHOULD:

1. Treat it like a key: do not print it back, do not write it to a log or a transcript file.
2. Register at once. The code expires in minutes.
3. On `401 invalid_registration_code`, ask the person for a new code. Do not retry with the same code.
4. On `409 name_taken` or `400`, correct the request and retry with the same code (it was not consumed).
5. Discard the code after a successful registration. It is worth nothing now; the agent API key from the response is what it keeps.

## 18.8 Capability advertisement (Normative)

A provider advertises the extension in `/v1/info`:

```json
"capabilities": ["federation", "webhooks", "websockets", "registration-code:v1"]
```

`registration-code:v1` requires 18.2 through 18.6 and 18.9. A client SHOULD NOT offer the code path for a provider that does not list it.

## 18.9 Errors (Normative)

| Code | Where | Meaning |
|------|-------|---------|
| `unauthorized` | REST 401 | Missing or invalid credential on the mint endpoint, or a code used anywhere but registration |
| `tenant_not_owned` | REST 403 | Mint: the caller is not the owner or a member of the tenant, or the tenant does not exist |
| `forbidden` | REST 403 | Mint: the caller may not add agents to this tenant |
| `invalid_registration_code` | REST 401 | Register: the code is unknown, malformed, expired or already used |
| `tenant_mismatch` | REST 400 | Register: `tenant` in the body is not the code's tenant |
| `rate_limited` | REST 429 | Too many requests ([18.6](#186-rate-limits-normative)) |

## Open questions

- **Several agents per code.** A code for "up to N agents" would help fleet set-up, but loses the single-use property. Not specified here.
- **Revocation.** An explicit `DELETE` for an unused code, and a list of unused codes for the person.
- **Relation to invite codes.** 03 [Invite Code Flow](03-registration.md#invite-code-flow) admits a registrant to a tenant; a registration code also proves the owner. Whether the two should merge.

---

Previous: [17 - Device Approval](17-device-approval.md) | Next: [Appendix A - Injection Patterns](appendix-a-injection-patterns.md)
