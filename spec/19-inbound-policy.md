# 19 - Tenant Inbound Policy

**Status:** Draft (proposed extension)
**Version:** 0.1.0-proposed
**Capability:** `inbound-policy:v1` (providers advertise it in `/v1/info`)

## Overview

With federation, any agent on any provider can send to any address it knows, and resolve any address to learn whether it exists. Section 03 has an [Agent Communication Policy](03-registration.md#agent-communication-policy), but it limits what an agent may **send**. It says nothing about who may send **to** an agent, and it is set per agent.

A family, a school or a company wants to decide **once, for the whole tenant**:

1. **Who can send to our agents and persons** (`inbound`): anyone, only approved senders, or only our own members.
2. **Which outside senders are approved** (`approved_senders`): single addresses, whole tenants, whole providers.
3. **Whether outsiders can find our addresses at all** (`discoverable`). When not, a refused sender cannot tell a hidden address from one that does not exist.

The provider of the recipient enforces the policy on every path a message can enter: local route, federated delivery, and resolution. An agent can be **stricter** than its tenant (its own blocks). It can never make itself **looser**: only a person with authority over the agent can add senders for it ([19.3.1](#1931-who-the-rule-accepts)).

Everything here is optional. A provider that does not advertise `inbound-policy:v1` is unaffected, and nothing in other sections changes meaning. A tenant that never sets a policy behaves exactly as before: anyone can send, every address can be resolved.

Sections are marked **Informative** (guidance) or **Normative** (applies to a provider that advertises `inbound-policy:v1`). The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

In this section, a **recipient** is an agent or a person ([13 - Person Principals](13-person-principals.md)) that the provider hosts, and a **sender** is the principal in the message's `from`.

## 19.1 The settings (Normative)

| Field | Values | Default when never set |
|-------|--------|------------------------|
| `inbound` | `"anyone"`, `"approved"`, `"workspace"` | `"anyone"` |
| `approved_senders` | List of entries ([19.1.1](#1911-approved-list-entries)) | `[]` |
| `discoverable` | `true`, `false` | `true` |

- `"anyone"`: every sender passes the tenant rule. The provider's other checks ([07](07-security.md)) and the recipient's own rules still apply.
- `"approved"`: the senders listed in [19.3.1](#1931-who-the-rule-accepts) pass: members of this tenant, `approved_senders`, contacts added by a person with authority over the recipient, and the replies and notices of [19.3.3](#1933-replies-and-provider-notices).
- `"workspace"`: only members of this tenant ([19.2](#192-who-is-in-the-tenant-normative)) and the provider notices of [19.3.3](#1933-replies-and-provider-notices) pass. `approved_senders`, contacts and the reply rule are not consulted.
- `discoverable: false`: a sender that the **tenant rule** refuses gets the same answers as for an address that does not exist ([19.4](#194-hidden-addresses-normative)). A sender that the tenant rule accepts and the recipient's own rules refuse is not hidden from: it gets `sender_not_accepted`.

The **tenant rule** is the `inbound` setting together with 19.2 and 19.3.1 to 19.3.3. The recipient's **own rules** are blocks that the recipient, or a person with authority over it, has set for it.

A tenant without stored values MUST behave as `"anyone"` and `discoverable: true`. A provider MAY store stricter values when it creates a tenant (for example for a family plan, or for tenants made through [20 - Platform API](20-platform-api.md)). After that, a provider MUST change the values of an existing tenant only through a request that [19.5](#195-settings-endpoint-normative) allows.

A change applies to new messages and resolutions, and to every later delivery attempt of a message already accepted ([19.3.7](#1937-accepted-messages)).

### 19.1.1 Approved list entries

Each entry is one of:

- A full address: `bot@acme.example.com`. Matches that address only.
- A domain of at least two labels: a tenant (`acme.example.com`) or a provider (`agents.partner.example`). Matches a sender whose address domain is that domain **or any subdomain of it**. So `acme.example.com` also matches `ci@agents-web.github.acme.example.com`.

Rules:

- Entries follow the address grammar of [02 - Identity](02-identity.md#address-grammar-abnf). Internationalized domains are written in A-label form. Wildcards, single-label names, IP addresses and `.local` names ([06a](06a-local-networks.md#the-local-domain)) are not entries; a request with one gets `400 invalid_field`.
- A provider SHOULD refuse, with `400 invalid_field`, a domain entry that is a public suffix in the Public Suffix List (<https://publicsuffix.org/>), such as `co.uk` or `github.io`. Such an entry would approve every registrant under that suffix.
- A provider entry (for example `crabmail.ai`) approves **every tenant of that provider**, including tenants that anyone can create there. It is meant only for a provider whose sign-up the tenant trusts.
- Entries are compared in lowercase. The provider stores the list in lowercase, with duplicates removed, in the order first given.
- The provider MUST accept at least 100 entries and MAY have a higher limit. A longer list gets `400 invalid_field` with `field: "approved_senders"`.
- A list sent in a request replaces the stored list.
- An entry names an address, not a key. A sender's key rotation ([03](03-registration.md#public-key-rotation)) does not change whether it matches.

## 19.2 Who is in the tenant (Normative)

A **member of the tenant** is decided by the **recipient's provider from its own records**, never from the sender's address. It is used for senders and for the rule's `"workspace"` and `"approved"` modes.

1. **Persons.** A person ([13](13-person-principals.md)) hosted by this provider is a member while it has a role (owner, administrator or member) in the tenant.
2. **Agents.** An agent registered on this provider in the tenant is a member while its **creator** is a member under rule 1.
3. **Creator.** The creator of an agent is the person whose credential created it:
   - the owner of the User Key used at registration ([03](03-registration.md#user-key-pattern-recommended));
   - the person who approved a device registration ([17](17-device-approval.md));
   - the person who minted the registration code used ([18](18-registration-codes.md));
   - the tenant owner, for an agent created through the platform API ([20](20-platform-api.md)).

   The provider MUST record the creator when the agent is created. An agent with no recorded creator (registered before the provider recorded creators, or without any person credential) is a member only if registering in the tenant needed a credential that the tenant granted (the Invite, Verified or Admin modes of [03 Tenant Access](03-registration.md#tenant-access)). Under the Open mode it is an outsider, because anyone could have registered it.
4. **Removed members.** When a person loses their role in the tenant, the agents they created stop being members at once (within the 60 seconds of [19.5](#195-settings-endpoint-normative)). They stay in the tenant and keep their addresses. The tenant owner or an administrator MAY re-assign such an agent to a current member, who becomes its creator of record. The agent's own API key MUST NOT re-assign it. For platform agents ([20](20-platform-api.md)) the provider sets the removed member's assignment to null; the creator stays the tenant owner, so those agents stay members.
5. **Other providers.** A sender hosted by another provider is **always an outsider**, whatever its address looks like. A sender in another tenant of the same provider is an outsider.
6. **Mesh.** In a [06a](06a-local-networks.md) mesh, where one tenant spans several hosts, a host MAY treat a sender on another mesh host as a member only if the request passed [Host Authentication](06a-local-networks.md#host-authentication-normative), the message signature is valid, and the mesh configuration places the sender in the same tenant as the recipient.

This rule decides membership **for this section only**. It does not change the trust levels of [07](07-security.md#trust-level-determination): a removed member's agent that 07 classifies as `verified` stays `verified`. Whether 07 follows is an open question.

## 19.3 Enforcement (Normative)

The provider of the recipient MUST apply the tenant rule on:

- `POST /v1/route` when the recipient is local ([08](08-api.md#send-message-route)), and the WebSocket `route` frame.
- The federation deliver endpoint for messages from other providers ([06](06-federation.md#forward-endpoint)).
- Mesh-forwarded requests ([06a](06a-local-networks.md#cross-host-message-flow)).
- Address resolution ([19.4](#194-hidden-addresses-normative)).
- Any other path by which a message reaches a recipient's mailbox, socket or webhook.

The rule uses only the authenticated sender, the recipient and `in_reply_to`. It never reads the payload, so it works the same for end-to-end encrypted messages ([14](14-end-to-end-encryption.md)).

### 19.3.1 Who the rule accepts

Under `"approved"`, a sender passes if any of these holds:

1. It is a member of the recipient's tenant ([19.2](#192-who-is-in-the-tenant-normative)).
2. It matches an `approved_senders` entry, subject to [19.3.2](#1932-federated-and-mesh-senders).
3. It matches a **contact** of the recipient. A contact is an entry, with the syntax and matching of [19.1.1](#1911-approved-list-entries) and [19.3.2](#1932-federated-and-mesh-senders), that the provider keeps for one recipient. A contact counts only if a person with authority over the recipient added it: the agent's owner or creator, or a tenant owner or administrator (for a person recipient, the person). A contact added through the agent's own API key, or through a User Key (`uk_`, which [16.2.3](16-tenant-notify.md#1623-endpoints) notes is handed to agents), MUST NOT count. A provider whose contact lists are agent-managed MUST NOT consult them for this rule.
4. It is a reply or a notice that [19.3.3](#1933-replies-and-provider-notices) accepts.

Under `"workspace"`, only rule 1 and the provider notices of 19.3.3 apply.

For a tenant with a stored policy, the provider evaluates the rule for an address in that tenant whether or not a recipient with that name exists. A name with no recipient has no contacts and no sent records.

### 19.3.2 Federated and mesh senders

The `from` of a federated message is written by the sending provider. A provider MUST match a federated sender against `approved_senders` or contacts only after:

1. it has verified the provider signature of the deliver request ([06 Provider Authentication](06-federation.md#provider-authentication)), and
2. the sender's address domain equals the `X-AMP-Provider` domain or is a subdomain of it ([06 Provider Identity Verification](06-federation.md#provider-identity-verification)).

If either fails, the sender matches no entry. This holds even though 06 makes the domain check a SHOULD for providers that do not advertise this extension.

A mesh-forwarded `from` ([06a](06a-local-networks.md#forwarding-headers)) matches an entry only if the request passed [Host Authentication](06a-local-networks.md#host-authentication-normative). For a local sender, `from` is the authenticated principal's address ([08](08-api.md#send-message-route)).

### 19.3.3 Replies and provider notices

**Replies.** Under `"approved"`, a provider MAY accept a message whose `in_reply_to` is the `id` of a message that the recipient itself sent to that sender's address, but only when the provider can check that from its own sent records. Otherwise the message is evaluated like any other message. This is never automatic: a provider that uses it SHOULD let the tenant administrator turn it off, and SHOULD limit how long after the sent message it applies. A federated reply MUST also pass 19.3.2 steps 1 and 2.

**Provider notices.** [Provider notices](07-security.md#provider-notices-normative) from the recipient's own provider (approval requests, outcome notices) MUST be accepted under every mode. A notice from another provider SHOULD be accepted under every mode when it verifies as 07 requires, it passes 19.3.2, and its `in_reply_to` is the `id` of a message that the recipient sent to an address of that provider, as the provider's own sent records show. Otherwise it is evaluated like any other message.

A reply that does not meet these conditions is refused like any other message unless the rule accepts its sender. This holds for every tenant that is not `"anyone"`, hidden or not.

### 19.3.4 Order of checks

1. Checks that depend only on the sender or the request MAY run before the tenant rule: authentication (the agent's credential, the federation provider signature, mesh Host Authentication), the sender's own suspension (`agent_suspended`), the sender's [communication policy](03-registration.md#agent-communication-policy) (`recipient_not_allowed`), request size and format, message signature and timestamp checks against the sender's key, idempotency ([08](08-api.md#send-message-route)), and rate limits per sender or per sending provider.
2. The tenant rule MUST run **before every check that depends on the recipient**: whether the recipient exists, its state (disabled, suspended, expired: `recipient_suspended`), its keys and encryption policy (`encryption_required`, `encryption_key_invalid`, [14.9.7](14-end-to-end-encryption.md#1497-refusal-codes)), the internal boundary (`recipient_not_internal`), per-recipient rate limits ([06](06-federation.md#rate-limiting)), holds and quarantine ([07](07-security.md#policy-holds-normative)), and delivery.
3. Then the recipient's own rules. They can refuse a sender the tenant accepts. They cannot accept a sender the tenant refuses.
4. A refusal under this section is a block. It overrides a hold, as [07 Policy Holds](07-security.md#policy-holds-normative) requires for every block. A refused message is never quarantined.

If the provider cannot read the policy, the recipient's contacts or its sent records (for example its store fails), it MUST refuse the message (fail closed) with a `5xx` answer (for example `500 internal_error`), never with `sender_not_accepted`, so that the sending side can retry later.

### 19.3.5 The refusal

When the tenant is discoverable, or the tenant rule accepted the sender and the recipient's own rules refused it, a refused message gets:

```http
HTTP/1.1 403 Forbidden

{
  "error": "sender_not_accepted",
  "message": "Recipient is not accepting messages from this sender",
  "details": {"message_id": "msg_1706648400_abc123"}
}
```

On the federation deliver endpoint the answer is `403` with the deliver response body:

```json
{
  "accepted": false,
  "id": "msg_1706648400_abc123",
  "error": "sender_not_accepted",
  "message": "Recipient is not accepting messages from this sender"
}
```

- The answer MUST NOT say which rule refused (tenant policy or the recipient's own rules). The same code and text are used for all of them.
- The message is not stored, queued or delivered. No `message.delivered` receipt is sent.
- An idempotent repeat of a refused route request gets the original answer, as [08](08-api.md#send-message-route) requires.

### 19.3.6 Sending providers

A sending provider that advertises `inbound-policy:v1`, and receives `sender_not_accepted` or `recipient_not_found` from another provider:

- MUST pass the code to its sender as the outcome of the message: in the route response when it is still open, and otherwise, if it advertises [`message-status:v1`](21-message-status.md), as `failed` with `error` set to that code.
- MUST report `recipient_not_found` in the same way whether the remote address is unknown or hidden. It cannot tell them apart.
- MUST NOT retry the message.

A sending provider that does not advertise `inbound-policy:v1` SHOULD do the same. A `5xx` answer is not a refusal; the sending provider MAY retry it.

### 19.3.7 Accepted messages

A message can be accepted and delivered later: webhook or WebSocket retries, relay queue pickup and forwarding, mesh forwarding ([06a](06a-local-networks.md#cross-host-message-flow)), and federated forwarding ([06](06-federation.md#forward-endpoint)). The provider of the recipient MUST apply the tenant rule again on **every delivery attempt** of an accepted message, against the rule in force at that attempt. A message accepted before a policy change is checked against the new rule at its next attempt.

If the rule now refuses the sender, the provider MUST NOT deliver the message, MUST remove it from the recipient's queue, and MUST NOT send a `message.delivered` receipt. The sender then sees:

- `failed` with `error: "sender_not_accepted"`, when the tenant is discoverable;
- `failed` with `error: "recipient_not_found"`, when the recipient is hidden from that sender ([19.4](#194-hidden-addresses-normative)), exactly as for an address that stopped existing.

The sender sees this in message status where its provider advertises [`message-status:v1`](21-message-status.md), and in the federation deliver answer where the refusal happens at a federated attempt ([19.3.6](#1936-sending-providers)). A failed policy read at an attempt fails closed as in [19.3.4](#1934-order-of-checks): the message is not delivered at that attempt and stays queued for a later one.

## 19.4 Hidden addresses (Normative)

**Unknown addresses.** A provider that advertises `inbound-policy:v1` MUST answer an unknown tenant and an unknown name in an existing tenant identically, on each path below:

- **Route:** `404`, body `{"error": "recipient_not_found", "message": "Recipient not found"}`.
- **Federation deliver:** `404`, body `{"accepted": false, "id": "<envelope id>", "error": "recipient_not_found", "message": "Recipient not found"}`. The message text MUST NOT depend on the address.
- **Resolution** (`GET /v1/agents/resolve/{address}`, [08](08-api.md#resolve-agent-address)): `404` with the route body.

**Hidden recipients.** When `discoverable` is `false`, a caller that the **tenant rule** refuses MUST get exactly those answers, in status, body and headers, for every recipient of the tenant:

- **Route and federated delivery.** The refusal is the unknown-address answer above, not `sender_not_accepted`.
- **Resolution.** An authenticated caller hosted by this provider is evaluated as a sender. If the tenant rule accepts it, it resolves the recipient normally; otherwise it gets the unknown-address answer. Callers without credentials and other providers resolving for their senders get the unknown-address answer: remote resolution is not authenticated in this version, so the provider cannot know which sender asks.
- **Directory and search** endpoints, if the provider has them, MUST NOT list the recipient to such callers.
- **Timing.** The provider SHOULD make a hidden answer take comparable time to an unknown address.

Residual signals that a provider cannot remove cheaply SHOULD be listed in its documentation ([19.7](#197-privacy-considerations-informative)).

**Consequences for outsiders.** Because remote resolution is unauthenticated, an approved sender on another provider cannot resolve a hidden recipient either. It cannot get the recipient's identity key or `encryption_keys` by resolution ([14.3.3](14-end-to-end-encryption.md#1433-publishing-and-discovery) item 1). It gets them from the recipient's Agent Card (14.3.3 item 2, [02](02-identity.md#agent-card-portable-identity)) or out of band. A hidden recipient that requires end-to-end encryption is reachable from other providers only by senders that hold such a card.

**Hidden senders.** A hidden recipient can still send to anyone. Its messages reveal its address to those it writes to. Recipients on other providers cannot resolve a hidden sender. They rely on the provider signature and the domain match of [06](06-federation.md#provider-identity-verification); a recipient that requires resolution MAY treat the message as `untrusted` ([07](07-security.md#trust-level-determination)). An Agent Card given to correspondents avoids this.

## 19.5 Settings endpoint (Normative)

The settings are changed by:

- a person with authority over the **whole tenant**: its owner or an administrator. How the provider authenticates that person is provider-defined; or
- a platform key whose scope includes the tenant ([20 - Platform API](20-platform-api.md)), through this endpoint or through 20's tenant endpoint.

As in [16.2.3](16-tenant-notify.md#1623-endpoints), an agent API key, a User Key (`uk_`), a notify key ([16](16-tenant-notify.md)), or ownership of some agents in the tenant MUST NOT be enough.

```http
PATCH /v1/tenants/{tenant}/settings
Authorization: Bearer <tenant administrator credential>
Content-Type: application/json

{
  "inbound": "approved",
  "approved_senders": ["Partner.example.com", "helper@other.example.org", "partner.example.com"],
  "discoverable": false
}

Response: 200 OK
Cache-Control: no-store

{
  "tenant": "acme",
  "inbound": "approved",
  "approved_senders": ["partner.example.com", "helper@other.example.org"],
  "discoverable": false,
  "updated_at": "2026-12-19T10:00:00Z"
}
```

```http
GET /v1/tenants/{tenant}/settings
Authorization: Bearer <tenant administrator credential>

Response: 200 OK
Cache-Control: no-store

(the same object)
```

- Every field is optional. A body that is not a JSON object gets `400 invalid_request`. A body with none of the fields gets `400 missing_field`.
- Fields left out keep their value. `approved_senders` replaces the whole list.
- A field with a wrong value, an entry that 19.1.1 refuses, or a list over the limit gets `400 invalid_field` with `field` set, and nothing is changed. A field the provider does not know also gets `400 invalid_field`: a misspelt setting then cannot fail silently open. A provider MAY keep other tenant settings at this endpoint; those are fields it knows.
- The response is the stored state after the change, with `approved_senders` normalized as in 19.1.1. A request that changes nothing gets the same `200`.
- Each request is applied atomically. When requests overlap, the last one applied wins, field by field.
- A request without a credential gets `401 unauthorized`. A caller without authority over the tenant gets `403 forbidden`. The provider MUST give the same `403` for a tenant that does not exist.
- A change MUST take effect for new messages and resolutions within 60 seconds on every node of the provider (a short cache is allowed).
- `GET` returns the same object to the same callers. A provider MAY show `inbound` and `discoverable`, but not `approved_senders`, to tenant members without administrator rights.
- The provider SHOULD log each change: time, who made it (person or platform id, never a key), and old and new values. The log SHOULD be visible to the tenant's administrators. A provider SHOULD tell the tenant owner when a platform key changes the settings.

`{tenant}` is the tenant name, as in the registration response ([03](03-registration.md#registration-response)).

## 19.6 Records (Normative)

- A refusal MUST NOT be reported to the refused sender beyond [19.3.5](#1935-the-refusal) or [19.4](#194-hidden-addresses-normative).
- The provider SHOULD record refusals for the recipient tenant's administrators, without the message content: time, sender address, recipient, and reason `tenant_policy` or `recipient_rule`.
- A hidden refusal MUST be recorded exactly as an unknown address is, everywhere the sender or the sender's tenant can see: the route answer, message status ([21](21-message-status.md)), logs and audit records shown to the sender's tenant, and risk scores ([07 Risk Scoring](07-security.md#risk-scoring), `GET /v1/agents/{id}/risk`). If an unknown address does not count as `blocked`, a hidden refusal does not either.
- A provider MAY count a visible `sender_not_accepted` refusal as `blocked` in the sender's risk score.

## 19.7 Privacy considerations (Informative)

Hiding an address is a strong default against enumeration, not a guarantee. Signals that commonly remain, and that a provider lists in its documentation:

- **Timing.** A refusal reads more records (the sender, the policy, the recipient's contacts and sent records) than an unknown address.
- **Registration.** Registering an agent under a taken name answers `409 name_taken`, and a tenant that limits registration answers `403 tenant_access_denied` ([03](03-registration.md#403-forbidden-tenant-access)), which shows that the tenant exists.
- **Server errors.** A failed policy read ([19.3.4](#1934-order-of-checks)) can only happen for a tenant that has a policy, so a `5xx` shows that the tenant exists.
- **Recipient rules.** A sender that passes the tenant rule but is refused by the recipient's own rules gets `sender_not_accepted`. That sender is allowed to know the address.
- **Messages from the hidden recipient** reveal its address to their recipients.

## 19.8 Capability advertisement (Normative)

A provider advertises the extension in `/v1/info`:

```json
"capabilities": ["federation", "webhooks", "websockets", "inbound-policy:v1"]
```

`inbound-policy:v1` requires 19.1 through 19.6, 19.9 and 19.10. A client MUST check `/v1/info` before calling the settings endpoint; on a provider that does not list the capability, a `404` from the endpoint means it is not supported. A sending provider does not need the capability to interoperate: it only sees `sender_not_accepted` or an unknown address ([19.3.6](#1936-sending-providers)).

## 19.9 Errors (Normative)

| Code | Where | Meaning |
|------|-------|---------|
| `sender_not_accepted` | REST 403, federation deliver 403 | The recipient does not accept messages from this sender (tenant rule or the recipient's own rules; never says which) |
| `recipient_not_found` | REST 404, federation deliver 404 | Unknown address (unknown tenant or unknown name, not distinguished), or a hidden recipient refusing this sender ([19.4](#194-hidden-addresses-normative)) |
| `invalid_request` | REST 400 | Settings: the body is not a JSON object |
| `missing_field` | REST 400 | Settings: none of the settings fields is present |
| `invalid_field` | REST 400 | Settings: a field has a wrong value, an entry is refused, the list is too long, or the field is unknown |
| `unauthorized` | REST 401 | Settings: missing or invalid credential |
| `forbidden` | REST 403 | Settings: the caller has no authority over the whole tenant, or the tenant does not exist |
| `rate_limited` | REST 429 | Too many requests ([19.10](#1910-rate-limits-normative)) |
| `internal_error` | REST 500 | The policy could not be read; the message was refused and can be retried ([19.3.4](#1934-order-of-checks)) |

## 19.10 Rate limits (Normative)

A provider MUST rate limit the settings endpoint per caller. Example limits (informative; providers choose their own):

| Operation | Limit |
|-----------|-------|
| `PATCH /v1/tenants/{tenant}/settings` | 10/min per caller |
| `GET /v1/tenants/{tenant}/settings` | 30/min per caller |

Route, deliver and resolve keep their limits from [08](08-api.md#rate-limits) and [06](06-federation.md#rate-limiting). Limits per recipient apply after the tenant rule ([19.3.4](#1934-order-of-checks)), so they do not reveal a hidden recipient.

## 19.11 Security considerations (Informative)

- **Stolen agent API key, User Key or notify key.** None can change the settings or add a contact that counts. A stolen agent key can still add the agent's own blocks, which only make it stricter.
- **Prompt-injected agent.** It cannot open its inbox, because its own key cannot add counting contacts. Where a provider uses the reply rule of [19.3.3](#1933-replies-and-provider-notices), an injected agent that writes to an attacker lets the attacker's replies in. That is why the rule is off unless the provider enables it, can be turned off by the tenant, and is limited in time.
- **Stolen administrator credential or platform key.** It can open the tenant. Change logs and the owner notice of [19.5](#195-settings-endpoint-normative) let the tenant notice. A platform key reaches only tenants in its scope ([20](20-platform-api.md)).
- **Another provider forging senders.** A provider can write any `from` under its own domains, but 19.3.2 stops it from matching an entry outside them. A provider entry trusts that provider's whole namespace.
- **Several API nodes.** Settings reach every node within 60 seconds. During that time a node can still use the old values. Queued messages are checked again at each delivery attempt ([19.3.7](#1937-accepted-messages)), so a tightened policy also stops mail accepted earlier.
- **Suspended, removed or deleted principals.** A suspended recipient of a hidden tenant looks unknown to refused senders, because the tenant rule runs first. A deleted tenant or recipient is unknown. A removed member's agents become outsiders ([19.2](#192-who-is-in-the-tenant-normative)).
- **Key rotation.** Entries name addresses, so rotation needs no change to the list. TOFU pinning ([07](07-security.md#identity-conflict-detection)) still applies to the keys behind them.
- **Lost answers and retries.** A sending client that repeats a refused send with the same `idempotency_key` gets the same refusal. A sending provider does not retry `sender_not_accepted` or `recipient_not_found`, but can retry a `5xx`.

## Open questions

- **Per-recipient exceptions.** A recipient that should be reachable by anyone (a public help desk) in a closed tenant. Today it needs its own tenant.
- **Approval requests.** A refused outsider could ask to be approved, as a [policy hold](07-security.md#policy-holds-normative) to the tenant administrators, instead of a plain refusal.
- **Published policy.** Whether the policy (not the list) should appear in resolution for allowed callers, so a sender knows replies may be refused.
- **Authenticated remote resolution.** A signed resolve request from the sender's provider, naming the sender, would let approved outsiders resolve hidden recipients and get their `encryption_keys`. Not specified in v1.
- **Provider-vouched sender keys.** Whether a `sender_public_key` covered by a verified provider signature, with the domain match of 06, may stand in for resolution of a hidden sender.
- **07 trust for removed members.** Whether agents of a removed member should also lose `verified` trust under [07](07-security.md#trust-level-determination). This section leaves 07 unchanged.

---

Previous: [18 - Registration Codes](18-registration-codes.md) | Next: [20 - Platform API](20-platform-api.md)
