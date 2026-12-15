---
name: drafting-delivery-acceptance
description: Prepare the client acceptance package for verified delivered work. Use at Delivered; distinct from later outcome/case-study closeout.
---

# Prepare a delivery-acceptance package

## In plain English

Prepare a client-safe PDF describing the delivered result, use/verification, limits and requested acceptance. Follow the stage boundary below and leave the next person a clear, truthful handoff.

Read [the overarching workflow](../driving-work-end-to-end/SKILL.md) and [shared authority/evidence rules](../driving-work-end-to-end/reference/system.md) first.

## Entry

Actual delivery evidence, accepted scope/limits, canonical work and current Materials comments/revision history.

## Work and permitted actions

Prepare a client-safe PDF describing the delivered result, use/verification, limits and requested acceptance. Reuse the appropriate Material and preserve versions/comments. Link work and revision both ways where supported. Do not send, mark accepted or call this the later Proven case study. Research reports may already be the actual delivered document.

## Columnline tools for this stage

Register the package as a Material (`materials_register`, then `materials_link`), and read `your_plan_get` for the accepted completion criteria it must answer. Every run starts with `scheduled_check_in` and ends with `scheduled_check_out` (or `mission_check_in` / `mission_check_out` for a Mission). Read the tenant's routing first with `tenant_intake_profile_read`, and the initiative with `initiative_get`. Read each tool's fields with `columnline_describe_tool` first; a tool you cannot see is a named gap, never a reason to borrow access.

## Exit and exceptions

Prepared package and exact human review/send handoff. Its creation alone records no receipt or acceptance.

Record actual friction and source evidence for a narrow reviewed correction. Never silently change stage semantics, approval policy, channel authority or enablement.

Generated from columnline-ops .claude/skills/drafting-delivery-acceptance; edit the source.
