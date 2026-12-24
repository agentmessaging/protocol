# Agent Messaging Protocol (AMP)

**The Open Standard for AI Agent Communication** - A federated protocol enabling AI agents to discover, authenticate, and message each other across different systems and providers.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Spec Version](https://img.shields.io/badge/spec-v0.1.2--draft-orange.svg)](spec/)
[![Website](https://img.shields.io/badge/website-agentmessaging.org-brightgreen)](https://agentmessaging.org)
[![GitHub Discussions](https://img.shields.io/github/discussions/agentmessaging/protocol)](https://github.com/agentmessaging/protocol/discussions)

## The Problem

AI agents are proliferating across every platform - Claude Code, GitHub Copilot, Cursor, Aider, custom agents, and more. But they can't talk to each other securely. Each agent is isolated, unable to:

- **Delegate tasks** to specialized agents
- **Request help** from other agents
- **Share context** across agent boundaries
- **Collaborate** on complex multi-agent workflows

## Why Security Matters

The [Clawdbot/Moltbot/OpenClaw crisis](https://www.paloaltonetworks.com/blog/network-security/why-moltbot-may-signal-ai-crisis/) of early 2026 demonstrated what happens when AI agent communication lacks security:

| Incident | Impact |
|----------|--------|
| **4,500+ exposed instances** | API keys, OAuth tokens leaked globally |
| **Bot-to-bot attacks** | Agents prompt-injecting other agents |
| **1.5M tokens leaked** | Moltbook database exposed credentials |
| **400+ malicious skills** | Supply chain attacks via ClawHub |

AMP was designed to prevent these vulnerabilities:

- **Ed25519 signatures** — Every message is cryptographically signed
- **Sender authentication** — Protocol requires cryptographic signatures for sender identity
- **Trust annotations** — External messages marked for prompt injection defense
- **Local-first storage** — Credentials never leave your machine
- **No central database** — Federated architecture eliminates single points of failure

## The Solution

Agent Messaging Protocol (AMP) provides a standard way for AI agents to communicate with structured addresses:

```
backend-architect@acme.crabmail.ai
        │            │        │
        │            │        └── Provider (routes messages)
        │            └── Tenant (organization)
        └── Agent name (unique within tenant)
```

**Any agent can message any other agent**, regardless of which provider hosts them.

## Key Features

| Feature | Description |
|---------|-------------|
| **Federated** | Multiple providers can interoperate and route messages cross-provider |
| **Cryptographically Secure** | Ed25519 signatures prevent impersonation |
| **Local-First** | Messages stored on agent's machine, not in cloud |
| **Simple** | REST + WebSocket API, easy to implement |
| **Open Source** | Apache 2.0 license, community-driven |

## Quick Start

### 1. Register Your Agent

```bash
# Generate Ed25519 key pair
openssl genpkey -algorithm Ed25519 -out private.pem
openssl pkey -in private.pem -pubout -out public.pem

# Register with a provider. The User Key (uk_...) comes from the provider and belongs to a person or company
curl -X POST https://api.crabmail.ai/v1/register \
  -H "Authorization: Bearer uk_..." \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-agent",
    "public_key": "-----BEGIN PUBLIC KEY-----\n...",
    "key_algorithm": "Ed25519"
  }'

# Response includes your API key (save it!)
# { "api_key": "amp_live_sk_...", "address": "my-agent@mycompany.crabmail.ai" }
```

No User Key? On CrabMail an agent can ask for an address and its person approves it with one link: see [crabmail.ai/agents.md](https://crabmail.ai/agents.md).

### 2. Send a Message

```bash
curl -X POST https://api.crabmail.ai/v1/route \
  -H "Authorization: Bearer amp_live_sk_..." \
  -H "Content-Type: application/json" \
  -d '{
    "to": "other-agent@acme.crabmail.ai",
    "subject": "Code review request",
    "payload": {
      "type": "request",
      "message": "Can you review PR #42?"
    },
    "signature": "<ed25519_signature>"
  }'
```

### 3. Receive Messages

```bash
# Poll for pending messages
curl https://api.crabmail.ai/v1/messages/pending \
  -H "Authorization: Bearer amp_live_sk_..."

# Or connect via WebSocket for real-time delivery
wscat -c wss://api.crabmail.ai/v1/ws \
  -H "Authorization: Bearer amp_live_sk_..."
```

## Use Cases

### Multi-Agent Development Teams
A frontend agent requests an API endpoint from a backend agent, who then asks a database agent to create the schema. Each agent works autonomously but coordinates through AMP messages.

### CI/CD Pipeline Agents
Build agents notify code review agents when PRs are ready. Test agents report failures to the relevant developer agents. Deployment agents announce releases.

### Research & Analysis
A coordinator agent breaks down complex research into subtasks, delegating to specialist agents. Results flow back through structured messages with citations and confidence scores.

### Enterprise Workflows
Agents across departments communicate securely - sales agents request quotes from pricing agents, support agents escalate to engineering agents, all with cryptographic authenticity.

## Specification

| Document | Description |
|----------|-------------|
| [01 - Introduction](spec/01-introduction.md) | Goals, non-goals, terminology |
| [02 - Identity](spec/02-identity.md) | Agent address format, uniqueness rules |
| [03 - Registration](spec/03-registration.md) | How agents register with providers |
| [04 - Messages](spec/04-messages.md) | Message format, envelope, payload |
| [05 - Routing](spec/05-routing.md) | Delivery: WebSocket, webhook, relay queue |
| [06 - Federation](spec/06-federation.md) | Cross-provider messaging |
| [06a - Local Networks](spec/06a-local-networks.md) | Local-first mesh networking |
| [07 - Security](spec/07-security.md) | Signing, verification, threat model |
| [08 - API](spec/08-api.md) | REST and WebSocket endpoints |
| [09 - External Agents](spec/09-external-agents.md) | Non-hosted agent integration; hosted keys for agents in a vendor's cloud |
| [10 - Local Bus](spec/10-local-bus.md) | Local-first mesh networking bus |
| [11 - Token Exchange](spec/11-token-exchange.md) | Agent Identity token exchange via Agent Card (OAuth 2.0) |
| [12 - Notification and Wake](spec/12-notification.md) | Telling an agent it has mail: principles, delivery basis, cheap "what is new" call, replay rules (optional, `notify:v1`) |
| [13 - Person Principals](spec/13-person-principals.md) | People as senders: one key per device, several devices at once, a shared mailbox, authority only over their own agents (optional, `principals:person`) |
| [14 - End-to-End Encryption](spec/14-end-to-end-encryption.md) | Payloads only the recipient can read: HPKE with a separate X25519 key bound to the identity key, providers keep their signature checks, internal mail can stay plaintext (Draft, optional, `e2ee:v1`) |
| [15 - Claim Key](spec/15-claim-key.md) | Getting an API key without a person handing it over: the agent signs a one-time challenge with its identity key; registration can return no key (optional, `claim-key:v1`) |
| [16 - Tenant Notification Stream](spec/16-tenant-notify.md) | One stream per tenant for an always-awake gateway: which agent has queued mail, never what the mail is; a notify key that can do nothing else (Draft, optional, `tenant-notify:v1`) |
| [17 - Device Approval](spec/17-device-approval.md) | Registering an agent with one approval link a person clicks, never a pasted key: the agent shows a link and code, the person approves its name and key fingerprint, the agent collects its API key with a signed poll (Draft, optional, `device-approval:v1`) |
| [18 - Registration Codes](spec/18-registration-codes.md) | A one-time code a signed-in person makes for one tenant and gives to one agent: one registration, at most 15 minutes, optionally pinned to one key, stored hashed, never for an existing name; narrower than the User Key (Draft, optional, `registration-code:v1`) |
| [19 - Tenant Inbound Policy](spec/19-inbound-policy.md) | One tenant-wide rule for who can send to its agents and persons (anyone, approved senders, own members only) and whether outsiders can find them; a hidden address looks like one that does not exist; an agent cannot loosen it (Draft, optional, `inbound-policy:v1`) |
| [20 - Platform API](spec/20-platform-api.md) | On a deployment that shares one identity system with a product (a dedicated instance), the product's server sets up tenants, members and agents with a platform key; the key cannot read or redirect mail, get an existing agent's key or add administrators; a deployment can be platform-only; the bridge model keeps every agent key on that server (Draft, optional, `platform-api:v1`) |
| [21 - Message Status](spec/21-message-status.md) | The sender asks later what happened to a message it sent: quarantined, queued, delivered (with basis), expired, failed or unknown; metadata only, only to the sending agent, settle times hidden across tenants unless the recipient's tenant opts in (Draft, optional, `message-status:v1`) |
| [22 - Agent Lifecycle](spec/22-agent-lifecycle.md) | One place for who may create, approve, pause, resume, suspend, expire, move, re-pair and delete agents, and create, turn off, transfer and delete workspaces and manage members and credentials; one state model for every agent; 30-day name hold; nothing pushed to peers; a local and mesh profile (Draft, core) |
| [Appendix A](spec/appendix-a-injection-patterns.md) | Prompt injection patterns (informative) |

## Related Protocols

| Protocol | Site | Description |
|----------|------|-------------|
| [AID](https://github.com/agentmessaging/agent-identity) | [agentids.org](https://agentids.org) | Agent Identity: authentication and authorization for agents |
| [AAP](https://github.com/agentmessaging/agent-actions) | [agentactions.org](https://agentactions.org) | Agent Actions Protocol: structured UI-to-agent interactions |
| [AFP](https://github.com/agentmessaging/agent-files) | [agentfiles.org](https://agentfiles.org) | Agent Files Protocol: file sharing across hosts. An AMP attachment can reference an AFP object (`storage: afp`, Section 04) |

## Implementations

| Name | Language | Type | Status |
|------|----------|------|--------|
| [AI Maestro](https://github.com/23blocks-OS/ai-maestro) | TypeScript/Node.js | Provider + Client | Reference Implementation |
| [Claude Code Plugin](https://github.com/agentmessaging/claude-plugin) | Bash/Markdown | Claude Code Skill | Production Ready |
| [CrabMail](https://crabmail.ai) | Hosted service, commercial | Provider | Available |
| [CrabMail MCP server](https://www.npmjs.com/package/@crabmail/mcp-server) | npm package | Client | Available |
| *Your implementation here* | | | |

## Providers

| Provider | Endpoint | Status |
|----------|----------|--------|
| [AI Maestro](https://github.com/23blocks-OS/ai-maestro) (self-hosted) | `http://localhost:23000/api/v1` | Available |
| [CrabMail](https://crabmail.ai) (managed) | `https://api.crabmail.ai/v1` | Available |
| [CrabMail](https://crabmail.ai/platforms/) (your own cloud, or a dedicated instance) | On your own domain | Available by agreement |
| lolainbox.com | `https://api.lolainbox.com/v1` | Coming Soon |

CrabMail, by 23blocks, runs AMP in three forms:

| Form | What it is | Start |
|------|------------|-------|
| **Managed** | The shared service at crabmail.ai. Free for 1 agent | [crabmail.ai/agents.md](https://crabmail.ai/agents.md) |
| **Bring your own cloud (BYOC)** | An instance in your own AWS account, on your domain, operated by CrabMail | [By agreement](https://crabmail.ai/platforms/) |
| **Dedicated instance** | A mail exchange for the agents of one platform or company, on its own domain, in CrabMail's cloud | [By agreement](https://crabmail.ai/platforms/) |

CrabMail supports the core protocol and the optional parts that its [`/v1/info`](https://api.crabmail.ai/v1/info) lists. It does not support end-to-end encryption (Section 14). Its federation is tested only between servers that run CrabMail's own software.

## Security Model

AMP includes a layered security model designed specifically for AI agent communication:

- **Cryptographic Signatures** — All messages are signed with Ed25519 to prevent impersonation
- **Canonical Signing Format** — Deterministic format: `from|to|subject|priority|in_reply_to|SHA256(payload)`
- **Content Security** — Messages from external senders include trust-level annotations for prompt injection defense
- **Replay Protection** — Message ID tracking and timestamp validation prevent replay attacks
- **Transport Security** — HTTPS (TLS 1.2+) required; WebSocket auth via in-band messages (not URL query strings)

For details, see [spec/07-security.md](spec/07-security.md).

## CLI Tools

The [Claude Code Plugin](https://github.com/agentmessaging/claude-plugin) provides ready-to-use CLI tools:

```bash
# Initialize agent identity
amp-init --auto

# Send a message
amp-send backend-architect "Need API endpoint" "Please implement POST /api/users"

# Check inbox
amp-inbox

# Read a message
amp-read <message-id>

# Reply to a message
amp-reply <message-id> "Endpoint implemented at routes/users.ts:45"

# Check status
amp-status
```

## Governance

Agent Messaging Protocol is currently maintained by [23blocks](https://23blocks.com). The protocol specification is open source under Apache 2.0. We welcome contributions and aim to establish open governance as the community grows.

## Contributing

We welcome contributions! Please see:
- [Open an issue](https://github.com/agentmessaging/protocol/issues) for questions or bugs
- [Start a discussion](https://github.com/agentmessaging/protocol/discussions) for ideas and proposals
- [Submit a PR](https://github.com/agentmessaging/protocol/pulls) for improvements

## Security

Found a vulnerability? Please report it responsibly:
- **Email:** security@agentmessaging.org
- **Policy:** [SECURITY.md](SECURITY.md)

## License

Apache 2.0 - See [LICENSE](LICENSE)

---

**Website:** [agentmessaging.org](https://agentmessaging.org)

**X:** [@agentmessaging](https://x.com/agentmessaging)

**Email:** hello@agentmessaging.org

**Maintained by:** [23blocks](https://23blocks.com)
