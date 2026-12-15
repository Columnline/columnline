---
name: coordinating-accepted-work
description: Review accepted work priorities, existing owner, cycle placement and start readiness. Use after plan acceptance and before actual builder pickup.
---

# Coordinate accepted work in the queue

## In plain English

Retain the existing owner. Follow the stage boundary below and leave the next person a clear, truthful handoff.

Read [the overarching workflow](../driving-work-end-to-end/SKILL.md) and [shared authority/evidence rules](../driving-work-end-to-end/reference/system.md) first.

## Entry

Actual scoped acceptance, existing plan owner, client priority and current builder/cycle context.

## Work and permitted actions

Retain the existing owner. Recommend placement, priority and date risks privately. Capture only actual agreed readiness/start decisions; do not assign builders, invent availability, add commitments or start work. Engineering cycles are Linear initiatives grouping projects; native Cycles are unused. Several ordered Main/Flex projects are allowed.

## Columnline tools for this stage

Read the board with `initiatives_board_read` and one item with `initiative_get`. Moving a plan between Main, Flex, Operating and Queue is `your_plan_move`, only after the responsible person agrees. A date change is `your_plan_milestone_date`. Every run starts with `scheduled_check_in` and ends with `scheduled_check_out` (or `mission_check_in` / `mission_check_out` for a Mission). Read the tenant's routing first with `tenant_intake_profile_read`, and the initiative with `initiative_get`. Read each tool's fields with `columnline_describe_tool` first; a tool you cannot see is a named gap, never a reason to borrow access.

## Exit and exceptions

Queue/readiness context and exact next owner decision. Actual pickup, rather than acceptance alone, begins In Progress.

Record actual friction and source evidence for a narrow reviewed correction. Never silently change stage semantics, approval policy, channel authority or enablement.

Generated from columnline-ops .claude/skills/coordinating-accepted-work; edit the source.
