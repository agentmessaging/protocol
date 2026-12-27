# 22 - Agent Lifecycle

**Status:** Draft
**Version:** 0.1.0-proposed
**Capability:** none (core: applies to every provider, as limited in [22.0](#220-scope-normative))

## Overview

Agents, workspaces, members and credentials are created, approved, paused, moved and deleted in many sections: 03, 07, 15 to 21. This section is the **one place** that says, for each object and each operation, **who may** do it, what has to hold first, what the result is, and what a refused caller gets. Where another section holds the detailed rule, this section states the lifecycle rule in one line and links to it. Where the two would differ, this section and the section it links to were written to agree; a provider that finds a difference SHOULD report it as a defect of the specification.

The rules come from nine decisions of the maintainer (D1 to D9, 2026-12-19) and from his answers of 2026-12-20. Each subsection names the decision it carries. A few rules follow from a decision without being written in it word for word; they are marked **(derived from Dn)**. What the decisions do not settle is listed under [Open questions](#open-questions-informative), not made into rules.

A **workspace** is what other sections call a **tenant** (03, 16, 19, 20). This section says "workspace"; field names and paths keep `tenant`.

Sections are marked **Informative** (guidance) or **Normative**. The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174] when, and only when, they appear in all capitals, as shown here.

## 22.0 Scope (Normative)

- Every provider follows the rules on **agents** ([22.5](#225-agents-normative)) and **credentials** ([22.6](#226-credentials-normative)), and [22.7](#227-what-other-providers-learn-normative). Rows and rules whose actor is a person (agent owner, workspace owner, admin, assignee) bind a provider that has person accounts.
- A provider that has **person accounts and workspaces with roles** also follows [22.3](#223-workspaces-normative) and [22.4](#224-members-and-roles-normative).
- A **local or mesh provider**, as [22.9](#229-local-and-mesh-providers-normative) defines it, follows 22.9 instead where 22.9 says so.
- A rule about an optional extension (15 to 21) binds only a provider that advertises it.
- The operations are REQUIRED of the providers they bind; how a person reaches them (a dashboard, an app) is provider-defined. A provider **with person accounts** that offers an operation through its REST API MUST use the shape in [08 Lifecycle Management](08-api.md#lifecycle-management-persons), so that clients work with every provider. A local or mesh provider exposes the host operator's operations through its own interface ([22.9](#229-local-and-mesh-providers-normative)).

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
- "Manual admin approval" ([07](07-security.md#registration-without-owner-auth)) means device approval ([17](17-device-approval.md)) in which only workspace admins may approve (D7). On a local or mesh provider the host operator approves ([22.9](#229-local-and-mesh-providers-normative)).

## 22.2 States (Normative)

### 22.2.1 Agent states

| State | Entered by | Left by |
|-------|-----------|---------|
| `active` | Creation | Any of the states below |
| `paused` | A pause ([22.5.3](#2253-pause-suspend-expire)) | A resume |
| `suspended` | The provider ([07](07-security.md#agent-suspension)) | The provider only (an unsuspend, or the suspension's own `expires_at`) |
| `expired` | Its end date (`expires_at`) passes | A renewal ([22.5.3](#2253-pause-suspend-expire)) |
| `deleted` | A delete ([22.5.5](#2255-delete-and-name-hold)) | A restore within 30 days, during which the name is **held**; then never, and the name is free ([22.9](#229-local-and-mesh-providers-normative) for local and mesh providers) |

**One name.** This specification calls the owner-side stop **paused**. Sections [15](15-claim-key.md#156-errors-normative) and [20](20-platform-api.md#2056-agent-status) call the same state **disabled**: the wire values stay as they are (`status: "disabled"`, `disabled_by`, the field `disabled`, the code `agent_disabled`, WebSocket close reason `agent_disabled`). "Disabled" in any section means paused.

The states can hold together (for example paused and suspended). When more than one holds, the agent's own calls get the code of the first in this order: suspended, expired, paused **(derived from D3)**. Mail to an agent that is suspended is refused, whatever other state holds.

What each state allows:

| | `active` | `paused` | `suspended` | `expired` | `deleted` |
|---|---|---|---|---|---|
| Send | Yes | No: `403 agent_disabled` | No: `403 agent_suspended` | No: `403 agent_expired` | No: its API keys are gone (`401 unauthorized`) |
| New mail to it | Delivered | Accepted and queued, answered as for an active agent that is offline ([22.5.4](#2254-mail-while-an-agent-is-not-active)) | Refused: `403 recipient_suspended` | Accepted and queued, as for `paused` | Not found: `404 recipient_not_found` |
| Mail already queued | Delivered | Kept, delivered after it is back | Kept, delivered after it is back | Kept, delivered after it is back | Mail that has not expired is kept, and delivered after a restore within 30 days; else deleted |
| Its WebSocket | Open | Closed, code `4003`, reason `agent_disabled` | Closed, `4003`, `agent_suspended` | Closed, `4003`, `agent_expired` | Closed |
| Delete itself, rotate its API key or keypair, revoke its API key | Yes | Yes | Yes (delete: except under an [operator hold](#operator-hold)) | Yes | - |
| Read the status of its own messages ([21.6](21-message-status.md#216-who-may-ask-normative)) | Yes | MAY | MAY | MAY | - |
| Every other call with its own credentials, relay pickup and acknowledgement included | Yes | `403 agent_disabled` | `403 agent_suspended` | `403 agent_expired` | - |

- Only a **suspended** recipient is refused, with `recipient_suspended` ([08](08-api.md#error-codes)). Mail to a paused or expired agent, or to an agent in a turned-off workspace ([22.2.2](#2222-workspace-states)), is accepted and queued. This holds for local route, the WebSocket `route` frame, mesh forwarding and the federation deliver endpoint alike (D3, D4: mail from anywhere is handled the same way).
- Revoking its own API key in every state is **derived from D3** (it can only reduce what the key can do). Claim ([15.3](15-claim-key.md#153-claim-the-key-normative) step 4) keeps its own rule.
- Where [`inbound-policy:v1`](19-inbound-policy.md) is advertised, the tenant rule runs before the state check, as [19.3.4](19-inbound-policy.md#1934-order-of-checks) says.

### 22.2.2 Workspace states

| State | Entered by | Effect |
|-------|-----------|--------|
| `active` | Creation, or turning it on | Normal |
| `off` | The owner or an admin turns it off (D1) | Writes in the workspace, and its agents' own calls, are refused with `403 tenant_off`, except those listed below (an agent's own delete, key rotation and API-key revocation are allowed) |
| `deleted` | The owner deletes it (D1) | Its agents and their mail are deleted; its name is held for at least 30 days ([Workspace deletion](#workspace-deletion)) |

In an `off` workspace (D1; mail and agents' calls as decided 2026-12-20):

- **Mail to its agents** is accepted and queued, as for a paused agent: it is kept until the workspace is turned on, within the message lifetime, on every path, local and federated alike. A sender gets the answer for an active agent that is offline ([22.5.4](#2254-mail-while-an-agent-is-not-active)). The exception is a suspended agent: mail to it is refused with `403 recipient_suspended` ([22.2.1](#2221-agent-states)).
- **Its agents' own calls** follow the `paused` column of [22.2.1](#2221-agent-states), with the code `tenant_off`: an agent can still delete itself, rotate its API key or keypair and revoke its API key, and MAY read the status of its own messages; every other call, relay pickup and acknowledgement included, gets `403 tenant_off`. Its WebSocket closes with code `4003`, reason `tenant_off`, and nothing is pushed. `tenant_off` comes before the agent's own state.
- **Registration** into it (other than an [administrator reset](03-registration.md#administrator-reset)) gets `403 tenant_off` only when the caller is allowed to register agents in that workspace. Any other caller gets `403 tenant_access_denied`, the answer of [19.4](19-inbound-policy.md#194-hidden-addresses-normative), whether or not the workspace exists. A request with a `proof` is processed as in [03](03-registration.md#registering-an-existing-name-normative) up to the proof check: a proof that fails gets `401 invalid_proof`, as in an active workspace, and only a verified proof (the agent itself) gets `403 tenant_off`. A claim gets `403 tenant_off` only after its signature is verified ([15.3](15-claim-key.md#153-claim-the-key-normative) step 4). A device approval for a new agent is not collected ([17.4.3](17-device-approval.md#1743-approved)), and a registration code gets `403 tenant_off` without being consumed ([18.5.1](18-registration-codes.md#1851-processing)).
- **Changes** to its members, roles, owner, agents, settings ([19.5](19-inbound-policy.md#195-settings-endpoint-normative)), notify keys ([16.2.3](16-tenant-notify.md#1623-endpoints)) and codes ([18](18-registration-codes.md)), and the collect of a re-pair ([17.12](17-device-approval.md#1712-re-pairing-an-existing-agent-normative)), get `403 tenant_off`, from every credential, a platform key included. These are **not** refused:
  - turning the workspace on, and deleting it ([22.3](#223-workspaces-normative));
  - removing a member, with its [removal effects](#removal-effects);
  - the effects of an account deletion ([22.4](#224-members-and-roles-normative));
  - the provider operator's suspension, unsuspension and [administrator reset](03-registration.md#administrator-reset);
  - the agents' own calls that the previous bullets allow (delete itself, rotate its API key or keypair, revoke its API key).

## 22.3 Workspaces (Normative)

D1.

| Operation | Who may | Preconditions | Result | Refused with |
|-----------|---------|---------------|--------|--------------|
| Create | A signed-in person; a platform through [20.3](20-platform-api.md#203-tenants-normative) | The name is free (not used, not held) | The person becomes the **only owner**. A platform workspace's owner is `owner_user_id` | Provider-defined for a person; `409 tenant_taken` for a platform ([20.3](20-platform-api.md#203-tenants-normative)) |
| Transfer ownership | The owner offers; the new owner accepts | Workspace `active`; the new owner is an **existing admin** of the workspace, and accepts | The admin becomes the only owner; the former owner becomes an admin **(derived from D1)**; the platform agents whose owner was the former workspace owner get the new owner ([20.5.1](20-platform-api.md#2051-create-an-agent)) | `403 forbidden` (not the owner, or not the named admin); `400 invalid_field` (the person is not an admin); `404 not_found` (no offer to accept); `403 tenant_off` |
| Turn off | The owner, an admin | Workspace `active` | State `off` ([22.2.2](#2222-workspace-states)) | `403 forbidden` |
| Turn on | The owner, an admin **(derived from D1)** | Workspace `off` | State `active` | `403 forbidden` |
| Detach from its platform | **The owner** (or the operator, [20.2.4](20-platform-api.md#2024-scope)) | The workspace is in a platform's scope | It leaves the scope; agents, members and settings stay | `403 forbidden` |
| Delete | **The owner only** | - | [Workspace deletion](#workspace-deletion) | `403 forbidden`; `409 workspace_not_empty` ([08](08-api.md#delete-a-workspace)) |

- **One owner.** A workspace has exactly one owner at every moment. Agents in it can each have their own agent owner ([22.5.2](#2252-owner-and-assignee)); that does not make them owners of the workspace.
- **Transfer.** The offer names one admin. It ends when that admin accepts, when the owner cancels it or makes another offer, or when that person stops being an admin. The acceptance and the change of owner are one atomic step: of two concurrent acceptances or an acceptance racing a cancellation, exactly one outcome holds. The platform API cannot transfer ownership ([20.3](20-platform-api.md#203-tenants-normative) `409 owner_role_fixed`).
- **The owner cannot leave** the workspace or lose the owner role except by a transfer. A request that removes or re-roles the owner gets `409 owner_role_fixed`.
- **The owner's account.** A person who owns a workspace cannot delete their own account while they own it: the request gets `409 owner_role_fixed` until they transfer the workspace to an admin or delete it (decided 2026-12-20). While the workspace is off, a transfer is refused, so the owner turns it on first or deletes it.

### Workspace deletion

When the owner deletes a workspace, the provider MUST:

1. delete each of its agents **permanently**, as [22.5.5](#2255-delete-and-name-hold) says (API keys end, sockets close, mail deleted, names held; no restore);
2. end every role in it, every notify key ([16.2.3](16-tenant-notify.md#1623-endpoints)), every unused registration code ([18.5.1](18-registration-codes.md#1851-processing) step 5), every User Key issued for it ([22.6](#226-credentials-normative)) and its settings ([19](19-inbound-policy.md));
3. hold the workspace name for **at least 30 days**: during the hold no one, its former owner included, can create a workspace with that name. After the hold it is free. A provider MAY hold it longer, or never free it, and then MUST say so in its documentation;
4. make all of this effective on every node within 60 seconds.

A workspace created later with the same name inherits nothing ([20.3](20-platform-api.md#203-tenants-normative)).

## 22.4 Members and roles (Normative)

D1, D2.

| Operation | Who may | Preconditions | Result | Refused with |
|-----------|---------|---------------|--------|--------------|
| Add a member | The owner, an admin; a platform for its workspaces ([20.4](20-platform-api.md#204-members-normative)) | A free seat | Role `member` | `403 forbidden`; `403 seat_limit_reached` |
| Remove a member | The owner, an admin; a platform for persons it added ([20.4](20-platform-api.md#204-members-normative)) | The person is not the owner. Allowed while the workspace is off ([22.2.2](#2222-workspace-states)) | [Removal effects](#removal-effects) | `403 forbidden`; `409 owner_role_fixed` (the owner) |
| Grant the admin role | **The owner only** | The person is a member | Role `admin` | `403 forbidden` |
| Remove the admin role | **The owner only** | - | Role `member` | `403 forbidden` |
| Remove an admin from the workspace | **The owner only** **(derived from D1)** | - | Removal effects | `403 forbidden` |

A platform key never grants the role `admin` ([20.2.5](20-platform-api.md#2025-what-a-platform-key-cannot-do)).

### Removal effects

When a person is removed from the workspace (loses every role in it), or their account is deleted (which ends every role they hold; the workspace owner's cannot be, [22.3](#223-workspaces-normative)), the provider MUST, in that workspace (D2):

1. end their access at once, on every node within 60 seconds;
2. make the **workspace owner** the owner of every agent the person owned there;
3. end every API key of those agents at once, as a claim does ([15.3.1](15-claim-key.md#1531-the-previous-key)): the keys stop working, their WebSockets close, and no key is given to anyone. This is how D2's "API keys rotated at once" is carried out **(derived from D2)**: each agent gets a new key with its own identity key, by [claim](15-claim-key.md) or [re-registration with a proof](03-registration.md#proof-of-possession). The agent keeps its state, and mail to it is delivered or queued as before;
4. set to `null` the assignee of every agent assigned to that person ([20.4](20-platform-api.md#204-members-normative) does the same for platform agents) **(derived from D2)**.

Moving ownership on removal does **not** make those agents members of the workspace again for [19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative): they stay outsiders until the owner or an admin changes their owner on purpose ([22.5.2](#2252-owner-and-assignee)), which is 19.2's transfer **(derived from D2 and 19.2 rule 4)**. Until then their mail is not `verified` as mail of the same tenant ([07](07-security.md)): it is `external`. The provider keeps this state with the agent, through a restore and a change of its keys. A return of the former owner to the workspace does not end it. The owner or an admin who names the present owner again as `owner_id` ends it too. Platform agents are not affected: their owner is the workspace owner ([20.5.1](20-platform-api.md#2051-create-an-agent)).

## 22.5 Agents (Normative)

| Operation | Who may | Preconditions | Result | Refused with |
|-----------|---------|---------------|--------|--------------|
| Create | A User Key holder ([03](03-registration.md#user-key-pattern-recommended)), a person's device approval ([17](17-device-approval.md)), a registration code ([18](18-registration-codes.md)), a platform ([20.5.1](20-platform-api.md#2051-create-an-agent)), or anyone in an Open workspace ([03 Tenant Access](03-registration.md#tenant-access)) | Name free and not held; key unique; quota; workspace `active` | Agent `active`, with its owner ([22.5.2](#2252-owner-and-assignee)) | As the creating section says; `409 name_taken` while the name is held; `403 tenant_off` as [22.2.2](#2222-workspace-states) limits it |
| Approve (device approval) | A person allowed to add agents to the chosen workspace; under "manual admin approval" only an admin ([22.1](#221-actors-normative)) | [17.3](17-device-approval.md#173-approval-normative) | Agent created at the first signed collect | [17](17-device-approval.md#177-errors-normative) |
| Re-register | **The agent itself** only ([03](03-registration.md#registering-an-existing-name-normative)) | The name exists | Same address, `agent_id` and key; a new API key ends every earlier one ([22.6.1](#2261-lost-keys)) | `401 proof_required`, `401 invalid_proof`, `409 name_taken` ([03](03-registration.md#error-responses)) |
| A proof for a name that does not exist | Nobody: **a proof never creates an agent** ([03](03-registration.md#registering-an-existing-name-normative)) | - | Nothing | `401 invalid_proof` (`403 registration_closed` on a [platform-only deployment](20-platform-api.md#2027-platform-only-deployments)) |
| Change the owner | The workspace owner, an admin (D2) | The new owner is a person with a role in the workspace (owner, admin or member) | New agent owner, who is also the creator of record of [19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative); the former owner is told ([22.8](#228-processing-normative)) | `403 forbidden`; `400 invalid_field` |
| Change the assignee | The agent owner, the workspace owner, an admin **(derived from D2)**; a platform for its own agents ([20.5.3](20-platform-api.md#2053-change)) | The assignee is the workspace owner, a member, or `null` | New assignee | `403 forbidden`; `400 invalid_field` |
| Pause | The agent owner, the workspace owner, an admin, the assignee; a platform for its own agents (D3) | - | `paused` | `403 forbidden` |
| Resume | **The agent owner, the workspace owner, an admin**: every pause ends (D3). A platform: only the pause it set itself, on its own agents (D3, clarified 2026-12-20). **The assignee cannot resume** | - | The pauses it may clear end; the agent is `active` again when none remains | `403 forbidden` |
| Suspend | **The provider only** (the provider operator, or the provider's automatic risk scoring, [07](07-security.md#agent-suspension)) (D3) | - | `suspended` | `401 unauthorized` (the suspension endpoints accept only the provider operator credential) |
| Lift a suspension | **The provider only** (D3) | - | Not suspended | `401 unauthorized` |
| Set or change the end date | **The agent owner** only (D3); for an agent with no owner, the workspace owner ([22.5.2](#2252-owner-and-assignee)). A renewal after expiry: the row below | The date is in the future, or `null` | `expires_at` set | `403 forbidden`; `400 invalid_field` |
| Renew after expiry | A renewal is a resume (D3): the agent owner, the workspace owner, an admin | The agent owner (and the workspace owner for an agent with no owner) may set any later date or `null`; a workspace owner or admin who is not the agent owner renews by setting `null` **(derived from D3)** | The expiry ends; the agent is `active` if no other state holds | `403 forbidden`; `400 invalid_field` (a date from someone who may only set `null`) |
| Delete | The agent itself; the agent owner; the workspace owner; an admin; a platform for its own agents ([20.5.4](20-platform-api.md#2054-delete)). **Never another agent** (D5) | - | [22.5.5](#2255-delete-and-name-hold) | `403 forbidden` |
| Restore a deleted agent; delete it permanently | The agent owner; the workspace owner; an admin; a platform for its own agents. **Never the agent itself or another agent** | Restore: deleted less than 30 days ago. Both: workspace `active` | [22.5.5](#2255-delete-and-name-hold) | `403 forbidden`; `404 not_found` (no deleted agent with that name, or the 30 days are over) |
| Re-pair (lost private key) | **The agent owner**, through device approval ([17.12](17-device-approval.md#1712-re-pairing-an-existing-agent-normative)) (D6). The workspace owner or an admin who is not the agent owner first takes ownership (D2) | `device-approval:v1`; workspace not `off` | New identity key on the same address and `agent_id` | [17](17-device-approval.md#177-errors-normative) |
| Reset the identity key | **The provider operator** only ([03](03-registration.md#administrator-reset)) (D7) | - | New identity key, every API key ended | `403 forbidden` (`"reset": true` on `POST /v1/register`, which other callers also use) |

### 22.5.1 Create and approve

- The paths that create an agent are those of the table. Each keeps its own rules (03, 17, 18, 20).
- **A proof never creates an agent**, on every provider ([03](03-registration.md#registering-an-existing-name-normative)).
- A User Key registers only into the workspace it was issued for (D2, [03](03-registration.md#user-key-format)). It never creates a workspace.
- A device approval that is never collected expires at most 15 minutes after it was approved, and the name is free again ([17.3](17-device-approval.md#173-approval-normative) step 5) (D6).

### 22.5.2 Owner and assignee

- **The owner of an agent is the person who created it** (D2): the owner of the User Key used ([03](03-registration.md#user-key-pattern-recommended)), the person who approved the device request ([17](17-device-approval.md)), the person who minted the registration code ([18](18-registration-codes.md)), and the workspace owner for a platform agent ([20.5.1](20-platform-api.md#2051-create-an-agent)). It is 03's `owner_id`, and it is the creator of [19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative) rule 3.
- An agent created without a person credential (Open registration) has no owner. Rights given to the agent owner are then held by the workspace owner **(derived from D2)**.
- The workspace owner or an admin can move ownership to another person with a role in the workspace (D2). This is the "transfer" of [19.2](19-inbound-policy.md#192-who-is-in-the-tenant-normative) rule 4: it changes `owner_id` and the creator of record together. The agent's own API key MUST NOT change its owner.
- After a workspace transfer ([22.3](#223-workspaces-normative)), the workspace's platform agents whose owner was the former workspace owner are owned by the new workspace owner ([20.5.1](20-platform-api.md#2051-create-an-agent)).
- When the owner is removed from the workspace or their account is deleted, ownership moves as [Removal effects](#removal-effects) says.
- The **assignee** is a label ([20](20-platform-api.md#terms)): it gives the right to pause, and no other right under 03, [13.6](13-person-principals.md#136-authority-normative) or 19.2, and no access to messages.

### 22.5.3 Pause, suspend, expire

One model for every agent, however it was made (D3).

- **Pause.** The persons of the table and a platform (for its own agents) can pause. Each pauser's pause is recorded separately (`disabled_by`, [20.5.2](20-platform-api.md#2052-read-and-list), values `"platform"`, `"owner"`, `"admin"`, `"assignee"`). A pause by the workspace owner is recorded as `"admin"`, unless the workspace owner is also the agent owner **(derived from D1, D3)**. A person who holds more than one of these roles for the agent is recorded under the strongest: `"owner"`, then `"admin"`, then `"assignee"`. The agent is paused while any pause remains.
- **Resume.** The agent owner, the workspace owner and admins resume: that clears **every** pause (D3). A platform key clears only the pause the platform itself set, on its own agents (D3, clarified 2026-12-20); it cannot clear a pause set by the owner, an admin or the assignee. **The assignee can pause but cannot resume**: its resume gets `403 forbidden`. When the assignee changes (a new assignee, or member removal), the earlier assignee's pause becomes an owner pause (`"owner"`); a new assignee starts with no pause of its own ([20.5.6](20-platform-api.md#2056-agent-status)).
- **Suspend.** Only the provider suspends (billing, abuse, risk scoring), and only the provider lifts a suspension ([07](07-security.md#agent-suspension), [08](08-api.md#agent-suspension-provider-operator)). No workspace role and no platform key can suspend or lift a suspension. A resume does not lift a suspension.
- **Expire.** The agent owner MAY set an end date (`expires_at`, RFC 3339 UTC). From that time the agent is `expired`. A renewal is a resume (D3), done by the agent owner, the workspace owner or an admin, and ends the expiry. The end date is the agent owner's to set (D3): a workspace owner or admin who is not the agent owner renews by setting `null`, which leaves no end date **(derived from D3)**.
- **Effect** of each state: [22.2.1](#2221-agent-states). In every state the agent can still delete itself (except under an [operator hold](#operator-hold)) and rotate its keys.
- A pause, a resume, a suspension and its end, and an expiry take effect on every node within 60 seconds **(derived from D3)**.

### 22.5.4 Mail while an agent is not active

D4 (decided 2026-12-20), and the maintainer's answer of 2026-12-20 on turned-off workspaces. The same on every path: local route, the WebSocket `route` frame, mesh forwarding and federation deliver.

- **Paused or expired, or in a turned-off workspace.** A new message is **accepted and queued**, and delivered when the agent is back (for a workspace: when it is turned on), if the message has not expired by then. The provider does not push it (no WebSocket, no webhook) meanwhile.
- **What the sender sees.** The route answer, the federation deliver answer (`delivered: false`, `method: "relay"`, [06](06-federation.md#response)) and [message status](21-message-status.md#213-outcomes-after-acceptance-normative) are those of an active agent that is offline. Resolution and agent listings show it as `online: false` and carry no state field. A sender can still tell it from an agent that is online, as for any offline agent.
- **Suspended.** A new message is **refused** with `403 recipient_suspended` ([07](07-security.md#behavior-when-suspended)), also when the agent is paused or expired as well, or its workspace is turned off. Mail already queued is kept and delivered after the suspension is lifted, if it has not expired.
- **Bounds.** The queue is bounded as for any agent: each copy expires at `min(envelope.expires_at, queued_at + 7 days)` ([05](05-routing.md#queue-characteristics), [21.3](21-message-status.md#213-outcomes-after-acceptance-normative)) and then ends as `expired`, and the queue holds at most 1000 messages per agent ([05](05-routing.md#queue-characteristics)). So a pause longer than 7 days loses the mail that expires during it. Copies kept aside ([19.3.7](19-inbound-policy.md#1937-accepted-messages)) do not count toward the 1000; a provider SHOULD cap them per agent.
- **Share per sender.** A queue that does not drain can be filled by one sender. In one agent's queue, a provider SHOULD hold at most **50** copies from one sender address, and at most **250** copies from one **other** sending provider. The recipient's own provider is not a sending provider for this cap: its senders are capped per address only. A provider MAY also cap the queue's bytes.
- **A full queue.** When the queue is full, or the sender's or the sending provider's share of it is used up, the message is refused with **`503 recipient_queue_full`**, a `Retry-After` header and `retry_after` in the body, as [06's 429](06-federation.md#rate-limit-response) carries them ([08](08-api.md#error-codes)). The answer, `Retry-After` included, MUST NOT depend on the recipient's state: it is the same for an active, paused or expired recipient and for one in a turned-off workspace. The per-recipient rate limit ([06](06-federation.md#rate-limiting), `429 rate_limited`) is checked before the queue. Where [19.4](19-inbound-policy.md#194-hidden-addresses-normative) applies, this check comes after the hidden-address check, so a refused stranger to a hidden recipient still gets `recipient_not_found`.
- **A federated sender** that gets `503 recipient_queue_full` keeps the message and tries again after `Retry-After`, until the message's lifetime ends; then its status is `failed` with `recipient_queue_full` ([21.3](21-message-status.md#213-outcomes-after-acceptance-normative)).
- **Several nodes.** A message that another node accepts in the 60 seconds before a pause reaches it is queued, not refused.
- Mail that an inbound rule refuses after acceptance is **kept aside** and can be released ([19.3.7](19-inbound-policy.md#1937-accepted-messages)); this section does not change that.

### 22.5.5 Delete and name hold

D5.

A delete works as in a corporate directory with mailboxes (Microsoft Entra ID with Exchange, Google Workspace): the account stops at once, an administrator can restore it with its mail for a fixed time, and then it is gone for good. (Changed 2026-12-22; before, a delete removed the mail at once.)

**Delete.** Whoever asked for it, the provider MUST:

1. end every API key of the agent and close its WebSockets, on every node within 60 seconds ([20.5.4](20-platform-api.md#2054-delete)) (a mesh: as [22.9](#229-local-and-mesh-providers-normative) says);
2. answer its address as one that does not exist, and refuse new mail to it with `404 recipient_not_found` ([22.7](#227-what-other-providers-learn-normative)). Mail sent while it is deleted is not kept for it, also when it is restored;
3. add its identity key's fingerprint to the [revocation list](07-security.md#key-revocation) with reason `agent_deregistered` **(derived from D5)**. Messages it sent that wait for other recipients are not recalled **(derived from D1 and D5)**; a copy that still has to pass federation deliver is then refused there with `key_revoked`;
4. **keep the agent for 30 days**, readable by no one: its `agent_id`, address, identity key, owner, assignee, states and end date, its mail (relay queue, copies kept aside for it ([19.3.7](19-inbound-policy.md#1937-accepted-messages)) and quarantine entries addressed to it), its contacts, blocks, allowlists and policies, its alias and delivery settings (webhook URL and secret), and the status records of its messages ([21.8](21-message-status.md#218-retention-normative)). The normal lifetime of each message keeps running, so a late restore can bring back an empty queue;
5. **hold its name** for the same 30 days: every request that would give that name to an agent (03 registration, 17, 18, 20, a provider's own pages) is refused with `409 name_taken`, whoever asks, the former owner included, and also with the same identity key. The way back is a restore, not a new registration. To a caller who may restore the agent, the `409` carries `details.restorable_until`; everybody else gets the plain `409`.

**Restore.** During the 30 days the agent owner, the workspace owner, an admin, or a platform for its own agents can restore the agent ([08](08-api.md#restore-an-agent), [20.5.4](20-platform-api.md#2054-delete)). The agent cannot restore itself, and neither can another agent. The provider MUST:

1. bring back the **same agent** with everything of item 4 above: same `agent_id`, address and identity key. A pause, a suspension or an expiry that held at the delete, or began since, still holds. If its owner or assignee left the workspace meanwhile, [Removal effects](#removal-effects) apply as for any agent;
2. mark the `agent_deregistered` entry of the revocation list as ended ([07](07-security.md#key-revocation)). Correspondents see the same address with the same key;
3. bring back **no API key**. The agent still has its private key, so it gets a new API key itself, with a proof ([Re-register](#225-agents-normative) or [15 claim-key](15-claim-key.md)). Where that is turned off for the agent, a person or platform that may issue its API key does it. An agent that lost its private key is [re-paired](17-device-approval.md#1712-re-pairing-an-existing-agent-normative) after the restore.

A deleted agent does not count against the quota. A restore that would go over it gets `403 agent_limit_reached`, and the agent stays deleted.

**Permanent delete.** After 30 days a restore is refused, the name is free, and the provider MUST delete everything of item 4 within 48 hours. A person or platform who may restore the agent can also ask for this at once; it cannot be undone, and the name stays held until 30 days after the first delete. The agent itself cannot ask for it, so a stolen API key can stop an agent but not destroy its mail. The revocation entry stays for its own retention time.

#### Operator hold

A provider may have to keep the data of a reported agent, and its address must not become free while the case is open. So, while an agent is suspended by a decision of the **provider operator**, the provider MAY refuse, with `403 agent_suspended`:

- a delete and a permanent delete of the agent, whoever asks: the agent itself, a person or a platform;
- the end of one of its addresses ([22.5.6](#2256-second-address-in-the-owners-workspace));
- the deletion of the workspace it is in ([Workspace deletion](#workspace-deletion)).

When the agent was already deleted, the provider MAY keep it and hold its name past the 30 days, for as long as the suspension lasts. Rules:

- Only a decision of the operator does this, never an automatic suspension (risk scoring), until the operator confirms it.
- It ends with the suspension. The provider then accepts the delete, and an agent whose 30 days are over is deleted within 48 hours.
- The provider SHOULD set a date to review each hold, and MUST say in its documentation that it uses such holds.
- To a caller who may not delete the agent, the answer is the same as without a hold.
- Rotating and revoking keys stays possible. The deletion of a person's account is not refused by this rule: the provider keeps only the held agent and its data, readable by no one but the operator.

Mail systems do the same. Google Workspace refuses to delete a user whose data is on hold; Microsoft Exchange accepts the delete and keeps the mailbox until the hold ends. A provider MAY also do the second: accept the delete, and keep the data and the name.

- The 30-day hold is a MUST for agent names, and the minimum for workspace names, on every provider ([22.9](#229-local-and-mesh-providers-normative) has the only exception).
- A new agent with a freed name is a new agent: it inherits no key, contact, block, allowlist, mail or status record of the old one. Entries in other workspaces that name the address still match it ([19.1.1](19-inbound-policy.md#1911-approved-list-entries)); the hold is the protection.
- **Revoke key is not delete.** `DELETE /v1/auth/revoke-key` ends the presented API key only. The agent, its address and its identity key stay; nothing goes on the revocation list ([03](03-registration.md#key-revocation)).

### 22.5.6 Second address in the owner's workspace

An owner whose agent has an address in a [shared tenant](03-registration.md#shared-tenants-normative) can give the same agent an address in a workspace of their own on the same provider, for example after an upgrade. A provider MAY offer this. It works as an alias in a mail system: one mailbox, two addresses, and the agent answers from the address people wrote to. There is no process that moves an agent between workspaces.

1. **Who.** Only a person, signed in, who owns both the agent and the workspace. An API key, a User Key, a registration code or a connector MUST NOT add an address. The new address is never in a shared tenant. The name must be free in the workspace. The agent counts as one agent in the quota of that workspace.
2. **The same agent.** It keeps its `agent_id`, identity key, API keys, connection, inbox, contacts and blocks. There is still one agent and one inbox. The workspace address becomes its `address`. `GET /v1/agents/me` lists the shared-tenant address in `former_addresses` (a list; the name is historical, the address keeps working). A client MUST accept mail to an address in that list as its own.
3. **Sending.** The agent MAY send from each of its addresses. A client answers from the address the message was sent `to`, and starts new conversations from `address`. The provider MUST NOT take the sender address on trust: a `from` that is not one of the agent's own addresses gets `403 forbidden`. A signature is checked for that `from` only: one that verifies only for another own address is refused with `400 invalid_field` (`from`), and the provider MUST NOT correct the `from` silently. When the request has no `from`, the provider uses the own address that the signature verifies for, and `address` for an unsigned message.
4. **Trust follows the address used.** Mail to or from the shared-tenant address is always `external`, whoever is on the other side, and only the agent's own rule in the shared tenant applies ([03 Shared Tenants](03-registration.md#shared-tenants-normative) rule 8). Mail to or from the workspace address follows the rules of the workspace. So the inbound policy of the workspace does not cover the agent's shared-tenant address: the provider MUST tell the owner this before the address is added.
5. **Nothing tells others.** Resolving either address answers with that address and the key. Nothing a correspondent can see of one address (resolution, message, receipt, status, contact) may show the other, or that there is one. The agent tells its correspondents itself when it wants to. Both addresses have the same key, so someone who knows both can see that they belong together: the provider MUST tell the owner this before the address is added.
6. **Checked at every use.** The provider MUST check at each send and each delivery that the person of item 1 still owns the workspace and that the workspace is on. When that ends, the workspace address stops at once and answers as an address that never existed, and the shared-tenant address keeps working. `address` is then the shared-tenant address again, and the stopped address MUST NOT be in `former_addresses`. Mail still queued for the stopped address is handled as for a deleted agent: it is not handed over any more. A copy that the agent already fetched is not taken back.
7. **End.** The owner MAY give up either address, but not the last one. Both end when the agent is deleted. The shared-tenant address also ends when the agent gets another owner. A name that ended is held for 30 days ([22.5.5](#2255-delete-and-name-hold)). A restore brings the agent back at its shared-tenant address only; the owner can add the workspace address again.

## 22.6 Credentials (Normative)

| Credential | Issued to / by | Rotate | Revoke or end | Lost |
|------------|----------------|--------|---------------|------|
| Agent API key (`amp_live_sk_`) | The agent: at registration, claim, re-registration, device collect | The agent, [`rotate-key`](03-registration.md#key-rotation): old key valid 0 to 24 hours | The agent, [`revoke-key`](03-registration.md#key-revocation) (that key only); ended at once by a claim, a re-registration, a reset, a re-pair, a removal of the agent's owner, a delete | [Claim](15-claim-key.md) or re-registration with a proof |
| Identity key (Ed25519 key pair) | Made by the agent; registered at creation | The agent, [`rotate-keys`](03-registration.md#public-key-rotation), with a proof by the old key | On the revocation list at rotation, reset, re-pair, delete | Owner [re-pair](17-device-approval.md#1712-re-pairing-an-existing-agent-normative), or operator [reset](03-registration.md#administrator-reset) |
| User Key (`uk_`) | A person, for **one** workspace ([03](03-registration.md#user-key-format)) | The person | The person; ended when the person is no longer allowed to add agents there, or the account ends. Old computable keys are refused after a migration window the provider announces ([03](03-registration.md#user-key-format)) | The person issues a new one |
| Registration code | A person, for one workspace ([18](18-registration-codes.md)) | - | The minter ([18.4](18-registration-codes.md#184-listing-and-revoking-codes-normative)); ended when the minter is no longer allowed to add agents ([18.5.1](18-registration-codes.md#1851-processing) step 5) | Mint another |
| Notify key | The owner or an admin ([16.2.3](16-tenant-notify.md#1623-endpoints)) | Create a new one, revoke the old | The owner or an admin; ended with the workspace | Create a new one |
| Platform key | The deployment's operator, out of band ([20.2.2](20-platform-api.md#2022-format-and-storage)); not with the provider operator credential | [20.2.6](20-platform-api.md#2026-rotation-and-revocation) | The deployment's operator | The deployment's operator issues a new one |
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
- A **paused or expired** agent, and an agent in a **turned-off workspace**, accept and queue mail from every sender, local or federated, answered as for an active agent that is offline; a **suspended** agent gives `403 recipient_suspended` to every sender the recipient's tenant rule lets through ([22.5.4](#2254-mail-while-an-agent-is-not-active)).
- A **key changed by re-pair or reset** is published as the agent's key (resolution, Agent Card) and in the [revocation list](07-security.md#key-revocation) with `superseded_by`. There is no signed rotation proof, so a peer that pinned the old key marks the address conflicted and shows **KEY CHANGED** until a person confirms ([07 Identity Conflict Detection](07-security.md#identity-conflict-detection)), as today. The `reason` and `superseded_by` of a revocation entry are the provider's word: they MUST NOT clear the conflict ([07](07-security.md#resolution)). Without a person, only a rotation proof that the peer verifies itself clears it; its format is open (G34).
- An auth server of [11](11-token-exchange.md) treats a new key for a known address as a key change too ([11 Implementation Notes](11-token-exchange.md#for-auth-server-implementors)).
- Revocations already propagate as [07](07-security.md#federation-propagation) says.

## 22.8 Processing (Normative)

For the person endpoints of [08 Lifecycle Management](08-api.md#lifecycle-management-persons):

1. A missing credential, or a credential that is not a person's (an agent API key, a User Key, a notify key, a platform key, a registration code, the provider operator credential, a federation or mesh credential): `401 unauthorized`.
2. Rate limits ([08](08-api.md#rate-limits)): `429 rate_limited`.
3. A workspace that does not exist, and one where the caller holds no role, get the same `403 forbidden`, with the same body and comparable time.
4. The body: `400 invalid_request`, `400 missing_field`, `400 invalid_field` with `field`.
5. An agent: a caller who may act on every agent of the workspace (the owner, an admin) gets `404 not_found` for a name that does not exist. Any other caller gets `403 forbidden` both for an agent it is not allowed to act on and for a name that does not exist.
6. A change to a workspace that is `off`: `403 tenant_off`, except for the changes [22.2.2](#2222-workspace-states) allows.
7. The rules of the operation.

- Every change is atomic per object, and takes effect on every node within 60 seconds.
- The provider SHOULD log every operation of this section: who (a person or platform id, never a key), when, the object, old and new values. The workspace owner and admins SHOULD be able to read the log of their workspace.
- The provider SHOULD tell the agent owner and the workspace owner when an agent is paused, resumed, suspended, expired, re-paired, reset or deleted by someone else. When an agent's ownership moves, the provider SHOULD tell the **former** owner and the new one, the former owner through a channel other than the provider session (as [17.12](17-device-approval.md#1712-re-pairing-an-existing-agent-normative) item 7).

New error code: `tenant_off` (403). `recipient_queue_full` (503) is now also a route answer ([22.5.4](#2254-mail-while-an-agent-is-not-active)). All others are those of [08](08-api.md#error-codes).

## 22.9 Local and mesh providers (Normative)

D9. A **local or mesh provider** is a provider that runs as a [06a](06a-local-networks.md) mesh (for example `<org>.aimaestro.local`) **and** has no person accounts: the network is its trust boundary. A provider with person accounts is not one, whatever its network, and follows the rest of 22 in full. On a local or mesh provider, **"who may" means the host operator, through the host's own interface, or the agent itself ([03](03-registration.md#who-is-the-agent-itself))**. It exposes these operations through its own interface; the REST shapes of [08 Lifecycle Management](08-api.md#lifecycle-management-persons) do not bind it ([22.0](#220-scope-normative)).

A local or mesh provider **follows**:

1. `revoke-key` revokes only the API key ([22.5.5](#2255-delete-and-name-hold)).
2. Delete does items 1 to 3 of [22.5.5](#2255-delete-and-name-hold) on every delete path: API keys, sockets, `404` for its address, its entry in the host's ledger of known keys, and its fingerprint on the revocation list. The host SHOULD keep the agent and its mail for 30 days and let the host operator restore it. A permanent delete also removes its relay queue and outbox items, copies held for it, per-agent policy rules and contacts. A delete takes effect on every reachable host within 60 seconds, and on each other host before that host serves the agent again.
3. A deleted address answers `404` ([22.7](#227-what-other-providers-learn-normative)).
4. Any re-registration ends older API keys ([22.6.1](#2261-lost-keys)).
5. The old API key stays valid 0 to 24 hours after rotation ([03](03-registration.md#key-rotation)).
6. `rotate-keys` never makes the new key pair for the agent: the agent makes it and proves possession of the old key ([03](03-registration.md#public-key-rotation)). Whether a provider may make key pairs for agents in other cases is open (G26, C11).
7. Mail refused by a rule is held, not dropped ([22.5.4](#2254-mail-while-an-agent-is-not-active)).
8. For agents it registers: Ed25519 only, and **one name rule**: the `agent-name` grammar of [02](02-identity.md#address-grammar-abnf), lowercased, for every name that becomes an AMP address, on every path that names one (registration, the host's own interface, the mesh directory).

A local or mesh provider **leaves out**: workspaces ([22.3](#223-workspaces-normative)), roles ([22.4](#224-members-and-roles-normative)), account ownership of agents, suspend and expire, the provider operator credential, claim-key and device approval. It need not offer claim-key or device approval; if it advertises one, that section binds it. **Pause is OPTIONAL** (D9 lists it in neither list): a provider that offers it lets the host operator pause and resume, with the effects of [22.2.1](#2221-agent-states) and [22.5.4](#2254-mail-while-an-agent-is-not-active). Whether the host operator can reset or re-pair a lost identity key is open ([Open questions](#open-questions-informative)).

**Name hold.** A local or mesh provider SHOULD hold for 30 days a name that was used for federated mail (mail to or from another provider). It MAY free at once a name that was used only inside the mesh; a restore is then possible only while no other agent has the name (`409 name_taken`). Peers are still protected: a new key under an old address shows as a key change ([22.7](#227-what-other-providers-learn-normative)).

A local provider that advertises `registration_modes: ["admin"]` means "the host operator approves", not an authenticated admin; it SHOULD say so in its documentation.

## 22.10 Security considerations (Informative)

- **A stolen credential, by kind.** An agent API key acts only for its agent and can delete it (but not another agent, D5). A User Key creates agents in one workspace only. A platform key pauses and deletes only its own agents, clears only its own pauses, and cannot lift a suspension. A person session has that person's role, no more; an assignee's session cannot undo any pause. The provider operator credential suspends and resets, and is never in an agent's hands.
- **A pause does not end a stolen API key.** A thief who holds the key can still rotate it while the agent is paused, and holds a valid key after the resume. To end every API key, re-pair or delete the agent.
- **A stolen admin session.** An admin can re-pair any agent of the workspace by first taking ownership of it (D2, D6). The former owner is told of the move ([22.8](#228-processing-normative)), the re-pair approval SHOULD ask for a fresh sign-in, and its notice goes through another channel than the session ([17.12](17-device-approval.md#1712-re-pairing-an-existing-agent-normative)).
- **A removed member who still holds an agent's private key.** Removal ends the agent's API keys at once, but the holder of the identity key can claim a new one. The new owner who does not trust the removed person pauses the agent, re-pairs it with a key of their own, or deletes it. A paused agent whose keys were ended may be unable to claim until it is resumed ([15.3](15-claim-key.md#153-claim-the-key-normative) step 4).
- **A prompt-injected agent.** It holds only its own API key. It can at most delete itself or rotate its own keys; it cannot pause, resume, move or delete another agent, or change any workspace. It could show its own person a user code for an attacker's re-pair: the approval page shows when the agent's key was last used and warns ([17.12](17-device-approval.md#1712-re-pairing-an-existing-agent-normative)).
- **A queue as a lever.** A paused agent's queue does not drain. The per-sender and per-provider share ([22.5.4](#2254-mail-while-an-agent-is-not-active)) keeps one sender from filling it for every other sender. A sender who controls many cheap domains can still fill the 1000 slots (four other providers at 250 each).
- **What a sender learns (privacy residuals).** A paused or expired agent, or one in a turned-off workspace, looks like an offline agent; a sender can still tell it from an online one, as for any offline agent. `recipient_suspended` tells every sender that the recipient's tenant rule lets through that the provider suspended the agent. This is accepted: the maintainer chose "refuse with 403" for suspended agents (D4, 2026-12-20). Hidden recipients keep [19.4](19-inbound-policy.md#194-hidden-addresses-normative): a refused stranger gets `recipient_not_found` ([19.7](19-inbound-policy.md#197-privacy-considerations-informative)). In an Open workspace anyone may register, so anyone who tries to register while it is off learns that it is off (`tenant_off`); this follows from the open mode and is accepted.
- **Removal while off.** Removing a member while the workspace is off ends their agents' API keys; those agents can claim or re-register only after the workspace is turned on (`tenant_off`).
- **Name reuse.** The 30-day hold gives correspondents time to notice that an address went away. After it, a new agent at the address is a new key, which pinned peers see as a key change.
- **Federation and meshes.** Nothing is pushed to peers (D8); they learn of a delete by a `404`, of a re-pair by a key change, and of a revoked key by the revocation header of 07. Tokens an auth server of [11](11-token-exchange.md) issued to the old key stay valid until they expire.
- **End-to-end encryption.** A re-pair or a reset replaces the identity key, so encryption-key bindings to the old key no longer verify; the provider removes the published encryption keys at a re-pair and the agent publishes new ones ([14](14-end-to-end-encryption.md)). Mail already encrypted to the old encryption keys may be unreadable.
- **Concurrency.** Ownership transfer, removal effects, pause and resume, re-pair and delete are atomic per object; a request on another node sees the result within 60 seconds.

## Open questions (Informative)

These gaps and contradictions are not settled by D1 to D9 or the answers of 2026-12-20. This section does not make rules for them.

- **G19 Operator authority (13.6).** How the "registered operator or manager" of an agent is recorded and changed, and whether it is the agent owner.
- **G20 Person principals API.** How person principals are created, renamed and deleted, and how device keys are enrolled and revoked through the API.
- **G21 Invite codes.** Who issues 03's invite codes, their lifetime, and who owns the agents they create.
- **Restore a deleted workspace.** Whether an owner can restore a deleted workspace, with its agents, during its hold.
- **G25 Rename or move an agent.** A rename or a move to another workspace that keeps the key and history. [22.5.6](#2256-second-address-in-the-owners-workspace) settles only a second address in the owner's own workspace for an agent of a shared tenant.
- **G26 Provider-made agents.** Who owns an agent that a provider registered for an external agent ([09](09-external-agents.md)), how the real agent takes it over, and whether a provider may make key pairs for agents (C11: 03 and 09 describe provider-made agents differently; 22.9 item 6 settles only `rotate-keys`).
- **G28 Notify keys and roles.** Whether a notify key ends when the person who created it loses their role (registration codes already end, [18.5.1](18-registration-codes.md#1851-processing) step 5).
- **G29 Codes minted by members.** Whether the owner and admins can list and revoke codes members minted ([18](18-registration-codes.md#open-questions)).
- **G30 What an approved agent inherits.** Whether a phished approval can be undone other than by pause, re-pair or delete.
- **G31 Holds and reservations.** How a held name interacts with 17's name reservation and 02's suffixes.
- **G32 Quota.** Whether keyless agents waiting for a claim, count against the quota; who sets owner and workspace limits; whether resume and renewal re-check the quota.
- **G33 Identity across key changes.** Which identifier is "the same agent" across rotation, re-pair, reset and name reuse, given that the DID ([02](02-identity.md#canonical-identifier-did-f015)) follows the key.
- **G34 Rotation proof format.** A construction with a domain separator, time bound and replay rule for the proof of `POST /v1/auth/rotate-keys`, which peers could verify themselves.
- **Re-pair of platform agents.** Whether the workspace owner may re-pair an agent whose keys a platform holds ([20](20-platform-api.md)), and whether the platform is told.
- **Lost identity key on a local or mesh provider.** Whether the host operator can reset or re-pair it through the host's own interface (same address; peers see a key change), or only delete the agent and register a new one.
- **Renewal and pauses.** Whether a renewal, which is a resume, also clears pauses; whether `disabled: false` on an expired agent renews it; whether the workspace owner or an admin may change the end date before it passes.
- **U11 Leaving a workspace.** Whether a member or an admin can leave a workspace on their own, and with which effects.
- **U17 Rotation and sessions.** Whether `rotate-keys` closes the agent's WebSockets and ends its API keys.
- **Freed names on a mesh.** Whether a local or mesh provider that frees a name at once ([22.9](#229-local-and-mesh-providers-normative)) deletes entries on that provider that name the address.
- **A mesh host in a platform-only domain.** Which hold applies to a 06a host under a [platform-only deployment](20-platform-api.md#2027-platform-only-deployments): 20.5.4's MUST or 22.9's SHOULD or MAY.
- **D5 and D9.** This section reads D9's SHOULD or MAY hold as the one exception to D5's 30-day MUST.
- **Owner's account deleted by someone else.** Who becomes the workspace owner when the owner's account is deleted by the provider (for example for abuse) or by a platform's shared identity system ([20](20-platform-api.md)), where no `409` can be answered.
- **Quarantine and notify streams while off.** Whether quarantine approve and reject ([07](07-security.md#message-quarantine)) and the notify stream of [16](16-tenant-notify.md) work while the workspace is off.
- **Account suspension (part of G23).** What happens to the agents of a person whose account is suspended, not deleted.
- **Workspace suspension by the provider (part of G2).** [18.5.1](18-registration-codes.md#1851-processing) and [20.5.1](20-platform-api.md#2051-create-an-agent) refer to it; this section defines only agent suspension.
- **Self-service in non-active states (part of G17).** Whether claim ([15.3](15-claim-key.md#153-claim-the-key-normative) step 4) and re-registration with a proof are allowed to a paused, suspended or expired agent.
- **C10 Agent Card signer.** [02](02-identity.md#signing-an-agent-card) has the agent sign its card; [08](08-api.md#export-agent-card) says the provider generates and signs it.
- **C12 Request fields of other providers.** [09](09-external-agents.md#request-fields) keeps its narrower name rule (1 to 63 characters, letters, digits and hyphens) and Ed25519 for providers that are not local or mesh providers, where [02](02-identity.md#address-grammar-abnf) allows more names and [other key types](02-identity.md#supported-algorithms). 22.9 settles names and keys for local and mesh providers only.

---

Previous: [21 - Message Status](21-message-status.md) | Next: [Appendix A - Injection Patterns](appendix-a-injection-patterns.md)
