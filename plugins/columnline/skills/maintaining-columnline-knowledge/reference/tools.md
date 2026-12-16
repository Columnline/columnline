# Knowledge: which tool for which job

Every name is a real tool. Read its exact fields with `columnline_describe_tool` before the first call. On ChatGPT and Codex each action of a multi-action tool is its own tool (for example `knowledge_page_retire`); on other apps it is the parent (`knowledge_structure_manage`) with that action.

## Find and read

| Job | Tool |
|---|---|
| Which bases and modes this connection has | `knowledge_list_resources` (and `columnline_whoami`) |
| Search, then read a page with its sources | `knowledge_search`, then `knowledge_get` |
| Every page in a base with owner, status, section, last updated, link | `knowledge_pages_list` (owner and status come from the page's first line) |
| A page's earlier versions | `knowledge_page_history` (pass `revision_id` to read one) |
| Research records on file | `research_list` (an inventory, not proof anything was read) |

## Save (the ordinary path)

| Job | Tool |
|---|---|
| Teach the base something, with its source | `knowledge_save` (one call; report the short receipt) |
| A sourced change through the governed path | `knowledge_change_submit`, then `knowledge_change_status` for its receipt |
| Write a whole page in the one write target | `knowledge_upsert_page` with the `expected_revision_id` you read. A direct edit replaces the whole page. |
| A page's editor guidance (not shown as prose) | `knowledge_set_page_description` |
| Your own suggestions and their decisions | `knowledge_suggestion_status` |
| Restore an earlier version (makes a new revision) | `knowledge_page_rollback` |

When unsure, suggest (`intent: propose`) instead of editing directly. Suggestions wait for a person. A suggestion's answer names who decides it (`approvers`: page owner, base owner, steward); tell the person who filed it.

## Review suggestions

`knowledge_proposal_manage` (split: `knowledge_proposals_review`, `knowledge_proposals_list`, `knowledge_proposal_read`, `knowledge_proposal_approve`, `knowledge_proposal_reject`). Read them all, brief the person in a short list, and let them decide. Never decide for them.

## Shape the base (administrators)

`knowledge_structure_manage` (split: `knowledge_section_create`, `knowledge_section_update`, `knowledge_section_move`, `knowledge_section_retire`, `knowledge_page_move`, `knowledge_page_retire`, `knowledge_page_restore`, `knowledge_structure_reverse`). Retiring keeps every revision. Any change can be undone with `knowledge_structure_reverse` and its receipt id.

## Who may read a base

| Job | Tool |
|---|---|
| See access profiles in a base you may share | `knowledge_access_inspect` |
| Give, change or remove one person's role | `knowledge_access_manage` (split: `knowledge_access_grant`, `knowledge_access_revise`, `knowledge_access_revoke`) |
| Name who decides suggestions on a base (owner at the client, Columnline steward) | `knowledge_access_manage` action `set_owner` (split: `knowledge_owner_set`); read back with `knowledge_list_bases` |
| Ask for a connection access change | `mcp_access_change_request` (drafts it for approval; changes nothing) |
| Check a connection's profile, or dry-run one decision | `mcp_connection_status`, `mcp_profile_test` |

Confirm the person and the role first. Changes take effect on that person's next request.

## Pictures on a page

A page holds a picture as one markdown line: `!what it shows`. To add one, call `knowledge_image_add` with the base, a short `alt` that says what the picture shows, and the file (PNG, JPEG, WebP, GIF or AVIF; a HEIC photo must be exported as JPEG first). It returns the line. Then `knowledge_get` the page and `knowledge_save` the complete page with the line where the picture belongs. `knowledge_image_add` alone changes no page. To see what a page holds, `knowledge_images_read` with the `page_id`; ask for one picture with `image`, and `as: "inline"` only when you need to look at it. Keep every existing `kb-image:` line when you rewrite a page, or its picture drops off the page.

## Comments on a page

`knowledge_discussion_read` first, then `knowledge_discussion_add`, `knowledge_discussion_reply`, `knowledge_discussion_resolve`, `knowledge_discussion_reopen`. A comment or reply cannot be edited or removed: confirm the words first.
