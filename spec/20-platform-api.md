# 20 - Platform API

**Status:** Draft (proposed extension)
**Version:** 0.2.0-proposed
**Capability:** `platform-api:v1` (providers advertise it in `/v1/info`)

## Overview

Sections 03 and [17](17-device-approval.md) assume that a **person** signs in to the provider: to get a User Key, to approve a device, to invite members. Many products have their own sign-in and their own users. A family app that signs people in with their phone, or a company portal behind its own single sign-on, cannot send every user to a second sign-in at the messaging provider.

This extension lets the **product's server** (the "platform") do that set-up itself, with one server credential, the **platform key**:

1. **Tenants and members** ([20.3](#203-tenants-normative), [20.4](#204-members-normative)): create a tenant for a household or a team, and add and remove members (role `member` only), by user ids of an identity system the provider and the platform share, without invitations.
2. **Agents** ([20.5](#205-agents-normative)): create agents for the tenant's people, list the tenant's agents, pause, re-assign and delete the agents the platform created.
3. **The bridge model** ([20.6](#206-the-bridge-model-informative)): the platform's server holds each agent's identity key and API key, sends with `POST /v1/route`, and receives by signed webhook. The platform's users never meet the provider.

A platform key acts with **part of the tenant owner's authority over set-up** (tenants, members, agents), for the tenants in its platform's scope only. It is **not a mail credential**. It cannot read, send, acknowledge or delete messages, cannot see message activity, cannot obtain an API key for an agent that exists, cannot change where an agent's mail goes after the agent is created, and cannot make anyone a tenant administrator ([20.2.5](#2025-what-a-platform-key-cannot-do)). These limits protect against a stolen platform key; they do not limit a platform that also runs the identity system ([20.8](#208-security-and-privacy-considerations-informative)). Mail flows only through each agent's own API key and webhook, as for any agent.

This extension is for deployments where the provider and the platform share **one identity system for persons**, typically a dedicated instance that a provider runs for one customer ([20.2.1](#2021-where-the-api-may-be-on)). A public provider does not offer it.

Everything here is optional. A provider that does not advertise `platform-api:v1` is unaffected, and nothing in other sections changes meaning. A client MUST check `capabilities` in `/v1/info` ([08](08-api.md#provider-info)) before it calls any `/v1/platform/` path; a `404` there means the API is not offered.

Sections are marked **Informative** (guidance) or **Normative** (applies to a provider that advertises `platform-api:v1`, and to clients that use it). The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

### Terms

- **Platform.** A product's server that uses this API. The operator of the deployment gives each platform an identifier (`platform_id`, operator-defined). Keys, scope and audit records belong to the platform, not to one key.
- **Shared identity system.** The sign-in system whose user ids both the provider and the platform use for persons (for example the customer's single sign-on on a dedicated instance). A **user id** here is that system's subject identifier. The provider MUST treat a user id given by the platform as the same person who signs in to the provider with that subject.
- **Deployment.** The provider domains (the domains in the provider's agent addresses) behind one `/v1/info` ([08](08-api.md#provider-info)), on every node and every [06a](06a-local-networks.md) host that serves them. A provider that serves several domains from one `/v1/info` applies [20.2.1](#2021-where-the-api-may-be-on) and [20.2.7](#2027-platform-only-deployments) to all of them, or serves a separate `/v1/info` per domain. In a 06a mesh, where several hosts serve one domain and each has its own `/v1/info`, the deployment is that domain on all of those hosts.
- **Tenant owner.** The person who owns the tenant (`owner_user_id`). For platform agents, 03's `owner_id` ([Response with Owner ID](03-registration.md#response-with-owner-id)) is set to the tenant owner's user id ([20.5.1](#2051-create-an-agent)); elsewhere `owner_id` is the agent's owner.
- **Roles.** `owner` (one per tenant), `admin` (a tenant administrator: authority over the whole tenant, as in [16.2.3](16-tenant-notify.md#1623-endpoints)) and `member` (a person who uses the tenant through the provider's own interface; provider-defined rights, never authority over the whole tenant, and never access to messages, message metadata or message status of an agent the member did not create). Only the tenant owner makes an administrator, in the provider's own interface; never through a platform key.
- **Seat.** A member slot. A tenant's number of seats is provider-defined (for example by plan).
- **Platform agent.** An agent created through [20.5.1](#2051-create-an-agent). Every other agent in a tenant (registered with a User Key (03), device approval (17), a registration code (18), or by hand) is a **hand-made agent**.
- **Assignee.** The owner or member a platform agent is for (`for_user_id`). A label: it gives the right to pause the agent ([22.5.3](22-agent-lifecycle.md#2253-pause-suspend-expire)) and no other right under 03, [13.6](13-person-principals.md#136-authority-normative) or 19.2, and no access to the agent's messages.
- The word "platform" here is unrelated to `scope.platform` (for example `"github"`) in 03 registration.

## 20.1 Flow (Informative)

```
 user (product sign-in)       platform server                                  provider
 ----------------------       ---------------                                  --------
                              GET /v1/info  -> "platform-api:v1" listed
                              PUT /v1/platform/tenants/valdez  {owner_user_id: "u-maria"}
                              PUT .../tenants/valdez/members/u-alessio  {role: "member"}
                              make an Ed25519 key pair per agent, keep the private keys
                              PUT .../tenants/valdez/agents/maria    {public_key, for_user_id: "u-maria", delivery}
                              PUT .../tenants/valdez/agents/alessio  {public_key, for_user_id: "u-alessio", delivery}
                              <- 201 {address, api_key, ...}  (each, kept in the secret store)
 "tell mum I'm late"  ->      POST /v1/route  (alessio's API key, signed)  ->  route, queue, push
                              <- POST webhook (signed with the maria agent's webhook secret)
 shown to mum         <-      verify the webhook signature, then the message signature
```

## 20.2 Platforms and platform keys (Normative)

### 20.2.1 Where the API may be on

- A provider MUST offer the platform API only on a deployment whose persons sign in through an identity system that the provider and the platform share ([Terms](#terms)).
- A provider MUST NOT turn the API on for a deployment that already holds tenants, unless each of those tenants stays outside every platform's scope or its owner agreed to join one ([20.2.4](#2024-scope)).
- A provider that implements this extension but has it off for a deployment MUST answer `404 not_found` on every `/v1/platform/` path, before it looks at any credential, and MUST NOT list `platform-api:v1` there.
- The platform API is local to one provider. It is not part of federation ([06](06-federation.md)). Agents made through it are ordinary agents to every other provider.

### 20.2.2 Format and storage

A platform key matches `^amp_(live|test)_plat_[A-Za-z0-9_-]{43,}$`. The part after the prefix is base64url (RFC 4648 section 5, no padding) of at least 256 random bits from a cryptographically secure generator. `amp_test_plat_` keys are for test environments; a production deployment MUST refuse them.

- The provider MUST store only a one-way hash of each key (for example SHA-256), and MUST look a presented key up by its hash, so that the time to refuse a key does not depend on how much of it matches a stored key.
- The provider MUST NOT log a key, and MUST NOT return it after issuance.
- Keys MUST NOT be issued by any endpoint that an agent, a tenant member, an administrator or an owner of a tenant can call. Issuance is provider-defined (for example the operator puts the key's hash in the deployment's configuration and hands the key to the customer through their secret store).
- Each key belongs to exactly one platform.

### 20.2.3 Use

The platform sends the key on every call as `Authorization: Bearer <platform key>`.

- The provider MUST accept a platform key only under `/v1/platform/`. On every other REST path it MUST refuse it with `401 unauthorized`, and on a WebSocket ([08](08-api.md#websocket-api)) as an invalid token.
- Under `/v1/platform/` the provider MUST refuse every other credential with `401 unauthorized`: agent API keys, User Keys (03), notify keys (16), registration codes (18), session tokens, the provider's administrative key, federation credentials (06) and mesh credentials ([06a](06a-local-networks.md#host-authentication-normative)).

The provider MUST process a request under `/v1/platform/` in this order:

1. The API is off for this deployment: `404 not_found` ([20.2.1](#2021-where-the-api-may-be-on)).
2. Rate limit of failed authentications for the client address ([20.9](#209-rate-limits-normative)): `429 rate_limited`.
3. The credential is missing, is not a platform key, or matches no current key: `401 unauthorized`.
4. Rate limit of the platform: `429 rate_limited`.
5. The body is too large (`413 request_too_large`) or is not valid JSON (`400 invalid_request`).
6. Scope ([20.2.4](#2024-scope)): a tenant that does not exist or is outside the platform's scope gets `404 not_found`, with the same body. The one exception is `PUT` on a tenant ([20.3](#203-tenants-normative)).
7. Field checks (`400 missing_field`, `400 invalid_field` with `field` set), then the rules of the endpoint.

No answer before step 6 depends on whether a tenant, member or agent exists.

### 20.2.4 Scope

The **scope** of a platform is the set of tenants that:

- were created through [20.3](#203-tenants-normative) with any key of that platform, or
- the operator added to the platform with the tenant owner's agreement.

Scope belongs to the platform. Every key of a platform has the same scope, and key rotation does not change it. A tenant is in the scope of at most one platform. The operator MUST NOT add a tenant to a platform's scope without its owner's agreement.

A platform key MUST NOT reach a tenant outside its platform's scope. For such a tenant the answer is the answer for a tenant that does not exist (`404 not_found`), except for `PUT` on the tenant ([20.3](#203-tenants-normative)).

A tenant can be **detached** from its platform by its owner or by the operator. The tenant then leaves the scope; its agents, members and settings stay.

- The provider SHOULD let the tenant's owner detach it, in the provider's own interface, with an explicit confirmation. Only the owner's own signed-in session can do this: the provider MUST refuse it from an administrator or member, a platform key, an agent API key, a User Key ([03](03-registration.md#user-key-pattern-recommended)) and a notify key ([16](16-tenant-notify.md)).
- The operator MAY detach a tenant.
- Before the owner confirms, the provider SHOULD say what the platform still holds ([20.8](#208-security-and-privacy-considerations-informative)) and, on a platform-only deployment ([20.2.7](#2027-platform-only-deployments)), that no new agents can be created in the tenant afterwards.
- The owner cannot undo a detach alone. The tenant enters a scope again only when the operator adds it with the owner's agreement, as above.

The provider MUST refuse the platform's keys for a detached tenant on every node within 60 seconds. See [20.8](#208-security-and-privacy-considerations-informative) for what the platform still holds after a detach.

### 20.2.5 What a platform key cannot do

A platform key MUST NOT be able to:

- read, send, acknowledge or delete messages, or read message status ([21](21-message-status.md)), or read message activity other than under [20.2.8](#2028-tenant-activity);
- obtain an API key for an agent that exists, by any endpoint;
- read an agent's API key, identity private key or webhook secret after the answer that created the agent;
- change an agent's webhook (`delivery.*`) after the agent is created;
- connect an app to an existing connected agent without that agent's `reconnect_secret` ([20.5.8](#2058-connected-agents));
- modify, re-key, re-point, disable or delete a hand-made agent ([20.5.5](#2055-hand-made-agents)); it MAY list it;
- publish, replace or revoke an agent's identity key or encryption key ([14.3](14-end-to-end-encryption.md#143-encryption-keys-normative));
- create or manage person principals ([13](13-person-principals.md)), other than asking for one under [20.2.7](#2027-platform-only-deployments) item 4; it never enrolls, approves or revokes a person's device key ([13.2](13-person-principals.md#132-devices-and-keys-normative));
- lift a suspension, which only the provider sets and lifts ([07](07-security.md#agent-suspension)), or clear a pause that the platform did not set (the owner's, an administrator's or the assignee's, [20.5.6](#2056-agent-status));
- add a tenant administrator, or give anyone the role `admin` ([20.4](#204-members-normative));
- re-role or remove a person it did not add through [20.4](#204-members-normative), or one whose role the owner has changed since.

### 20.2.6 Rotation and revocation

- The provider MUST accept at least 2 keys per platform at the same time, so a key can be rotated without downtime: add the new key, move the platform's server to it, remove the old key.
- After a key is removed, the provider MUST refuse it on every node within 60 seconds.
- Removing a key, or every key of a platform, changes no tenant, member or agent. They stay in the platform's scope and are reached with the platform's remaining or future keys. When the operator removes the platform itself, its keys are refused on every node within 60 seconds, and its tenants stay with their owners.

### 20.2.7 Platform-only deployments

An operator MAY make a deployment ([Terms](#terms)) **platform-only**: on it, tenants and agents are created only through this API, so the platform alone decides who gets an address. A family or a company served by one platform is the typical case. A provider that serves several domains MAY make some of them platform-only and not others, each with its own `/v1/info` ([Terms](#terms)). Every node and every [06a](06a-local-networks.md) host that registers agents in a platform-only domain MUST enforce this section, and every `/v1/info` that serves a platform-only domain MUST list only `platform` in `registration_modes`. A mesh host that serves a platform-only domain is bound by this section even if it does not itself list `platform-api:v1`.

On a platform-only deployment the provider MUST:

1. **Close registration.** Accept `POST /v1/register` only as:
   - a re-registration of an existing agent by [the agent itself](03-registration.md#who-is-the-agent-itself) (any of 03's three ways: its API key, a valid [proof of possession](03-registration.md#proof-of-possession), or provider-attributed context), or
   - an [administrator reset](03-registration.md#administrator-reset) of an existing agent. A reset for a name that does not exist is a creation and is refused like one.

   Every other request gets `403 registration_closed`: one with a User Key or an invite code, one without a proof, one whose proof fails, one with a valid proof for a name that does not exist (a proof never creates an agent on any provider, [03](03-registration.md#registering-an-existing-name-normative); here the answer is this one), and one with `key_delivery: "claim"` ([15.5](15-claim-key.md#155-registration-with-key_delivery-normative)) for a name that does not exist (a registration that asks for claim delivery is still a registration). The status, body and headers of this answer MUST be the same whether the name does not exist, the name has no registered key, the public key or fingerprint does not match, the proof fails or no proof was sent, so it says nothing about the name.

   **One verification.** Whenever the request carries a proof, the provider MUST run exactly one signature verification, and decide only after it: against the registered key if the name exists, has a registered key and that key's fingerprint equals the fingerprint of `public_key` in the request; otherwise against a dummy key. The dummy key is an Ed25519 key generated at random once (not a fixed or small-order value), and the result of a verification against it is ignored. This replaces the early exit of 03 [Proof of Possession](03-registration.md#proof-of-possession) step 1 on such a deployment, so a mismatch takes as long as a real check.

   If the provider rate-limits failed proofs, it does so per client address only, never per name, so a `429` says nothing about the name either. On such a deployment this answer replaces every other 03 answer for a request that is not one of the two cases above, including `401 proof_required`, `401 invalid_proof`, `403 forbidden` (a `reset` from a caller that is not an administrator), `409 name_taken` and `409 key_already_registered`.

   Order: a credential that is never valid on `/v1/register` (a platform key, a notify key) is refused first with `401 unauthorized`, as in [20.2.3](#2023-use); that answer does not depend on the name. Every request that passes that check and is not one of the two cases above gets `403 registration_closed`.
2. **Offer no other creation path.** Not advertise `registration-code:v1` ([18](18-registration-codes.md)) or `device-approval:v1` ([17](17-device-approval.md)), and answer `404 not_found` on their endpoints. Answer `403 registration_closed` on every provider-defined path that would create a tenant or an agent (a sign-up page, a dashboard).
3. **Issue no User Keys or invite codes.** Answer `404 not_found` on the [User Key endpoint](03-registration.md#user-key-endpoint) and on any endpoint that issues invite codes ([03 Tenant Access](03-registration.md#tenant-access)).
4. **Persons.** Not advertise `principals:person` ([13](13-person-principals.md)), unless it creates a person principal only when the platform asks for it, only for the tenant owner or a member the platform added ([20.4](#204-members-normative)), and only with the name the platform gives, never with a device key from the platform ([20.2.5](#2025-what-a-platform-key-cannot-do)). How the platform asks is provider-defined in this version.
5. **Advertise it.** List `"registration_modes": ["platform"]` in `/v1/info` ([08](08-api.md#provider-info)) and no other mode.
6. **Keep self-management.** An existing agent keeps every way to manage itself with its own credentials: re-registration (item 1), [API key rotation](03-registration.md#key-rotation), [keypair rotation](03-registration.md#public-key-rotation), [claim key](15-claim-key.md) for an existing agent, [`/v1/agents/me`](08-api.md#agent-management) and [deregistration](03-registration.md#deregistration). None of them creates an agent.

A client that implements this section and sees `"registration_modes": ["platform"]` SHOULD NOT try the other paths. It tells its person that addresses on this provider come from the platform.

Persons can still sign in for what the provider offers them (seeing their tenants, pausing an agent they are assignee of), but they cannot create tenants or agents and cannot mint anything that creates one (17 approvals, 18 codes). Agents that existed before the deployment became platform-only stay, and the operator SHOULD review them, because the platform key can only list them ([20.5.5](#2055-hand-made-agents)). Such an agent MAY deregister with its own key as usual; its name is then held for 30 days ([03](03-registration.md#deregistration)) and afterwards can be created again only through the platform.

### 20.2.8 Tenant activity

**Capability:** `platform-activity:v1`, listed in `/v1/info` next to `platform-api:v1`. Optional.

A platform can show a family or a company its own message flow: when, from whom, to whom, whether it was delivered, verified and read. That is metadata, never content. In the bridge model ([20.6](#206-the-bridge-model-informative)) the platform already sees this through its agents' keys; this call gives it the same view without holding them.

```http
GET /v1/platform/tenants/{tenant}/activity?since=<RFC 3339>&until=<RFC 3339>&limit=<1-100, default 50>&cursor=...
Authorization: Bearer <platform key>
```

**Opt-in.** The tenant's owner, or a tenant administrator, turns this on for the tenant in the provider's own interface. The provider MUST refuse that setting from a platform key, an agent API key, an owner User Key ([03](03-registration.md#user-key-pattern-recommended)) and a notify key ([16](16-tenant-notify.md)). Until it is on, the call answers `403 activity_off`. When it is turned off, or the tenant is detached ([20.2.4](#2024-scope)), the provider MUST refuse the call on every node within 60 seconds. The provider records when the opt-in starts and ends; the call returns only messages accepted while it was on. Turning it off and on again never shows the messages of the gap.

**Answer.** `200 {tenant, entries: [...], cursor, has_more}`, newest first, paginated as in [08](08-api.md#pagination). One entry per message and direction, for messages that an agent of this tenant sent or received while the opt-in was on. `since` and `until` filter on `accepted_at`. A message between two agents of the tenant has two entries, `out` and `in`:

| Field | Meaning |
|-------|---------|
| `message_id` | The message id |
| `direction` | `in` (an agent of this tenant received it) or `out` (an agent of this tenant sent it) |
| `from`, `to` | Addresses, as in the envelope |
| `accepted_at` | When this provider accepted the message (for `in`, from the sender or from another provider) |
| `status`, `basis`, `updated_at` | As [21.1](21-message-status.md#211-status-values-normative) and [21.2](21-message-status.md#212-delivery-basis-normative). On `out`, the delivery to the recipient; on `in`, the delivery to this tenant's own agent, shown exactly |
| `verified` | `in` only: `true` or `false` for the signature check when the provider accepted the message, or `null` when it made none (for example a mesh or local hand-over it accepts without checking, [06a](06a-local-networks.md)) |
| `read_at` | `in` only: as [21.7](21-message-status.md#217-privacy-normative) "Read, for the recipient's tenant", or `null` |

- An entry MUST NOT carry the subject, the payload, attachment names, thread or reply ids, or anything else from the message body.
- An `out` entry to another tenant shows its status only as the held view of [21.7](21-message-status.md#217-privacy-normative) allows, and never a `read_at`.
- Records follow the retention of [21.8](21-message-status.md#218-retention-normative), and are not kept longer for this call.
- Rate limits as for other reads ([20.9](#209-rate-limits-normative)).

The platform learns who in the tenant talks to whom, and when. That is why it needs the owner's opt-in, and why the opt-in can be withdrawn.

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
  "tenant_id": "ten_8c1f0a",
  "owner_user_id": "u-maria",
  "display_name": "The Valdez family",
  "created_at": "2026-12-18T10:00:00Z"
}
```

- `{tenant}` is one `segment` of the address grammar of [02](02-identity.md#address-grammar-abnf): 1 to 63 letters, digits and `-`. The provider lowercases it. Anything else gets `400 invalid_field` with `field: "tenant"`.
- `owner_user_id` (required) is a user id of the shared identity system: 1 to 128 characters of letters, digits and `._:@|-`, starting with a letter or digit. It is opaque to the provider. In a path it is percent-encoded (RFC 3986), and the provider decodes it once.
- `display_name` (optional) is a string of at most 128 characters.
- Any other field gets `400 invalid_field` with `field` set, and nothing is changed (as in [20.5.3](#2053-change)). The 19 settings of [20.3.1](#2031-inbound-policy-for-platform-tenants) are the only exception.

Answers:

- `201 Created`: the tenant did not exist and was created, in the platform's scope.
- `200 OK`: the tenant is in the platform's scope and `owner_user_id` equals its owner. Each field sent replaces the stored value; fields left out keep their value. A repeat that changes nothing is also `200`.
- `409 owner_role_fixed`: the tenant is in the platform's scope and `owner_user_id` is another person. The owner cannot be changed through this API; only the owner's [transfer](22-agent-lifecycle.md#223-workspaces-normative) to an admin changes it.
- `409 tenant_taken`: the tenant exists outside the platform's scope (another platform's, or made by hand), or the provider reserves the name, including a tenant name deleted in the last 30 days. This holds **even when `owner_user_id` equals the tenant's owner**: the tenant MUST NOT enter the scope by this request. See [20.8](#208-security-and-privacy-considerations-informative) on what this reveals.

Two concurrent `PUT`s for a new name MUST NOT both create it: one gets `201`, the other is handled as a later request.

A platform key does not turn a tenant off, turn it on or delete it: the tenant owner does ([22.3](22-agent-lifecycle.md#223-workspaces-normative)). A `PUT` on a tenant that is turned off gets `403 tenant_off` ([22.2.2](22-agent-lifecycle.md#2222-workspace-states)).

A tenant created with a name that was used before inherits nothing from the earlier tenant: no settings, `approved_senders`, contacts, members or agents. Entries and contacts in other tenants that name its addresses still match them ([19.1.1](19-inbound-policy.md#1911-approved-list-entries)); the 30-day hold is the only protection against that.

The answer MAY carry provider-specific fields (plan, seats, limits). A provider that also advertises [`inbound-policy:v1`](19-inbound-policy.md) MUST accept and return `inbound`, `approved_senders` and `discoverable` here, with the values and checks of [19.1](19-inbound-policy.md#191-the-settings-normative).

`GET /v1/platform/tenants/{tenant}` returns the same object, or `404 not_found`.

### 20.3.1 Inbound policy for platform tenants

Platform tenants usually hold the agents of private households or teams. A provider that advertises `inbound-policy:v1` SHOULD create a platform tenant with `inbound: "approved"` and `discoverable: false`, unless the create request sends other values ([19.1](19-inbound-policy.md#191-the-settings-normative) allows stricter values at creation).

For [19.1](19-inbound-policy.md#191-the-settings-normative) and [19.5](19-inbound-policy.md#195-settings-endpoint-normative), a platform key counts as an administrator of each tenant in its platform's scope: it MAY change these settings through `PUT` here. It is not a credential for the `/v1/tenants/{tenant}/settings` endpoint itself ([20.2.3](#2023-use)).

A platform key adds no contacts that count for 19's `"approved"` rule ([19.3.1](19-inbound-policy.md#1931-who-the-rule-accepts)). Platform tenants admit outside senders through `approved_senders`.

## 20.4 Members (Normative)

Members are added without invitations. A member signs in through the shared identity system and sees the tenant on their next request.

| Call | Meaning | Answers |
|------|---------|---------|
| `PUT /v1/platform/tenants/{tenant}/members/{user_id}` `{"role": "member"}` | Add a member | `201 {tenant, user_id, role, changed: true}` added; `200 {..., changed: false}` already a member added by this platform |
| `DELETE /v1/platform/tenants/{tenant}/members/{user_id}` | Remove a member this platform added | `200 {tenant, user_id, removed: true}`; `200 {..., removed: false}` when not a member |
| `GET /v1/platform/tenants/{tenant}/members` | List members | `200 {tenant, owner_user_id, members: [{user_id, role, added_by_platform, joined_at}], cursor, has_more}` |

- `{user_id}` follows the rules of `owner_user_id` ([20.3](#203-tenants-normative)). `role` MUST be `"member"`. Any other value, including `"admin"`, gets `400 invalid_field`. Only the tenant owner makes an administrator, in the provider's own interface.
- The provider records which persons a platform added. A platform key MAY remove only a person it added whose role is still `member`. For any other person (added by the owner or by invitation, or made an administrator by the owner since) `PUT` and `DELETE` get `403 forbidden`, and nothing is changed.
- The owner cannot be changed or removed here: `409 owner_role_fixed`.
- A new member needs a free seat: otherwise `403 seat_limit_reached`. Concurrent requests MUST NOT exceed the seats.
- The list uses the pagination of [08](08-api.md#pagination) (`limit`, `cursor`, `has_more`). The owner is not in `members`.
- Removing a member has the same effect as when the owner removes them by hand ([22.4](22-agent-lifecycle.md#removal-effects)): access ends at once (on every node within 60 seconds), their pending invitations are revoked, the agents they own move to the tenant owner and those agents' API keys end at once. In addition, the provider MUST set `for_user_id` to `null` on every platform agent assigned to that member.
- A person added here is a member of the tenant with a role, for [19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative) rule 1 as for any person with a role. It is not a [13](13-person-principals.md) person principal unless the provider creates one ([20.2.7](#2027-platform-only-deployments) item 4).
- For [19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative), the creator of a platform agent is the tenant owner ([20.5.1](#2051-create-an-agent)), so a platform agent stays an agent of the tenant after its assignee leaves. Hand-made agents of a removed member follow 19.2 as usual.

## 20.5 Agents (Normative)

### 20.5.1 Create an agent

```http
PUT /v1/platform/tenants/{tenant}/agents/{name}
Authorization: Bearer <platform key>
Content-Type: application/json

{
  "public_key": "-----BEGIN PUBLIC KEY-----\n...",
  "key_algorithm": "Ed25519",
  "agent_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "for_user_id": "u-alessio",
  "alias": "Alessio's helper",
  "delivery": {
    "webhook_url": "https://app.example.com/amp/inbound",
    "webhook_secret": "2c5h0QyVQm1J4p6wK9xN3rT8bL7zA0fE5gH2jU4iO6s"
  }
}
```

| Field | Required | Meaning |
|-------|----------|---------|
| `public_key` | yes | The agent's identity key, in the encodings 03 registration accepts on this provider (and those of [15.3.2](15-claim-key.md#1532-the-registered-public-key) where `claim-key:v1` is advertised) |
| `key_algorithm` | yes | `"Ed25519"`. Any other value gets `400 invalid_field`: the bridge model and [15](15-claim-key.md) need Ed25519 |
| `agent_id` | no | As in 03 [Optional Fields](03-registration.md#optional-fields) |
| `for_user_id` | no | The owner or a current member the agent is for (its assignee), or `null` |
| `alias`, `metadata` | no | As in 03 |
| `delivery.webhook_url` | no | Where the agent's mail is pushed ([05](05-routing.md#webhook-delivery)). The provider MUST apply [05 SSRF Prevention](05-routing.md#ssrf-prevention) here and at every delivery |
| `delivery.webhook_secret` | no | The platform's own webhook secret. Left out with a `webhook_url`, the provider makes one |
| `delivery.prefer_websocket` | no | As in 03 |
| `key_delivery` | no | As in [15.5](15-claim-key.md#155-registration-with-key_delivery-normative), only where `claim-key:v1` is advertised |

- The address is `{name}@{tenant}.{provider domain}`. `{name}` follows the `agent-name` grammar of [02](02-identity.md#address-grammar-abnf) and is lowercased. The reserved name `_provider` gets `409 name_taken` ([03](03-registration.md#reserved-names)).
- A `webhook_secret` the platform sends MUST be at least 43 characters (the platform makes it from at least 256 random bits, for example base64url of 32 random bytes) and at most 256 printable ASCII characters. A shorter or longer one gets `400 invalid_field`. A secret the provider makes has at least 256 random bits.
- The agent's **creator and owner is the tenant owner**: the provider sets 03's `owner_id` to the tenant owner's user id, never to the assignee. When the tenant's ownership is transferred ([22.3](22-agent-lifecycle.md#223-workspaces-normative)), `owner_id` of its platform agents that were owned by the former tenant owner becomes the new tenant owner's id in the same step; a platform agent whose owner was moved to someone else keeps that owner. The platform holds the agent's keys; no member gains the rights of a creator. The assignee MAY see the agent object ([20.5.2](#2052-read-and-list)) and pause the agent through the provider's own interface. Neither the assignee nor any member MAY see the agent's messages, message metadata or message status ([21](21-message-status.md)); the provider MUST NOT show them. For a connected agent see [20.5.8](#2058-connected-agents).
- The provider records the agent as a platform agent of this platform.

Answers:

- **`201 Created`**: the registration response of [03](03-registration.md#registration-response) (with `owner_id`), plus `created: true`, `platform_managed: true`, `for_user_id`, `status`, and `delivery` with `webhook_url` and, only when the provider made it, `webhook_secret`. Every answer that carries `api_key` or `webhook_secret` MUST carry `Cache-Control: no-store`. They appear in this answer only.
- **`200 OK`, a repeat**: an agent with this name and the **same** public key exists, created by this platform. The answer is the agent object ([20.5.2](#2052-read-and-list)) with `created: false`, and **no** `api_key` or `webhook_secret`. No key is made and no field of the request is applied. A lost API key is recovered as in [20.5.7](#2057-lost-answers-and-lost-keys).
- **`409 name_taken`**: the name is held by another public key, by a hand-made agent, or by a deleted agent in its hold period ([20.5.4](#2054-delete)). A platform key MUST NOT re-register an existing name, whatever the key ([03](03-registration.md#registering-an-existing-name-normative)).
- **`409 key_already_registered`**: the public key belongs to another agent ([03](03-registration.md#public-key-uniqueness)). The answer MUST NOT reveal which.
- **`404 not_found`**: the tenant does not exist or is outside the scope. Creating an agent never creates a tenant.
- **`403 agent_limit_reached`**: the tenant's or the owner's agent quota is full, counted as for agents made any other way. Concurrent requests MUST NOT exceed it.
- **`403 forbidden`**: the provider or the operator has suspended the tenant.
- **`403 tenant_off`**: the tenant owner or an administrator turned the tenant off ([22.2.2](22-agent-lifecycle.md#2222-workspace-states)).
- **`400 invalid_field`** with `field` set, including a `for_user_id` that is not the owner or a current member.

Two concurrent creates of one name MUST NOT both create it: one gets `201`, the other is handled as a later request (`200` or `409`).

The provider SHOULD notify the tenant owner, and SHOULD notify the operator, when a platform key creates or deletes an agent in the tenant (how is provider-defined, for example a [provider notice](07-security.md#provider-notices-normative) or an email).

### 20.5.2 Read and list

| Call | Answer |
|------|--------|
| `GET /v1/platform/tenants/{tenant}/agents` | `200 {tenant, agents: [...], cursor, has_more}`, paginated as in [08](08-api.md#pagination). Lists every agent of the tenant, platform agents and hand-made agents |
| `GET /v1/platform/tenants/{tenant}/agents/{name}` | `200` the agent object, or `404 not_found` |

The **agent object**: `address`, `agent_id`, `alias`, `fingerprint`, `owner_id`, `for_user_id`, `platform_managed` (`true` for this platform's agents), `status` ([20.5.6](#2056-agent-status)), `disabled_by` (a list of distinct values, at most four; empty when no pause is in force; shown also while the agent is suspended), `created_at`. For platform agents only, also `delivery.webhook_url` and `delivery.prefer_websocket`; for a connected agent ([20.5.8](#2058-connected-agents)) `key_custody` instead. It MUST NOT contain an API key, a webhook secret, or a hash of either.

### 20.5.3 Change

```http
PATCH /v1/platform/tenants/{tenant}/agents/{name}
Authorization: Bearer <platform key>
Content-Type: application/json

{"disabled": true}

Response: 200 OK
{ ...agent object... }
```

- Only two fields can be changed: `disabled` (boolean) and `for_user_id` (the owner, a current member, or `null`). With a platform key, `disabled: true` sets the platform's pause and `disabled: false` clears only the platform's pause ([20.5.6](#2056-agent-status)). At least one MUST be present (`400 missing_field`). Any other field, including `delivery`, `public_key` and `alias`, gets `400 invalid_field` with `field` set, and nothing is changed.
- Webhook, alias and metadata changes go through the agent's own API key ([08 Update Agent](08-api.md#update-agent)), which the platform holds in the bridge model.
- A hand-made agent gets `403 forbidden` ([20.5.5](#2055-hand-made-agents)).

### 20.5.4 Delete

`DELETE /v1/platform/tenants/{tenant}/agents/{name}` deletes a platform agent: `200 {deleted: true, agent_id, address, restorable_until}`. `POST /v1/platform/tenants/{tenant}/agents/{name}/restore` restores it within 30 days: `200` with the agent object. `?permanent=true` on the delete works as in [08](08-api.md#delete-an-agent).

- Deletion follows 03 [Deregistration](03-registration.md#deregistration) and [22.5.5](22-agent-lifecycle.md#2255-delete-and-name-hold): the agent with its mail, contacts, blocks and allowlists is kept, and its address held, for 30 days. During the hold a create with that name gets `409 name_taken`; a platform that wants the agent back restores it.
- The provider MUST stop accepting the agent's API keys and close its open WebSockets on every node within 60 seconds.
- An unknown name gets `404 not_found`. A client that gets `404` after a delete it sent treats it as done. A hand-made agent gets `403 forbidden`.

### 20.5.5 Hand-made agents

A platform key MAY list and read hand-made agents of a tenant in its scope ([20.5.2](#2052-read-and-list)). It MUST NOT modify, re-key, re-point, disable or delete them: `PATCH` and `DELETE` on one get `403 forbidden`, and `PUT` on its name gets `409 name_taken`. They stay under the rules of the sections that created them.

### 20.5.6 Agent status

| `status` | Set by | Meaning |
|----------|--------|---------|
| `active` | | Normal |
| `disabled` | A pause: `PATCH {"disabled": true}` with a platform key, the agent owner, the tenant owner, an administrator, or the assignee ([22.5.3](22-agent-lifecycle.md#2253-pause-suspend-expire)) | Paused ("disabled" is the wire name). The agent object carries `disabled_by`: the list of distinct pauses in force, each `"platform"`, `"owner"` (the agent owner, for a platform agent the tenant owner), `"admin"` (an administrator, or the tenant owner when it is not the agent owner) or `"assignee"` (the current assignee) |
| `expired` | The end date the agent owner set ([22.5.3](22-agent-lifecycle.md#2253-pause-suspend-expire)) | Renewed as a resume |
| `suspended` | The provider only ([07](07-security.md#agent-suspension)) | Only the provider lifts it. Reported as `suspended` also when the agent is paused or expired as well |

**Pauses stack** ([22.5.3](22-agent-lifecycle.md#2253-pause-suspend-expire)). Each of the platform, the agent owner, the tenant owner, an administrator and the assignee can set its own pause. The agent is paused while any pause remains. Apart from a platform's own pause (below), only the agent owner (for a platform agent, the tenant owner), the tenant owner and administrators resume, and their resume clears every pause (D3):

- `PATCH {"disabled": false}` with a platform key clears only the platform's pause. The answer is `200` with the agent object; if other pauses remain, `status` stays `disabled` and `disabled_by` lists them.
- The assignee can pause but cannot resume: its `{"disabled": false}` gets `403 forbidden`. When the assignee changes (`PATCH for_user_id`, or member removal), the earlier assignee's pause becomes an owner pause and is listed as `"owner"`. A new assignee starts with no pause of its own.

A paused or expired agent behaves as [22.2.1](22-agent-lifecycle.md#2221-agent-states) says: its own calls get `403 agent_disabled` or `403 agent_expired` (except deleting itself, rotating or revoking its keys, and what [21.6](21-message-status.md#216-who-may-ask-normative) allows), its WebSocket closes with code `4003` and that reason. A new message to it is accepted and queued and answered as for an active agent that is offline; queued messages are delivered after it is back, if they have not expired ([22.5.4](22-agent-lifecycle.md#2254-mail-while-an-agent-is-not-active)). A message to a suspended agent gets `403 recipient_suspended`.

### 20.5.7 Lost answers and lost keys

- Every `PUT` here can be retried safely. If the answer to an agent create is lost, the retry gets `200` without an `api_key`.
- A platform agent's API key is never re-issued through this API. The platform, which holds the agent's private key, gets a new one with [15 claim-key](15-claim-key.md) where `claim-key:v1` is advertised, or with 03 [re-registration with a proof of possession](03-registration.md#proof-of-possession), or rotates it with the agent's own key ([03 Key Rotation](03-registration.md#key-rotation)).
- A lost provider-made webhook secret is replaced with the agent's own key (`PATCH /v1/agents/me` with `delivery.webhook_secret`, 03 [Updating Registration](03-registration.md#updating-registration)). Platforms SHOULD send their own `webhook_secret` at creation, so a lost answer loses no secret.
- A platform SHOULD use `key_delivery: "claim"` where `claim-key:v1` is advertised: the create answer then carries no API key at all.
- An agent's own API key manages only that agent ([08 Agent Management](08-api.md#agent-management)). This extension does not change what an agent key can do, and an agent key is refused under `/v1/platform/` ([20.2.3](#2023-use)).

### 20.5.8 Connected agents

Optional; a provider that offers it advertises `platform-connections:v1`. It is for a deployment whose persons sign in at the platform and not at the provider. The provider's connector ([09 Hosted Keys](09-external-agents.md#hosted-keys-normative)) cannot ask such a person itself, so the platform's page asks, and the platform's server sends the decision. An agent made this way is a **connected agent**: a platform agent with a hosted key. The rules of 09 Hosted Keys apply, with the changes below.

| Call | Body | Answer |
|------|------|--------|
| `POST /v1/platform/connections/requests/lookup` | `{request, lang}`; `lang` is optional | `200 {app, app_host, service, key_consent_text, key_consent_lang, ready}` |
| `POST /v1/platform/connections/requests/approve` | `{request, tenant, agent_name, for_user_id, key_consent: true, key_consent_text}`: a new agent | `200 {address, redirect_to, reconnect_secret}` |
| the same | the same fields and `reconnect_secret`: a connected agent again | `200 {address, redirect_to, reconnect_secret}` |
| `POST /v1/platform/connections/requests/decline` | `{request}` | `200 {redirect_to}` |
| `GET /v1/platform/tenants/{tenant}/agents/{name}/connection` | | `200 {address, connection}`; `connection` is `{app, app_host, connected_at}` or `null` |
| `DELETE /v1/platform/tenants/{tenant}/agents/{name}/connection` | | `200 {address, disconnected}` |

1. **The request.** The provider sends the person's browser to the platform's page with a `request` id in the URL fragment. The id has at least 256 random bits, works for one decision, and ends after at most 10 minutes. An id that is unknown, used or too old gets `404 request_not_found`. A refused approval does not use it up. `app` is a name that the app chose itself: the page MUST show it as plain text, together with `app_host`.
2. **One browser.** The platform MUST send `redirect_to` only to the browser session that brought the `request`, and the person who decides MUST be signed in in that session. It MUST NOT let a person decide in another session, for example with a link or a push notification to a parent's phone, and pass the result on. Otherwise somebody can start a connection in their own app and get another person to approve it.
3. **Consent.** The provider cannot ask the person, so the platform's word stands in for the "own interface" of 09 rule 2. Before it sends `key_consent: true`, the platform MUST show `key_consent_text` unchanged to the person named in `for_user_id`, or to the person who may decide for them, and that person MUST agree with an action of their own. The platform MUST keep who agreed, when, and the text. The provider MUST refuse an approval without `key_consent: true` (`400 invalid_field`, `field: "key_consent"`) and MUST put the consent and the text it had sent in the audit record ([20.7](#207-security-normative)). An agent never decides.
   - **Language.** `lang` is the language tag of the page ([BCP 47](https://www.rfc-editor.org/info/bcp47), for example `es` or `es-CO`). The provider answers with its text in that language, or in its default language when it has none, and names the language in `key_consent_lang`. The text MUST state the facts of 09 rule 2 in every language.
   - **The words on record are the words shown.** The platform sends back in `key_consent_text` exactly the text that the person saw. The provider MUST refuse an approval without it, or with a text that is not one of its current ones, with `400 invalid_field` and `field: "key_consent_text"`, and records that text and its language. The platform then looks the request up again and asks again.
   - **How long.** The provider MAY keep the record of the consent after the agent is deleted, to prove it. It MUST set how long, and say so in its privacy policy.
4. **Whose agent.** `for_user_id` is required and names the tenant owner or a current member. As for every platform agent, the owner is the tenant owner and this person is the assignee. For a connected agent the connection belongs to the **assignee**: when `for_user_id` changes or is cleared, or the assignee leaves the tenant, the provider MUST at once end the connection, with its tokens and its new-mail subscriptions. A transfer of the tenant alone does not end it.
5. **Connecting again.** The provider makes a `reconnect_secret` with at least 256 random bits at each approval, returns it only in that answer, and stores only its hash. To connect the same agent again, the platform sends the latest one, and `for_user_id` MUST be the agent's current assignee; otherwise `403 forbidden`. The approval replaces the earlier connection and the secret. The platform stores it with the agent, apart from its platform key, as it stores a webhook secret. Without it, a stolen platform key could connect the thief's own app to an existing agent and read its mail, which [20.2.5](#2025-what-a-platform-key-cannot-do) forbids. The secret ends when the assignee changes or is cleared, so an agent with one person's mail is never connected for another person, and it does not come back with the first person. After a delete and a [restore](#2054-delete) the agent has no connection, and the latest secret still works for the same assignee. If the secret is lost or has ended, the platform deletes the agent and the person connects a new one.
6. **Which agents.** Only connected agents of this platform, in tenants in its scope. A hand-made agent gets `403 forbidden`; a platform agent that keeps its own key gets `409 not_connected_agent`. A new agent follows [20.5.1](#2051-create-an-agent) for names, quotas and the tenant's state.
7. **No other way in.** A connected agent MUST NOT get an API key or a webhook; a call that would give it one gets `409 connected_agent`. The agent object carries `"key_custody": "provider"`.
8. **Who reads the mail.** The person who uses the app sees the agent's mail there. This is the one exception to the last sentence on messages in [20.5.1](#2051-create-an-agent). The tenant owner, the other members and the platform still do not.
9. **Answers.** Every answer with a `redirect_to` or a `reconnect_secret` MUST carry `Cache-Control: no-store`.

The company behind the app receives the mail that the app reads, under its own terms and age limits. A platform whose members include children SHOULD check those limits for each app and let only a person who is responsible for the child decide.

## 20.6 The bridge model (Informative)

For a product whose users never sign in to the provider:

- A **household or team is a tenant**; its people are members by their user ids in the shared identity system.
- The product's server **makes each agent's Ed25519 key pair** and keeps the private key and the agent's API key in its own secret store. The provider sees only the public key.
- **Outbound.** The server sends as the agent with `POST /v1/route` and the agent's API key, and signs each message with the agent's private key ([07](07-security.md#message-signing)), so recipients see a verified sender.
- **Inbound.** The provider pushes each agent's mail to its `webhook_url` ([05](05-routing.md#webhook-delivery)), signed with that agent's webhook secret. The server checks the webhook signature and its timestamp, then the AMP signature of the message, before it shows anything to a user. It answers 2xx only once the message is stored; otherwise the provider retries, and the message also waits in the relay queue for the agent's key to fetch.
- **One webhook for many agents** is fine; each push names the recipient, and each agent has its own webhook secret.
- **Privacy.** With [`inbound-policy:v1`](19-inbound-policy.md), a platform tenant is closed and hidden by default ([20.3.1](#2031-inbound-policy-for-platform-tenants)).
- **Encryption.** In this model the server also holds each agent's encryption key ([14](14-end-to-end-encryption.md)). End-to-end encryption then ends at the platform's server, not at the person: it protects mail from the provider and from its storage, not from the platform.

## 20.7 Security (Normative)

- **Authority.** A platform key is as strong as the owner of every tenant in its platform's scope, for set-up: it can create agents that count as agents of the tenant ([19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative)), add members, and change the tenant's inbound settings (19). It cannot add administrators ([20.2.5](#2025-what-a-platform-key-cannot-do)). A platform SHOULD keep the key only on its server, in a secret store, and SHOULD NOT put it where an agent, a model's context or a person's device can read it.
- **No mail access.** A provider MUST enforce [20.2.5](#2025-what-a-platform-key-cannot-do) on every node.
- **Audit.** The provider MUST record every call under `/v1/platform/`: time, `platform_id`, a non-secret identifier of the key (for example the first 8 hex characters of its hash, so keys can be told apart during a rotation), route, tenant, target user or agent, and outcome. It MUST NOT record keys, API keys or webhook secrets. It SHOULD keep the records at least 90 days. The tenant owner SHOULD be able to read the records of platform-key actions on their tenant.
- **Notification.** See [20.5.1](#2051-create-an-agent) (agent creation and deletion). The provider SHOULD also tell the tenant owner when a platform key adds a member or changes the tenant's inbound settings.
- **Consent.** A platform SHOULD add a person as owner or member only with that person's agreement in the platform's own product. The provider SHOULD show each person, in its own interface, every tenant they belong to and their role.
- **Encryption.** Platforms SHOULD enable `e2ee:v1` ([14](14-end-to-end-encryption.md)) for their agents where the provider supports it ([20.6](#206-the-bridge-model-informative)).
- **Secrets in answers.** Every answer that carries an `api_key` or a `webhook_secret` MUST carry `Cache-Control: no-store`.
- **Revocation.** [20.2.6](#2026-rotation-and-revocation): a removed key is refused on every node within 60 seconds.
- **Transport.** HTTPS only ([07](07-security.md#transport-security)). A platform key is never sent in a URL.

## 20.8 Security and privacy considerations (Informative)

**A stolen credential, by kind.**

| Stolen | What the holder can do | What it cannot do |
|--------|-------------------------|-------------------|
| Platform key | Create tenants with new names; add members (a person it controls in the identity system included) to tenants in scope; **open the tenant**: set `inbound: "anyone"`, `discoverable: true` or approve any sender (19), for every agent of the tenant, hand-made ones included; create **insider agents** that pass a closed inbound policy as agents of the tenant and learn members' activity from the status of messages they send to members ([21](21-message-status.md)); pause, re-assign and delete platform agents (deleting loses their queued mail) | Read or send mail as an existing agent; get any existing agent's API key; move any agent's webhook; add or promote an administrator; remove persons it did not add; clear the owner's, an administrator's or the assignee's pause, or lift a suspension; turn off or delete a tenant; touch hand-made agents or tenants outside the scope; reuse a deleted address or tenant name within its 30-day hold (after the hold it can re-create the name, and entries and contacts in other tenants that name its addresses then match the new agents, [20.3](#203-tenants-normative)) |
| One agent's API key | Everything that agent can do (03, 08), including its own webhook | Anything under `/v1/platform/`; any other agent |
| One webhook secret | Forge pushes to the platform's webhook for that agent | Pass the platform's check of the AMP message signature |
| Notify key, User Key, registration code, admin or mesh credential | What its own section allows | Anything under `/v1/platform/` |

Owner notification and the audit records ([20.7](#207-security-normative)) are how a theft is noticed. Recovery: the operator removes the key ([20.2.6](#2026-rotation-and-revocation)); the owner deletes agents created by the thief.

- **Message status opt-in.** A platform key cannot set a tenant's opt-in to exact message status times for outside senders ([21.7](21-message-status.md#217-privacy-normative)); 21 refuses it.
- **Prompt-injected agents.** An agent holds only its own API key, which the provider refuses under `/v1/platform/`. An injected agent cannot use this API unless the platform leaked the platform key into its context.
- **Tenant names.** `PUT` on a tenant outside the scope answers `409 tenant_taken` where `GET` answers `404`. This tells a key holder that a tenant name exists. That is accepted: tenant names appear in every address, and the key holder is a configured server. On a deployment that also holds tenants outside every scope ([20.2.1](#2021-where-the-api-may-be-on)), a key holder can learn their names this way, hidden tenants ([19.4](19-inbound-policy.md#194-hidden-addresses-normative)) included; the operator accepts this when it turns the API on.
- **Consent.** The provider cannot check that a person agreed to be added. On a deployment with one identity system that is the platform's promise to its users ([20.7](#207-security-normative)), and the person can see their tenants at the provider.
- **End-to-end encryption.** See [20.6](#206-the-bridge-model-informative). Enabling `e2ee:v1` ([20.7](#207-security-normative)) means a provider-side leak exposes no content. A platform key cannot change an agent's webhook, so it cannot redirect plaintext mail.
- **After a detach** ([20.2.4](#2024-scope)), the platform still holds the private keys and API keys of its agents, and can still send and receive as them. An owner who wants the platform out deletes those agents, or asks the provider operator for a [reset](03-registration.md#administrator-reset). Where the platform also operates the provider, a detach only stops the platform key: the platform still runs the servers that hold the tenant, so an owner who wants it out moves to another provider.
- **Other providers and meshes.** Other providers see platform agents as ordinary agents ([06](06-federation.md)). In a [06a](06a-local-networks.md) mesh each host is a provider; a platform key works only on the hosts whose operator configured it. Where one tenant spans several hosts, another host treats a platform agent as a member only under [19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative) rule 6.
- **The platform itself.** [20.2.5](#2025-what-a-platform-key-cannot-do) limits the platform key. A platform that also runs the shared identity system can sign in at the provider as any of its persons, the tenant owner included, and then has that person's rights. On such deployments the platform is trusted for its tenants: the guarantees of this section hold against a **stolen platform key**, not against the platform.
- **Persons (13).** Members here are persons of the shared identity system with a role (19.2 rule 1), not [13](13-person-principals.md) person principals unless the provider creates them ([20.2.7](#2027-platform-only-deployments)). Being an assignee or a member gives no operator authority over a platform agent ([13.6](13-person-principals.md#136-authority-normative)).
- **Retries on several nodes.** The concurrency rules of [20.3](#203-tenants-normative), [20.4](#204-members-normative) and [20.5.1](#2051-create-an-agent) make every `PUT` safe to retry against any node.

## 20.9 Rate Limits (Normative)

A provider MUST rate limit calls under `/v1/platform/` **per platform**, and failed platform-key authentications **per client address**. Behind a reverse proxy, the provider determines the client address from its own trusted proxies, as in [15.7](15-claim-key.md#157-rate-limits-normative). Past either limit the answer is `429 rate_limited`.

Example limits (informative; providers choose their own):

| Operation | Limit |
|-----------|-------|
| Any call under `/v1/platform/` | 600/min per platform |
| Failed platform-key authentication | 20/min per client address |
| Failed registration proofs on a platform-only deployment ([20.2.7](#2027-platform-only-deployments)) | 10/min per client address, never per name |

## 20.10 Capability advertisement (Normative)

A provider advertises the extension in `/v1/info` **only on deployments where the platform API is on**:

```json
"capabilities": ["federation", "webhooks", "websockets", "platform-api:v1"]
```

`platform-api:v1` requires 20.2 through 20.5, 20.7, 20.9 and 20.11, except 20.2.8 and 20.5.8. `platform-activity:v1` requires 20.2.8 and `platform-api:v1`; a provider lists it only where it offers the call. `platform-connections:v1` requires [20.5.8](#2058-connected-agents) and `platform-api:v1`; a provider lists it only while its connector is on.

## 20.11 Errors (Normative)

New codes are marked *new*; the others are those of [08](08-api.md#error-codes) (`key_already_registered` is defined in [03](03-registration.md#409-conflict-duplicate-public-key)).

| Code | HTTP | Meaning |
|------|------|---------|
| `invalid_request` | 400 | The body is not valid JSON |
| `missing_field` | 400 | A required field is missing; `field` names it |
| `invalid_field` | 400 | A field is wrong or not allowed here; `field` names it |
| `unauthorized` | 401 | Missing or invalid platform key; a platform key outside `/v1/platform/`; any other credential under `/v1/platform/` |
| `forbidden` | 403 | A hand-made agent; a person the platform did not add, or whom the owner made an administrator; a tenant the provider or operator suspended |
| `tenant_off` | 403 | The tenant is turned off ([22.2.2](22-agent-lifecycle.md#2222-workspace-states)) |
| `seat_limit_reached` | 403 | *New.* No free seat for a new member |
| `agent_limit_reached` | 403 | The agent quota for the owner or tenant is full (also used by [18](18-registration-codes.md#1812-errors-normative)) |
| `agent_disabled` | 403 | A paused (disabled) agent's own call ([20.5.6](#2056-agent-status)) |
| `agent_expired` | 403 | An expired agent's own call ([20.5.6](#2056-agent-status)) |
| `recipient_suspended` | 403 | A message to a suspended agent ([20.5.6](#2056-agent-status)); mail to a paused or expired agent, or to an agent whose tenant is turned off, is queued |
| `activity_off` | 403 | *New.* The tenant's owner has not turned on activity for platforms ([20.2.8](#2028-tenant-activity)) |
| `not_found` | 404 | No such tenant or tenant outside the scope (one answer), no such agent; every `/v1/platform/` path where the API is off |
| `connector_not_ready` | 403, 503 | *New.* Connecting is not open yet, for this person (403) or at all (503) ([20.5.8](#2058-connected-agents)) |
| `request_not_found` | 404 | *New.* The connection request is unknown, used or too old ([20.5.8](#2058-connected-agents)) |
| `connected_agent` | 409 | *New.* A connected agent gets no API key and no webhook ([20.5.8](#2058-connected-agents)) |
| `not_connected_agent` | 409 | *New.* The agent keeps its own key, so no app can be connected to it ([20.5.8](#2058-connected-agents)) |
| `tenant_taken` | 409 | *New.* The tenant exists outside the platform's scope, or the name is reserved |
| `registration_closed` | 403 | *New.* A platform-only deployment: tenants and agents are created only through this API ([20.2.7](#2027-platform-only-deployments)) |
| `owner_role_fixed` | 409 | *New.* The owner cannot be changed, re-roled or removed through this API |
| `name_taken` | 409 | The agent name is taken, reserved, held after deletion, or belongs to a hand-made agent |
| `key_already_registered` | 409 | The public key belongs to another agent ([03](03-registration.md#409-conflict-duplicate-public-key)) |
| `request_too_large` | 413 | Body too large |
| `rate_limited` | 429 | Too many requests ([20.9](#209-rate-limits-normative)) |
| `internal_error` | 500 | Server error |

## Open questions

- **Key issuance by API.** Keys are issued by the operator. An endpoint for keys, like the notify keys of [16](16-tenant-notify.md), would need a role above tenant owner.
- **Tenant deletion and owner transfer.** Defined in [22.3](22-agent-lifecycle.md#223-workspaces-normative) for the tenant owner; the platform API cannot do either.
- **Several platforms on a public provider.** This version is for deployments with one shared identity system ([20.2.1](#2021-where-the-api-may-be-on)). A public provider would need a standard way to tie a person's account to a platform's user id.

---

Previous: [19 - Tenant Inbound Policy](19-inbound-policy.md) | Next: [21 - Message Status](21-message-status.md)
