---
name: checking-plan-acceptance
description: Read exact human-delivered plan revisions and actual client assent or feedback; manage authorized 24-hour/day-five follow-up. Use at Plan delivered.
---

# Check plan acceptance

## In plain English

Record only explicit assent to this scope/revision. Follow the stage boundary below and leave the next person a clear, truthful handoff.

Read [the overarching workflow](../driving-work-end-to-end/SKILL.md) and [shared authority/evidence rules](../driving-work-end-to-end/reference/system.md) first.

## Entry

Actual human delivery receipt, exact current work/Material revision, named authorized responder and complete source/thread/comments.

## Work and permitted actions

Record only explicit assent to this scope/revision. Questions, negation, conditional or ambiguous language and silence do not count. Checkpoint mentions are not approvals; preserve partial assent and unresolved checkpoints. Follow the shared bounded nudge policy within actual authority and reconcile unknown sends. Scope-changing feedback needs revision/review, not acceptance.

## Columnline tools for this stage

Read the plan (`your_plan_get`) and the delivered Material (`materials_get`, with its comments). Record a real scoped yes with `your_plan_record_yes` (phase plan). Record the send itself with `materials_record_send` or `materials_record_presented`. Every run starts with `scheduled_check_in` and ends with `scheduled_check_out` (or `mission_check_in` / `mission_check_out` for a Mission). Read the tenant's routing first with `tenant_intake_profile_read`, and the initiative with `initiative_get`. Read each tool's fields with `columnline_describe_tool` first; a tool you cannot see is a named gap, never a reason to borrow access.

## Exit and exceptions

Actual scoped acceptance queues only this work and preserves owner/unrelated parent scope. Incorporate accepted child scope into project milestones only through the existing authorized owner decision; no automatic build or new promises.

Record actual friction and source evidence for a narrow reviewed correction. Never silently change stage semantics, approval policy, channel authority or enablement.

Generated from columnline-ops .claude/skills/checking-plan-acceptance; edit the source.
