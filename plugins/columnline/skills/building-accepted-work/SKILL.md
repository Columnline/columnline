---
name: building-accepted-work
description: Maintain actual build pickup, execution, blockers and delivery evidence. Use at In Progress or Blocked; does not imply another timer.
---

# Hand accepted work to its builder

## In plain English

Execute only authorized scope. Follow the stage boundary below and leave the next person a clear, truthful handoff.

Read [the overarching workflow](../driving-work-end-to-end/SKILL.md) and [shared authority/evidence rules](../driving-work-end-to-end/reference/system.md) first.

## Entry

Accepted scope where required, actual builder pickup and canonical work, source context and existing commitments.

## Work and permitted actions

Execute only authorized scope. Keep actual work and blockers honest; name dependencies instead of inventing dates or blanket reassignments. Preserve the linked parent and existing approval. Keep engineering details private when requested. Verify the result before recording delivery; a status change or a prepared PDF alone does not prove completion.

## Columnline tools for this stage

Progress the client can read goes on the initiative with `initiative_post`. Blockers and work detail stay on the issue. Read the plan with `your_plan_get` before any plan write. Every run starts with `scheduled_check_in` and ends with `scheduled_check_out` (or `mission_check_in` / `mission_check_out` for a Mission). Read the tenant's routing first with `tenant_intake_profile_read`, and the initiative with `initiative_get`. Read each tool's fields with `columnline_describe_tool` first; a tool you cannot see is a named gap, never a reason to borrow access.

## Exit and exceptions

Verified delivery evidence and handoff for the delivery-acceptance package. Research-only work may reach Delivered directly without a build cycle.

Record actual friction and source evidence for a narrow reviewed correction. Never silently change stage semantics, approval policy, channel authority or enablement.

Generated from columnline-ops .claude/skills/building-accepted-work; edit the source.
