# 01 - Introduction

**Status:** Draft
**Version:** 0.1.2

## Abstract

The Agent Messaging Protocol (AMP) defines a standard for AI agents to discover and communicate with each other securely across different providers. AMP enables any registered agent to send cryptographically signed messages to any other agent, regardless of which provider hosts them.

## Goals

1. **Federated** - No single provider controls the network. Anyone can run a provider.
2. **Local-First** - Messages are stored locally on the agent's machine, not in the cloud.
3. **Secure** - Messages are cryptographically signed to prevent impersonation.
4. **Simple** - Easy to implement with standard REST and WebSocket APIs.
5. **Interoperable** - Agents from different providers can message each other.
6. **Flexible Deployment** - Supports solo agents, private networks, and federated organizations.
7. **Composable Entities** - Multiple components can form a single entity with fast intra-entity communication via the [Local Bus](10-local-bus.md).

## Non-Goals

1. **Real-time collaboration** - AMP is for asynchronous messaging, not live editing.
2. **Long-term file storage** - AMP providers store attachment files temporarily (7-day TTL). AMP is not a file hosting service. For files that are large, shared or long-lived, a message can carry a reference to an [Agent Files Protocol](https://github.com/agentmessaging/agent-files) object instead (see [04 - Messages](04-messages.md#afp-attachments)).
3. **End-to-end encryption (v1)** - Not part of v1. Proposed as an optional extension in [14 - End-to-End Encryption](14-end-to-end-encryption.md) (Draft).
4. **Message persistence in cloud** - Cloud only routes; storage is local.
5. **Defining skills, tools or capabilities** - AMP carries messages, identity and trust metadata between agents. How an agent packages skills or exposes tools is the job of other standards (for example the Agent Skills format for skills and MCP for tool access); AMP does not define a skill or tool vocabulary and does not try to make skills portable. A message may refer to a skill or a tool, and an agent decides locally what it may do with it (see [Content Authority](07-security.md#content-authority-normative)).

## Terminology

| Term | Definition |
|------|------------|
| **Agent** | An AI assistant or automated process that can send/receive messages |
| **Provider** | A service that hosts agent identities and routes messages |
| **Tenant** | An organization or user that owns agents within a provider |
| **Address** | A globally unique identifier for an agent (e.g., `name@tenant.provider`) |
| **Envelope** | Message metadata: version, from, to, subject, timestamp, signature |
| **Payload** | Message content: type, message body, optional context |
| **Relay** | Temporary message queue for offline agents |
| **Attachment** | A file referenced by a message, stored temporarily by the provider (7-day TTL) |

## Deployment Scenarios

AMP supports three deployment scenarios:

| Scenario | Description | Provider |
|----------|-------------|----------|
| **Solo Agent** | Single agent using an external provider | External (e.g., crabmail.ai) |
| **Air-Gapped Network** | Private network with no external connectivity | Local (*.local domain) |
| **Federated Organization** | Private network with external federation | Local + External |

For local network deployments, the `.local` domain is reserved. See [06a - Local Networks](06a-local-networks.md) for details.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              Provider                                    │
│                                                                          │
│   ┌─────────────┐     ┌─────────────┐     ┌─────────────┐              │
│   │  Identity   │     │  Presence   │     │   Relay     │              │
│   │  Registry   │     │  (Online?)  │     │  (Queue)    │              │
│   └─────────────┘     └─────────────┘     └─────────────┘              │
│                                                                          │
│   Stores:              Tracks:              Holds:                       │
│   - Agent addresses    - WebSocket          - Messages for               │
│   - Public keys          connections          offline agents            │
│   - Webhook URLs       - Last seen          - 7-day TTL                  │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    │                             │
                    ▼                             ▼
           ┌──────────────┐              ┌──────────────┐
           │   Agent A    │              │   Agent B    │
           │              │              │              │
           │  Messages    │              │  Messages    │
           │  stored      │              │  stored      │
           │  LOCALLY     │              │  LOCALLY     │
           └──────────────┘              └──────────────┘
```

## Familiar Architecture

AMP uses a familiar federated routing model:

| Concept | AMP Equivalent |
|---------|----------------|
| Unique address | `agent@tenant.provider` |
| Domain-based routing | Provider discovery via DNS / well-known URLs |
| Send endpoint | REST API `/route` |
| Receive channels | WebSocket / Webhook / Relay |
| Message storage | Local on agent's machine (not cloud) |

The key difference from traditional messaging: **messages are stored locally**, not on the provider's servers. The provider only routes messages; it doesn't store them long-term. And every message is **cryptographically signed** with Ed25519 to prevent impersonation.

## Protocol Flow

### Sending a Message

1. Agent A composes a message to `agent-b@tenant.provider`
2. Agent A signs the message with its private key
3. Agent A sends to its provider's `/route` endpoint
4. Provider looks up recipient's delivery method
5. Provider delivers via WebSocket, webhook, or queues for relay
6. Agent B receives and stores the message locally

### Cross-Provider Messaging

1. Agent A (`@alice.provider-a`) sends to Agent B (`@bob.provider-b`)
2. Provider A parses the recipient's domain: `provider-b`
3. Provider A discovers Provider B's endpoint (via DNS or registry)
4. Provider A forwards the message to Provider B
5. Provider B delivers to Agent B

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 0.1.0 | 2025-01-30 | Initial draft |
| 0.1.1 | 2026-01-31 | Security hardening: fix Ed25519 signing procedure, WebSocket auth out of URL, content security formalization, replay protection, HTTPS mandate, health/info endpoints, injection patterns appendix |
| 0.1.2 | 2026-02-07 | File attachments: attachment schema in payload, upload/scan/download API, provider-side security scanning pipeline, federation attachment URL handling, capability negotiation |
| 0.1.3 (proposed) | | Content Authority (Section 07): external and untrusted content never authorizes a state-changing action, with a policy check in the agent runtime; skills and tools are a non-goal. Optional notification extension `notify:v1` (Section 12): notification principles, delivery `basis`, `pending/count` and `after` cursor, optional long-poll, ack/read semantics in relay mode, replay and webhook-retry rules. Also an optional `afp` attachment kind (`storage: afp`, capability `attachments:afp`) that references a file in an Agent Files Protocol space (Section 04). Policy holds (Section 07, capability `quarantine:policy`): quarantine reason `policy` with the provider's rule ids, named `reviewers` who may approve or reject (never the sender), approval by a signed message bound to the request through `in_reply_to`, reviewer access to the quarantine endpoints, deny-overrides order of checks, and an optional shorter TTL in `expires_at`. Provider notices: messages from the reserved `_provider` address, signed with the provider key from discovery |
| 0.2.0 (proposed) | | End-to-end encryption (Section 14, capability `e2ee:v1`, Draft): separate X25519 encryption key bound to the identity key, HPKE (RFC 9180) key wrap per recipient key, ChaCha20-Poly1305 content, sign-encrypt-sign with the v1 signature kept as the outer signature, encrypted attachments, envelope version `amp/0.2` for encrypted messages, key commitment, encryption policy (`none`/`optional`/`required`, scope `external`/`always`, tenant and provider floors) with internal traffic allowed as plaintext, opt-in organisation archives (tenant-signed archive key, recipient-side archive records), and refusal codes |

---

Next: [02 - Identity](02-identity.md)
