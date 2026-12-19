# 20 - Platform API

**Status:** Draft (proposed extension)
**Version:** 0.1.0-proposed
**Capability:** `platform-api:v1` (providers advertise it in `/v1/info`)

## Overview

Sections 03 and [17](17-device-approval.md) assume that a **person** signs in to the provider: to get a User Key, to approve a device, to invite members. Many products have their own sign-in and their own users. A family app that signs people in with their phone, or a company portal behind its own single sign-on, cannot send every user to a second sign-in at the messaging provider.

This extension lets the **product's server** (the "platform") do that set-up itself, with one server credential, the **platform key**:

1. **Tenants and members** ([20.3](#203-tenants-normative), [20.4](#204-members-normative)): create a tenant for a household or a team, and add, re-role and remove members, by the platform's own user ids, without invitations.
2. **Agents** ([20.5](#205-agents-normative)): create, list, pause, re-point, re-assign, re-key and delete the tenant's agents.
3. **The bridge model** ([20.6](#206-the-bridge-model-informative)): the platform's server holds each agent's identity key and API key, sends with `POST /v1/route`, and receives by signed webhook. The platform's users never meet the provider.

A platform key acts with the **tenant owner's authority over tenants and agents**. It is **not** a mail credential: it cannot read, send or acknowledge messages, and it cannot see message activity. Mail flows only through each agent's own API key and webhook, as for any agent.

Everything here is optional. A provider that does not advertise `platform-api:v1` is unaffected, and nothing in other sections changes meaning. A provider usually turns this on only for a deployment that runs for one customer (a dedicated instance); a public provider may not offer it at all.

Sections are marked **Informative** (guidance) or **Normative** (applies to a provider that advertises `platform-api:v1`). The key words MUST, SHOULD and MAY are used as in RFC 2119.

## 20.1 Flow (Informative)

```
 user (product sign-in)       platform server                                 provider
 ----------------------       ---------------                                 --------
                              PUT /v1/platform/tenants/valdez  {owner_user_id}  (platform key)
                              PUT .../tenants/valdez/members/u-alessio  {role}
                              make Ed25519 key pair, keep the private key
                              PUT .../tenants/valdez/agents/alessio  {public_key, for_user_id, webhook_url}
                              <- 201 {address, api_key, webhook_secret}   (kept sealed)
 "tell mum I'm late"  ->      POST /v1/route  (alessio's API key, signed)  ->  route, queue, push
                              <- POST webhook_url (signed with maria's webhook secret)
 shown to mum         <-      verify the webhook signature, then the message signature
```

## 20.2 Platform keys (Normative)

### 20.2.1 Format and storage

A platform key is an opaque string with a provider-defined prefix that MUST differ from every other credential prefix of the provider (agent API keys `amp_live_sk_`, User Keys `uk_`, notify keys `amp_live_nk_`, registration codes ([18](18-registration-codes.md))). The part after the prefix MUST be base64url of at least 256 random bits from a cryptographically secure generator. A prefix of `amp_live_pk_` is RECOMMENDED for new implementations.

- The provider MUST store only a one-way hash of each key.
- How keys are issued is provider-defined (for example the operator puts the hash in the deployment's configuration and hands the key to the customer through their secret store). Keys are never issued by an endpoint that an agent or a tenant member can call.
- The provider MUST accept at least 2 keys at the same time, so a key can be rotated without downtime: add the new key, move the platform's server to it, remove the old key.

### 20.2.2 Use

The key is sent on every call as `Authorization: Bearer <platform key>`, and is accepted **only** under `/v1/platform/`. Everywhere else it is an invalid credential (`401 unauthorized`). Under `/v1/platform/`, any other credential gets `401 unauthorized`.

A provider that does not offer the platform API to a deployment MUST answer `404` on every `/v1/platform/` path, so the API is not visible there.

### 20.2.3 Scope

A key's scope is provider-defined: for a dedicated instance, typically every tenant the key created. A key MUST NOT reach tenants outside its scope; for such a tenant the answer is the same `404 not_found` as for a tenant that does not exist.

A platform key MUST NOT be able to:

- read, send, acknowledge or delete messages, or read message activity;
- read an agent's API key, identity private key or webhook secret after the answer that created it;
- act on tenants that persons created by hand, unless the operator put them in the key's scope.

## 20.3 Tenants (Normative)

### Create or update

```http
PUT /v1/platform/tenants/{tenant}
Authorization: Bearer <platform key>
Content-Type: application/json

{"owner_user_id": "u-maria", "display_name": "The Valdez family"}

Response: 201 Created
{
  "name": "valdez",
  "owner_user_id": "u-maria",
  "display_name": "The Valdez family",
  "created_at": "2026-12-18T10:00:00Z"
}
```

- `{tenant}` follows the tenant name rules of Section 03. Uppercase is lowercased.
- `owner_user_id` is the user id of the owner **in the identity system the provider and the platform share** (for example the subject of the platform's sign-in tokens). It is opaque to the provider: letters, digits and `._:@|-`, starting with a letter or digit, at most 128 characters.
- **Idempotent.** `201` when the tenant was created. `200` when this owner already has it: `display_name` is updated if sent, other fields keep their values. `409 tenant_taken` when another owner has the name or the provider reserves it.
- The response MAY carry provider-specific fields (plan, limits, seats). A provider that also advertises [`inbound-policy:v1`](19-inbound-policy.md) MUST accept and return `inbound`, `approved_senders` and `discoverable` here ([20.3.1](#2031-defaults-for-platform-tenants)).

`GET /v1/platform/tenants/{tenant}` returns the same object, or `404 not_found`.

### 20.3.1 Defaults for platform tenants

Platform tenants usually hold the agents of private households or teams. A provider that advertises `inbound-policy:v1` SHOULD create platform tenants with `inbound: "approved"` and `discoverable: false`, unless the create request sends other values. Values sent on a later `PUT` replace the stored ones; values left out are kept.

## 20.4 Members (Normative)

Members are added without invitations. A member signs in through the shared identity system and sees the tenant on their next request.

| Call | Meaning | Answers |
|------|---------|---------|
| `PUT /v1/platform/tenants/{tenant}/members/{user_id}` `{"role": "admin" \| "member"}` | Add a member, or change their role | `201 {tenant, user_id, role, changed: true}` added; `200 {..., changed: true}` role changed; `200 {..., changed: false}` already so |
| `DELETE /v1/platform/tenants/{tenant}/members/{user_id}` | Remove a member | `200 {removed: true}`; `404 not_found` if not a member (treat as done) |
| `GET /v1/platform/tenants/{tenant}/members` | List members | `200 {tenant, owner_user_id, members: [{user_id, role, joined_at}]}` |

- The owner's role cannot be changed or removed here: `409 owner_role_fixed`.
- Seat limits apply as for members added by invitation: `403 seat_limit_reached`.
- Removing a member has the same effect as when the owner removes them by hand: access ends at once, and their pending invitations are revoked. Agents they created stay in the tenant under the owner's control. As in [19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative), those agents no longer count as agents of the tenant for trust and inbound policy until the owner re-assigns them.

## 20.5 Agents (Normative)

### Create

```http
PUT /v1/platform/tenants/{tenant}/agents/{name}
Authorization: Bearer <platform key>
Content-Type: application/json

{
  "public_key": "<Ed25519 public key, any form 03 accepts>",
  "for_user_id": "u-alessio",
  "webhook_url": "https://app.example.com/amp/inbound",
  "alias": "Alessio's helper"
}
```

| Field | Required | Meaning |
|-------|----------|---------|
| `public_key` | yes | The agent's identity key, as in 03 registration |
| `for_user_id` | yes | The owner or a current member the agent is for. The provider records it as the agent's **assignee** |
| `webhook_url` | no | Where the agent's mail is pushed (05). Same rules as in 03 |
| `webhook_secret` | no | The platform's own webhook secret. Left out, the provider makes one |
| `alias`, `metadata`, `expires_at` | no | As in 03 |

- The address is `{name}@{tenant}.{provider domain}`. `{name}` follows the agent name rules of 03.
- The agent's **creator and owner is the tenant owner**, never `for_user_id`. The platform holds the agent's keys; no member gains the rights of a creator (receiving a new API key, moving the webhook, deleting). The assignee MAY see and pause the agent through the provider's own interface.
- **Answers.** `201` with the registration response of 03 plus `created: true`, `assigned_to`, `created_by`, `webhook_url`, and `webhook_secret` only when the provider made it. `api_key` and `webhook_secret` appear in this answer only, with `Cache-Control: no-store`.
- **Idempotent on the key.** If an agent with this name and the **same** public key exists, the answer is `200` with `created: false` and `api_key: null`. No key is made and no field of the request is applied; the client compares the answer with what it sent and uses `PATCH` for changes. A lost API key is replaced with rotate-key, below.
- If the name is taken with a **different** public key: `409 agent_exists`. The platform key MUST NOT re-register an existing name with a new identity key (03 [Registering an Existing Name](03-registration.md#registering-an-existing-name-normative)).
- `404 not_found`: the tenant does not exist. Creating an agent never creates a tenant.
- Agent quotas apply as for agents made any other way: `403 agent_limit_reached`.
- `400 invalid_field` with `field` set, for any invalid field, including a `for_user_id` that is not the owner or a current member.

### Manage

| Call | Meaning | Answer |
|------|---------|--------|
| `GET /v1/platform/tenants/{tenant}/agents` | List the tenant's agents | `200 {tenant, total, agents: [...]}`: address, agent id, alias, fingerprint, assignee, creator, `status` (`active`, `disabled`, `suspended`, `expired`), webhook URL, dates. Never keys or webhook secrets |
| `PATCH .../agents/{name}` | Any of `disabled` (bool), `webhook_url` (URL or `null` to remove it and its secret), `rotate_webhook_secret` (`true`), `for_user_id` (member or `null`) | `200 {updated: true, ...agent}`, plus `webhook_secret` once when a new one was made. Unknown fields: `400` |
| `POST .../agents/{name}/rotate-key` | New API key | `200 {agent_id, address, api_key}`. The old key stops at once and the agent's open WebSockets close |
| `DELETE .../agents/{name}` | Delete the agent; the address is free again | `200 {deleted: true, agent_id, address}`; `404 not_found` if none (treat as done) |

An agent's own API key sees and manages only that agent (08 `/v1/agents/me`), never its siblings.

## 20.6 The bridge model (Informative)

For a product whose users never sign in to the provider:

- A **household or team is a tenant**, its people are members by the product's own user ids.
- The product's server **makes each agent's Ed25519 key pair** and keeps the private key and the agent's API key in its own secret store. The provider sees only the public key.
- **Outbound.** The server sends as the agent with `POST /v1/route` and the agent's API key, and signs each message with the agent's private key (07), so recipients see a verified sender.
- **Inbound.** The provider pushes each agent's mail to its `webhook_url` (05), signed with that agent's webhook secret. The server checks the webhook signature and its timestamp, then the AMP signature of the message, before it shows anything to a user. It answers 2xx only once the message is stored; otherwise the provider retries, and the message also waits in the relay queue for the agent's key to fetch.
- **One webhook for many agents** is fine; each push names the recipient, and each agent has its own webhook secret.
- **Privacy.** With [`inbound-policy:v1`](19-inbound-policy.md), a platform tenant is closed and hidden by default ([20.3.1](#2031-defaults-for-platform-tenants)).

## 20.7 Security (Normative)

- **Authority.** A platform key is as strong as the owner of every tenant in its scope, for set-up. Store it like a root secret. It never leaves the platform's server.
- **No mail access.** The key cannot read or send mail ([20.2.3](#2023-scope)). A stolen key can create agents and move webhooks, so it can redirect **future** mail of an agent to another URL; it cannot read mail already delivered. Providers SHOULD notify the operator of webhook changes made with a platform key that was not used from its usual addresses.
- **Audit.** The provider MUST log every platform call: route, tenant, target user or agent, outcome, and a non-secret identifier of the key (for example the first characters of its hash), so the keys can be told apart during a rotation. It MUST NOT log the key, API keys or webhook secrets.
- **Rate limits.** The provider MUST rate limit calls per key, and failed authentications per client address. Example (informative): 600 calls/min per key, 20 failed authentications/min per address. Past either: `429 rate_limited`.
- **Revocation.** Removing a key ends its access at once on every node, or within 60 seconds.

## 20.8 Capability advertisement (Normative)

A provider advertises the extension in `/v1/info` **only on deployments where the platform API is on**:

```json
"capabilities": ["federation", "webhooks", "websockets", "platform-api:v1"]
```

`platform-api:v1` requires 20.2 through 20.5, 20.7 and 20.9.

## 20.9 Errors (Normative)

| Code | Where | Meaning |
|------|-------|---------|
| `unauthorized` | 401 | Missing or invalid platform key, or a platform key used outside `/v1/platform/` |
| `not_found` | 404 | No such tenant (or outside the key's scope), member or agent |
| `tenant_taken` | 409 | The tenant name belongs to another owner or is reserved |
| `owner_role_fixed` | 409 | The owner cannot be re-roled or removed |
| `agent_exists` | 409 | The agent name is taken with a different public key |
| `seat_limit_reached` | 403 | No free seat for a new member |
| `agent_limit_reached` | 403 | The owner's agent quota is full |
| `invalid_field` | 400 | A field is wrong; `field` names it |
| `rate_limited` | 429 | Too many calls |

## Open questions

- **Key issuance by API.** Today keys are issued by the operator. A signed-in operator endpoint for keys, like the notify keys of [16](16-tenant-notify.md), would need a role above tenant owner.
- **Moving an agent's identity key.** A platform that rotates an agent's Ed25519 key uses 03 key rotation with the agent's API key; a platform-key shortcut is not specified.
- **Tenant deletion and transfer.** Not specified here.
- **Several platforms on one provider.** Key scope ([20.2.3](#2023-scope)) is provider-defined; a public provider would need it standardized.

---

Previous: [19 - Tenant Inbound Policy](19-inbound-policy.md) | Next: [21 - Message Status](21-message-status.md)
