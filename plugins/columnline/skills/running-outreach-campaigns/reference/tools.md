# Outreach: which tool for which job

Every name is a real tool. Read its exact fields with `columnline_describe_tool` before the first call. On ChatGPT and Codex each action of a multi-action tool is its own tool (for example `outreach_reply_save_draft`); on other apps it is the parent (`outreach_replies`) with that action.

Nothing in this list sends an email, starts a campaign or spends money unless its own description says so. A saved draft is not a send.

## Campaigns

| Job | Tool |
|---|---|
| Campaigns, mailboxes and numbers at a glance | `outreach_overview`, `outreach_programs_read` |
| One campaign: numbers, steps, copy | `outreach_campaign_read` (own account), `outreach_program_read` (a client's other named sending account) |
| Change a campaign's emails | `outreach_copy_edit`: read first, send `expected_sequence_hash` and the whole sequence |
| How people get into a sequence | `outreach_entry_rules_read` |
| Who is told when someone replies | `outreach_reply_handoff_read` |
| Mark a row as a test, or a CRM workflow as "not outreach" | `outreach_test_mark`, `outreach_workflow_mark` |
| Tie people already loaded in campaigns to their Leads | `outreach_import` (`outreach_import_from_instantly` is its old name) |
| Deals, meetings and outcomes | `outreach_pipeline` (stages, meetings and cash are different evidence) |
| Nurture plays | `outreach_nurture` (a saved plan is not a sent follow-up) |

## Infrastructure

| Job | Tool |
|---|---|
| Every sending address, warm-up and daily limit | `outreach_mailboxes_read` |
| Phone lines and their calls | `outreach_numbers_read` |
| Mark a number as reported for spam, or clear it | `outreach_number_mark` |

## Batches (a record of one push of campaigns)

| Job | Tool |
|---|---|
| Read batches | `outreach_batches_read` |
| Make one, or plan one ahead with no campaign yet | `outreach_batch_create`, `outreach_batch_plan` |
| Reword (name, approach, launch day: all three every time) | `outreach_batch_edit` |
| Set which campaigns it holds (the whole list every time) | `outreach_batch_set_contents` |
| Say what it is about (its Library angle) | `outreach_batch_concepts_set` |
| Add, mark off, move or take out one thing | `outreach_batch_members` (split: `outreach_batch_member_add`, `outreach_batch_member_mark_off`, `outreach_batch_member_move`, `outreach_batch_member_unlist`) |
| Delete (cannot be undone; campaigns are kept) | `outreach_batch_delete` |

Admins and staff only. Confirm name, approach and campaigns with the person first.

## Library, rules and ideas

| Job | Tool |
|---|---|
| Concepts tagged for Outreach | `outreach_library_concepts` |
| Add a concept (staff) | `outreach_library_add` |
| Rules a batch can carry | `outreach_rules_read` |
| Who may add Outreach ideas (staff) | `outreach_idea_authors_set` |

Ideas: `outreach_ideas_add`, `outreach_ideas_read`, `outreach_idea_save`, `outreach_idea_move`, `outreach_ideas_decide`, `outreach_idea_draft_tag`, `outreach_idea_checks`, `outreach_idea_approval`, and comments on an idea with `outreach_idea_comment`, `outreach_idea_comment_reply`, `outreach_idea_comment_resolve`, `outreach_idea_comment_reopen`. See the "Ideas before a campaign" section of the skill.

## Calendar (Columnline staff's own planning)

`outreach_events_read`, `outreach_event_save`, `outreach_event_archive`. An archived event has no screen to bring it back.

## Comments on a campaign

`outreach_discussion_read` first, then `outreach_discussion_add`, `outreach_discussion_reply`, `outreach_discussion_resolve`, `outreach_discussion_reopen`. A comment or reply cannot be edited or removed: confirm the words first. Resolve only when what it asked is done.

## Replies to people who wrote back

1. `outreach_reply_list` or `outreach_reply_timing` to find who is waiting.
2. `outreach_reply_lead_read` and `outreach_reply_history` for the lead.
3. `outreach_reply_context` before drafting: the conversation, the assigned approach and its guidance, related Knowledge.
4. `outreach_reply_save_draft`. A person reviews and approves it in Columnline. It never sends.
5. After a person really sent it: `outreach_reply_record_sent` (approved draft) or `outreach_reply_record_existing` (sent outside Columnline). `outreach_reply_refresh` pulls the latest messages.
6. `outreach_reply_record_outcome` for what came of it, with evidence.

Approaches: `outreach_reply_compare` (how they performed), `outreach_reply_set_approach` (default for a campaign or the workspace, or a test), `outreach_reply_save_approach` (make one from a Knowledge page, or retire one). `outreach_reply_get` reads one saved reply.

Keep draft, approved, sent, booked, held and closed apart. Never repeat an uncertain send.
