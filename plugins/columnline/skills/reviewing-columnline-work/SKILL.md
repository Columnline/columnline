---
name: reviewing-columnline-work
description: Read current Inbox, Work and plan commitments through Columnline, and work through Annotate notes on Platform screens. Use for a daily briefing, what needs attention, waiting approvals, delivery status, open annotations, or resolving and reopening annotation notes.
---

# Reviewing Columnline work

## In plain English

Read current Inbox, Work and plan commitments through Columnline. This follows the work your account can access and shows what the evidence actually proves.

## Workflow

Start with `using-columnline` to check identity and discover available reads. Select one authorized tenant. Internal users may repeat for several tenants, keeping each result labelled separately.

Read Inbox Needs you and Updates (`inbox_read`), then relevant Work cards (`work_list`, and `work_apps_list` then `work_app_get` for a Work app) and the client-visible plan (`your_plan_read`). Follow returned pagination when the user asks for a complete review. Treat source warnings as incomplete coverage, not an empty queue. Read the linked evidence for an important claim; a card title or status alone is not delivery proof.

Put decisions needing this person first, followed by meaningful changes and commitments at risk. Link each item to its authoritative record. Distinguish planned, running, waiting for approval, completed by the agent, delivered and accepted. State the exact missing evidence when completion cannot be established.

When asked to act, discover the item's supported action and inspect its schema. Preserve its revision and actor. Approval of a proposal and execution of an external action are separate steps unless the actual user request explicitly includes both. A missing tool should lead to the returned app link, not a fabricated action or a new duplicate task.

## Annotate notes

**Client feedback and approvals start here.** Every comment in the app is a Select comment, filed under the client's workspace. Before reporting what a client said about an ad, post, page or plan, or whether they approved it, run `annotations_list` with that workspace's `tenant_id` (add `module`, such as `ads` or `content`, or `created_since`) and read each thread with `annotations_get`; then read the item's own Approve or Reject. A comment that names nobody sends no alert, on purpose: this list is where it is found. Details: where they live and how to query them.

Read the full conversation in the original workspace. Keep the record IDs for a group selection. Apply the requested edit through its field editor, reopen the saved value, then reply on the original thread, confirm the reply is visible, resolve with proof and check the result. For a direct edit without a thread, read-back finishes the task. The comment and edit workflow has repo examples.

Annotate notes are feedback people pinned to Platform screens. Only the Columnline team can read, resolve or reopen them; for anyone else the tools are absent or refuse.

For a feedback pass, include resolved notes with `status: "all"` and follow all pages. Recheck the original intent against the live result using working with annotations. Keep the original ID for any miss. For an open-only request, list open notes with `annotations_list`, narrowing by page path, `assigned_to: "me"`, or whether the daily sweep filed them to Linear. Open means nobody has resolved it yet, not that the problem is still there.

Before resolving, read the whole note with `annotations_get`. Follow “Reply before resolving” in the annotation skill, including for batches. If you cannot post an authorized reply or verify it on that thread, keep it open. Resolve only when what it asked for is actually done and you can point at the proof. Use the exposed `annotations_resolve` or `annotations_reopen` action with the state you just read as `expected_state`, a reason that says what was done and where, and a fresh `request_id`. The state check only detects a changed state. Check the latest reply immediately before and after closure. Flag any new request and reopen it in an authorized fix pass. After an unclear result, read the note and retry with the same `request_id`, never a new one.

To resolve or reopen many notes at once, use `annotations_set_state_many` (up to 100, each item the same checks as one). After you file notes into a Linear issue yourself, record that issue on them with `annotations_set_filed` so the daily sweep never files them again.

Resolving records your name and reason. It does not fix anything, file a card, or tell the author. During an authorized fix pass, reopen with a reason when a resolved note turns out not to be fixed.

A note, including one left on a client's own website, is not finished until its thread is resolved here: one line on what changed, plus the proof link (the live page, the PR, or the delivery package). Resolve only after the fix is live and checked on the real page. A note that waits on the client stays open, with a reply that says what is needed from them; use the original thread for an authorized reply. If you cannot reply there, report the blocker to the requester. Report how many notes you resolved and how many stay open, and why.

Generated from columnline-ops .claude/skills/reviewing-columnline-work; edit the source.
