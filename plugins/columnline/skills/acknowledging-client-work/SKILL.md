---
name: acknowledging-client-work
description: Acknowledge client work with an existing owner-approved decision, short/full plan, fix or research date. Use after capture and before planning; avoid duplicate replies.
---

# Acknowledge an owned commitment

## In plain English

Determine what is owed and by when. Follow the stage boundary below and leave the next person a clear, truthful handoff.

Read [the overarching workflow](../driving-work-end-to-end/SKILL.md) and [shared authority/evidence rules](../driving-work-end-to-end/reference/system.md) first.

## Entry

Canonical ask, complete actual thread and receipts, current tenant rules, existing owner and agreed commitment/date.

## Work and permitted actions

Determine what is owed and by when. Reuse prior truthful acknowledgment, including a dated owner commitment already recorded. Respect working-day/agreed-date and builder-accepted-date exceptions. Send only within actual current authority on the verified original source, with applicable eyes reaction. Missing owner/date/authority produces a specific decision draft; do not invent an urgent completion SLA.

## Columnline tools for this stage

Read the plan and its board stage with `initiative_get` and `initiatives_board_read`. A client-visible note on the initiative is `initiative_post`; a plan-level update is `your_plan_publish_update`. Every run starts with `scheduled_check_in` and ends with `scheduled_check_out` (or `mission_check_in` / `mission_check_out` for a Mission). Read the tenant's routing first with `tenant_intake_profile_read`, and the initiative with `initiative_get`. To send the acknowledgment itself, use `intake_acknowledgment_send` on the caught message: preview first, then send with the preview's token. It is refused while the client's saved setting is `blocked`, and a refusal is final for that call (see `operating-client-intake`, "Sending an acknowledgment"). Read each tool's fields with `columnline_describe_tool` first; a tool you cannot see is a named gap, never a reason to borrow access.

## Exit and exceptions

Actual acknowledgment/commitment and exact date/source evidence recorded on this issue. A parent milestone or mere manual label is not a substitute for the commitment.

Record actual friction and source evidence for a narrow reviewed correction. Never silently change stage semantics, approval policy, channel authority or enablement.

Generated from columnline-ops .claude/skills/acknowledging-client-work; edit the source.
