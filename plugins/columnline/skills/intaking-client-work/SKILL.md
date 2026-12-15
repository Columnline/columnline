---
name: intaking-client-work
description: Capture, classify and deduplicate incoming client asks, updates, questions and annotations. Use for client intake scans; no acknowledgment or stage work.
---

# Capture and deduplicate client intake

## In plain English

Open the source and relevant attachments. Follow the stage boundary below and leave the next person a clear, truthful handoff.

Read [the overarching workflow](../driving-work-end-to-end/SKILL.md) and [shared authority/evidence rules](../driving-work-end-to-end/reference/system.md) first.

Columnline staff: how intake itself is set up and run (add a client, switch a source off, read a whole conversation, close or reopen messages, scheduled jobs) is in operating-client-intake.

## Entry

A new source item in the correct client scope, plus the existing request/work ledger and recent receipts.

## Work and permitted actions

Open the source and relevant attachments. Classify new ask, existing-work update, simple Question, information-only or excluded. Preserve exact words, tenant and native source identity. Search before filing; reuse the existing canonical item. Route simple questions to handling-snapshot-questions. Do not send a text acknowledgment/answer, promise dates, prepare a plan, promote a project or start stage work. The optional explicitly authorized Question eyes reaction follows the Questions contract; it grants no other action.

## Columnline tools for this stage

Find new notes with `annotations_list` and `annotations_get`. Save a simple question with `snapshot_question_register` (staff) and hand it to `handling-snapshot-questions`. After filing notes into an issue yourself, mark them with `annotations_set_filed`. Staff keep the tenant's sources in `tenant_intake_profile_read` and `tenant_intake_profile_save` (read first, pass its revision). Every run starts with `scheduled_check_in` and ends with `scheduled_check_out` (or `mission_check_in` / `mission_check_out` for a Mission). Read the tenant's routing first with `tenant_intake_profile_read`, and the initiative with `initiative_get`. Read each tool's fields with `columnline_describe_tool` first; a tool you cannot see is a named gap, never a reason to borrow access.

## Exit and exceptions

A captured/deduplicated item and reason, source coverage and the appropriate shared-worker handoff. Internal intake remains stopped.

Record actual friction and source evidence for a narrow reviewed correction. Never silently change stage semantics, approval policy, channel authority or enablement.

Generated from columnline-ops .claude/skills/intaking-client-work; edit the source.
