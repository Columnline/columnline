---
name: editing-columnline-sites
description: Change a workspace's website pages and its saved account links through Columnline, draft first and live only on a yes. Use for website copy edits, publishing a page, fixing a page someone flagged, or adding and removing the social, ad and CRM accounts shown under Links.
---

# Editing Columnline Sites

## In plain English

A workspace's websites live in Sites. People can change a page's words and photos, then put that draft live. Sites also keeps the workspace's outside accounts (Instagram, Meta Business, the CRM and so on) as saved links. This skill changes both safely: read first, change the draft, show the person, publish only on their yes, then read it back.

Blog posts are not pages. They are Content: follow `preparing-columnline-content`. Traffic and results questions: follow `analyzing-columnline-sites`.

## Find the page

1. `columnline_whoami`, then pick the workspace.
2. `sites_list` gives the workspace's Sites and their `card_id`.
3. `sites_pages_read` with that `card_id` lists the editable pages: key, label, address, version, and whether a draft is waiting.
4. `sites_pages_read` with `page` gives every field: label, type, draft value, live value, and what the live page shows when a field is empty (`shownOnSite`). Add `field` to read one long value whole.

## Change the draft

1. Write the new words with the person. Confirm them before saving.
2. `sites_page_update` with `page`, the `version` you just read (0 for a page never saved), and `changes` as `{ field: value }`, only the fields you change. `null` or `""` clears a field back to the page's built-in words.
3. Keep one `request_id` for retries of the same save. If the answer is unclear, read the page again before anything else.

Nothing goes live from a draft. The public page is unchanged.

## Publish

1. `sites_page_publish` without `confirm`: it lists each field that would change, live against draft, and the version. Nothing is published yet.
2. Show the person those changes in plain words.
3. Only on their yes: call again with `confirm: true`, the same version and a new `request_id`.
4. Read back with `sites_pages_read` and open the live address to check it. A change is done when the live page shows it.

Only a publisher on that Site can publish. An editor can save drafts only.

## Saved accounts (Links)

- `sites_accounts_read` lists the saved accounts and the workspace's Lists. Pass `module` (content, ads, outreach, sites) to see exactly what that page's Links button shows.
- `sites_account_save` adds or changes one: `module`, `name` (up to 60 characters), the account's own https `url`, optional `note` and `list`. Saving the same address on the same page updates that row.
- `sites_account_remove` takes one off by its id. Confirm with the person first.

A saved account is only a link. It signs in to nothing, and removing it changes nothing at the account itself. Workspace admins and Columnline staff only.

## Comments on a page

A note someone pinned on a website page is an Annotate note. Fix it here, check the live page, then resolve the note as `reviewing-columnline-work` says.

## Never

- Never publish without showing the exact changes and getting a yes.
- Never paste words into a page the person has not seen.
- Never treat a saved draft as live.

Generated from columnline-ops .claude/skills/editing-columnline-sites; edit the source.
