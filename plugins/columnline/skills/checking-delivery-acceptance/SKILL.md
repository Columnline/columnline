---
name: checking-delivery-acceptance
description: Check actual human-sent delivery package/report and scoped client yes or feedback. Use for final delivery acceptance; preserve Live parent state.
---

# Check delivery acceptance

## In plain English

Record actual scoped acceptance. Follow the stage boundary below and leave the next person a clear, truthful handoff.

Read [the overarching workflow](../driving-work-end-to-end/SKILL.md) and [shared authority/evidence rules](../driving-work-end-to-end/reference/system.md) first.

## Entry

Actual human send/presentation receipt for the exact package/report revision, current source and authorized response scope.

## Work and permitted actions

Record actual scoped acceptance. Feedback is retained on the canonical work and specific Material revision where supported, and returns affected pending Delivered work to In Progress. Reuse the issue for repeated feedback. Apply only the shared authorized bounded follow-up policy; no automatic Question answers or new promises.

## Columnline tools for this stage

Read the package with `materials_get`. Record the real scoped yes with `your_plan_record_yes` (phase completion) and the Material's acceptance with `materials_record_accepted`. Completing a plan is `your_plan_complete`, after client-safe proof is published. Every run starts with `scheduled_check_in` and ends with `scheduled_check_out` (or `mission_check_in` / `mission_check_out` for a Mission). Read the tenant's routing first with `tenant_intake_profile_read`, and the initiative with `initiative_get`. Read each tool's fields with `columnline_describe_tool` first; a tool you cannot see is a named gap, never a reason to borrow access.

## Exit and exceptions

Actual yes moves this work to Live/Complete. A child yes does not complete the parent. Feedback or underuse on an already functioning Live parent creates/reuses a linked improvement ask/fix instead of demoting it.

Record actual friction and source evidence for a narrow reviewed correction. Never silently change stage semantics, approval policy, channel authority or enablement.

Generated from columnline-ops .claude/skills/checking-delivery-acceptance; edit the source.
