---
name: working-with-client-systems
description: Read and carefully change a workspace's connected business systems (QuickBooks, AppFolio, GoHighLevel, Quo and similar) through Columnline with your own sign-in and no keys. Use for books, reports, rent rolls, units, leases, leasing pipeline, calls and texts, month-end checks, or a previewed change to one of those systems.
---

# Working with a client's connected systems

## In plain English

Some workspaces connect their own business software to Columnline: accounting (QuickBooks), property management (AppFolio), a CRM (GoHighLevel), a leasing assistant, phones (Quo). This skill reads those systems as you, under your own name, and never with a key. Changes are rare. Every change is shown first and happens only after the person says yes to that exact preview.

## Before you start

1. `columnline_whoami`: confirm who you are and pick the workspace (`tenant_id`).
2. `client_guide_read`: if the workspace has its own guide, read it and follow it. It lists that workspace's systems, company keys, routes and checks. The guide wins over this skill on details.
3. If neither `client_data_read` nor `client_crm_read` is offered, this person is not a named reader. Say so. Never borrow another person's login and never ask for a key. Staff can check the list with `client_data_readers_read`.

## Read

| Need | Tool | How |
|---|---|---|
| A report or a few records | `client_data_read` | `path` is a route under the system, e.g. QuickBooks `companies`, `<company>/report/ProfitAndLoss`, `<company>/query` with `params.q`; AppFolio `report/rent_roll`, `db/units`. A cut answer has `truncated: true` and a `next` link: pass it back as `params.next`. |
| A large pull or many companies | `client_data_pass` | One-hour, read-only pass for a script in your own code environment. Use the returned `baseUrl`, header and routes. Never show, save or paste the pass. Ask for a new one when it expires. |
| The leasing pipeline | `client_crm_read` | Views: overview, renters, tasks, not_called. Your grant decides whose work you see. Page with `next_cursor`. |

Rules for every read:
- **Missing is never zero.** A company or period that returned nothing is "no data returned", not $0.
- Say which company, period and system each figure came from, and when it was read.
- AppFolio answers depend on your access level (leasing, leadership, full). Stay inside the routes you were given.
- Use a script for anything that would fill the chat. Work on the numbers there and report the answer.

## Change (only when asked)

AppFolio and QuickBooks:
1. `client_data_change_plan` with no `request` returns the rules. Then send the exact request. It changes nothing.
2. Show the person the plan in plain words: what record, before and after, totals.
3. Only on their yes to that plan: `client_data_change_apply` with the same request and the returned preview (QuickBooks also needs a fresh `request_id`).
4. Report each result as returned: written, verified, did_not_land, pending, refused or skipped.
5. A failed or timed-out apply is uncertain. Plan again to see what is true. Never apply twice blindly.

Nothing here deletes, posts a payment or moves money. Journal entries are drafts for a person to review and post.

GoHighLevel (leasing managers only), each a preview then an apply:
- Move a card: `client_crm_move_preview` then `client_crm_move`
- Reassign a card: `client_crm_assign_preview` then `client_crm_assign`
- Finish a task: `client_crm_task_complete_preview` then `client_crm_task_complete`
- Add a note: `client_crm_note_add_preview` then `client_crm_note_add`

Those are the names ChatGPT and Codex see. On the general Columnline connection the same four changes are one pair: `client_crm_prepare` (pick the action, get the preview) then `client_crm_action` (the same inputs plus the returned `preview`).

Use a fresh `request_id` per change and reuse it only to retry the same change. Moving a card can trigger the client's own workflows; say so before the yes.

A change to a GoHighLevel *workflow* is not made here. It goes to the Columnline team, who edit workflows through GoHighLevel's Workflows API where the account has it on, and in the browser only when the API refuses.

## Who may read (staff only)

`client_data_readers_read` lists each system's named people and the revision. `client_data_readers_save` sets the whole list. Add only people the business owner named, confirm names first, and read the list back after saving.

## Never

- Never copy a client's financial data into Knowledge, Linear, Slack or a document unless the person asked for that exact output.
- Never print a pass, a key or a private tenant or renter detail.
- Never claim a figure is current without saying when it was read.

Generated from columnline-ops .claude/skills/working-with-client-systems; edit the source.
