# 16 - Tenant Notification Stream

**Status:** Draft (proposed extension)
**Version:** 0.1.0-proposed
**Capability:** `tenant-notify:v1` (providers advertise it in `/v1/info`)

## Overview

[12 - Notification and Wake](12-notification.md) lets **one agent** find out cheaply that it has mail. That needs a client per agent, each holding that agent's API key. An organization that runs many agents on its own machines usually has one process that is always awake (a gateway, a "front desk") and many agents that sleep until something wakes them.

This extension gives that process **one stream per tenant**. When a message for any agent of the tenant is placed in the relay queue, the stream says which agent has mail. The gateway wakes that agent, and the agent fetches the message itself, with its own key, through the normal wrapped path.

The stream says **who has mail, never what the mail is**. It carries no subject, sender, body, attachment or thread. Its credential, a **notify key**, can open the stream and do nothing else. A stolen notify key shows when the tenant's agents get mail. It cannot read, send, acknowledge, register or resolve.

Everything here is optional. A provider that does not advertise `tenant-notify:v1` is unaffected, and nothing in Sections 01-15 changes meaning.

Sections are marked **Informative** (guidance) or **Normative** (applies to a provider that advertises `tenant-notify:v1`). The key words MUST, SHOULD and MAY are used as in RFC 2119.

## 16.1 Flow (Informative)

```
┌──────────────┐                ┌─────────────┐                 ┌──────────────┐
│ Tenant owner │                │  Provider   │                 │   Gateway    │
└──────┬───────┘                └──────┬──────┘                 └──────┬───────┘
       │ 1. POST /v1/tenants/{t}/notify-keys                           │
       │──────────────────────────────>│                               │
       │ 2. {id, key} (key shown once) │                               │
       │<──────────────────────────────│                               │
       │ 3. Owner stores the key where the gateway reads it            │
       │                               │  4. wss://.../v1/ws           │
       │                               │     {"type":"notify.auth"}    │
       │                               │<──────────────────────────────│
       │                               │  5. notify.connected          │
       │                               │     pending.summary           │
       │                               │──────────────────────────────>│
       │                               │                               │
       │       (a message for kai@t is placed in the relay queue)      │
       │                               │  6. message.queued {to: kai}  │
       │                               │──────────────────────────────>│
       │                               │                               │ 7. wake kai
       │                               │  8. kai: GET /v1/messages/pending (its own key)
       │                               │<──────────────────────────────────────────────
```

## 16.2 Notify keys (Normative)

### 16.2.1 Format

A notify key is `amp_live_nk_` followed by at least 43 characters of base64url (RFC 4648 section 5, no padding) that encode at least 256 random bits from a cryptographically secure generator. A provider MAY issue `amp_test_nk_` keys in a test environment.

The prefix differs from agent API keys (`amp_live_sk_`, Section 03). A client or a secret scanner can tell the two apart, and a provider refuses one where the other belongs.

### 16.2.2 What a notify key can do

A notify key MUST be accepted only in the `notify.auth` frame ([16.3](#163-opening-the-stream-normative)). Every other endpoint and frame MUST refuse it as it refuses an invalid credential (`401 unauthorized`, or for a WebSocket `auth` frame, close `4001`). In particular a notify key cannot send, fetch, acknowledge, read, register, resolve with presence, or manage other keys.

### 16.2.3 Endpoints

The tenant's owner, or an administrator of the tenant, manages notify keys. How the provider authenticates that person is provider-defined (for example a user session token). An agent API key MUST NOT be enough.

**Create**

```http
POST /v1/tenants/{tenant}/notify-keys
Authorization: Bearer <owner credential>
Content-Type: application/json

{"label": "front desk"}

Response: 201 Created
Cache-Control: no-store

{
  "id": "nk_3f9a1c2b7d4e",
  "key": "amp_live_nk_...",
  "tenant": "acme",
  "label": "front desk",
  "created_at": "2026-12-14T00:00:00Z"
}
```

- `label` is optional, a string of at most 64 characters, for the owner's own use.
- `key` appears in this response only. The provider MUST store only a one-way hash of it (for example SHA-256) and MUST NOT return or log the key again.
- `id` is not secret. It names the key in the list, in revocation, and in `notify.connected`.
- A provider MUST allow at least 2 keys per tenant, so a key can be rotated: create the new key, move the gateway to it, revoke the old key. When the tenant is at the provider's maximum, the response is `409 Conflict` with error code `limit_reached`.
- A caller that does not manage the tenant gets `403 Forbidden`. A provider SHOULD give the same answer for a tenant that does not exist, so that the endpoint does not reveal which tenants exist.

**List**

```http
GET /v1/tenants/{tenant}/notify-keys

Response: 200 OK
{"tenant": "acme", "keys": [{"id": "nk_3f9a1c2b7d4e", "label": "front desk", "created_at": "2026-12-14T00:00:00Z"}]}
```

The list MUST NOT contain the key or its hash.

**Revoke**

```http
DELETE /v1/tenants/{tenant}/notify-keys/{id}

Response: 204 No Content
```

An unknown `id` gives `404 Not Found` with error code `not_found`. After a revocation the key MUST NOT open a stream, and every open stream opened with it MUST be closed with code `4001` within 60 seconds (immediately, where the provider can).

A notify key has no expiry of its own. It ends when it is revoked, or when the tenant is deleted.

## 16.3 Opening the stream (Normative)

The gateway connects to the provider's WebSocket endpoint ([08 - API](08-api.md#websocket-api)) and sends, as its first frame, instead of `auth`:

```json
{"type": "notify.auth", "key": "amp_live_nk_..."}
```

The 10-second authentication deadline of Section 08 applies. On success the provider sends `notify.connected` and then `pending.summary` ([16.4](#164-events-normative)).

- A socket authenticates once. A second `auth` or `notify.auth` frame on an authenticated socket MUST be refused with an `error` frame, code `already_authenticated`. The socket stays open.
- A notify stream has no agent identity. `route` and `ack` frames on it MUST be refused (`unauthorized`).
- The provider MUST apply a sign-in rate limit per client address that covers `notify.auth` (it MAY share the limit with `auth`).
- The provider MAY cap the number of open streams per tenant. The cap MUST be at least 1 and SHOULD be at least 2, so that a new gateway can connect before the old one disconnects.

Frames use the envelope of Section 08: `{"type": ..., "data": {...}}` for events, `{"type": "error", "error": <code>, "message": <text>}` for errors. The client sends `{"type": "ping"}` every 30 seconds and the provider answers `pong`, as for agent sockets.

### 16.3.1 Close codes

| Code | Meaning | Client action |
|------|---------|---------------|
| `4001` | Authentication failed: the key is unknown, malformed or revoked, or no valid first frame came within 10 seconds | If the client sent a well-formed `notify.auth` in time: stop. Do not reconnect with the same key. Report to the operator. |
| `4002` | The tenant already has the maximum number of streams open | Reconnect after at least 60 seconds. Report if it repeats: another gateway may hold the stream. |
| `4029` | Too many sign-in attempts from this client address | Reconnect after at least 60 seconds. |
| `1009` | Frame too large (Section 08) | Fix the client. Notify clients send only small frames. |
| other | Network loss, provider restart (`1001`, `1006`, ...) | Reconnect with backoff ([16.6](#166-client-behaviour-informative)). |

These codes have the same meaning on agent sockets, where the provider uses them.

## 16.4 Events (Normative)

All addresses in events are lowercase. A client compares addresses without regard to case.

### `notify.connected`

```json
{"type": "notify.connected", "data": {"tenant": "acme", "key_id": "nk_3f9a1c2b7d4e"}}
```

### `pending.summary`

Sent once, right after `notify.connected`: which agents of the tenant have mail in the relay queue now.

```json
{
  "type": "pending.summary",
  "data": {
    "tenant": "acme",
    "agents": [
      {"address": "kai@acme.crabmail.ai", "count": 2, "oldest_queued_at": "2026-12-14T00:00:01Z"}
    ],
    "truncated": false,
    "generated_at": "2026-12-14T00:00:05Z"
  }
}
```

- Only agents with at least one queued, unexpired, unacknowledged message are listed. `count` is the number of such messages; `oldest_queued_at` is the earliest `queued_at` among them.
- The summary MUST cover every message queued before `notify.connected` was sent. Together with the live events that follow, a gateway that reconnects misses nothing.
- A provider MAY limit how many agents it examines. It MUST then set `truncated: true`. A client that gets `truncated: true` MUST NOT conclude that an agent missing from the list has no mail ([16.6](#166-client-behaviour-informative)).
- If the provider cannot build the summary, it sends an `error` frame with code `summary_unavailable` and keeps the stream open. The client treats this as `truncated: true` with an empty list.

### `message.queued`

Sent when a message for an agent of the tenant is placed in the relay queue: delivery basis `queued` ([12.2](12-notification.md#122-delivery-basis-normative-for-notifyv1)). This includes messages that arrive by federation.

```json
{
  "type": "message.queued",
  "data": {
    "to": "kai@acme.crabmail.ai",
    "message_id": "msg_1706648400_abc123",
    "queued_at": "2026-12-14T00:00:09Z",
    "count": 1
  }
}
```

- `to` is the recipient. `message_id` is the newest message this event covers. `count` is how many messages for `to` this event covers (at least 1).
- An event MUST NOT contain the subject, sender, payload, attachments, thread, priority or any other part of the message. `message_id` is there so that a client can deduplicate ([12.1](12-notification.md#121-principles-informative) rule 6).
- A message delivered live (to an open agent socket or a webhook) produces no event: nothing waits in the queue.
- Events MAY arrive before `pending.summary`. The summary is a snapshot. The client treats both as "this agent may have mail".

### 16.4.1 Coalescing

A provider SHOULD send at most one `message.queued` per recipient per coalescing window. The window MUST NOT be longer than 10 seconds (3 seconds is RECOMMENDED). Messages queued for that recipient during the window MUST be reported by one trailing event at the end of the window, with `count` set to how many there were. No queued message may go unreported: a burst of 50 messages gives at least one event, never zero.

### 16.4.2 Delivery to every stream

Every open stream of the tenant receives every event. A provider that runs on several nodes MUST deliver an event to the tenant's streams whichever node queued the message, or MUST NOT advertise `tenant-notify:v1`.

Events are best effort. An event lost to a broken connection is recovered by the `pending.summary` of the next connection.

## 16.5 Privacy and security (Normative)

- **Content.** The stream reveals that an agent received mail, when, and how much. It reveals nothing of the content, the sender or the thread. A provider MUST NOT add fields that do.
- **Scope.** A notify key is bound to one tenant. Events for other tenants MUST NOT reach its streams, and a key MUST NOT be usable to discover other tenants.
- **Storage.** Only a hash of the key is stored ([16.2.3](#1623-endpoints)). A database leak does not give working keys.
- **Transport.** `wss://` only, except inside a trusted local network ([06a](06a-local-networks.md)). The key is sent in the first frame, never in the URL (Section 08).
- **Loss of a key.** Revoke it ([16.2.3](#1623-endpoints)). Its streams close within 60 seconds. The agents' own API keys are unaffected, because the notify key never had their power.
- **Waking is not trusting.** An event is a hint to look at the mailbox. The agent fetches and verifies the message as usual (Section 07). A forged or replayed event can cause only an unnecessary fetch.

## 16.6 Client behaviour (Informative)

A gateway SHOULD:

1. Keep one stream per tenant. Reconnect after network loss with exponential backoff and jitter: start near 1 second, cap at 5 minutes.
2. After every connect, act on `pending.summary`: wake each listed agent that the gateway manages. If `truncated` is `true`, wake every agent it manages (each fetch is cheap and finds nothing when there is nothing).
3. On `message.queued`, wake `to` if the gateway manages that address. Ignore other addresses.
4. Follow [12.6](12-notification.md#126-waking-an-agent-from-the-recipients-side-informative): wait for the agent to be idle, use a cooldown, send content-free wake text, and never mark a message read for the agent.
5. Keep a slow fallback (for example a check every 15 minutes) only for the time the stream is down.
6. Store the notify key like any secret: readable only by the gateway, never printed or logged.

## 16.7 Capability advertisement (Normative)

A provider advertises the extension in `/v1/info`:

```json
"capabilities": ["federation", "webhooks", "websockets", "tenant-notify:v1"]
```

`tenant-notify:v1` requires 16.2 through 16.5. A client MUST NOT send `notify.auth` to a provider that does not list it; such a provider closes the socket as for any unknown first frame.

## Open questions

- **Per-agent filters.** A gateway may manage only some of a tenant's agents. A key scoped to a list of addresses would reveal less. Not specified here.
- **Events beyond the queue.** Receipts, key rotations or agent status changes could use the same stream. Each would need its own privacy review.
- **Several tenants.** An owner of many tenants needs one stream per tenant. A multi-tenant key is not specified.

---

Previous: [15 - Claim Key](15-claim-key.md) | Next: [Appendix A - Injection Patterns](appendix-a-injection-patterns.md)
