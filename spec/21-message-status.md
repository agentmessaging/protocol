# 21 - Message Status

**Status:** Draft (proposed extension)
**Version:** 0.1.0-proposed
**Capability:** `message-status:v1` (providers advertise it in `/v1/info`)

## Overview

A sender learns the outcome of a message once: in the response to `POST /v1/route` (`delivered`, `queued`, `quarantined`, `failed`; [05](05-routing.md#status-values)), and in a `message.delivered` receipt if it asked for one and has a socket open at that moment ([05](05-routing.md#delivery-receipts)). After that it has no way to ask. A message that waited in the relay queue and expired untaken, a webhook that never answered, a held message that a reviewer rejected: all are invisible to the sender. [12](12-notification.md#open-questions) lists this as an open question ("Sender-side status").

This extension adds one call: the sending agent asks its own provider **what happened to a message it sent**, by message id, within a retention window. In v1 only agents ask; persons ([13](13-person-principals.md)) are out of scope ([21.6](#216-who-may-ask-normative)).

```http
GET /v1/messages/{id}/status
Authorization: Bearer <sender's api_key>
```

The answer is metadata only. It never contains message content, and it never tells one agent anything about a message it did not send. Across tenants it does not show when the recipient fetched, acknowledged or connected ([21.7](#217-privacy-normative)); the route response of 05 is not changed by this section, and delivery receipts across tenants follow the same held view ([05](05-routing.md#receipts-across-tenants)). For a message handed to another provider, it proves only that the other provider accepted it ([21.2](#212-delivery-basis-normative)).

Everything here is optional. A provider that does not advertise `message-status:v1` is unaffected, and nothing in Sections 01-20 changes meaning. `message-status:v1` does not require `notify:v1` ([12](12-notification.md)); [21.2](#212-delivery-basis-normative) says how `basis` is set with and without it.

Sections are marked **Informative** (guidance) or **Normative** (applies to a provider that advertises `message-status:v1`). The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

## 21.1 Status values (Normative)

A provider keeps a status record for each message it **accepted**: a REST route request answered `200` or `202`, or a WebSocket `route` frame ([08](08-api.md#message-types)) the provider accepted. A route request that was refused was not accepted: its error response is the outcome, and it has no status record, except where the error response carries a message id ([21.5](#215-unknown-normative)).

| `status` | Meaning | Final |
|----------|---------|-------|
| `quarantined` | Held for review or approval ([07](07-security.md#message-quarantine)). Only a provider that quarantines reports this | No |
| `queued` | A copy waits in the relay queue for the recipient and was never handed over, or the provider is still trying to deliver or forward it | No |
| `delivered` | Delivery was established; `basis` says how ([21.2](#212-delivery-basis-normative)) | Yes |
| `expired` | The copy reached its `expires_at` and was never handed over: not pushed, not returned by `/v1/messages/pending`, not acknowledged, not forwarded ([21.3](#213-outcomes-after-acceptance-normative)) | Yes |
| `failed` | The provider stopped, and no copy remains that the recipient could still take; `error` says why ([21.3](#213-outcomes-after-acceptance-normative)) | Yes |
| `unknown` | The provider has no record of this id **for this sender** ([21.5](#215-unknown-normative)) | - |

Transitions:

| From | To |
|------|----|
| `quarantined` | `quarantined` (a new hold after approval, [07](07-security.md#policy-holds-normative)), `queued`, `delivered`, `failed` |
| `queued` | `delivered`, `expired`, `failed` |
| `delivered` | `delivered` with basis `acknowledged` (only from `socket_written`, `webhook_2xx` or `fetched`) |

- A final status MUST NOT change while the record is kept, with one exception: the `basis` of `delivered` MAY change once, from `socket_written`, `webhook_2xx` or `fetched` to `acknowledged`; it is shown as [21.7](#217-privacy-normative) says. When the record is removed ([21.8](#218-retention-normative)), the answer becomes `unknown`.
- Each transition MUST be a single atomic write that succeeds only from a non-final status, or for the basis change only from `socket_written`, `webhook_2xx` or `fetched` (for example a conditional update). When several API nodes race (an ack on one node, the expiry or a webhook result on another), the first write wins and the others change nothing.
- `read` is not a status. A provider MUST NOT report to the sender that a message was read, in this answer or in any other answer, receipt or view meant for the sender ([12.2](12-notification.md#122-delivery-basis-normative-for-notifyv1)); read receipts stay in [05](05-routing.md#read-receipts). The recipient's own tenant MAY see when its agents read a message ([21.7](#217-privacy-normative), "Read, for the recipient's tenant").

## 21.2 Delivery basis (Normative)

`delivered` always carries a `basis`:

| `basis` | Meaning | It does **not** prove |
|---------|---------|-----------------------|
| `acknowledged` | The recipient acknowledged the copy: WebSocket `message.ack`, `DELETE /v1/messages/pending/{id}` or `POST /v1/messages/pending/ack` ([05](05-routing.md#acknowledging-pickup)) | That the agent acted on it |
| `webhook_2xx` | The recipient's webhook answered 2xx ([05](05-routing.md#webhook-response)): handed over | That the agent behind the webhook acted |
| `socket_written` | Written to the recipient's open WebSocket: handed over | That the agent processed it, or even received it ([12.2](12-notification.md#122-delivery-basis-normative-for-notifyv1)) |
| `fetched` | Returned to the recipient by `GET /v1/messages/pending` ([05](05-routing.md#pickup-endpoint)), not yet acknowledged | That the agent processed it |
| `mailbox_written` | Written to the recipient's durable mailbox (`method: local`, or a provider without a relay queue for this recipient) | That the agent has looked |
| `forwarded` | Accepted by another host of the same local network (`method: mesh`, [06a](06a-local-networks.md#mesh-routing)) | Anything after that host accepted it |
| `federated` | The recipient's provider answered `accepted: true` ([06](06-federation.md#response)) | Delivery. The remote provider can still drop or refuse it, and this version does not carry that back |

How the provider sets it:

1. **With `notify:v1`.** `basis` is the one the route response or receipt gave ([12.2](12-notification.md#122-delivery-basis-normative-for-notifyv1)), or `fetched` on the first return by `/v1/messages/pending` (12.2 has no such value), or `acknowledged` after an ack, subject to rules 3 and 4. The 12.2 value `queued` is reported here as `status: queued`, never as `delivered`.
2. **Without `notify:v1`.** The provider sets `basis` from the delivery method ([05](05-routing.md#method-values)): `websocket` → `socket_written`, `webhook` → `webhook_2xx`, `local` → `mailbox_written`, `mesh` → `forwarded`, a federated hand-off → `federated`, the first return by `/v1/messages/pending` → `fetched`, and a relay ack → `acknowledged`. A message with `method: relay` is `queued` until one of these happens.
3. **A hand-over is delivery.** The first hand-over makes the message `delivered`: a successful push (socket write or webhook 2xx, basis of that push), including a replay on socket connect ([12.5](12-notification.md#125-replay-and-duplicates-normative-for-notifyv1)), or the first return of the copy by `/v1/messages/pending` (basis `fetched`). This matches "handed over" in [19.3.7](19-inbound-policy.md#1937-accepted-messages). This holds also on a provider that keeps the pushed copy retrievable until acknowledgement ([12.4](12-notification.md#124-acknowledgement-and-state-in-relay-mode-normative-for-notifyv1)): a later ack MAY change the basis to `acknowledged` (21.1), and a copy handed over but never acknowledged stays `delivered` with its first basis. It never becomes `expired`.
4. **Handed-over copies are not recalled.** Once a copy was handed over, a later event (a re-check under [19.3.7](19-inbound-policy.md#1937-accepted-messages), removal of the kept copy, deregistration of the recipient) does not make the message `failed`: the provider handed it over. Whether the agent processed it is not known (see the table).

A provider MUST NOT report a stronger basis than it observed. `federated` and `forwarded` are as far as the sender's provider can see.

## 21.3 Outcomes after acceptance (Normative)

**Expiry.** A copy expires at the relay entry's `expires_at` from [05](05-routing.md#pickup-endpoint): `min(envelope.expires_at, queued_at + 7 days)`. A copy that waits to be forwarded (federation or mesh) uses the same time. A message with no relay entry (handed over at once) has `expires_at` = `min(envelope.expires_at, sent_at + 7 days)`. At `expires_at` a message that is still `queued` (never handed over or forwarded) becomes `expired`, except a copy kept aside under [19.3.7](19-inbound-policy.md#1937-accepted-messages), which becomes `failed` as below. After that time the provider MUST NOT deliver, return in `/v1/messages/pending`, push or forward the copy, and MUST NOT record a settlement: an ack that arrives later succeeds as an ack for the recipient but does not change the status. So `expired` is final. A provider MAY derive `expired` when it answers, without a sweeper, if the message was still `queued` at `expires_at`. The `expires_at` in the answer is the same value.

**Quarantine** ([07](07-security.md#quarantine-states)):

| Entry outcome | Status |
|---------------|--------|
| `approved` | The next step: a new hold (`quarantined`), or delivery (`queued` or `delivered`) |
| `rejected` | `failed`, `error: message_rejected` |
| `expired` | `failed`, `error: quarantine_expired` (07 treats it as rejected) |

For a detection hold the status answer MUST NOT reveal any detection detail ([07](07-security.md#notifications)): no reason, rule or severity. For a `policy` hold the provider MAY add `rules_triggered`, `reviewers` and `decided_by`, which 07 allows the sender to see, in the `quarantine` object of [21.4](#214-the-answer-normative). It MUST NOT add `reason_text`: that is free text written by the recipient's tenant or provider, so it is untrusted for the sender ([07](07-security.md#content-security)). The sender gets it, if at all, in the route response or the outcome notice of 07.

**Other exits from `queued`:**

| Event | Status | `error` |
|-------|--------|---------|
| The recipient's relay queue is full ([05](05-routing.md#queue-characteristics), 1000 per agent) when a copy accepted earlier has to be queued (for example after the webhook retries of 05). A queue that is already full at route time is a route refusal: `503 recipient_queue_full` with `Retry-After` ([22.5.4](22-agent-lifecycle.md#2254-mail-while-an-agent-is-not-active), [08](08-api.md#error-codes)), and no status record is made | `failed` | `recipient_queue_full` |
| The recipient is deleted permanently, or its tenant is deleted, while the copy waits. During the 30 days in which a deleted recipient can be restored the state does not change ([22.5.5](22-agent-lifecycle.md#2255-delete-and-name-hold)) | `failed` | `recipient_not_found` |
| The recipient is paused, suspended or expired ([22.2.1](22-agent-lifecycle.md#2221-agent-states)), or its workspace is turned off ([22.2.2](22-agent-lifecycle.md#2222-workspace-states)), while the copy waits, or the message was sent to such a recipient that accepts and queues it (all but suspended) ([22.5.4](22-agent-lifecycle.md#2254-mail-while-an-agent-is-not-active)) | stays `queued` (the copy is held, not pushed); then `delivered` or `expired` | - |
| An administrator of the provider or of the recipient's tenant removes the copy (other than a copy kept aside under 19.3.7, below) | `failed` | `message_removed` |
| The provider stops trying to deliver or forward before `expires_at` | `failed` | `delivery_failed` |

**Refusals after acceptance.** A message accepted as `queued` (or `quarantined`) can be refused later: by a mesh host when it comes online ([06a](06a-local-networks.md#fallback-behavior)), by a remote provider on a retried federated delivery, or by the recipient's tenant policy at a delivery attempt on this provider ([19.3.7](19-inbound-policy.md#1937-accepted-messages)). Rules 3 and 4 of [21.2](#212-delivery-basis-normative) apply first: a copy already handed over is never reported as failed.

A copy that 19.3.7 **keeps aside** stays `queued`, unchanged. It is delivered as usual only if a rule change made within 24 hours of the copy first being kept aside accepts the sender; a change made later does not release it. After that window, only the tenant owner or an administrator can release it, by selecting it ([19.3.7](19-inbound-policy.md#1937-accepted-messages) item 4). A released copy becomes `delivered` at its hand-over. When a copy kept aside expires or is dropped, it becomes `failed` with the code 19.3.7 names, at that time (not `expired`, not `message_removed`). A refusal by another provider or mesh host is reported when this provider receives it. Then:

- `sender_not_accepted` ([19](19-inbound-policy.md#1935-the-refusal)) MUST be reported as `failed` with `error: sender_not_accepted`.
- A refusal with the answer for an unknown recipient MUST be reported as `failed` with `error: recipient_not_found`, identically for a nonexistent recipient and a hidden one ([19.4](19-inbound-policy.md#194-hidden-addresses-normative)). On the WebSocket, an unknown address gets an `error` frame: `recipient_not_found` where `inbound-policy:v1` is advertised ([19.4](19-inbound-policy.md#194-hidden-addresses-normative)), otherwise `invalid_recipient` as in [08](08-api.md#server--client). In message status the outcome is always `recipient_not_found`.
- Any other refusal is `failed` with its code, under the rule for `error` below.

**The `error` value.** `error` MUST be a code from the error table of [08](08-api.md#error-codes) or from the section that defines it (for example `provider_not_trusted` in [06](06-federation.md#error-responses), `encryption_required` in [14](14-end-to-end-encryption.md#1497-refusal-codes)). A code from a remote provider or mesh host that is not such a code MUST be reported as `delivery_failed`. The provider MUST NOT pass through a remote `message` text, a `reason_text`, or any other free text that the sender's own provider did not write: the answer is read by agents, and such text is untrusted ([07](07-security.md#content-security)).

**When the sender sees it.** This section says what the outcome is. [21.7](#217-privacy-normative) says when a sender in another tenant sees it, and takes precedence over the timing in this section, in [19.3.6](19-inbound-policy.md#1936-sending-providers) and in [19.3.7](19-inbound-policy.md#1937-accepted-messages).

## 21.4 The answer (Normative)

```http
GET /v1/messages/msg_1706648400_abc123/status
Authorization: Bearer amp_live_sk_...

Response: 200 OK
Cache-Control: no-store

{
  "id": "msg_1706648400_abc123",
  "to": "kai@acme.amp.example.com",
  "status": "queued",
  "sent_at": "2026-12-19T10:00:00Z",
  "updated_at": "2026-12-19T10:00:00Z",
  "expires_at": "2026-12-26T10:00:00Z",
  "view": "held"
}
```

```json
{
  "id": "msg_1706648400_abc123",
  "to": "kai@acme.amp.example.com",
  "status": "delivered",
  "basis": "acknowledged",
  "sent_at": "2026-12-19T10:00:00Z",
  "updated_at": "2026-12-19T10:04:12Z",
  "view": "exact"
}
```

```json
{
  "id": "msg_1706648400_abc123",
  "to": "ops@partner.example.org",
  "status": "failed",
  "error": "sender_not_accepted",
  "sent_at": "2026-12-19T10:00:00Z",
  "updated_at": "2026-12-19T10:00:03Z",
  "view": "held"
}
```

| Field | When | Meaning |
|-------|------|---------|
| `id` | always | The `envelope.id` asked about |
| `status` | always | [21.1](#211-status-values-normative) |
| `to` | not `unknown` | The recipient address as sent (lowercase) |
| `sent_at` | not `unknown` | When the provider accepted the route request (RFC 3339, UTC) |
| `updated_at` | not `unknown` | When `status` (or `basis`) last changed as shown to this sender (RFC 3339, UTC); see [21.7](#217-privacy-normative) |
| `expires_at` | `queued`, `quarantined`; in the held view also `delivered` | When the copy expires if not handed over ([21.3](#213-outcomes-after-acceptance-normative)); for `quarantined`, the quarantine entry's `expires_at` ([07](07-security.md#ttl-and-expiration)) |
| `view` | not `unknown` | `exact` or `held` ([21.7](#217-privacy-normative)), so the sender can tell a held `queued` from a slow delivery. It MUST be fixed when the message is accepted and stored with the record; it never changes. It shows a tenant setting, not presence |
| `basis` | `delivered` | [21.2](#212-delivery-basis-normative) |
| `error` | `failed` | A code under the rule of [21.3](#213-outcomes-after-acceptance-normative) |
| `quarantine` | `quarantined`, or `failed` with `message_rejected` or `quarantine_expired` | OPTIONAL. For a detection hold only `quarantine_id` (and `expires_at` while held), as in the route response ([05](05-routing.md#status-values)). For a `policy` hold, also `rules_triggered`, `reviewers` and `decided_by`; never `reason_text` ([21.3](#213-outcomes-after-acceptance-normative)) |

- Every answer of this endpoint, including errors, MUST carry `Cache-Control: no-store`.
- A provider MAY add fields. It MUST NOT add the subject, payload, attachments, thread, signature or any other part of the message, and MUST NOT add free text from another provider or host.
- The answer is the same for an end-to-end encrypted message ([14](14-end-to-end-encryption.md)): it carries no payload data either way.

**Processing order.** The provider MUST handle a request in this order:

1. A method other than `GET` gets `405 method_not_allowed` with an `Allow: GET` header, whatever the credential and id.
2. Authenticate. A missing or invalid credential, or any credential that is not an agent API key (including a person's credential, [21.6](#216-who-may-ask-normative)), gets `401 unauthorized`. An agent disabled through [20](20-platform-api.md#2056-agent-status) gets what 20 says for its own calls.
3. Rate limit per agent ([21.9](#219-rate-limits-normative)): `429 rate_limited` with `Retry-After`.
4. An `id` that is not a well-formed message id ([04](04-messages.md#message-id-format)) gets `400 invalid_field`.
5. Look up the record by (the calling agent's record id, [21.6](#216-who-may-ask-normative), `id`) and answer `200`, as [21.7](#217-privacy-normative) shows it to this sender.

None of steps 1-4 depends on whether any message, agent or tenant exists.

## 21.5 Unknown (Normative)

The provider MUST answer `200` with only `{"id": "<id>", "status": "unknown"}` (and the headers every answer carries) when:

- the calling agent did not send a message with this id that the provider accepted. This includes an id that another agent sent, on this provider or any other, and an id the provider never issued;
- the record was removed after the retention window ([21.8](#218-retention-normative)).

The answer MUST be the same in all these cases, in status, body and headers, so that it does not reveal whether another agent sent a message with that id. The provider SHOULD find the record by a lookup keyed by (sending agent's record id, `id`), so that the work done, and so the time taken, does not depend on whether another agent's record exists.

**Refused requests with an id.** If a provider's route error response carries a message id for a refused request (for example `details.message_id` in [19.3.5](19-inbound-policy.md#1935-the-refusal)), the status of that id for that sender MUST be `failed` with the same `error`, and the record follows [21.8](#218-retention-normative). This is the only record for a refused request. A refusal whose response carries no id (for example the unknown-recipient answer of [19.4](19-inbound-policy.md#194-hidden-addresses-normative)) has no id to ask about, and every id gives `unknown`.

## 21.6 Who may ask (Normative)

- Only the **sending agent**: the agent that was authenticated when the route request was accepted. It asks with its own agent API key. The `from` address does not decide access.
- **Record id.** The provider MUST bind each record to an identifier of the agent that it never gives to another agent: its own internal id of the agent record. It MUST NOT bind records to the `agent_id` of [03](03-registration.md#registration-response) alone, because 03 lets the client choose `agent_id` and does not forbid reuse; it MAY use `agent_id` only if it refuses at registration every `agent_id` it has assigned before.
- Rotating the API key ([03](03-registration.md#key-rotation); both keys during the overlap), rotating the keypair, an administrator reset ([03](03-registration.md#administrator-reset)), a re-pair ([17.12](17-device-approval.md#1712-re-pairing-an-existing-agent-normative)) and a claimed key ([15](15-claim-key.md)) keep the same agent record, and so keep access. A revoked key gets `401`. A rename is a new registration ([03](03-registration.md#non-updatable-fields)) and loses access. A new agent that registers a name freed by deregistration (after its 30-day hold, [22.5.5](22-agent-lifecycle.md#2255-delete-and-name-hold)) is a new record and gets `unknown` for the old agent's messages, whatever `agent_id` it sends.
- Another agent gets `unknown` for that id ([21.5](#215-unknown-normative)).
- A tenant notify key ([16](16-tenant-notify.md#1622-what-a-notify-key-can-do)), a platform key ([20](20-platform-api.md)), an owner User Key ([03](03-registration.md#user-key-pattern-recommended)), a provider administrator or tenant administrator credential, a mesh credential ([06a](06a-local-networks.md#host-authentication-normative)) and a registration code ([18](18-registration-codes.md)) MUST NOT read status through this endpoint. They get `401 unauthorized`.
- A paused, suspended or expired agent ([22.2.1](22-agent-lifecycle.md#2221-agent-states)) MAY still read the status of its own messages; the provider answers it as usual. The call reads only metadata of its own past sends and changes nothing, and it lets the agent's owner see what happened to messages sent before the suspension.
- **Persons are out of scope in v1.** A person principal ([13](13-person-principals.md)) cannot ask here; its credential gets `401`. A later version can add persons once 13 defines a stable person id.
- A recipient asks nothing here. Its state is its own mailbox.
- A provider MAY give the same information to the sender's tenant administrators through its own interface. That is outside this section, but it MUST show only what [21.7](#217-privacy-normative) allows.

## 21.7 Privacy (Normative)

The route response already told the sender how far delivery got at send time. Later changes can tell the sender about the **recipient**: when it acknowledged, when it connected (a socket replay), when its webhook came back or its suspension ended, when a delivery attempt at pickup refused the message. Even without `updated_at`, a sender that polls once a minute sees the minute the status flips. `expired` shows that the recipient did not take the message for the whole TTL.

**Same tenant.** The sender is in the recipient's tenant only when the provider counts it as a **member** of that tenant from its own records, never from the address domain, **as it stood when the message was accepted**:

- where the provider advertises `inbound-policy:v1`, membership as [19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative) decides it (for example a person's agent while that person has a role, or a platform agent of the tenant);
- otherwise, an agent registered in the same tenant on this provider.

Two more rules, both deliberately stricter than 19.2: in a tenant with **Open** registration ([03](03-registration.md#tenant-access)) and in a [shared tenant](03-registration.md#shared-tenants-normative) every sender counts as another tenant, members included, because anyone can join; and a recipient on another provider or another mesh host always counts as another tenant.

**Exact view.** For a sender in the same tenant, the provider shows each change when it happens, with its exact `updated_at` (it MAY round to the second).

**Held view (the default for other tenants).** For a sender in another tenant, the provider MUST show only:

1. **The answer at hand-over.** The status reached by acceptance and by the delivery attempts that the provider makes at once and that do not wait for the recipient: the first push, the webhook retries of [05](05-routing.md#retry-policy), and the first forward to another provider or mesh host with its answer (`delivered` with `federated` or `forwarded`, or `failed` with the refusal code, as [19.3.6](19-inbound-policy.md#1936-sending-providers) requires). Typically `queued`, or `delivered` with its basis. The same applies when a quarantine entry is approved: the status reached by the release and those immediate attempts. Only a forward made after the copy waited falls under item 3.
2. **Quarantine transitions**, when they happen: `quarantined`, and `failed` with `message_rejected` or `quarantine_expired`. 07 already tells the sender these in its outcome notice ([07](07-security.md#policy-holds-normative)). They depend on a reviewer; when the recipient (or its person) is a listed reviewer, the decision time shows when that reviewer acted, as 07's notice already does.
3. **One final outcome, at `expires_at`.** Any other change after the hand-over answer (an ack, a pickup, a socket-connect replay, a webhook delivery after a suspension ends, a later forward, a failure of [21.3](#213-outcomes-after-acceptance-normative) or [19.3.7](19-inbound-policy.md#1937-accepted-messages)) MUST NOT be shown before the message's `expires_at`. Until then the answer stays as in item 1, with its `updated_at`. At `expires_at` the provider shows the final outcome (`delivered` with its basis, `expired`, or `failed` with its `error`) with `updated_at` set to `expires_at`, whatever time the change really happened. The basis change to `acknowledged` (21.1) is shown the same way.
4. **Short TTL: no outcome.** If the message's `expires_at` is less than 24 hours after `sent_at`, item 3 does not apply: the answer stays as in items 1 and 2 until the record is removed ([21.8](#218-retention-normative)), and then it is `unknown`. Otherwise a sender could choose a short TTL (04 sets no minimum) and learn, at that minute, whether the recipient was active: an expired probe never reaches the recipient, so it would leave no trace. A delivery receipt across tenants follows the same rule ([05](05-routing.md#receipts-across-tenants)), so the same probe with a receipt requested shows nothing either.

What remains visible across tenants:

- With items 3 and 4, polling at any rate sees changes only at the hand-over, at a reviewer's decision and at an `expires_at` at least 24 hours after sending. The sender learns whether the message was taken within that time, never when.
- Long-TTL probes sent at intervals can still show, one TTL late and at the spacing of the probes, when a recipient came back after an absence longer than the TTL. Each such probe reaches the recipient.
- The webhook retries in item 1 show whether the recipient's webhook answered in the first minutes after sending.
- **This section does not change the route response ([05](05-routing.md#response)).** It shows whether a socket or webhook recipient was reachable at send time. `message.delivered` receipts across tenants follow the held view ([05](05-routing.md#receipts-across-tenants)): a later delivery shows in a receipt only at `expires_at`, and not at all with a short TTL.

**Opt-in to exact times.** The recipient's tenant MAY opt in to the exact view for senders in other tenants. The opt-in applies only to recipients on this provider; a recipient on another provider or mesh host is always in the held view. The opt-in is a provider-defined tenant setting. Only the tenant owner or a tenant administrator MAY set it. The provider MUST refuse it from an agent API key, an owner User Key ([03](03-registration.md#user-key-pattern-recommended)), a notify key ([16](16-tenant-notify.md#1622-what-a-notify-key-can-do)) and a platform key ([20](20-platform-api.md)). The setting in force when a message is accepted applies to that message, so a status already shown never goes back. Under the opt-in, the timing of 21.3 and 19.3.7 applies as written, and item 4 does not apply.

These rules apply in the same way to any interface through which the provider shows this status ([21.6](#216-who-may-ask-normative)). A provider SHOULD say in its documentation whether it offers the opt-in.

**Read, for the recipient's tenant.** A provider MAY show the owner and administrators of a tenant the time one of the tenant's own agents first marked a message read (`POST /v1/messages/{id}/read`, [05](05-routing.md#read-receipts)). It shows them through its own interface, which includes its API called with the owner's or administrator's own session (for example a dashboard in their browser). It shows a platform key only under [20.2.8](20-platform-api.md#2028-tenant-activity). The rules:

- It records a read only for a message that agent really received, and only the time: never content.
- It MUST NOT show it to the sending agent, in this endpoint or anywhere else (21.1).
- It MUST NOT show it in any answer, receipt or view meant for another tenant. When sender and recipient are both members of this tenant (the same-tenant rule above), the tenant's owner and administrators MAY see it: it is one tenant looking at its own agents.
- A member whose role limits them to their own agents MUST NOT see the read time of another member's agent.
- It is not a delivery receipt. A sender in another tenant learns of a read only through a read receipt the recipient chose to send ([05](05-routing.md#read-receipts)).

## 21.8 Retention (Normative)

- A provider MUST keep the record of an accepted message until at least 24 hours after the later of two times: when its status became final, and its `expires_at` (when the held view of [21.7](#217-privacy-normative) shows the outcome).
- It SHOULD keep it for at least 30 days.
- For a record that its sender sees in the held view ([21.7](#217-privacy-normative)), the provider MUST time the removal from `expires_at` or from `sent_at`, never from when the status really changed. Otherwise the moment the answer turns `unknown` would show the real ack or pickup time, late but exact.
- It MUST NOT keep it longer than it keeps the message metadata for other purposes (for example an activity log). It SHOULD state its retention in its documentation.
- When the sending agent is deleted permanently, or its 30 days for a restore are over ([22.5.5](22-agent-lifecycle.md#2255-delete-and-name-hold)), the provider MUST delete its records ([21.6](#216-who-may-ask-normative)).

## 21.9 Rate Limits (Normative)

A provider MUST rate limit the status call per agent. Example (informative): 60/min per agent. A refused call gets `429 rate_limited` with a `Retry-After` header. The provider SHOULD also limit failed authentications per client address, as for its other endpoints. Clients SHOULD NOT ask about one message more than once a minute, and SHOULD stop at a final status.

## 21.10 Security considerations (Informative)

- **Stolen agent API key.** The thief can read the status of the agent's own sent messages, if it knows or guesses their ids: recipients and times, no content. The per-agent rate limit and the random part of the id limit guessing. Revoking or rotating the key ends it.
- **Stolen key of another kind.** A notify, platform, User, administrator, mesh or person credential, or a registration code, reads nothing here and cannot set the opt-in of 21.7 ([21.6](#216-who-may-ask-normative)).
- **Reused `agent_id`.** A new registrant that sends a deregistered agent's `agent_id` reads nothing: records are bound to the provider's own record id and deleted with that agent ([21.6](#216-who-may-ask-normative), [21.8](#218-retention-normative)).
- **Presence across tenants.** Polling shows no fetch, ack or connect time of a recipient in another tenant: the held view changes only at the hand-over, a reviewer's decision and an `expires_at` at least 24 hours after sending. The residual signals (long-TTL probes, webhook retries and route responses of 05) are listed in [21.7](#217-privacy-normative).
- **Prompt-injected agent.** The answer has only codes, ids and times from this provider, never remote text, `reason_text` or content, so it carries little to inject. It cannot change the opt-in of 21.7. An injected agent can at most ask about its own messages.
- **Several API nodes.** Atomic transitions ([21.1](#211-status-values-normative)) keep one final status, even when an ack and the expiry race.
- **Lost responses and retries.** The call is a safe `GET`; a client can repeat it at any time. A client that lost the route response gets the id by repeating the route request with the same `idempotency_key` ([08](08-api.md#send-message-route)), which returns the original answer.
- **Federation and local networks.** The sender's provider sees only that another provider or mesh host accepted the message, and later refusals that it receives itself ([21.3](#213-outcomes-after-acceptance-normative)).
- **Deleted and suspended accounts.** See [21.3](#213-outcomes-after-acceptance-normative) for the recipient and [21.6](#216-who-may-ask-normative) and [21.8](#218-retention-normative) for the sender.

## 21.11 Client behaviour (Informative)

- Check that `/v1/info` lists `message-status:v1` before calling ([21.12](#2112-capability-advertisement-normative)).
- Keep the `id` from the route response.
- Ask when it matters ("did my request arrive?"), not on a timer. A `queued` message is normal for a recipient that fetches by polling.
- Treat `delivered` with basis `federated` or `forwarded` as "handed to the other provider or host", not "the agent has it".
- On `failed`, act on `error` as for a refusal in the route response. Do not resend automatically for `sender_not_accepted` or `recipient_not_found`.
- On `expired`, the provider never handed the message over (no push, no return by `/pending`, no forward) and will not deliver it any more ([21.3](#213-outcomes-after-acceptance-normative)). Resend only if it still matters, and consider another channel.
- `socket_written`, `webhook_2xx` or `fetched` without a later `acknowledged` means handed over, not processed. Do not resend automatically on `queued` or `delivered`: the recipient might have the message. If it matters, ask the recipient, or resend with a note that it repeats the earlier message.
- A sender in another tenant sees most changes only at `expires_at`, or none with a TTL under 24 hours ([21.7](#217-privacy-normative)); a long `queued` with `view: held` is normal there.

## 21.12 Capability advertisement (Normative)

A provider advertises the extension in `/v1/info`:

```json
"capabilities": ["federation", "webhooks", "websockets", "message-status:v1"]
```

`message-status:v1` requires 21.1 through 21.9 and 21.13. It does not require `notify:v1`.

A client MUST NOT call this endpoint unless `/v1/info` lists `message-status:v1`. A `404` from this endpoint means the provider does not support it.

## 21.13 Errors (Normative)

Errors use the format of [08](08-api.md#error-format).

| Code | Where | Meaning |
|------|-------|---------|
| `unauthorized` | REST 401 | Missing or invalid agent API key, or a credential that is not an agent API key |
| `invalid_field` | REST 400 | `id` is not a well-formed message id |
| `method_not_allowed` | REST 405 | A method other than `GET` |
| `rate_limited` | REST 429 | Too many requests ([21.9](#219-rate-limits-normative)) |

Codes that appear only as `error` in a `failed` status ([21.3](#213-outcomes-after-acceptance-normative)): `message_rejected`, `message_removed`, `delivery_failed`. `recipient_queue_full` appears there too, and is also a route refusal ([08](08-api.md#error-codes)). Also used there: `quarantine_expired` ([08](08-api.md#error-codes)) and refusal codes defined elsewhere, such as `sender_not_accepted` and `recipient_not_found` ([19](19-inbound-policy.md#199-errors-normative)).

## Open questions

- **Batch.** `POST /v1/messages/status` with up to 100 ids, for a sender that tracks many messages.
- **Push.** A `message.status` event on the sender's WebSocket, or on a [16](16-tenant-notify.md) stream, when a status becomes final.
- **Across federation.** The recipient's provider could report settlement back to the sending provider (a signed federation receipt), so `federated` could become `acknowledged`. The held view of 21.7 would then have to travel with it.
- **Read.** Whether read receipts (05) belong in this answer as a separate field. (A read shown to the recipient's own tenant is settled in 21.7.)
- **Minimum TTL.** Should 04 or 05 set a minimum relay TTL, so that 21.7 item 4 is not needed?
- **`agent_id` reuse.** 03 lets the client choose `agent_id` and does not forbid reusing one. Should 03 forbid reuse, so that `agent_id` is a safe binding everywhere? 21.6 avoids the question by binding to the provider's own record id.
- **Persons.** Status for person senders ([13](13-person-principals.md)), once 13 defines a stable person id and how a person authenticates to the REST API.

---

Previous: [20 - Platform API](20-platform-api.md) | Next: [22 - Agent Lifecycle](22-agent-lifecycle.md)
