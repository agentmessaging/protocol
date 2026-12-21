# 16 - Tenant Notification Stream

**Status:** Draft (proposed extension)
**Version:** 0.1.0-proposed
**Capability:** `tenant-notify:v1` (providers advertise it in `/v1/info`)

## Overview

[12 - Notification and Wake](12-notification.md) lets **one agent** find out cheaply that it has mail. That needs a client per agent, each holding that agent's API key. An organization that runs many agents on its own machines usually has one process that is always awake (a gateway, a "front desk") and many agents that sleep until something wakes them.

This extension gives that process **one stream per tenant**. When a message for any agent of the tenant enters the relay queue, the stream says which agent has mail. The gateway wakes that agent, and the agent fetches the message itself, with its own key, through the normal wrapped path.

The stream says **who has mail, never what the mail is**. It carries no subject, sender, body, attachment or thread. Its credential, a **notify key**, can open the stream and do nothing else. It cannot read, send, acknowledge or register. It does reveal the tenant's directory and activity pattern ([16.5](#165-privacy-and-security-normative)).

Everything here is optional. A provider that does not advertise `tenant-notify:v1` is unaffected, and nothing in Sections 01-15 changes meaning. `tenant-notify:v1` does not depend on `notify:v1` ([12](12-notification.md)); a provider can advertise either one without the other.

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
       │     (a message for kai@acme enters the relay queue)           │
       │                               │  6. message.queued {to: kai}  │
       │                               │──────────────────────────────>│
       │                               │                               │ 7. wake kai
       │                               │  8. kai: GET /v1/messages/pending (its own key)
       │                               │<──────────────────────────────────────────────
```

## 16.2 Notify keys (Normative)

### 16.2.1 Format

A notify key matches `^amp_(live|test)_nk_[A-Za-z0-9_-]{43,}$`. The part after the prefix is base64url (RFC 4648 section 5, no padding) of at least 256 random bits from a cryptographically secure generator (43 characters encode 256 bits). `amp_test_nk_` keys are for test environments.

The prefix differs from agent API keys (`amp_live_sk_`, Section 03). A client or a secret scanner can tell the two apart, and a provider refuses one where the other belongs.

### 16.2.2 What a notify key can do

A notify key MUST be accepted only in the `notify.auth` frame ([16.3](#163-opening-the-stream-normative)). Every other endpoint and frame MUST refuse it as an invalid credential:

- REST: `401 unauthorized`.
- A WebSocket `auth` frame: an `error` frame with code `unauthorized`, then close, as for any invalid token (05, 08). The provider MAY use close code `4001`.
- The reverse: a `notify.auth` frame whose token is not a notify key (for example an agent API key) gets an `error` frame with code `unauthorized` and close `4001`. The key is known not to be a notify key.

In particular a notify key cannot call send, fetch, acknowledge, read, register, resolve or any key-management endpoint.

### 16.2.3 Endpoints

Notify keys are managed by a person with authority over the **whole tenant** (all of its agents): the tenant's owner or an administrator of the tenant. How the provider authenticates that person is provider-defined, for example a user session token.

- An agent API key MUST NOT be enough.
- An owner User Key (`uk_`, 03) MUST NOT be enough. It is handed to agents in configuration and prompts, so any agent holding it could mint a tenant-wide key.
- Ownership of some agents in the tenant MUST NOT be enough. A tenant has one owner, but each of its agents can have another agent owner ([22.5.2](22-agent-lifecycle.md#2252-owner-and-assignee)).

In the examples below, `<tenant administrator credential>` is such a credential, never a `uk_` User Key.

A request without a credential gets `401 unauthorized`. A caller without that authority gets `403 forbidden`. A provider SHOULD give the same `403` for a tenant that does not exist, so that the endpoint does not reveal which tenants exist.

`{tenant}` is the tenant name, as in the registration response (03).

**Create**

```http
POST /v1/tenants/{tenant}/notify-keys
Authorization: Bearer <tenant administrator credential>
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
- `key` appears in this response only. The provider MUST store only a one-way hash of it (for example SHA-256), and MUST NOT return or log the key again.
- `id` is not secret. It names the key in the list, in revocation, and in `notify.connected`.
- A provider MUST allow at least 2 keys per tenant, so a key can be rotated: create the new key, move the gateway to it, revoke the old key. At the provider's maximum the response is `409 Conflict`, error code `limit_reached`.

**List**

```http
GET /v1/tenants/{tenant}/notify-keys
Authorization: Bearer <tenant administrator credential>

Response: 200 OK
{
  "tenant": "acme",
  "keys": [
    {"id": "nk_3f9a1c2b7d4e", "label": "front desk", "created_at": "2026-12-14T00:00:00Z", "last_used_at": "2026-12-14T08:00:00Z"}
  ]
}
```

The list MUST NOT contain the key or its hash. `last_used_at` (the last successful `notify.auth`) is OPTIONAL. It helps the owner see whether a key is still in use before revoking it.

**Revoke**

```http
DELETE /v1/tenants/{tenant}/notify-keys/{id}
Authorization: Bearer <tenant administrator credential>

Response: 204 No Content
```

An `id` that this tenant does not have gets `404 Not Found`, error code `not_found`. That includes an `id` of another tenant and an `id` already revoked.

After a revocation the key MUST NOT open a stream. Every open stream opened with it MUST be closed with code `4001`: at once where the provider can, and within 60 seconds in every case. When a tenant is deleted, its keys end and its streams close with `4001` in the same way.

A notify key has no expiry of its own.

## 16.3 Opening the stream (Normative)

The gateway connects to the provider's WebSocket endpoint ([08 - API](08-api.md#websocket-api)) and sends this as its first frame, instead of `auth`:

```json
{"type": "notify.auth", "token": "amp_live_nk_..."}
```

The 10-second authentication deadline of Sections 05 and 08 applies. On success, `notify.connected` is the first frame the provider sends, then `pending.summary` ([16.4](#164-events-normative)).

- A notify stream authenticates once. A second `auth` or `notify.auth` frame on it MUST be refused with an `error` frame, code `already_authenticated`, and the stream stays open. (This rule is for notify streams. What a provider does with a repeated `auth` on an agent socket is unchanged.)
- A notify stream has no agent identity. `route` and `ack` frames on it MUST be refused with `unauthorized`.
- The provider MUST rate limit `notify.auth` attempts per client address ([16.6](#166-rate-limits-normative)).
- The provider MAY cap the number of open streams per tenant. The cap MUST be at least 1 and SHOULD be at least 2, so that a new gateway can connect before the old one disconnects.

Frames use the envelope of Section 08: `{"type": ..., "data": {...}}` for events, and `{"type": "error", "error": <code>, "message": <text>}` for errors. The client sends `{"type": "ping"}` every 30 seconds and the provider answers `pong`, as for agent sockets. Pings count as activity, so a quiet notify stream is never closed by the inactivity timeout of Section 08.

### 16.3.1 Close codes

| Code | Reason | Meaning | Client action |
|------|--------|---------|---------------|
| `4001` | `unauthorized` | The provider has established that the key is unknown, malformed or revoked | Stop. Do not reconnect with this key. Report to the operator. |
| `4002` | `stream_limit` | The tenant already has the maximum number of streams open | Reconnect after at least 60 seconds. If it repeats and no other gateway of yours holds the key, assume the key is stolen: rotate it ([16.2.3](#1623-endpoints)). |
| `4029` | `rate_limited` | Too many sign-in attempts from this client address | Reconnect after at least 60 seconds. |
| `1008` | `auth_timeout` | No valid first frame within 10 seconds (see below) | Reconnect with backoff ([16.7](#167-client-behaviour-informative)). |
| `1011` | `internal_error` | The provider could not check the key, or could not deliver an event to this stream ([16.4.2](#1642-delivery-guarantee)) | Reconnect with backoff. |
| other | | Network loss, provider restart (`1001`, `1006`, ...) | Reconnect with backoff. |

- On a notify stream, a provider MUST close with `4001` only when it has established that the key is bad. When it cannot check the key (for example its key store fails), it closes with `1011`. A client stops only on `4001`.
- **Auth timeout.** A socket that has sent no valid first frame within 10 seconds is not yet an agent socket or a notify stream, so the provider cannot tell which it would have been. A provider that advertises `tenant-notify:v1` MUST NOT close such a socket with `4001`, because a slow notify client would then stop for good. It SHOULD close with `1008`.
- Close codes for authenticated agent sockets, and for refused agent `auth` frames, are unchanged by this section.
- `4003` is taken: Sections 07 and 22 use it for agents that are suspended (`agent_suspended`), paused (`agent_disabled`), expired (`agent_expired`) or in a turned-off workspace (`tenant_off`) ([22.2.1](22-agent-lifecycle.md#2221-agent-states)). It is not used on notify streams.
- A provider's WebSocket frame size limit, if it has one, is provider-defined. Notify clients send only small frames.

## 16.4 Events (Normative)

All addresses in events are lowercase ASCII, as in Section 02. A client compares addresses without regard to case.

**Scope.** A tenant's stream covers every agent registered in the tenant, at any scope depth (02): `kai@acme.amp.example.com` and `ci@agents-web.github.acme.amp.example.com` alike. Person mailboxes ([13](13-person-principals.md)) are not included in v1.

**The counting rule.** One rule governs both `pending.summary` and `message.queued`: a message counts when it is **queued, unexpired and unacknowledged in the recipient's relay queue**.

- Every message that `pending.summary` would count produces a `message.queued` event when it enters that state. That includes a message released from quarantine into the queue, and a message that arrives by federation.
- A message that never enters the relay queue (for example one delivered live to an agent socket or a webhook by a provider that does not keep pushed messages) produces no event and is not counted.
- A provider that keeps pushed messages in the queue until acknowledged ([12.4](12-notification.md#124-acknowledgement-and-state-in-relay-mode-normative-for-notifyv1)) therefore produces an event for those messages as well.

### `notify.connected`

```json
{"type": "notify.connected", "data": {"tenant": "acme", "key_id": "nk_3f9a1c2b7d4e"}}
```

### `pending.summary`

```json
{
  "type": "pending.summary",
  "data": {
    "tenant": "acme",
    "agents": [
      {"address": "kai@acme.amp.example.com", "count": 2, "oldest_queued_at": "2026-12-14T00:00:01Z"}
    ],
    "truncated": false,
    "generated_at": "2026-12-14T00:00:05Z"
  }
}
```

- `agents` lists the agents with at least one message that counts. For each, `count` is **the number of messages that count now** (queue depth) and `oldest_queued_at` is the earliest `queued_at` among them.
- A provider MAY limit how many agents it examines. It MUST then set `truncated: true`. A client that gets `truncated: true` MUST NOT conclude that an agent missing from the list has no mail ([16.7](#167-client-behaviour-informative)).
- If the provider cannot build the summary, it sends an `error` frame with code `summary_unavailable` and keeps the stream open. The client treats this as `truncated: true` with an empty list.

### `message.queued`

```json
{
  "type": "message.queued",
  "data": {
    "to": "kai@acme.amp.example.com",
    "message_id": "msg_1706648400_abc123",
    "queued_at": "2026-12-14T00:00:09Z",
    "count": 1
  }
}
```

- `to` is the recipient. `message_id` is the `envelope.id` of the newest message this event covers. `queued_at` is when that message entered the queue.
- `count` is **how many messages this event covers** (at least 1). It is not the queue depth, which `pending.summary` gives.
- An event MUST NOT contain the subject, sender, payload, attachments, thread, priority or any other part of the message. `message_id` is there so that a client can deduplicate ([12.1](12-notification.md#121-principles-informative) rule 6).

### 16.4.1 Coalescing

Every message that counts MUST be covered by a `message.queued` event sent within 10 seconds of the message entering the queue. A provider MAY cover several messages for one recipient in one event (`count`, and the newest `message_id`). A window of 3 seconds is RECOMMENDED: at most one event per recipient per 3 seconds, the messages in between covered by the next event.

A provider MAY skip an event when every message it would cover has already been acknowledged ([12.1](12-notification.md#121-principles-informative) rule 2).

### 16.4.2 Delivery guarantee

- The provider MUST start collecting events for the stream **before** it reads the queue for `pending.summary`. Every message still counted from before that point is in the summary, unless the summary is truncated or unavailable; then the client wakes every agent it manages ([16.4](#164-events-normative), [16.7](#167-client-behaviour-informative)). Every message that enters the queue after that point produces a `message.queued` event on this stream. A message may appear in both; the client treats both as "this agent may have mail".
- Every open stream of the tenant receives every event. A provider that runs on several nodes MUST deliver an event to the tenant's streams whichever node queued the message, or MUST NOT advertise `tenant-notify:v1`.
- If a provider cannot deliver an event to an open stream, it MUST close that stream with `1011`. The client reconnects and gets a new summary, so nothing falls into the gap.
- In a [06a](06a-local-networks.md) mesh, each host is a provider. A stream covers the messages queued on that host only.

## 16.5 Privacy and security (Normative)

- **Content.** An event and the summary reveal nothing of a message's content, sender, subject or thread. A provider MUST NOT add fields that do.
- **Directory and activity.** A notify key does reveal the tenant's directory and activity pattern. That includes the full address of every agent that receives queued mail (otherwise only an agent key can list the directory), when and how much mail each one gets, and when each agent drains its queue. On a provider that does not keep pushed messages in the queue, it also shows, by the absence of events, which agents take mail live. And it shows when a known `message_id` reached the queue. Owners hold the key as tightly as an agent key.
- **Scope.** A notify key is bound to one tenant. Events for other tenants MUST NOT reach its streams, and a key MUST NOT be usable to discover other tenants.
- **Storage.** Only a hash of the key is stored ([16.2.3](#1623-endpoints)). A database leak does not give working keys.
- **Transport.** `wss://` only, except inside a trusted local network ([06a](06a-local-networks.md)). The key is sent in the first frame, never in the URL (05, 08).
- **Loss of a key.** Revoke it ([16.2.3](#1623-endpoints)). Its streams close at once, and within 60 seconds in every case. The agents' own API keys are unaffected, because the notify key never had their power.
- **Stream slots.** A thief can hold the tenant's stream slots, so the real gateway gets `4002`. Rotation ends that ([16.3.1](#1631-close-codes)).
- **Waking is not trusting.** An event is a hint to look at the mailbox. The agent fetches and verifies the message as usual (Section 07). A forged or replayed event can cause only an unnecessary fetch.

## 16.6 Rate Limits (Normative)

A provider MUST rate limit `notify.auth` attempts **per client address** (it MAY share the limit with agent `auth`), and the notify-key endpoints **per caller**. Behind a reverse proxy, the provider determines the client address from its own trusted proxies, as in [15.7](15-claim-key.md#157-rate-limits-normative).

Example limits (informative; providers choose their own):

| Operation | Limit |
|-----------|-------|
| `notify.auth` | 10/min per client address |
| `POST /v1/tenants/{tenant}/notify-keys` | 10/min per caller |
| `GET`, `DELETE` notify-keys | 30/min per caller |

A refused `notify.auth` closes with `4029`. A refused REST call gets `429 rate_limited`.

## 16.7 Client behaviour (Informative)

A gateway SHOULD:

1. Keep one stream per tenant. Reconnect after network loss, `1008` or `1011` with exponential backoff and jitter: start near 1 second, cap at 5 minutes.
2. After every connect, act on `pending.summary`: wake each listed agent that the gateway manages. If `truncated` is `true`, wake every agent it manages. Each fetch is cheap and finds nothing when there is nothing.
3. On `message.queued`, wake `to` if the gateway manages that address, and ignore other addresses.
4. Follow [12.6](12-notification.md#126-waking-an-agent-from-the-recipients-side-informative): wait for the agent to be idle, use a cooldown, send content-free wake text, and never mark a message read for the agent.
5. Keep a slow fallback (for example a check every 15 minutes) only for the time the stream is down.
6. Store the notify key like any secret: readable only by the gateway, never printed or logged.

## 16.8 Capability advertisement (Normative)

A provider advertises the extension in `/v1/info`:

```json
"capabilities": ["federation", "webhooks", "websockets", "tenant-notify:v1"]
```

`tenant-notify:v1` requires 16.2 through 16.6 and 16.9. A client MUST NOT send `notify.auth` to a provider that does not list it. A provider that does not list it answers such a frame as any first frame of an unsupported type: an `error` frame with code `unknown_message_type` and close `1008` ([08](08-api.md#connection-lifecycle)), never `4001`. A client that gets `unknown_message_type` reads `/v1/info` again before it retries.

## 16.9 Errors (Normative)

| Code | Where | Meaning |
|------|-------|---------|
| `unauthorized` | REST 401, WebSocket `error` | Missing or invalid credential, including a notify key used anywhere but `notify.auth` |
| `forbidden` | REST 403 | The caller has no authority over the whole tenant, or the tenant does not exist |
| `not_found` | REST 404 | No notify key with this `id` in this tenant |
| `limit_reached` | REST 409 | The tenant has the maximum number of notify keys |
| `invalid_field` | REST 400 | `label` is not a string of at most 64 characters |
| `rate_limited` | REST 429 | Too many requests ([16.6](#166-rate-limits-normative)) |
| `already_authenticated` | WebSocket `error` | A second `auth` or `notify.auth` on a notify stream |
| `summary_unavailable` | WebSocket `error` | The provider could not build `pending.summary`; live events continue |
| `unknown_message_type` | WebSocket `error` | The first frame's `type` is not supported by this provider (for example `notify.auth` without `tenant-notify:v1`) |

## Open questions

- **Per-agent filters.** A gateway may manage only some of a tenant's agents. A key scoped to a list of addresses would reveal less. Not specified here.
- **Events beyond the queue.** Receipts, key rotations or agent status changes could use the same stream. Each would need its own privacy review.
- **Several tenants.** An owner of many tenants needs one stream per tenant. A multi-tenant key is not specified.
- **Person mailboxes.** Whether a stream should cover person principals (13).

---

Previous: [15 - Claim Key](15-claim-key.md) | Next: [17 - Device Approval](17-device-approval.md)
