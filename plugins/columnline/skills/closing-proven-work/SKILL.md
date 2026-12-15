---
name: closing-proven-work
description: Prepare evidence-led outcome/case-study closeout and its separate acceptance. Use for later Proven review; automation remains inactive.
---

# Review an outcome case study

## In plain English

Prepare the later case study: original purpose, outcomes, process changes, patterns, limits and lessons. Follow the stage boundary below and leave the next person a clear, truthful handoff.

Read [the overarching workflow](../driving-work-end-to-end/SKILL.md) and [shared authority/evidence rules](../driving-work-end-to-end/reference/system.md) first.

## Entry

Live/accepted work, original intent and actual adoption/usage/results evidence with an agreed review context.

## Work and permitted actions

Prepare the later case study: original purpose, outcomes, process changes, patterns, limits and lessons. Distinguish result evidence from testimonials and delivery acceptance. Preserve explicit no-share instructions. A status, high usage, elapsed week or outcome-card display alone does not establish acceptance of this document. Do not activate a Proven/retirement worker or impose a universal observation window.

## Columnline tools for this stage

Record each measured result with `outcome_record` (a new operation key per outcome) and read them with `outcome_list`. Correct one with `outcome_update`. The case study itself is a Material (`materials_register`). Every run starts with `scheduled_check_in` and ends with `scheduled_check_out` (or `mission_check_in` / `mission_check_out` for a Mission). Read the tenant's routing first with `tenant_intake_profile_read`, and the initiative with `initiative_get`. Read each tool's fields with `columnline_describe_tool` first; a tool you cannot see is a named gap, never a reason to borrow access.

## Exit and exceptions

Actual scoped acceptance of the outcome/case-study document may support a deliberate Proven decision. Standing services continue; retirement requires a separate explicit decision.

Record actual friction and source evidence for a narrow reviewed correction. Never silently change stage semantics, approval policy, channel authority or enablement.

Generated from columnline-ops .claude/skills/closing-proven-work; edit the source.
