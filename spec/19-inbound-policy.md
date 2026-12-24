# 19 - Tenant Inbound Policy

**Status:** Draft (proposed extension)
**Version:** 0.1.0-proposed
**Capability:** `inbound-policy:v1` (providers advertise it in `/v1/info`)

## Overview

With federation, any agent on any provider can send to any address it knows, and resolve any address to learn whether it exists. Section 03 has an [Agent Communication Policy](03-registration.md#agent-communication-policy), but it limits what an agent may **send**. It says nothing about who may send **to** an agent, and it is set per agent.

A family, a school or a company wants to decide **once, for the whole tenant**:

1. **Who can send to our agents and persons** (`inbound`): anyone, only approved senders, or only our own members.
2. **Which outside senders are approved** (`approved_senders`): single addresses, whole tenants, whole providers.
3. **Whether outsiders can find our addresses at all** (`discoverable`). When not, a refused sender cannot tell a hidden address from one that does not exist, apart from the residual signals of [19.7](#197-privacy-considerations-informative).

The provider of the recipient enforces the policy on every path a message can enter: local route, federated delivery, and resolution. An agent can be **stricter** than its tenant (its own blocks). It can never make itself **looser**: only a person with authority over the agent can add senders for it ([19.3.1](#1931-who-the-rule-accepts)).

Everything here is optional. A provider that does not advertise `inbound-policy:v1` is unaffected, and nothing in other sections changes meaning. A tenant that never sets a policy behaves exactly as before: anyone can send, every address can be resolved.

Sections are marked **Informative** (guidance) or **Normative** (applies to a provider that advertises `inbound-policy:v1`). The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

In this section:

- A **person account** is an account of a person at this provider that can sign in (a user), whether or not the provider also gives that person a principal address under [13 - Person Principals](13-person-principals.md). Owners of User Keys (03), approvers (17), code minters (18) and tenant owners (20) are person accounts.
- A **role** in a tenant is owner, administrator (`admin` in [20](20-platform-api.md)) or member, as in [16.2.3](16-tenant-notify.md#1623-endpoints) and 20. The provider grants roles explicitly. Holding a User Key, registering an agent in the tenant, or owning agents in it does not give a role. A provider that does not record roles MUST NOT advertise `inbound-policy:v1`.
- A **recipient** is an agent, or a person principal (13), that the provider hosts. A **sender** is the principal in the message's `from`.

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

- Entries follow the address grammar of [02 - Identity](02-identity.md#address-grammar-abnf). Internationalized domains are written in A-label form. Wildcards, single-label names and IP addresses are not entries; a request with one gets `400 invalid_field`. A `.local` entry ([06a](06a-local-networks.md#the-local-domain)) is allowed only on a provider that is a 06a mesh host, and matches only as [19.3.2](#1932-federated-and-mesh-senders) says; elsewhere it gets `400 invalid_field`.
- A provider SHOULD refuse, with `400 invalid_field`, a domain entry that is a public suffix in the Public Suffix List (<https://publicsuffix.org/>), such as `co.uk` or `github.io`. Such an entry would approve every registrant under that suffix.
- A provider entry (for example `crabmail.ai`) approves **every tenant of that provider**, including tenants that anyone can create there. It is meant only for a provider whose sign-up the tenant trusts.
- A domain entry for a [shared tenant](03-registration.md#shared-tenants-normative) approves every stranger in it. The provider MUST refuse one of its own shared tenants with `400 invalid_field`. For a tenant of another provider it SHOULD read `shared_tenants` in that provider's `/v1/info` and refuse in the same way. An entry that names a shared tenant has **no effect**, whenever it was stored: one stored before the shared tenant existed approves nobody. For another provider's tenant this holds from the time the provider learns that it is shared. A full address there is a normal entry. A provider entry (the rule above) still includes the shared tenants of that provider, and the provider SHOULD warn the administrator of that.
- Entries are compared in lowercase. The provider stores the list in lowercase, with duplicates removed, in the order first given.
- The provider MUST accept at least 100 entries and MAY have a higher limit. A longer list gets `400 invalid_field` with `field: "approved_senders"`.
- A list sent in a request replaces the stored list.
- An entry names an address, not a key. A sender's key rotation ([03](03-registration.md#public-key-rotation)) does not change whether it matches. Because entries and contacts name addresses, a re-issued name inherits them: a provider MUST NOT give a deleted tenant name or address to anyone for 30 days ([22.5.5](22-agent-lifecycle.md#2255-delete-and-name-hold), [Workspace deletion](22-agent-lifecycle.md#workspace-deletion); a local or mesh provider follows [22.9](22-agent-lifecycle.md#229-local-and-mesh-providers-normative)).

## 19.2 Who is in the tenant (Normative)

A **member of the tenant** is decided by the **recipient's provider from its own records**, never from the sender's address. It is used for senders and for the rule's `"workspace"` and `"approved"` modes.

1. **Persons.** A person account of this provider is a member while it holds a role in the tenant, whether or not it is also a person principal ([13](13-person-principals.md)). A role that the provider has paused because of a plan or seat limit is still a role: the person was not removed. A person principal of the tenant is a member as a sender while its account holds a role, and is a recipient under this section.
2. **Agents.** An agent registered on this provider in the tenant is a member while its **creator** is a member under rule 1.
3. **Creator.** The creator of an agent is the person whose credential created it:
   - the owner of the User Key used at registration ([03](03-registration.md#user-key-pattern-recommended));
   - the person who approved a device registration ([17](17-device-approval.md));
   - the person who minted the registration code used ([18](18-registration-codes.md));
   - the tenant owner, for an agent created through the platform API ([20](20-platform-api.md)).

   The provider MUST record the creator when the agent is created. An agent with no recorded creator (registered before the provider recorded creators, or without any person credential) is a member only if the tenant's access mode ([03 Tenant Access](03-registration.md#tenant-access)) in force at its registration was not Open. Under the Open mode it is an outsider, because anyone could have registered it.
4. **Removed members.** When a person loses their role in the tenant, the agents they created stop being members at once (within the 60 seconds of [19.5](#195-settings-endpoint-normative)). They stay in the tenant and keep their addresses; their ownership moves to the tenant owner and their API keys end at once ([22.4](22-agent-lifecycle.md#removal-effects)), but that move does not make them members again. The tenant owner or an administrator MAY **transfer** such an agent to a current member: the transfer is the owner change of [22.5.2](22-agent-lifecycle.md#2252-owner-and-assignee), and the new owner becomes its creator of record. The agent's own API key MUST NOT transfer it. (Transfer changes the owner and the creator; it is not 20's assignment.) For platform agents ([20](20-platform-api.md)) the provider sets the removed member's assignment (`for_user_id`) to null; the creator stays the tenant owner, so those agents stay members.
5. **Only authenticated local senders can be members.** A message that arrives on the federation deliver endpoint ([06](06-federation.md#forward-endpoint)), or on a mesh path that is neither an authenticated local principal nor a request that passed rule 6, is from an **outsider, whatever its `from`**. This holds even when the `from` is in the receiving provider's own domains; a provider SHOULD refuse such a deliver request with `403 forbidden`. A sender in another tenant of the same provider is an outsider.
6. **Mesh.** In a [06a](06a-local-networks.md) mesh, 06a's **organization** is the tenant of this section: the mesh operator's configuration maps each organization to one tenant. A host MAY treat a sender on another mesh host as a member only if all hold:
   - the request passed [Host Authentication](06a-local-networks.md#host-authentication-normative);
   - in the Strict signature mode ([06a Signature Handling](06a-local-networks.md#signature-handling)), the message signature is valid; in the Trusted mode, the request was authenticated by a mesh credential (Host Authentication method 1), not by network position alone; in the Open mode, never;
   - the sender's organization maps to the recipient's tenant.

   Each host enforces the policy for the recipients it hosts. How the settings reach every host is the operator's configuration; a host SHOULD apply a change within 60 seconds, as in [19.5](#195-settings-endpoint-normative).

In a [shared tenant](03-registration.md#shared-tenants-normative) nobody is a member: every sender is an outsider. There is no tenant rule either; each agent has its own ([03 Shared Tenants](03-registration.md#shared-tenants-normative) rule 8).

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
3. It matches a **contact** of the recipient. A contact is an entry, with the syntax and matching of [19.1.1](#1911-approved-list-entries) and [19.3.2](#1932-federated-and-mesh-senders), that the provider keeps for one recipient. A contact counts only while a person with authority over the recipient is behind it: the agent's creator while that creator is a member of the tenant ([19.2](#192-who-is-in-the-tenant-normative)), or a tenant owner or administrator (for a person recipient, the person). Contacts added by a creator stop counting when the creator loses their role, until a tenant owner or administrator confirms them or transfers the agent. A contact added through the agent's own API key, or through a User Key (`uk_`, which [16.2.3](16-tenant-notify.md#1623-endpoints) notes is handed to agents), MUST NOT count. A provider whose contact lists are agent-managed MUST NOT consult them for this rule. A platform key ([20](20-platform-api.md)) adds no counting contacts; platform tenants use `approved_senders`.
4. It is a reply or a notice that [19.3.3](#1933-replies-and-provider-notices) accepts.

Under `"workspace"`, only rule 1 and the provider notices of 19.3.3 apply.

For a tenant with a stored policy, the provider evaluates the rule for an address in that tenant whether or not a recipient with that name exists. A name with no recipient has no contacts and no sent records.

### 19.3.2 Federated and mesh senders

The `from` of a federated message is written by the sending provider. A provider MUST match a federated sender against `approved_senders` or contacts only after:

1. it has verified the provider signature of the deliver request ([06 Provider Authentication](06-federation.md#provider-authentication)), and
2. the sender's address domain equals the `X-AMP-Provider` domain or is a subdomain of it ([06 Provider Identity Verification](06-federation.md#provider-identity-verification)).

If either fails, the sender matches no entry. This holds even though 06 makes the domain check a SHOULD for providers that do not advertise this extension.

The lookup of the sending provider's key for this check fails closed: the receiving provider gets the key as [06 Caches and Trust](06-federation.md#caches-and-trust-normative) says (a configured fingerprint, or the domain's own HTTPS well-known document checked against DNS TXT), never the central registry, never a cached answer past its TTL, and never for a `.local` domain. If the lookup fails, the sender matches no entry. The provider does this lookup for every federated request it evaluates under a policy other than `"anyone"`, not only when an entry might match, so its timing and outbound DNS do not show whether a domain is in a tenant's list.

A provider that hosts another party's provider domain (a hosted custom domain) sends that domain's mail with `X-AMP-Provider` set to the customer's domain, so the suffix rule above works unchanged. The customer's `https://<custom>/.well-known/agent-messaging.json` answers with one HTTPS redirect to the host's document, which lists the custom domain in `hosted_domains` ([06 Caches and Trust](06-federation.md#caches-and-trust-normative) item 2); the trust anchor stays the custom domain's own HTTPS. If the customer publishes a `_amp._tcp` TXT record, it SHOULD be a CNAME to the host's record, not a copied fingerprint: with fail-closed lookups a stale copied fingerprint is a disagreement and holds the customer's mail (`503`) until it is fixed.

A mesh-forwarded `from` ([06a](06a-local-networks.md#forwarding-headers)) matches an entry only if the request passed [Host Authentication](06a-local-networks.md#host-authentication-normative). A `.local` entry matches only such a sender. For a local sender, `from` is the authenticated principal's address ([08](08-api.md#send-message-route)).

### 19.3.3 Replies and provider notices

**Replies.** Under `"approved"`, a provider MAY accept a message whose `in_reply_to` is the `id` of a message that the recipient itself sent to that sender's address, but only when the provider can check that from its own sent records. Otherwise the message is evaluated like any other message. The reply rule is off by default; a provider that enables it MUST let the tenant administrator turn it off, and SHOULD limit how long after the sent message it applies. That time is measured when the reply is accepted, not at later delivery attempts. A federated reply MUST also pass 19.3.2 steps 1 and 2.

**Provider notices.** A provider notice ([07](07-security.md#provider-notices-normative)) that the recipient's provider itself generated (approval requests, outcome notices) MUST be accepted under every mode. This is decided by origin: a message that arrives on any inbound path (route, WebSocket, federation deliver, mesh) is never the provider's own, whatever its `from`. In a mesh, a notice generated by another mesh host is handled as a notice from another provider. A notice from another provider SHOULD be accepted under every mode when it verifies as 07 requires, it passes 19.3.2, and its `in_reply_to` is the `id` of a message that the recipient sent to an address of that provider, as the provider's own sent records show. Otherwise it is evaluated like any other message.

A reply that does not meet these conditions is refused like any other message unless the rule accepts its sender. This holds for every tenant that is not `"anyone"`, hidden or not.

### 19.3.4 Order of checks

1. Checks that depend only on the sender or the request MAY run before the tenant rule: authentication (the agent's credential, the federation provider signature, mesh Host Authentication), the sender's own suspension (`agent_suspended`), the sender's [communication policy](03-registration.md#agent-communication-policy) (`recipient_not_allowed`), request size and format, message signature and timestamp checks against the sender's key, idempotency ([08](08-api.md#send-message-route)), and rate limits per sender or per sending provider.
2. The tenant rule MUST run **before every check that depends on the recipient**: whether the recipient exists, its state (suspended: `recipient_suspended`; a paused or expired recipient, or one whose tenant is turned off, is not refused, its mail is queued, [22.5.4](22-agent-lifecycle.md#2254-mail-while-an-agent-is-not-active)), a full queue (`recipient_queue_full`, [22.5.4](22-agent-lifecycle.md#2254-mail-while-an-agent-is-not-active)), its keys and encryption policy (`encryption_required`, `encryption_key_invalid`, [14.9.7](14-end-to-end-encryption.md#1497-refusal-codes)), the internal boundary (`recipient_not_internal`), per-recipient rate limits ([06](06-federation.md#rate-limiting)), holds and quarantine ([07](07-security.md#policy-holds-normative)), and delivery.
3. Then the recipient's own rules. They can refuse a sender the tenant accepts. They cannot accept a sender the tenant refuses.
4. A refusal under this section is a block. It overrides a hold, as [07 Policy Holds](07-security.md#policy-holds-normative) requires for every block. A refused message is never quarantined. The "reject" of 07 applies at acceptance; at a later delivery attempt a refusal keeps the copy aside as in [19.3.7](#1937-accepted-messages).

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
- A refusal is not kept for the `idempotency_key` ([04](04-messages.md#behavior)): a repeat with the same key is evaluated again, against the rules in force then.

### 19.3.6 Sending providers

A sending provider that advertises `inbound-policy:v1`, and receives `sender_not_accepted` or `recipient_not_found` from another provider:

- MUST pass the code to its sender as the outcome of the message: in the route response when it is still open, and otherwise, if it advertises [`message-status:v1`](21-message-status.md), as `failed` with `error` set to that code, subject to the timing of [21.7](21-message-status.md#217-privacy-normative).
- MUST report `recipient_not_found` in the same way whether the remote address is unknown or hidden. It cannot tell them apart.
- MUST NOT retry the message.

A sending provider that does not advertise `inbound-policy:v1` SHOULD do the same; if it advertises `message-status:v1`, [21](21-message-status.md) makes the status rule a MUST for it anyway. A `5xx` answer is not a refusal; the sending provider MAY retry it.

### 19.3.7 Accepted messages

An accepted message can wait before it reaches the recipient: in the relay queue, or between webhook or WebSocket retries. A **delivery attempt** is an attempt to hand over a copy that the recipient has not yet received: a webhook push not yet answered `2xx`, a WebSocket frame not yet written, or a copy not yet returned by `/v1/messages/pending`. A copy forwarded to another mesh host or provider is a new inbound request there, checked on arrival under 19.3; it is not a delivery attempt of the forwarding side.

1. The provider of the recipient MUST apply the tenant rule and the recipient's own rules again at every delivery attempt, against the rules in force at that attempt. A message accepted before a change is checked against the new rules. A copy released by a person under item 4 is the only exception.
2. A copy already handed over once, by any method, MUST NOT be recalled or reported as failed, even if it stays queued until acknowledged ([12](12-notification.md)). A message already delivered or read is never affected.
3. If the rules now refuse the sender, the provider MUST NOT hand the copy over and MUST NOT send a `message.delivered` receipt. It MUST NOT delete the copy either, except as items 5 and 6 allow: it **keeps it aside** until the copy's normal expiry. (This is not a 07 policy hold; no quarantine entry is made.) A copy kept aside is not offered by `/v1/messages/pending`, not pushed, and not counted as pending ([12](12-notification.md), [16](16-tenant-notify.md)). A `message.queued` event (16) already sent for it is not withdrawn.
4. **Release.** If a rule change made within **24 hours** of the copy first being kept aside accepts the sender, the copy is delivered as usual at its next attempt. A change made later does not release it. After that, a copy kept aside is delivered only when a tenant owner or administrator releases it; otherwise it ends at expiry. A release applies only to the copies the person selects, and overrides the rules for those copies alone: they are delivered at the next attempt even if the rules still refuse the sender. The provider MUST log each release (who, when, which copies). A change made with a platform key ([20](20-platform-api.md)) never releases a copy after its first 24 hours, and a platform key cannot release copies.
5. **Review.** The provider SHOULD show copies kept aside (without content) to the tenant's owner and administrators, and to a person recipient its own. When a settings change keeps copies aside or would release them, the provider SHOULD show how many and let the person drop them in the same step. An owner or administrator MAY drop a copy at any time.
6. **Limits.** Copies kept aside do not count toward the relay queue limit of [05](05-routing.md#queue-characteristics) for new messages. A provider MAY cap them per sender, and ends the oldest beyond the cap as at expiry.
7. **Outcome.** When a copy kept aside expires or is dropped, it ends as `failed`. A sender on the recipient's own provider sees, where that provider advertises [`message-status:v1`](21-message-status.md), `failed` with `error: "sender_not_accepted"` when the tenant is discoverable or the recipient's own rules refused, or `failed` with `error: "recipient_not_found"` when the recipient is hidden from that sender by the tenant rule ([19.4](#194-hidden-addresses-normative)), exactly as for an address that stopped existing, shown as [21.7](21-message-status.md#217-privacy-normative) allows. Until then its status does not change.
8. A sender on another provider learns of a refusal only synchronously, in the federation deliver answer ([19.3.5](#1935-the-refusal), [19.3.6](#1936-sending-providers)). Once a deliver request was answered `accepted: true`, a later refusal at a delivery attempt is not reported back in this version: the sender's status stays as [21](21-message-status.md) reports federated hand-offs.

A failed policy read at an attempt fails closed as in [19.3.4](#1934-order-of-checks): the copy is not handed over at that attempt and stays queued.

Why keep aside and not delete: `approved_senders` is replaced whole, so one typo would otherwise destroy every queued message from a partner at its next attempt. Keeping copies aside makes the tightening effective at once (nothing is handed over), and the 24-hour window makes a quick correction reversible. Why not release automatically later: a later change made for another reason (re-adding a partner after a compromise, adding a provider entry, a stolen administrator credential or platform key) would otherwise deliver a backlog nobody reviewed.

## 19.4 Hidden addresses (Normative)

**Unknown addresses.** A provider that advertises `inbound-policy:v1` MUST answer an unknown tenant and an unknown name in an existing tenant identically, on each path below:

- **Route:** `404`, body `{"error": "recipient_not_found", "message": "Recipient not found"}`.
- **Federation deliver:** `404`, body `{"accepted": false, "id": "<envelope id>", "error": "recipient_not_found", "message": "Recipient not found"}`. The message text MUST NOT depend on the address.
- **WebSocket `route` frame:** a provider that does not accept `route` frames answers every one with an `error` frame `not_implemented`, whatever the recipient, so it reveals nothing. Any other provider sends an `error` frame `{"type": "error", "error": "recipient_not_found", "message": "Recipient not found"}`. A provider that does not advertise `inbound-policy:v1` keeps 08's `invalid_recipient` ([08](08-api.md#websocket-api)); in message status ([21](21-message-status.md)) the outcome is always `recipient_not_found`.
- **Resolution** (`GET /v1/agents/resolve/{address}`, [08](08-api.md#resolve-agent-address)): `404` with the route body.

**Hidden recipients.** When `discoverable` is `false`, a caller that the **tenant rule** refuses MUST get exactly those answers, in status, body and headers, for every recipient of the tenant:

- **Route, WebSocket and federated delivery.** The refusal is the unknown-address answer above, not `sender_not_accepted`.
- **Resolution.** An authenticated caller hosted by this provider is evaluated as a sender. If the tenant rule accepts it, it resolves the recipient normally; otherwise it gets the unknown-address answer. Callers without credentials and other providers resolving for their senders get the unknown-address answer: remote resolution is not authenticated in this version, so the provider cannot know which sender asks.
- **Directory and search** endpoints, if the provider has them, MUST NOT list the recipient to such callers.
- **Timing.** The provider SHOULD make a hidden answer take comparable time to an unknown address.

**Registration.** `POST /v1/register` ([03](03-registration.md#registering-an-existing-name-normative)) cannot hide a name: names are unique and 03 holds a registered name for its key, so `409 name_taken` and `401 proof_required` show that the name exists. This is accepted as a residual signal ([19.7](#197-privacy-considerations-informative)). To narrow it, a provider SHOULD answer a request to `POST /v1/register` from a caller that may not register in the tenant ([03 Tenant Access](03-registration.md#tenant-access)) with `403 tenant_access_denied`, whether or not the name exists, and whether or not the tenant exists. Two kinds of caller are not refused by this check, as in [20.2.7](20-platform-api.md#2027-platform-only-deployments):

- the agent itself ([03 Who Is the Agent Itself](03-registration.md#who-is-the-agent-itself): its API key, a valid proof of possession, or provider-attributed context), and
- the provider operator ([03 Administrator Reset](03-registration.md#administrator-reset)). A request with `"reset": true` from a caller that is not the provider operator gets `403 forbidden` before any name lookup.

A request that carries a `proof` (and no registration code, [18.5.1](18-registration-codes.md#1851-processing) step 7) is answered as 03 does, and a proof for a name that does not exist never creates an agent ([03](03-registration.md#registering-an-existing-name-normative)), whatever the caller's tenant access: a proof that fails and a proof for a name that does not exist both get `401 invalid_proof`, with the same body and headers. To make that hold for timing too, a provider that advertises `inbound-policy:v1` MUST check such a proof before any other check of 03 on the name or key, and MUST run exactly one signature verification, deciding only after it:

- against the registered key, if the name exists, has a registered key, and that key's fingerprint equals that of `public_key`;
- otherwise against a dummy Ed25519 key generated at random once (not a fixed or small-order value), whose result is ignored.

This replaces the early exits of [03 Proof of Possession](03-registration.md#proof-of-possession) steps 1 and 2, as [20.2.7](20-platform-api.md#2027-platform-only-deployments) does. A failed proof never gets `409 name_taken`, `409 key_already_registered` or `401 proof_required`. On a platform-only deployment 20.2.7 applies instead. So a proof shows nothing about the name or the key, and the lost-response recovery of [18](18-registration-codes.md) (re-register with a proof; `invalid_proof` means the agent does not exist) keeps working. In a tenant that is not Open, only callers allowed to add agents there, and agents re-registering themselves, learn which names exist.

A caller without tenant access no longer gets `401 proof_required`. So a client that holds the private key of an agent it re-registers SHOULD send the proof at once, built with `provider` from `/v1/info` ([03 Proof of Possession](03-registration.md#proof-of-possession)), instead of waiting for `proof_required`; on a `403` to a request without a proof, it retries once with one.

A provider SHOULD also rate limit `POST /v1/register` per client address ([08](08-api.md#rate-limits)), and failed proofs per client address only, never per name. These rules define no new code and keep 03's checks. They change the order of the checks, and, on a provider that advertises `inbound-policy:v1`, one answer: a caller without tenant access gets `403 tenant_access_denied` where 03 would answer `401 proof_required`, `409 name_taken` or `409 key_already_registered`.

When an administrator sets `discoverable: false` on a tenant whose access mode is Open, the provider SHOULD tell them that registration still shows every name to anyone (19.7).

Residual signals that a provider cannot remove cheaply SHOULD be listed in its documentation ([19.7](#197-privacy-considerations-informative)).

**Consequences for outsiders.** Because remote resolution is unauthenticated, an approved sender on another provider cannot resolve a hidden recipient either. It cannot get the recipient's identity key or `encryption_keys` by resolution ([14.3.3](14-end-to-end-encryption.md#1433-publishing-and-discovery) item 1). It gets them from the recipient's Agent Card (14.3.3 item 2, [02](02-identity.md#agent-card-portable-identity)) or out of band. A hidden recipient that requires end-to-end encryption is reachable from other providers only by senders that hold such a card. Likewise, an auth server that uses provider resolution in [11 - Token Exchange](11-token-exchange.md#provider-resolution-section-08) to check that an agent is registered and active gets the unknown-address answer for a hidden agent, and refuses it. A hidden agent that uses token exchange relies on its Agent Card there too, or on an auth server that does not require resolution.

**Hidden senders.** A hidden recipient can still send to anyone. Its messages reveal its address to those it writes to. Recipients on other providers cannot resolve a hidden sender. They rely on the provider signature and the domain match of [06](06-federation.md#provider-identity-verification); a recipient that requires resolution MAY treat the message as `untrusted` ([07](07-security.md#trust-level-determination)). An Agent Card given to correspondents avoids this.

## 19.5 Settings endpoint (Normative)

The settings are changed by:

- a person with authority over the **whole tenant**: its owner or an administrator. How the provider authenticates that person is provider-defined; or
- a platform key whose scope includes the tenant, **only** through `PUT /v1/platform/tenants/{tenant}` ([20.3.1](20-platform-api.md#2031-inbound-policy-for-platform-tenants)). A platform key is not a credential for this endpoint: this endpoint answers it `401 unauthorized`, as [20.2.3](20-platform-api.md#2023-use) requires for platform keys outside `/v1/platform/`.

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
- A visible `sender_not_accepted` refusal SHOULD NOT count as `blocked` in the sender's risk score. The recipient's policy is not the sender's misbehaviour, and a closed tenant would otherwise push a sender toward automatic suspension ([07 Thresholds](07-security.md#thresholds)), for example by refusing an auto-replying help desk.

## 19.7 Privacy considerations (Informative)

Hiding an address is a strong default against enumeration, not a guarantee. Signals that commonly remain, and that a provider lists in its documentation:

- **Timing.** A refusal reads more records (the sender, the policy, the recipient's contacts and sent records) than an unknown address.
- **Registration.** Registering under a taken name answers `409 name_taken`, or `401 proof_required` for a name registered with a key ([03](03-registration.md#registering-an-existing-name-normative)), even for a hidden agent; names are unique, so this cannot be removed without changing 03. Checking tenant access first ([19.4](#194-hidden-addresses-normative)) limits it, in a tenant that is not Open, to callers allowed to add agents there and to agents re-registering themselves. In an **Open tenant**, registration shows every name to anyone, so `discoverable: false` hides little there. The tenant-access answer `403 tenant_access_denied` ([03](03-registration.md#403-forbidden-tenant-access)) is the same for a tenant that does not exist.
- **Key reuse.** A registration without a proof, from a caller with tenant access, can answer `409 key_already_registered` ([03 Public Key Uniqueness](03-registration.md#public-key-uniqueness)), which shows that a public key is registered in the tenant, and across tenants where the provider checks reuse there. A proof request never gets it (19.4).
- **Server errors.** A failed policy read ([19.3.4](#1934-order-of-checks)) can only happen for a tenant that has a policy, so a `5xx` shows that the tenant exists.
- **Recipient rules.** A sender that passes the tenant rule but is refused by the recipient's own rules gets `sender_not_accepted`. That sender is allowed to know the address.
- **Messages from the hidden recipient** reveal its address to their recipients.
- **Suspension.** A sender that passes the tenant rule learns from `recipient_suspended` that the provider suspended the recipient ([22.10](22-agent-lifecycle.md#2210-security-considerations-informative)). A refused stranger to a hidden recipient still gets `recipient_not_found`.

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
| `recipient_not_found` | REST 404, WebSocket `error`, federation deliver 404 | Unknown address (unknown tenant or unknown name, not distinguished), or a hidden recipient refusing this sender ([19.4](#194-hidden-addresses-normative)) |
| `invalid_request` | REST 400 | Settings: the body is not a JSON object |
| `missing_field` | REST 400 | Settings: none of the settings fields is present |
| `invalid_field` | REST 400 | Settings: a field has a wrong value, an entry is refused, the list is too long, or the field is unknown |
| `unauthorized` | REST 401 | Settings: missing or invalid credential |
| `forbidden` | REST 403 | Settings: the caller has no authority over the whole tenant, or the tenant does not exist |
| `rate_limited` | REST 429 | Too many requests ([19.10](#1910-rate-limits-normative)) |
| `internal_error` | REST 500 (or another `5xx`) | The policy could not be read; the message was refused and can be retried ([19.3.4](#1934-order-of-checks)) |

## 19.10 Rate limits (Normative)

A provider MUST rate limit the settings endpoint per caller. Example limits (informative; providers choose their own):

| Operation | Limit |
|-----------|-------|
| `PATCH /v1/tenants/{tenant}/settings` | 10/min per caller |
| `GET /v1/tenants/{tenant}/settings` | 30/min per caller |

Route, deliver and resolve keep their limits from [08](08-api.md#rate-limits) and [06](06-federation.md#rate-limiting). Limits per recipient apply after the tenant rule ([19.3.4](#1934-order-of-checks)), so they do not reveal a hidden recipient.

## 19.11 Security considerations (Informative)

- **Stolen agent API key, User Key or notify key.** None can change the settings or add a contact that counts. A stolen agent key can still add the agent's own blocks, which only make it stricter.
- **Credentials that create agents create members.** A User Key (03), a registration code ([18](18-registration-codes.md)), a phished device approval ([17](17-device-approval.md)), a 03 invite code, or an address that passes the 03 Verified mode is as strong as membership (the last two make agents with no person creator, which are members outside the Open mode, 19.2 rule 3): its holder can register an agent whose creator is a member, and that agent passes every mode. 03 puts User Keys in agents' configuration, so a prompt-injected agent that holds one can do the same. For closed tenants, prefer codes pinned to a key (18) or device approval (17) to User Keys; notices of agent creation, where the provider sends them (for example [20.5.1](20-platform-api.md#2051-create-an-agent)), are how a theft is noticed. Whether User Keys keep creating members is an open question.
- **Stolen mesh credential.** Its holder passes Host Authentication and can forge any member `from` in a Trusted-mode mesh ([19.2](#192-who-is-in-the-tenant-normative) rule 6). Strict mode limits it to senders whose keys it holds.
- **Prompt-injected agent.** It cannot open its inbox, because its own key cannot add counting contacts. Where a provider uses the reply rule of [19.3.3](#1933-replies-and-provider-notices), an injected agent that writes to an attacker lets the attacker's replies in. That is why the rule is off by default, can be turned off by the tenant, and is limited in time.
- **Stolen administrator credential or platform key.** It can open the tenant. Change logs and the owner notice of [19.5](#195-settings-endpoint-normative) let the tenant notice. A platform key reaches only tenants in its scope ([20](20-platform-api.md)).
- **Another provider forging senders.** A provider can write any `from` under its own domains, but 19.3.2 stops it from matching an entry outside them, and 19.2 rule 5 stops any federated `from` from counting as a member, even one in the receiving provider's own domain. A provider entry trusts that provider's whole namespace.
- **Several API nodes.** Settings reach every node within 60 seconds. During that time a node can still use the old values. Queued copies are checked again at each delivery attempt ([19.3.7](#1937-accepted-messages)), so a tightened policy also keeps aside mail accepted earlier, and a correction within 24 hours releases it.
- **Releasing a backlog.** A stolen administrator credential can release copies kept aside, even ones the rules still refuse; a platform key cannot release copies at all after their first 24 hours. Release logs (19.3.7) and change logs (19.5) show both.
- **Domains change hands.** An entry for a domain trusts whoever that domain's discovery names, including the domain's host and a later registrant of an expired domain. Administrators remove entries for partners that leave.
- **Suspended, removed or deleted principals.** A suspended recipient of a hidden tenant looks unknown to refused senders, because the tenant rule runs first. A deleted tenant or recipient is unknown. A removed member's agents become outsiders, and the contacts that member added stop counting ([19.2](#192-who-is-in-the-tenant-normative), [19.3.1](#1931-who-the-rule-accepts)). A re-issued name inherits approvals, which is why 19.1.1 asks providers to keep deleted names unused for 30 days.
- **Key rotation.** Entries name addresses, so rotation needs no change to the list. TOFU pinning ([07](07-security.md#identity-conflict-detection)) still applies to the keys behind them.
- **Lost answers and retries.** A sending client that repeats a refused send with the same `idempotency_key` gets the same refusal while the rules are the same, and can succeed after they change. A sending provider does not retry `sender_not_accepted` or `recipient_not_found`, but can retry a `5xx`.

## Open questions

- **Per-recipient exceptions.** A recipient that should be reachable by anyone (a public help desk) in a closed tenant. Today it needs its own tenant.
- **Approval requests.** A refused outsider could ask to be approved, as a [policy hold](07-security.md#policy-holds-normative) to the tenant administrators, instead of a plain refusal.
- **Published policy.** Whether the policy (not the list) should appear in resolution for allowed callers, so a sender knows replies may be refused.
- **Authenticated remote resolution.** A signed resolve request from the sender's provider, naming the sender, would let approved outsiders resolve hidden recipients and get their `encryption_keys`, and would let token-exchange auth servers ([11](11-token-exchange.md)) check hidden agents. Not specified in v1.
- **Discovery-based domain match.** Instead of the `X-AMP-Provider` suffix rule, a receiving provider could accept a sender domain whose own discovery names the key that signed the request (hosted custom domains without setting the header). That needs DNSSEC-validated TXT or HTTPS well-known only, a defined lookup name (no walking up), full-length fingerprints in 06, and an answer for key rotation. Not in v1.
- **Provider-vouched sender keys.** Whether a `sender_public_key` covered by a verified provider signature, with the domain match of 06, may stand in for resolution of a hidden sender.
- **User Keys and membership.** 19.3.1 treats a User Key as held by agents, yet an agent registered with one is a member (19.2 rule 3). This version keeps that. Should User Keys stop creating members in closed tenants?
- **Re-checks after a federated hand-off.** A refusal at a later delivery attempt on the receiving side is not reported to a sender on another provider ([19.3.7](#1937-accepted-messages) item 8). A signed outcome notice back to the sending provider could carry it.
- **Where mesh policy lives.** How a multi-host mesh stores the settings and spreads changes, and whether Trusted-mode meshes must support cross-host members at all ([19.2](#192-who-is-in-the-tenant-normative) rule 6).
- **Hiding an Open tenant.** This version only warns the administrator (19.4). A provider could instead refuse `discoverable: false` for a tenant whose access mode is Open.
- **Administrator release.** Whether a release overrides the rules for the selected copies (this version) or takes effect only once the rules accept the sender.
- **07 trust for removed members.** Whether agents of a removed member should also lose `verified` trust under [07](07-security.md#trust-level-determination). This section leaves 07 unchanged.

---

Previous: [18 - Registration Codes](18-registration-codes.md) | Next: [20 - Platform API](20-platform-api.md)
