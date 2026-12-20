# 22 - Agent Lifecycle

**Status:** Draft
**Version:** 0.1.0-proposed
**Capability:** none (core: applies to every provider, as limited in [22.0](#220-scope-normative))

## Overview

Agents, workspaces, members and credentials are created, approved, paused, moved and deleted in many sections: 03, 07, 15 to 21. This section is the **one place** that says, for each object and each operation, **who may** do it, what has to hold first, what the result is, and what a refused caller gets. Where another section holds the detailed rule, this section states the lifecycle rule in one line and links to it. Where the two would differ, this section and the section it links to were written to agree; a provider that finds a difference SHOULD report it as a defect of the specification.

The rules come from nine decisions of the maintainer (D1 to D9, 2026-12-19). Each subsection names the decision it carries. A few rules follow from a decision without being written in it word for word; they are marked **(derived from Dn)**.

A **workspace** is what other sections call a **tenant** (03, 16, 19, 20). This section says "workspace"; field names and paths keep `tenant`.

Sections are marked **Informative** (guidance) or **Normative**. The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

## 22.0 Scope (Normative)

- Every provider follows the rules on **agents** ([22.5](#225-agents-normative)) and **credentials** ([22.6](#226-credentials-normative)), and [22.7](#227-what-other-providers-learn-normative).
- A provider that has **person accounts and workspaces with roles** also follows [22.3](#223-workspaces-normative) and [22.4](#224-members-and-roles-normative).
- A **local or mesh provider** ([06a](06a-local-networks.md)) follows [22.9](#229-local-and-mesh-providers-normative) instead where 22.9 says so.
- A rule about an optional extension (15 to 21) binds only a provider that advertises it.
- The operations are REQUIRED; how a person reaches them (a dashboard, an app) is provider-defined. A provider that offers an operation through its REST API MUST use the shape in [08 Lifecycle Management](08-api.md#lifecycle-management-persons), so that clients work with every provider.

## 22.1 Actors (Normative)

| Actor | Who it is | How it authenticates |
|-------|-----------|----------------------|
| **Person** | A human with an account at the provider that can sign in ([19](19-inbound-policy.md#overview) "person account") | The provider's own sign-in (provider-defined, for example a session) |
| **Workspace owner** | The one person who owns a workspace (D1) | As a person |
| **Workspace admin** | A person with the role `admin` in the workspace (D7) | As a person |
| **Member** | A person with the role `member` in the workspace | As a person |
| **Agent owner** | The person who owns an agent ([22.5.2](#2252-owner-and-assignee)) (D2) | As a person |
| **Assignee** | The owner or a member an agent is for (`for_user_id`, [20](20-platform-api.md#terms)); a label that gives the right to pause and nothing else (D3) | As a person |
| **The agent itself** | The agent, as [03](03-registration.md#who-is-the-agent-itself) defines it: its API key, a proof of possession of its identity key, or provider-attributed context | As 03 says |
| **Platform** | A product server with a platform key ([20](20-platform-api.md)), for the workspaces in its scope | Platform key, only under `/v1/platform/` |
| **Provider operator** | Whoever runs the provider, with a **provider-wide credential**, used only for an [administrator reset](03-registration.md#administrator-reset) and for [suspension](07-security.md#agent-suspension). It is never handed to agents (D7) | Provider operator credential |

Rules:

- The workspace owner has every right a workspace admin has in that workspace **(derived from D1)**.
- A person acts only for themselves. Holding a credential that is handed to agents (an agent API key, a User Key, a registration code, a notify key, a platform key) never makes the holder one of the person actors above ([16.2.3](16-tenant-notify.md#1623-endpoints), [19.5](19-inbound-policy.md#195-settings-endpoint-normative)).
- The provider operator credential is not a person credential: it does not act as a workspace owner or admin, and the endpoints of [08 Lifecycle Management](08-api.md#lifecycle-management-persons) refuse it with `401 unauthorized` (D7).
- **Another agent never acts on an agent** (D5). An agent API key manages only its own agent ([08 Agent Management](08-api.md#agent-management)).
- "Manual admin approval" ([07](07-security.md#registration-without-owner-auth)) means device approval ([17](17-device-approval.md)) in which only workspace admins may approve (D7).

## 22.2 States (Normative)

### 22.2.1 Agent states

| State | Entered by | Left by |
|-------|-----------|---------|
| `active` | Creation | Any of the states below |
| `paused` | A pause ([22.5.3](#2253-pause-suspend-expire)) | A resume |
| `suspended` | The provider ([07](07-security.md#agent-suspension)) | The provider only (an unsuspend, or the suspension's own `expires_at`) |
| `expired` | Its end date (`expires_at`) passes | A renewal, which is a resume |
| `deleted` | A delete ([22.5.5](#2255-delete-and-name-hold)) | Never. The name is **held** for 30 days, then free |

**One name.** This specification calls the owner-side stop **paused**. Sections [15](15-claim-key.md#156-errors-normative) and [20](20-platform-api.md#2056-agent-status) call the same state **disabled**: the wire values stay as they are (`status: "disabled"`, `disabled_by`, the field `disabled`, the code `agent_disabled`, WebSocket close reason `agent_disabled`). "Disabled" in any section means paused.

The states can hold together (for example paused and suspended). When more than one holds, the agent's own calls get the code of the first in this order: suspended, expired, paused **(derived from D3)**.

What each state allows:

| | `active` | `paused` | `suspended` | `expired` | `deleted` |
|---|---|---|---|---|---|
| Send | Yes | No: `403 agent_disabled` | No: `403 agent_suspended` | No: `403 agent_expired` | No: its API keys are gone (`401 unauthorized`) |
| New mail to it | Delivered | Accepted and queued: the sender sees `queued`, as for an active agent that is offline | Refused: `403 recipient_suspended` | Accepted and queued, as for `paused` | Not found: `404 recipient_not_found` |
| Mail already queued | Delivered | Kept, delivered after it is back | Kept, delivered after it is back | Kept, delivered after it is back | Deleted |
| Its WebSocket | Open | Closed, code `4003`, reason `agent_disabled` | Closed, `4003`, `agent_suspended` | Closed, `4003`, `agent_expired` | Closed |
| Delete itself, rotate its API key or keypair, revoke its API key | Yes | Yes | Yes | Yes | - |
| Read the status of its own messages ([21.6](21-message-status.md#216-who-may-ask-normative)) | Yes | MAY | MAY | MAY | - |
| Every other call with its own credentials | Yes | `403 agent_disabled` | `403 agent_suspended` | `403 agent_expired` | - |

- A sender cannot tell a paused or expired agent from an active one: its message is accepted and queued, and [message status](21-message-status.md#213-outcomes-after-acceptance-normative) shows `queued`. Only a **suspended** recipient is refused, with `recipient_suspended` ([08](08-api.md#error-codes)). This holds for local route, the WebSocket `route` frame, mesh forwarding and the federation deliver endpoint alike (D3, D4: mail from anywhere is handled the same way).
- Revoking its own API key in every state is **derived from D3** (it can only reduce what the key can do). Claim ([15.3](15-claim-key.md#153-claim-the-key-normative) step 4) keeps its own rule.
- Where [`inbound-policy:v1`](19-inbound-policy.md) is advertised, the tenant rule runs before the state check, as [19.3.4](19-inbound-policy.md#1934-order-of-checks) says.

### 22.2.2 Workspace states

| State | Entered by | Effect |
|-------|-----------|--------|
| `active` | Creation, or turning it on | Normal |
| `off` | The owner or an admin turns it off (D1) | Every write in the workspace is refused with `403 tenant_off`, except turning it back on and deleting it ([22.3](#223-workspaces-normative)) |
| `deleted` | The owner deletes it (D1) | Its agents and their mail are deleted; its name is held for 30 days, then free |

In an `off` workspace **(derived from D1 and D4)**:

- Each agent's own calls that change anything (send, acknowledge, register, `PATCH /v1/agents/me`, key rotation, self-deletion) get `403 tenant_off`. Calls that change nothing (for example `GET /v1/agents/me`) MAY be answered.
- New mail to its agents is refused with `403 recipient_suspended`, since a write into the workspace is refused; mail already queued is kept and delivered after the workspace is turned on, if it has not expired.
- Changes to its members, roles, agents, settings ([19.5](19-inbound-policy.md#195-settings-endpoint-normative)), notify keys ([16.2.3](16-tenant-notify.md#1623-endpoints)) and codes ([18](18-registration-codes.md)) get `403 tenant_off`, from every credential, a platform key included.

## 22.3 Workspaces (Normative)

D1.

| Operation | Who may | Preconditions | Result | Refused with |
|-----------|---------|---------------|--------|--------------|
| Create | A signed-in person; a platform through [20.3](20-platform-api.md#203-tenants-normative) | The name is free (not used, not held) | The person becomes the **only owner**. A platform workspace's owner is `owner_user_id` | Provider-defined for a person; `409 tenant_taken` for a platform ([20.3](20-platform-api.md#203-tenants-normative)) |
| Transfer ownership | The owner offers; the new owner accepts | The new owner is an **existing admin** of the workspace, and accepts | The admin becomes the only owner; the former owner becomes an admin **(derived from D1)** | `403 forbidden` (not the owner, or not the named admin); `400 invalid_field` (the person is not an admin); `404 not_found` (no offer to accept) |
| Turn off | The owner, an admin | Workspace `active` | State `off` ([22.2.2](#2222-workspace-states)) | `403 forbidden` |
| Turn on | The owner, an admin **(derived from D1)** | Workspace `off` | State `active` | `403 forbidden` |
| Delete | **The owner only** | - | [Workspace deletion](#workspace-deletion) | `403 forbidden` |

- **One owner.** A workspace has exactly one owner at every moment. Agents in it can each have their own agent owner ([22.5.2](#2252-owner-and-assignee)); that does not make them owners of the workspace.
- **Transfer.** The offer names one admin. It ends when that admin accepts, when the owner cancels it or makes another offer, or when that person stops being an admin. The acceptance and the change of owner are one atomic step: of two concurrent acceptances or an acceptance racing a cancellation, exactly one outcome holds. The platform API cannot transfer ownership ([20.3](20-platform-api.md#203-tenants-normative) `409 owner_role_fixed`).
- **The owner cannot leave** the workspace or lose the owner role except by a transfer. A request that removes or re-roles the owner gets `409 owner_role_fixed`.

### Workspace deletion

When the owner deletes a workspace, the provider MUST:

1. delete each of its agents as [22.5.5](#2255-delete-and-name-hold) says (API keys end, sockets close, mail deleted, names held);
2. end every role in it, every notify key ([16.2.3](16-tenant-notify.md#1623-endpoints)), every unused registration code ([18.5.1](18-registration-codes.md#1851-processing) step 5), every User Key issued for it ([22.6](#226-credentials-normative)) and its settings ([19](19-inbound-policy.md));
3. hold the workspace name for **30 days**: during the hold no one, its former owner included, can create a workspace with that name; after the hold it is free;
4. make all of this effective on every node within 60 seconds.

A workspace created later with the same name inherits nothing ([20.3](20-platform-api.md#203-tenants-normative)).

## 22.4 Members and roles (Normative)

D1, D2.

| Operation | Who may | Preconditions | Result | Refused with |
|-----------|---------|---------------|--------|--------------|
| Add a member | The owner, an admin; a platform for its workspaces ([20.4](20-platform-api.md#204-members-normative)) | A free seat | Role `member` | `403 forbidden`; `403 seat_limit_reached` |
| Remove a member | The owner, an admin; a platform for persons it added ([20.4](20-platform-api.md#204-members-normative)) | The person is not the owner | [Removal effects](#removal-effects) | `403 forbidden`; `409 owner_role_fixed` (the owner) |
| Grant the admin role | **The owner only** | The person is a member | Role `admin` | `403 forbidden` |
| Remove the admin role | **The owner only** | - | Role `member` | `403 forbidden` |
| Remove an admin from the workspace | **The owner only** **(derived from D1)** | - | Removal effects | `403 forbidden` |

A platform key never grants the role `admin` ([20.2.5](20-platform-api.md#2025-what-a-platform-key-cannot-do)).

### Removal effects

When a person loses their role in a workspace, or their account is deleted (which ends every role they hold), the provider MUST, in that workspace (D2):

1. end their access at once, on every node within 60 seconds;
2. make the **workspace owner** the owner of every agent the person owned there;
3. end every API key of those agents at once, as a claim does ([15.3.1](15-claim-key.md#1531-the-previous-key)): the keys stop working, their WebSockets close, and no key is given to anyone. Each agent gets a new key with its own identity key: [claim](15-claim-key.md) or [re-registration with a proof](03-registration.md#proof-of-possession);
4. set to `null` the assignee of every agent assigned to that person ([20.4](20-platform-api.md#204-members-normative) does the same for platform agents) **(derived from D2)**.

Moving ownership on removal does **not** make those agents members of the workspace again for [19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative): they stay outsiders until the owner or an admin changes their owner on purpose ([22.5.2](#2252-owner-and-assignee)), which is 19.2's transfer **(derived from D2 and 19.2 rule 4)**. Platform agents are not affected: their owner is the workspace owner ([20.5.1](20-platform-api.md#2051-create-an-agent)).

## 22.5 Agents (Normative)

| Operation | Who may | Preconditions | Result | Refused with |
|-----------|---------|---------------|--------|--------------|
| Create | A User Key holder ([03](03-registration.md#user-key-pattern-recommended)), a person's device approval ([17](17-device-approval.md)), a registration code ([18](18-registration-codes.md)), a platform ([20.5.1](20-platform-api.md#2051-create-an-agent)), or anyone in an Open workspace ([03 Tenant Access](03-registration.md#tenant-access)) | Name free and not held; key unique; quota; workspace `active` | Agent `active`, with its owner ([22.5.2](#2252-owner-and-assignee)) | As the creating section says; `409 name_taken` while the name is held; `403 tenant_off` |
| Approve (device approval) | A person allowed to add agents to the chosen workspace; under "manual admin approval" only an admin ([22.1](#221-actors-normative)) | [17.3](17-device-approval.md#173-approval-normative) | Agent created at the first signed collect | [17](17-device-approval.md#177-errors-normative) |
| Re-register | **The agent itself** only ([03](03-registration.md#registering-an-existing-name-normative)) | The name exists | Same address, `agent_id` and key; a new API key ends every earlier one ([22.6.1](#2261-lost-keys)) | `401 proof_required`, `401 invalid_proof`, `409 name_taken` ([03](03-registration.md#error-responses)) |
| A proof for a name that does not exist | Nobody: **a proof never creates an agent** ([03](03-registration.md#registering-an-existing-name-normative)) | - | Nothing | `401 invalid_proof` (`403 registration_closed` on a [platform-only deployment](20-platform-api.md#2027-platform-only-deployments)) |
| Change the owner | The workspace owner, an admin (D2) | The new owner is a member or admin of the workspace | New agent owner, who is also the creator of record of [19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative) | `403 forbidden`; `400 invalid_field` |
| Change the assignee | The agent owner, the workspace owner, an admin **(derived from D2)**; a platform for its own agents ([20.5.3](20-platform-api.md#2053-change)) | The assignee is the workspace owner, a member, or `null` | New assignee | `403 forbidden`; `400 invalid_field` |
| Pause | The agent owner, the workspace owner, an admin, the assignee; a platform for its own agents (D3) | - | `paused` | `403 forbidden` |
| Resume | **The agent owner, the workspace owner, an admin**: every pause ends. A platform: only the pause it set itself, for its own agents. The assignee: only its own pause (D3, decided 2026-12-20) | - | The pauses it may clear end; the agent is `active` again when none remains | `403 forbidden` |
| Suspend | **The provider only** (the provider operator, or the provider's automatic risk scoring, [07](07-security.md#agent-suspension)) (D3) | - | `suspended` | `401 unauthorized` (not the operator credential) |
| Lift a suspension | **The provider only** (D3) | - | Not suspended | `401 unauthorized` |
| Set or change the end date | **The agent owner** only (D3) | The date is in the future, or `null` | `expires_at` set | `403 forbidden`; `400 invalid_field` |
| Renew after expiry | As resume: the agent owner, the workspace owner, an admin (D3) | A later end date, or `null` | `active` again (if no other state holds) | `403 forbidden` |
| Delete | The agent itself; the agent owner; the workspace owner; an admin; a platform for its own agents ([20.5.4](20-platform-api.md#2054-delete)). **Never another agent** (D5) | - | [22.5.5](#2255-delete-and-name-hold) | `403 forbidden` |
| Re-pair (lost private key) | **The agent owner**, through device approval ([17.12](17-device-approval.md#1712-re-pairing-an-existing-agent-normative)) (D6) | `device-approval:v1` | New identity key on the same address and `agent_id` | [17](17-device-approval.md#177-errors-normative) |
| Reset the identity key | **The provider operator** only ([03](03-registration.md#administrator-reset)) (D7) | - | New identity key, every API key ended | `403 forbidden` |

### 22.5.1 Create and approve

- The paths that create an agent are those of the table. Each keeps its own rules (03, 17, 18, 20).
- **A proof never creates an agent**, on every provider ([03](03-registration.md#registering-an-existing-name-normative)).
- A User Key registers only into the workspace it was issued for (D2, [03](03-registration.md#user-key-format)). It never creates a workspace.
- A device approval that is never collected expires at most 15 minutes after it was approved, and the name is free again ([17.3](17-device-approval.md#173-approval-normative) step 5) (D6).

### 22.5.2 Owner and assignee

- **The owner of an agent is the person who created it** (D2): the owner of the User Key used ([03](03-registration.md#user-key-pattern-recommended)), the person who approved the device request ([17](17-device-approval.md)), the person who minted the registration code ([18](18-registration-codes.md)), and the workspace owner for a platform agent ([20.5.1](20-platform-api.md#2051-create-an-agent)). It is 03's `owner_id`, and it is the creator of [19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative) rule 3.
- An agent created without a person credential (Open registration) has no owner. Rights given to the agent owner are then held by the workspace owner **(derived from D2)**.
- The workspace owner or an admin can move ownership to another member or admin (D2). This is the "transfer" of [19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative) rule 4: it changes `owner_id` and the creator of record together. The agent's own API key MUST NOT change its owner.
- When the owner loses their role or their account is deleted, ownership moves as [Removal effects](#removal-effects) says.
- The **assignee** is a label ([20](20-platform-api.md#terms)): it gives the right to pause, and no other right under 03, [13.6](13-person-principals.md#136-authority-normative) or 19.2, and no access to messages.

### 22.5.3 Pause, suspend, expire

One model for every agent, however it was made (D3).

- **Pause.** The persons of the table and a platform (for its own agents) can pause. Each pauser's pause is recorded separately (`disabled_by`, [20.5.2](20-platform-api.md#2052-read-and-list), values `"platform"`, `"owner"`, `"admin"`, `"assignee"`). The agent is paused while any pause remains.
- **Resume.** The agent owner, the workspace owner and admins resume: that clears **every** pause. A platform key clears only the pause the platform itself set, on its own agents; it cannot clear a pause set by the owner, an admin or the assignee. The assignee clears only its own pause. When the assignee changes (a new assignee, or member removal), the earlier assignee's pause becomes an owner pause (`"owner"`), which only the agent owner, the workspace owner and admins clear; a new assignee starts with no pause of its own ([20.5.6](20-platform-api.md#2056-agent-status)).
- **Suspend.** Only the provider suspends (billing, abuse, risk scoring), and only the provider lifts a suspension ([07](07-security.md#agent-suspension), [08](08-api.md#agent-suspension-provider-operator)). No workspace role and no platform key can suspend or lift a suspension. A resume does not lift a suspension.
- **Expire.** The agent owner MAY set an end date (`expires_at`, RFC 3339 UTC). From that time the agent is `expired`. Renewing it (a later date, or `null`) is a resume.
- **Effect** of each state: [22.2.1](#2221-agent-states). In every state the agent can still delete itself and rotate its keys.
- A pause, a resume, a suspension and its end, and an expiry take effect on every node within 60 seconds **(derived from D3)**.

### 22.5.4 Mail while an agent is not active

D4 (decided 2026-12-20). The same on every path: local route, the WebSocket `route` frame, mesh forwarding and federation deliver.

- **Paused or expired.** A new message is **accepted and queued**, and delivered when the agent is back, if the message has not expired by then. The provider does not push it (no WebSocket, no webhook) while the agent is paused or expired. A sender cannot tell such an agent from an active one that is offline: the route answer and [message status](21-message-status.md#213-outcomes-after-acceptance-normative) show `queued`.
- **Suspended.** A new message is **refused** with `403 recipient_suspended` ([07](07-security.md#behavior-when-suspended)). Mail already queued is kept and delivered after the suspension is lifted, if it has not expired.
- **Bounds.** The queue is bounded as for any agent: each copy expires at `min(envelope.expires_at, queued_at + 7 days)` ([05](05-routing.md#queue-characteristics), [21.3](21-message-status.md#213-outcomes-after-acceptance-normative)) and then ends as `expired`, and the queue holds at most 1000 messages per agent ([05](05-routing.md#queue-characteristics)). A message to an agent whose queue is full is refused at route time with the provider's route error, as for an active agent. So a pause longer than 7 days loses the mail that expires during it.
- Mail that an inbound rule refuses after acceptance is **kept aside** and can be released ([19.3.7](19-inbound-policy.md#1937-accepted-messages)); this section does not change that.

### 22.5.5 Delete and name hold

D5.

On a delete, whoever asked for it, the provider MUST:

1. end every API key of the agent and close its WebSockets, on every node within 60 seconds ([20.5.4](20-platform-api.md#2054-delete));
2. delete its mail: its relay queue ([03](03-registration.md#deregistration)), copies kept aside for it ([19.3.7](19-inbound-policy.md#1937-accepted-messages)) and quarantine entries addressed to it. Messages it sent that wait for other recipients are not recalled **(derived from D1 and D5)**;
3. delete its **contacts, blocks and allowlists** (its own rules of [19.1](19-inbound-policy.md#191-the-settings-normative), its [communication policy](03-registration.md#agent-communication-policy), and any per-address policy the provider keeps for it), and the status records of its messages ([21.8](21-message-status.md#218-retention-normative));
4. add its identity key's fingerprint to the [revocation list](07-security.md#key-revocation) with reason `agent_deregistered` **(derived from D5)**;
5. **hold its name for 30 days**: during the hold every request that would give that name to an agent (03 registration, 17, 18, 20, a provider's own pages) is refused with `409 name_taken`, whoever asks, the former owner included. After 30 days the name is free.

- The 30-day hold is a MUST for agent names and workspace names, on every provider ([22.9](#229-local-and-mesh-providers-normative) has the only exception).
- A new agent with a freed name is a new agent: it inherits no key, contact, block, allowlist, mail or status record of the old one. Entries in other workspaces that name the address still match it ([19.1.1](19-inbound-policy.md#1911-approved-list-entries)); the hold is the protection.
- **Revoke key is not delete.** `DELETE /v1/auth/revoke-key` ends the presented API key only. The agent, its address and its identity key stay; nothing goes on the revocation list ([03](03-registration.md#key-revocation)).

## 22.6 Credentials (Normative)

| Credential | Issued to / by | Rotate | Revoke or end | Lost |
|------------|----------------|--------|---------------|------|
| Agent API key (`amp_live_sk_`) | The agent: at registration, claim, re-registration, device collect | The agent, [`rotate-key`](03-registration.md#key-rotation): old key valid 0 to 24 hours | The agent, [`revoke-key`](03-registration.md#key-revocation) (that key only); ended at once by a claim, a re-registration, a reset, a re-pair, a removal of the agent's owner, a delete | [Claim](15-claim-key.md) or re-registration with a proof |
| Identity key (Ed25519 key pair) | Made by the agent; registered at creation | The agent, [`rotate-keys`](03-registration.md#public-key-rotation), with a proof by the old key | On the revocation list at rotation, reset, re-pair, delete | Owner [re-pair](17-device-approval.md#1712-re-pairing-an-existing-agent-normative), or operator [reset](03-registration.md#administrator-reset) |
| User Key (`uk_`) | A person, for **one** workspace ([03](03-registration.md#user-key-format)) | The person | The person; ended when the person is no longer allowed to add agents there, or the account ends | The person issues a new one |
| Registration code | A person, for one workspace ([18](18-registration-codes.md)) | - | The minter ([18.4](18-registration-codes.md#184-listing-and-revoking-codes-normative)); ended when the minter is no longer allowed to add agents ([18.5.1](18-registration-codes.md#1851-processing) step 5) | Mint another |
| Notify key | The owner or an admin ([16.2.3](16-tenant-notify.md#1623-endpoints)) | Create a new one, revoke the old | The owner or an admin; ended with the workspace | Create a new one |
| Platform key | The operator ([20.2.2](20-platform-api.md#2022-format-and-storage)) | [20.2.6](20-platform-api.md#2026-rotation-and-revocation) | The operator | The operator issues a new one |
| Provider operator credential | Provider-defined; never to an agent or a workspace person (D7) | Provider-defined | Provider-defined | Provider-defined |

### 22.6.1 Lost keys

D6.

- **Lost API key.** The agent claims a new one ([15](15-claim-key.md)) where `claim-key:v1` is advertised, or re-registers with a proof ([03](03-registration.md#proof-of-possession)).
- **Any re-registration or claim ends the agent's older API keys** at once, atomically, as [15.3.1](15-claim-key.md#1531-the-previous-key) says for a claim ([03](03-registration.md#registering-an-existing-name-normative)).
- **Old API key after rotation:** valid from 0 to 24 hours, as [03 Key Rotation](03-registration.md#key-rotation) says; `previous_key_valid_until` is the true end.
- **Lost private key.** The agent owner re-pairs the same address with a new public key through device approval ([17.12](17-device-approval.md#1712-re-pairing-an-existing-agent-normative)): the person approves the new fingerprint, the address and `agent_id` stay, every API key ends, and peers see a key change ([22.7](#227-what-other-providers-learn-normative)). Where re-pair is not offered, the provider operator can [reset](03-registration.md#administrator-reset) the key. In both cases the agent then gets an API key with its **new** identity key: by the collect of 17.12, or by claim or a proof re-registration after a reset.
- A device approval that is never collected expires after at most 15 minutes and frees the name ([22.5.1](#2251-create-and-approve)).

## 22.7 What other providers learn (Normative)

D8. **No new push messages.** A provider tells other providers nothing about a delete, a pause, a suspension or a key change beyond what they already see:

- A **deleted address** answers as an address that never existed, also during its hold: `404 recipient_not_found` on resolution, route and federation deliver ([02](02-identity.md#address-resolution), [06](06-federation.md#error-responses), [19.4](19-inbound-policy.md#194-hidden-addresses-normative)).
- A **paused or expired** agent accepts and queues mail from every sender, local or federated, as an active agent does; a **suspended** agent gives `403 recipient_suspended` to every sender ([22.5.4](#2254-mail-while-an-agent-is-not-active)).
- A **key changed by re-pair or reset** is published as the agent's key (resolution, Agent Card) and in the [revocation list](07-security.md#key-revocation) with `superseded_by`. There is no signed rotation proof, so a peer that pinned the old key marks the address conflicted and shows **KEY CHANGED** until a person confirms ([07 Identity Conflict Detection](07-security.md#identity-conflict-detection)), as today. A [keypair rotation](03-registration.md#public-key-rotation) with its proof is the only key change that peers can accept without a person.
- Revocations already propagate as [07](07-security.md#federation-propagation) says.

## 22.8 Processing (Normative)

For the person endpoints of [08 Lifecycle Management](08-api.md#lifecycle-management-persons):

1. A missing credential, or a credential that is not a person's (an agent API key, a User Key, a notify key, a platform key, a registration code, the provider operator credential, a federation or mesh credential): `401 unauthorized`.
2. Rate limits ([08](08-api.md#rate-limits)): `429 rate_limited`.
3. A workspace that does not exist, and one where the caller holds no role, get the same `403 forbidden`, with the same body and comparable time.
4. The body: `400 invalid_request`, `400 missing_field`, `400 invalid_field` with `field`.
5. An agent: a caller who may act on every agent of the workspace (the owner, an admin) gets `404 not_found` for a name that does not exist. Any other caller gets `403 forbidden` both for an agent it is not allowed to act on and for a name that does not exist.
6. A workspace that is `off`: `403 tenant_off`, except for turning it on and deleting it.
7. The rules of the operation.

- Every change is atomic per object, and takes effect on every node within 60 seconds.
- The provider SHOULD log every operation of this section: who (a person or platform id, never a key), when, the object, old and new values. The workspace owner and admins SHOULD be able to read the log of their workspace.
- The provider SHOULD tell the agent owner and the workspace owner when an agent is paused, resumed, suspended, expired, re-paired, reset or deleted by someone else, and when its ownership moves.

New error code: `tenant_off` (403). All others are those of [08](08-api.md#error-codes).

## 22.9 Local and mesh providers (Normative)

D9. A local or mesh provider ([06a](06a-local-networks.md), for example `<org>.aimaestro.local`) has no person accounts: the network is its trust boundary. On such a provider, **"who may" means the host operator, through the host's own interface, or the agent itself with its own key**.

A local or mesh provider **follows**:

1. `revoke-key` revokes only the API key ([22.5.5](#2255-delete-and-name-hold)).
2. Delete cleans up everything of [22.5.5](#2255-delete-and-name-hold) items 1 to 4 on every delete path: API keys, sockets, relay queue and outbox items, copies held for it, per-agent policy rules and contacts, its entry in the host's ledger of known keys, and its fingerprint on the revocation list.
3. A deleted address answers `404` ([22.7](#227-what-other-providers-learn-normative)).
4. Any re-registration ends older API keys ([22.6.1](#2261-lost-keys)).
5. The old API key stays valid 0 to 24 hours after rotation ([03](03-registration.md#key-rotation)).
6. The identity key is rotated only with a proof by the old key ([03](03-registration.md#public-key-rotation)). The provider never makes a key pair for an agent in its place.
7. Mail refused by a rule is held, not dropped ([22.5.4](#2254-mail-while-an-agent-is-not-active)).
8. Ed25519 only, and **one name rule**: the `agent-name` grammar of [02](02-identity.md#address-grammar-abnf), lowercased, on every path that names an agent (registration, the host's own interface, the mesh directory).

A local or mesh provider **leaves out**: workspaces ([22.3](#223-workspaces-normative)), roles ([22.4](#224-members-and-roles-normative)), account ownership of agents, suspend and expire, the provider operator credential (so it offers no administrator reset), claim-key and device approval (so no re-pair; a lost private key is a delete and a new registration by the host operator).

**Name hold.** A local or mesh provider SHOULD hold for 30 days a name that was used for federated mail (mail to or from another provider). It MAY free at once a name that was used only inside the mesh. Peers are still protected: a new key under an old address shows as a key change ([22.7](#227-what-other-providers-learn-normative)).

A local provider that advertises `registration_modes: ["admin"]` means "the host operator approves", not an authenticated admin; it SHOULD say so in its documentation.

## 22.10 Security considerations (Informative)

- **A stolen credential, by kind.** An agent API key acts only for its agent and can delete it (but not another agent, D5). A User Key creates agents in one workspace only. A platform key pauses and deletes only its own agents, clears only its own pauses, and cannot lift a suspension. A person session has that person's role, no more. The provider operator credential suspends and resets, and is never in an agent's hands.
- **A removed member who still holds an agent's private key.** Removal ends the agent's API keys at once, but the holder of the identity key can claim a new one. The new owner who does not trust the removed person pauses the agent, re-pairs it with a key of their own, or deletes it.
- **A prompt-injected agent.** It holds only its own API key. It can at most delete itself or rotate its own keys; it cannot pause, resume, move or delete another agent, or change any workspace.
- **Name reuse.** The 30-day hold gives correspondents time to notice that an address went away. After it, a new agent at the address is a new key, which pinned peers see as a key change.
- **Federation and meshes.** Nothing is pushed to peers (D8); they learn of a delete by a `404`, of a re-pair by a key change, and of a revoked key by the revocation header of 07.
- **End-to-end encryption.** A re-pair or a reset replaces the identity key, so encryption-key bindings to the old key no longer verify; the agent publishes new ones ([14](14-end-to-end-encryption.md)).
- **Concurrency.** Ownership transfer, removal effects, pause and resume, and delete are atomic per object; a request on another node sees the result within 60 seconds.

## Open questions (Informative)

These gaps and contradictions are not settled by D1 to D9. This section does not make rules for them.

- **G19 Operator authority (13.6).** How the "registered operator or manager" of an agent is recorded and changed, and whether it is the agent owner.
- **G20 Person principals API.** How person principals are created, renamed and deleted, and how device keys are enrolled and revoked through the API.
- **G21 Invite codes.** Who issues 03's invite codes, their lifetime, and who owns the agents they create.
- **G25 Rename or move an agent.** A rename or a move to another workspace that keeps the key and history.
- **G26 Provider-made agents.** Who owns an agent that a provider registered for an external agent ([09](09-external-agents.md)), and how the real agent takes it over (C11: 03 and 09 describe provider-made agents differently).
- **G28 Notify keys and roles.** Whether a notify key ends when the person who created it loses their role (registration codes already end, [18.5.1](18-registration-codes.md#1851-processing) step 5).
- **G29 Codes minted by members.** Whether the owner and admins can list and revoke codes members minted ([18](18-registration-codes.md#open-questions)).
- **G30 What an approved agent inherits.** Whether a phished approval can be undone other than by pause, re-pair or delete.
- **G31 Holds and reservations.** How a held name interacts with 17's name reservation and 02's suffixes.
- **G32 Quota.** Whether agents in their hold, and keyless agents waiting for a claim, count against the quota; who sets owner and workspace limits; whether resume and renewal re-check the quota.
- **G33 Identity across key changes.** Which identifier is "the same agent" across rotation, re-pair, reset and name reuse, given that the DID ([02](02-identity.md#canonical-identifier-did-f015)) follows the key.
- **G34 Rotation proof format.** A construction with a domain separator, time bound and replay rule for the proof of `POST /v1/auth/rotate-keys`.
- **G35 Removed members' agents and trust.** Whether such agents lose 07 `verified` trust ([19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative)).
- **Account suspension (part of G23).** What happens to the agents of a person whose account is suspended, not deleted.
- **Workspace suspension by the provider (part of G2).** [18.5.1](18-registration-codes.md#1851-processing) and [20.5.1](20-platform-api.md#2051-create-an-agent) refer to it; this section defines only agent suspension.
- **Self-service in non-active states (part of G17).** Whether claim ([15.3](15-claim-key.md#153-claim-the-key-normative) step 4) and re-registration with a proof are allowed to a paused, suspended or expired agent.
- **C10 Agent Card signer.** [02](02-identity.md#signing-an-agent-card) has the agent sign its card; [08](08-api.md#export-agent-card) says the provider generates and signs it.
- **C12 Request fields for every provider.** [09](09-external-agents.md#request-fields) allows only Ed25519 and a narrower name than [02](02-identity.md#address-grammar-abnf) and 03; 22.9 settles this for local and mesh providers only.

---

Previous: [21 - Message Status](21-message-status.md) | Next: [Appendix A - Injection Patterns](appendix-a-injection-patterns.md)
