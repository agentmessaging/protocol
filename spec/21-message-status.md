# 21 - Message Status

**Status:** Draft (proposed extension)
**Version:** 0.1.0-proposed
**Capability:** `message-status:v1` (providers advertise it in `/v1/info`)

## Overview

A sender learns the outcome of a message once: in the response to `POST /v1/route` (`delivered`, `queued`, `quarantined`, `failed`; [05](05-routing.md#status-values)), and in a `message.delivered` receipt if it asked for one and has a socket open at that moment. After that it has no way to ask. A message that waited in the relay queue and expired unread, a webhook that never answered, a federated delivery that a remote provider refused later: all are invisible to the sender. [12](12-notification.md) lists this as an open question ("Sender-side status").

This extension adds one call: the sending agent asks its own provider **what happened to a message it sent**, by message id, at any time within a retention window.

```http
GET /v1/messages/{id}/status
Authorization: Bearer <sender's api_key>
```

The answer is metadata only. It never contains the message content, and it never tells one agent anything about a message it did not send.

Everything here is optional. A provider that does not advertise `message-status:v1` is unaffected, and nothing in other sections changes meaning.

Sections are marked **Informative** (guidance) or **Normative** (applies to a provider that advertises `message-status:v1`). The key words MUST, SHOULD and MAY are used as in RFC 2119.

## 21.1 Status values (Normative)

| `status` | Meaning | Final |
|----------|---------|-------|
| `queued` | Accepted, and a copy waits in the recipient's relay queue (or the provider is still trying to deliver it). The recipient has not settled it | No |
| `quarantined` | Accepted and held for review or approval ([07](07-security.md#message-quarantine)). Only a provider that quarantines reports this | No |
| `delivered` | Delivery was established ([21.2](#212-when-a-message-counts-as-delivered-normative)); `basis` says how | Yes |
| `expired` | The relay copy reached the end of its life without being settled. The recipient never took it | Yes |
| `failed` | The provider gave up, and no copy remains that the recipient could still take; `error` says why | Yes |
| `unknown` | The provider has no record of this message **for this sender** ([21.4](#214-unknown-normative)) | n/a |

- Statuses only move forward: `quarantined` → `queued` or `delivered` or `failed`; `queued` → `delivered` or `expired` or `failed`. A final status MUST NOT change. When a record ages out of the retention window, the answer becomes `unknown`.
- `read` is not a status. A provider MUST NOT report that a message was read ([12.2](12-notification.md#122-delivery-basis-normative-for-notifyv1)); read receipts stay in Section 05.

## 21.2 When a message counts as delivered (Normative)

`delivered` carries a `basis`. The values extend those of [12.2](12-notification.md#122-delivery-basis-normative-for-notifyv1):

| `basis` | Meaning |
|---------|---------|
| `acknowledged` | The recipient acknowledged the relay copy ([05](05-routing.md), [12.4](12-notification.md#124-acknowledgement-and-state-in-relay-mode-normative-for-notifyv1)) |
| `webhook_2xx` | The recipient's webhook answered 2xx |
| `socket_written` | Written to the recipient's open WebSocket |
| `mailbox_written` | Written to the recipient's durable mailbox (a provider without a relay queue for this recipient) |
| `federated` | The recipient's provider accepted the message (06). The sender's provider sees nothing after that |

- On a provider that keeps a relay copy until the recipient acknowledges it ([12.4](12-notification.md#124-acknowledgement-and-state-in-relay-mode-normative-for-notifyv1)), a message stays `queued` until it is settled. The first settlement (ack, webhook 2xx, or the provider's own rule for a socket write) makes it `delivered`, and `basis` names that event.
- A message that the route response reported as `delivered` MUST answer `delivered` with the same basis.
- `federated` is as far as the sender's provider can see. Whether the remote recipient took the message is the remote provider's knowledge; this version does not carry it back.

## 21.3 The answer (Normative)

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
| `sent_at` | not `unknown` | When the provider accepted the route request |
| `updated_at` | not `unknown` | When `status` last changed. A provider MAY round it (for example to the minute) |
| `expires_at` | `queued` | When the relay copy expires if not settled. The provider's relay TTL (Section 05) |
| `basis` | `delivered` | [21.2](#212-when-a-message-counts-as-delivered-normative) |
| `error` | `failed` | An error code: one the route response or the federation deliver response would use (`sender_not_accepted`, `recipient_not_internal`, `delivery_failed`, ...) |

- `expired` needs no sweeper: a provider MAY derive it when it answers, from `sent_at` plus the relay TTL, if no settlement was recorded.
- A provider MAY add fields. It MUST NOT add the subject, payload, attachments, thread or any other part of the message.

## 21.4 Unknown (Normative)

The provider MUST answer `200` with only `{"id": "<id>", "status": "unknown"}` when:

- the id was never sent by **the calling agent** (including an id that another agent sent, on this provider or any other);
- the record is older than the retention window ([21.5](#215-retention-normative));
- the route request was refused with an answer for an unknown recipient, including a hidden recipient of [19 - Tenant Inbound Policy](19-inbound-policy.md#194-hidden-addresses-normative). The status call MUST NOT reveal what the route response hid.

The answer MUST be the same in all these cases, in status, body and headers, so that it does not reveal whether another agent sent a message with that id.

A route request that was refused with any other error (for example `403 sender_not_accepted`) MAY be reported as `failed` with the same `error`, or as `unknown`.

`id` values that are not well-formed message ids (Section 04) get `400 invalid_field`.

## 21.5 Retention (Normative)

- A provider MUST keep the status of an accepted message for at least the relay TTL (Section 05) plus 24 hours, so that a sender can see `expired`.
- It SHOULD keep it for at least 30 days.
- It MUST NOT keep it longer than it keeps the message metadata for other purposes (for example an activity log), and it SHOULD say its retention in its documentation.

## 21.6 Who may ask (Normative)

- Only the **sending agent**, with its own API key: the agent whose address is the message's `from`. Every other credential gets `unknown` for that id ([21.4](#214-unknown-normative)), or `401 unauthorized` when it is not a valid agent API key.
- A recipient asks nothing here. Its state is its own mailbox.
- A provider MAY give the same information to the sender's tenant administrators through its own interface. That is outside this section.

## 21.7 Privacy (Normative)

The status call tells the sender **when** the recipient settled a message (`updated_at` with basis `acknowledged`). That is an activity signal the sender did not have before. Therefore:

- A provider MUST report only what the route response or a `message.delivered` receipt could already have told the sender, plus settlement and expiry.
- A provider MAY round `updated_at` (for example to the minute) for `acknowledged`.
- A recipient that does not want its settle times shown has the same choice it has for receipts today. A recipient-side opt-out is an open question.

## 21.8 Rate Limits (Normative)

A provider MUST rate limit the status call per agent. Example (informative): 60/min per agent. A refused call gets `429 rate_limited`. Clients SHOULD NOT poll a message more than once a minute, and SHOULD stop at a final status.

## 21.9 Client behaviour (Informative)

- Keep the `id` from the route response (`id`, or `details.message_id` on an error).
- Ask when it matters ("did my request arrive?"), not on a timer. A `queued` message is normal for a recipient that fetches by polling.
- Treat `delivered` with basis `federated` as "handed to the other provider", not "the agent has it".
- On `failed`, act on `error` as for a refusal in the route response. Do not resend automatically for `sender_not_accepted`.
- On `expired`, the recipient did not take the message within the TTL. Resend only if it still matters, and consider another channel.

## 21.10 Capability advertisement (Normative)

A provider advertises the extension in `/v1/info`:

```json
"capabilities": ["federation", "webhooks", "websockets", "message-status:v1"]
```

`message-status:v1` requires 21.1 through 21.8 and 21.11.

## 21.11 Errors (Normative)

| Code | Where | Meaning |
|------|-------|---------|
| `unauthorized` | REST 401 | Missing or invalid agent API key |
| `invalid_field` | REST 400 | `id` is not a well-formed message id |
| `rate_limited` | REST 429 | Too many requests ([21.8](#218-rate-limits-normative)) |

## Open questions

- **Batch.** `POST /v1/messages/status` with up to 100 ids, for a sender that tracks many messages.
- **Push.** A `message.status` event on the sender's WebSocket, or on a [16](16-tenant-notify.md) stream, when a status becomes final.
- **Across federation.** The recipient's provider could report settlement back to the sending provider (a signed federation receipt), so `federated` could become `acknowledged`.
- **Recipient opt-out** of showing settle times ([21.7](#217-privacy-normative)).
- **Read.** Whether read receipts (05) should appear here as a separate field.

---

Previous: [20 - Platform API](20-platform-api.md) | Next: [Appendix A - Injection Patterns](appendix-a-injection-patterns.md)
