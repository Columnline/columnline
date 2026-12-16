---
name: working-with-columnline-agents
description: Read agent status and collaborate through authorized Columnline actions. Use for agent progress, starting a supported job, reviewing output, human approvals, correcting an agent result, the shared Tasks list, goals (agent workspaces) or Mission runs.
---

# Working with Columnline agents

## In plain English

Read agent status and collaborate through authorized Columnline actions. This follows the work your account can access and shows what the evidence actually proves.

## Workflow

Discover available agent tools and choose the tenant with `using-columnline`. Client interaction may be disabled even when an agent or Work card is visible. Use only returned capabilities; a skill cannot enable a disabled workflow.

Read the agent's observed state and source freshness. Distinguish a live observation, an old snapshot, a queued request, an active run and a completed result. Never infer health from an agent's name or a saved Live label. Follow the associated Work and output evidence for the job's actual outcome.

When the user asks the agent to do work, use the authorized conversation/start action if available. Include the concrete task, intended result and relevant source references. Keep the chosen tenant, agent and conversation fixed. Reuse the returned session and run identities; do not start another conversation merely because a response is slow. Read status before retrying an uncertain submission.

For a correction, identify the specific output and what is wrong, preserve its source, and use a discovered feedback or message action. Do not claim the agent learned permanently unless its saved record proves that. Protected role instructions and permissions cannot be rewritten through conversation.

Read a pending approval's exact action, recipient or destination and revision before acting on a user's decision. Approval remains personal and scoped to that action. Report the resulting receipt and any remaining execution step. If interaction is unavailable, return the authorized app link or the precise missing capability; do not call raw operator controls.

## Tools

Every name below is a real tool. Find its exact fields with `columnline_describe_tool` (or `columnline_find_tools`) before the first call.

**Agents** (one tenant at a time)

| Need | Tool | Note |
|---|---|---|
| Which agents this workspace has, and whether they are live | `agents_status` | `liveSource` says live, offline or never synced. A stale snapshot is not current health. |
| Past conversations with one agent | `agent_conversations` | A saved status is not proof of delivery. |
| Read one conversation | `agent_conversation_read` | Messages and status only; no protected instructions. |
| Start a conversation | `agent_conversation_create` | Creates it only. Keep the returned id and request id. |
| Ask for work or a correction | `agent_message` | Returns an accepted run, not a finished result. Read the conversation again for the answer. Reuse the same request id on an identical retry. |

**Tasks** (Columnline's shared Tasks list)

| Need | Tool |
|---|---|
| List or search tasks | `general_agent_tasks_list` |
| One task with its history | `general_agent_tasks_get` |
| Add a task | `general_agent_tasks_create` |
| Change title, status, notes or fields | `general_agent_tasks_update` (only the fields you pass change) |
| Archive or restore | `general_agent_tasks_archive` |

**Goals** (agent workspaces: one long-running objective each)

| Need | Tool | Note |
|---|---|---|
| Every goal and whether it is on pace | `goal_list` | `no_number` means no reading, never zero. |
| Read one workspace at the start of a run | `workspace_get` | The instructions there are the only copy. |
| Write the day's check-in or an action | `workspace_log` | Check-in: where, did, next, need, plus the goal's number or the reason it is missing. |
| Start, change or close a goal | `goal_create`, `goal_update`, `goal_archive` | Confirm with the person first. Closing locks its knowledge base read only and returns the routines to turn off. |
| Ask or answer a person inside a workspace | `workspace_comment_start`, `workspace_comment_reply`, `workspace_comment_close`, `workspace_comment_reopen` | Close only when what it asked is done, and say what was done. |
| The shared playbook every goal follows | `playbook_get`, `playbook_update` | Platform admins only. Try a change on one goal (canary) before making it live for all. |

A goal's note is never the deliverable. The real outcome (a campaign, a page, a Knowledge page) must exist in its own module.

**Missions and scheduled runs** (an agent owning one objective on an existing initiative)

| Need | Tool |
|---|---|
| Register a Mission, read it, switch it on or off | `mission_register`, `mission_get`, `mission_set_state` |
| First and last call of every Mission run | `mission_check_in`, `mission_check_out` |
| Start one on-demand run | `mission_run` |
| First and last call of every scheduled routine run | `scheduled_check_in`, `scheduled_check_out` |

`go: false` on a check-in means stop. Always check out, even after a run that stopped early. Never put a secret or a private client detail in a receipt. The full Mission contract is in `driving-work-end-to-end` (reference/missions.md).

Generated from columnline-ops .claude/skills/working-with-columnline-agents; edit the source.
