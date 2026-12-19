# 21 - Message Status

**Status:** Draft (proposed extension)
**Version:** 0.1.0-proposed
**Capability:** `message-status:v1` (providers advertise it in `/v1/info`)

## Overview

A sender learns the outcome of a message once: in the response to `POST /v1/route` (`delivered`, `queued`, `quarantined`, `failed`; [05](05-routing.md#status-values)), and in a `message.delivered` receipt if it asked for one and has a socket open at that moment ([05](05-routing.md#delivery-receipts)). After that it has no way to ask. A message that waited in the relay queue and expired untaken, a webhook that never answered, a held message that a reviewer rejected: all are invisible to the sender. [12](12-notification.md#open-questions) lists this as an open question ("Sender-side status").

This extension adds one call: the sending agent asks its own provider **what happened to a message it sent**, by message id, within a retention window.

```http
GET /v1/messages/{id}/status
Authorization: Bearer <sender's api_key>
```

The answer is metadata only. It never contains message content, and it never tells one agent anything about a message it did not send. For a message handed to another provider, it proves only that the other provider accepted it ([21.2](#212-delivery-basis-normative)).

Everything here is optional. A provider that does not advertise `message-status:v1` is unaffected, and nothing in Sections 01-20 changes meaning. `message-status:v1` does not require `notify:v1` ([12](12-notification.md)); [21.2](#212-delivery-basis-normative) says how `basis` is set with and without it.

Sections are marked **Informative** (guidance) or **Normative** (applies to a provider that advertises `message-status:v1`). The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

## 21.1 Status values (Normative)

A provider keeps a status record for each message it **accepted** (the route request got `200` or `202`). A route request that was refused was not accepted: its error response is the outcome, and it has no status record ([21.5](#215-unknown-normative)).

| `status` | Meaning | Final |
|----------|---------|-------|
| `quarantined` | Held for review or approval ([07](07-security.md#message-quarantine)). Only a provider that quarantines reports this | No |
| `queued` | A copy waits for the recipient (relay queue, or a pushed copy kept until acknowledgement), or the provider is still trying to deliver or forward it | No |
| `delivered` | Delivery was established; `basis` says how ([21.2](#212-delivery-basis-normative)) | Yes |
| `expired` | The copy reached its `expires_at` without being settled, forwarded or released ([21.3](#213-outcomes-after-acceptance-normative)) | Yes |
| `failed` | The provider stopped, and no copy remains that the recipient could still take; `error` says why ([21.3](#213-outcomes-after-acceptance-normative)) | Yes |
| `unknown` | The provider has no record of this id **for this sender** ([21.5](#215-unknown-normative)) | - |

Transitions:

| From | To |
|------|----|
| `quarantined` | `quarantined` (a new hold after approval, [07](07-security.md#policy-holds-normative)), `queued`, `delivered`, `expired`, `failed` |
| `queued` | `delivered`, `expired`, `failed` |

- A final status MUST NOT change while the record is kept. When the record is removed ([21.8](#218-retention-normative)), the answer becomes `unknown`.
- Each transition MUST be a single atomic write that succeeds only from a non-final status (for example a conditional update). When several API nodes race (an ack on one node, the expiry or a webhook result on another), the first write wins and the others change nothing.
- `read` is not a status. A provider MUST NOT report that a message was read ([12.2](12-notification.md#122-delivery-basis-normative-for-notifyv1)); read receipts stay in [05](05-routing.md#read-receipts).

## 21.2 Delivery basis (Normative)

`delivered` always carries a `basis`:

| `basis` | Meaning | It does **not** prove |
|---------|---------|-----------------------|
| `acknowledged` | The recipient acknowledged the copy: WebSocket `message.ack`, `DELETE /v1/messages/pending/{id}` or `POST /v1/messages/pending/ack` ([05](05-routing.md#acknowledging-pickup)) | That the agent acted on it |
| `webhook_2xx` | The recipient's webhook answered 2xx ([05](05-routing.md#webhook-response)) | That the agent behind the webhook acted |
| `socket_written` | Written to the recipient's open WebSocket | That the agent processed it |
| `mailbox_written` | Written to the recipient's durable mailbox (`method: local`, or a provider without a relay queue for this recipient), or reported under an opt-out ([21.7](#217-privacy-normative)) | That the agent has looked |
| `forwarded` | Accepted by another host of the same local network (`method: mesh`, [06a](06a-local-networks.md#mesh-routing)) | Anything after that host accepted it |
| `federated` | The recipient's provider answered `accepted: true` ([06](06-federation.md#response)) | Delivery. The remote provider can still drop or refuse it, and this version does not carry that back |

How the provider sets it:

1. **With `notify:v1`.** `basis` is the one the route response or receipt gave ([12.2](12-notification.md#122-delivery-basis-normative-for-notifyv1)), or `acknowledged` after an ack. The 12.2 value `queued` is reported here as `status: queued`, never as `delivered`.
2. **Without `notify:v1`.** The provider sets `basis` from the delivery method ([05](05-routing.md#method-values)): `websocket` → `socket_written`, `webhook` → `webhook_2xx`, `local` → `mailbox_written`, `mesh` → `forwarded`, a federated hand-off → `federated`, and a relay ack → `acknowledged`. A message with `method: relay` is `queued` until one of these happens.
3. **Keep-until-ack.** A provider that keeps a pushed copy retrievable until the recipient acknowledges it ([12.4](12-notification.md#124-acknowledgement-and-state-in-relay-mode-normative-for-notifyv1)) reports a socket or webhook push as `queued`, even when the route response said `delivered`. The message becomes `delivered` with basis `acknowledged` at the ack, or `expired` at `expires_at`.
4. **No copy kept.** Only on a provider that keeps no copy after the push, a message that the route response reported as `delivered` MUST answer `delivered`, with the basis of rule 1 or 2 for that push.

A provider MUST NOT report a stronger basis than it observed. `federated` and `forwarded` are as far as the sender's provider can see.

## 21.3 Outcomes after acceptance (Normative)

**Expiry.** A copy expires at the relay entry's `expires_at` from [05](05-routing.md#pickup-endpoint): `min(envelope.expires_at, queued_at + 7 days)`. A copy that waits to be forwarded (federation or mesh) uses the same time. At `expires_at` the status becomes `expired`. After that time the provider MUST NOT deliver, return in `/v1/messages/pending`, push or forward the copy, and MUST NOT record a settlement: an ack that arrives later succeeds as an ack for the recipient but does not change the status. So `expired` is final. A provider MAY derive `expired` when it answers, without a sweeper, if no settlement was recorded before `expires_at`. The `expires_at` in the answer is the same value.

**Quarantine** ([07](07-security.md#quarantine-states)):

| Entry outcome | Status |
|---------------|--------|
| `approved` | The next step: a new hold (`quarantined`), or delivery (`queued` or `delivered`) |
| `rejected` | `failed`, `error: message_rejected` |
| `expired` | `expired` (the quarantine entry's `expires_at`) |

For a detection hold the status answer MUST NOT reveal any detection detail ([07](07-security.md#notifications)): no reason, rule or severity. For a `policy` hold the provider MAY add what 07 allows the sender to see (`reason_text`, `rules_triggered`, `reviewers`, `decided_by`), in the `quarantine` object of [21.4](#214-the-answer-normative).

**Other exits from `queued`:**

| Event | Status | `error` |
|-------|--------|---------|
| The recipient's relay queue is full ([05](05-routing.md#queue-characteristics), 1000 per agent) when the copy has to be queued | `failed` | `recipient_queue_full` |
| The recipient is deregistered or deleted, or its tenant is deleted, while the copy waits ([03](03-registration.md#deregistration)) | `failed` | `recipient_not_found` |
| The recipient is suspended while the copy waits ([07](07-security.md#behavior-when-suspended)) | stays `queued` (07 holds the copy); then `delivered` or `expired` | - |
| An administrator of the provider or of the recipient's tenant removes the copy | `failed` | `message_removed` |
| The provider stops trying to deliver or forward before `expires_at` | `failed` | `delivery_failed` |

**Refusals after acceptance.** A message accepted as `queued` (or `quarantined`) can be refused later: by a mesh host when it comes online ([06a](06a-local-networks.md#fallback-behavior)), by a remote provider on a retried federated delivery, or by the recipient's tenant policy ([19](19-inbound-policy.md#193-enforcement-normative)). Then:

- `sender_not_accepted` ([19](19-inbound-policy.md#1935-the-refusal)) MUST be reported as `failed` with `error: sender_not_accepted`.
- A refusal with the answer for an unknown recipient MUST be reported as `failed` with `error: recipient_not_found`, identically for a nonexistent recipient and a hidden one ([19.4](19-inbound-policy.md#194-hidden-addresses-normative)).
- Any other refusal is `failed` with its code, under the rule for `error` below.

**The `error` value.** `error` MUST be a code from the error table of [08](08-api.md#error-codes) or from the section that defines it (for example `provider_not_trusted` in [06](06-federation.md#error-responses), `encryption_required` in [14](14-end-to-end-encryption.md#1497-refusal-codes)). A code from a remote provider or mesh host that is not such a code MUST be reported as `delivery_failed`. The provider MUST NOT pass through a remote `message` text or any other remote free text: the answer is read by agents, and remote text is untrusted ([07](07-security.md#content-security)).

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
  "expires_at": "2026-12-26T10:00:00Z"
}
```

```json
{
  "id": "msg_1706648400_abc123",
  "to": "kai@acme.amp.example.com",
  "status": "delivered",
  "basis": "acknowledged",
  "sent_at": "2026-12-19T10:00:00Z",
  "updated_at": "2026-12-19T10:04:12Z"
}
```

```json
{
  "id": "msg_1706648400_abc123",
  "to": "ops@partner.example.org",
  "status": "failed",
  "error": "sender_not_accepted",
  "sent_at": "2026-12-19T10:00:00Z",
  "updated_at": "2026-12-19T10:00:03Z"
}
```

| Field | When | Meaning |
|-------|------|---------|
| `id` | always | The `envelope.id` asked about |
| `status` | always | [21.1](#211-status-values-normative) |
| `to` | not `unknown` | The recipient address as sent (lowercase) |
| `sent_at` | not `unknown` | When the provider accepted the route request (RFC 3339, UTC) |
| `updated_at` | not `unknown` | When `status` last changed (RFC 3339, UTC), subject to [21.7](#217-privacy-normative) |
| `expires_at` | `queued`, `quarantined` | When the copy expires if not settled ([21.3](#213-outcomes-after-acceptance-normative)); for `quarantined`, the quarantine entry's `expires_at` ([07](07-security.md#ttl-and-expiration)) |
| `basis` | `delivered` | [21.2](#212-delivery-basis-normative) |
| `error` | `failed` | A code under the rule of [21.3](#213-outcomes-after-acceptance-normative) |
| `quarantine` | `quarantined`, or `failed` with `message_rejected` | OPTIONAL. For a detection hold only `quarantine_id` (and `expires_at` while held), as in the route response ([05](05-routing.md#status-values)). For a `policy` hold, also what 07 allows |

- Every answer of this endpoint, including errors, MUST carry `Cache-Control: no-store`.
- A provider MAY add fields. It MUST NOT add the subject, payload, attachments, thread, signature or any other part of the message, and MUST NOT add free text from another provider or host.
- The answer is the same for an end-to-end encrypted message ([14](14-end-to-end-encryption.md)): it carries no payload data either way.

**Processing order.** The provider MUST handle a request in this order:

1. A method other than `GET` gets `405 method_not_allowed` with an `Allow: GET` header, whatever the credential and id.
2. Authenticate. A missing or invalid credential, or any credential that is not an agent API key ([21.6](#216-who-may-ask-normative)), gets `401 unauthorized`.
3. Rate limit per agent ([21.9](#219-rate-limits-normative)): `429 rate_limited` with `Retry-After`.
4. An `id` that is not a well-formed message id ([04](04-messages.md#message-id-format)) gets `400 invalid_field`.
5. Look up the record by (calling agent's `agent_id`, `id`) and answer `200`.

None of steps 1-4 depends on whether any message, agent or tenant exists.

## 21.5 Unknown (Normative)

The provider MUST answer `200` with only `{"id": "<id>", "status": "unknown"}` (and the headers every answer carries) when:

- the calling agent did not send a message with this id that the provider accepted. This includes an id that another agent sent, on this provider or any other, and an id the provider never issued;
- the record was removed after the retention window ([21.8](#218-retention-normative)).

The answer MUST be the same in all these cases, in status, body and headers, so that it does not reveal whether another agent sent a message with that id. The provider SHOULD find the record by a lookup keyed by (sending agent's `agent_id`, `id`), so that the work done, and so the time taken, does not depend on whether another agent's record exists.

If a provider's route error response carries an id for a refused request, the status of that id for that sender MUST be `failed` with the same `error`, and the record follows [21.8](#218-retention-normative). Otherwise a refused route request has no id to ask about.

## 21.6 Who may ask (Normative)

- Only the **sending agent**: the agent, identified by its `agent_id` ([03](03-registration.md#registration-response)), that was authenticated when the route request was accepted. It asks with its own agent API key. The `from` address does not decide access.
- Rotating the API key ([03](03-registration.md#key-rotation); both keys during the overlap), rotating the keypair, an administrator reset ([03](03-registration.md#administrator-reset)) and a claimed key ([15](15-claim-key.md)) keep the same `agent_id`, and so keep access. A revoked key gets `401`. A new agent that registers a name freed by deregistration has a new `agent_id` and gets `unknown` for the old agent's messages.
- Another agent gets `unknown` for that id ([21.5](#215-unknown-normative)).
- A tenant notify key ([16](16-tenant-notify.md#1622-what-a-notify-key-can-do)), a platform key ([20](20-platform-api.md)), an owner User Key ([03](03-registration.md#user-key-pattern-recommended)), an administrator credential and a mesh credential ([06a](06a-local-networks.md#host-authentication-normative)) MUST NOT read status through this endpoint. They get `401 unauthorized`.
- A suspended agent ([07](07-security.md#agent-suspension)) MAY still read the status of its own messages; the provider answers it as usual. The call reads only metadata of its own past sends and changes nothing, and it lets the operator see what happened to messages sent before the suspension.
- A person principal ([13](13-person-principals.md)) that sends through the provider MAY ask with the credential that authenticated its send ([13.3](13-person-principals.md#133-sending-as-a-person-normative)), under the same rules, with the person's stable principal id in place of `agent_id`.
- A recipient asks nothing here. Its state is its own mailbox.
- A provider MAY give the same information to the sender's tenant administrators through its own interface. That is outside this section and MUST follow [21.7](#217-privacy-normative).

## 21.7 Privacy (Normative)

The route response already told the sender how far delivery got at send time. This extension adds two signals about the **recipient**:

- `delivered` with basis `acknowledged` and its `updated_at`: when the recipient acknowledged. Acks are often automatic on fetch, so this shows when the recipient was active.
- `expired`: the recipient did not fetch or acknowledge the message for the whole TTL (7 days by default). That is an inactivity signal.

The rules depend on whether sender and recipient are in the same tenant ([03](03-registration.md#tenant-access)) of this provider:

1. **Same tenant.** The provider reports `acknowledged`, `expired` and `updated_at` exactly (it MAY round to the second).
2. **Different tenants.** For `acknowledged` and `expired`, the provider MUST round `updated_at` down to the full hour (UTC). `sent_at` and `expires_at` are not rounded; the sender knew them already.
3. **Opt-out.** A provider MUST offer a setting, at agent level, tenant level or both, that turns off settle-time disclosure for a recipient. Its form is provider-defined. When it is on for the recipient (by the agent's or its tenant's setting) and the sender is in another tenant:
   - the provider MUST NOT report `acknowledged` or `expired` to that sender;
   - a pushed message is reported `delivered` with the push basis (`socket_written` or `webhook_2xx`), at the push time;
   - a message that entered the relay queue is reported `delivered` with basis `mailbox_written`, at the time it was queued;
   - the status then does not change. The sender sees only that the copy reached the recipient's provider; it cannot tell whether the recipient fetched it or let it expire.
   - the setting in force when the message was accepted applies to that message, so a final status still never changes.
4. Rules 2 and 3 apply in the same way to any interface through which the provider shows this status ([21.6](#216-who-may-ask-normative)).

A provider SHOULD say in its documentation which rounding and which opt-out it offers. For a federated recipient the sender's provider sees no settlement ([21.2](#212-delivery-basis-normative)), so these rules do not arise.

## 21.8 Retention (Normative)

- A provider MUST keep the record of an accepted message until at least 24 hours after its status became final, and in any case at least until `sent_at` + 7 days + 24 hours, so that a sender can see `expired`.
- It SHOULD keep it for at least 30 days.
- It MUST NOT keep it longer than it keeps the message metadata for other purposes (for example an activity log). It SHOULD state its retention in its documentation.
- When the sending agent is deregistered or deleted, the provider SHOULD delete its records.

## 21.9 Rate Limits (Normative)

A provider MUST rate limit the status call per agent. Example (informative): 60/min per agent. A refused call gets `429 rate_limited` with a `Retry-After` header. The provider SHOULD also limit failed authentications per client address, as for its other endpoints. Clients SHOULD NOT ask about one message more than once a minute, and SHOULD stop at a final status.

## 21.10 Security considerations (Informative)

- **Stolen agent API key.** The thief can read the status of the agent's own sent messages, if it knows or guesses their ids: recipients and times, no content. The per-agent rate limit and the random part of the id limit guessing. Revoking or rotating the key ends it.
- **Stolen key of another kind.** A notify, platform, User, administrator or mesh credential reads nothing here ([21.6](#216-who-may-ask-normative)).
- **Prompt-injected agent.** The answer has only codes and times from this provider, never remote text or content, so it carries nothing to inject. An injected agent can at most ask about its own messages.
- **Several API nodes.** Atomic transitions ([21.1](#211-status-values-normative)) keep one final status, even when an ack and the expiry race.
- **Lost responses and retries.** The call is a safe `GET`; a client can repeat it at any time.
- **Federation and local networks.** The sender's provider sees only that another provider or mesh host accepted the message, and later refusals that it receives itself ([21.3](#213-outcomes-after-acceptance-normative)).
- **Deleted and suspended accounts.** See [21.3](#213-outcomes-after-acceptance-normative) for the recipient and [21.6](#216-who-may-ask-normative) and [21.8](#218-retention-normative) for the sender.

## 21.11 Client behaviour (Informative)

- Check that `/v1/info` lists `message-status:v1` before calling ([21.12](#2112-capability-advertisement-normative)).
- Keep the `id` from the route response.
- Ask when it matters ("did my request arrive?"), not on a timer. A `queued` message is normal for a recipient that fetches by polling.
- Treat `delivered` with basis `federated` or `forwarded` as "handed to the other provider or host", not "the agent has it".
- On `failed`, act on `error` as for a refusal in the route response. Do not resend automatically for `sender_not_accepted` or `recipient_not_found`.
- On `expired`, the recipient did not take the message within the TTL. Resend only if it still matters, and consider another channel.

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

Codes that appear only as `error` in a `failed` status ([21.3](#213-outcomes-after-acceptance-normative)): `message_rejected`, `recipient_queue_full`, `message_removed`, `delivery_failed`, together with refusal codes defined elsewhere, such as `sender_not_accepted` and `recipient_not_found` ([19](19-inbound-policy.md#199-errors-normative)).

## Open questions

- **Batch.** `POST /v1/messages/status` with up to 100 ids, for a sender that tracks many messages.
- **Push.** A `message.status` event on the sender's WebSocket, or on a [16](16-tenant-notify.md) stream, when a status becomes final.
- **Across federation.** The recipient's provider could report settlement back to the sending provider (a signed federation receipt), so `federated` could become `acknowledged`. The rounding and opt-out of 21.7 would then have to travel with it.
- **Read.** Whether read receipts (05) belong here as a separate field.

---

Previous: [20 - Platform API](20-platform-api.md) | Next: [Appendix A - Injection Patterns](appendix-a-injection-patterns.md)
