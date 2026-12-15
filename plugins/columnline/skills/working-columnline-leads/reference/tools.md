# Leads and Pursuits: which tool for which job

Every name is a real tool. Read its exact fields with `columnline_describe_tool` before the first call. On ChatGPT and Codex each action of a multi-action tool is its own tool (for example `pursuits_approve`); on other apps it is the parent tool (`pursuits_change`) with that action. Both reach the same check and receipt.

Writes that change many things at once preview first and return a confirm word. Show the person the preview and send the confirm only on their clear yes.

## Pursuits (one card per company or project we pursue)

| Job | Tool |
|---|---|
| List pursuits, and the leads tied to them | `pursuits_list`, `pursuits_leads` |
| Turn a pursuit's contacts into leads | `pursuit_contact_leads_preview`, then `pursuit_contact_leads_make` |
| One pursuit's contacts, reachability and campaign coverage | `pursuits_analytics` |
| The people saved on one pursuit | `pursuit_contacts_read` |
| Add or correct one person on a pursuit | `pursuit_contact_save` (read contacts first so you correct, not duplicate) |
| Feedback, scores, notes, call transcript | `pursuit_feedback_read`, then `pursuit_feedback_write` with the exact `updated_at` you read |
| Approve, release, archive, restore, put on or take off a List | `pursuits_change` (split: `pursuits_approve`, `pursuits_release`, `pursuits_archive`, `pursuits_restore`, `pursuits_list_add`, `pursuits_list_remove`) |
| New lead requests in flight (staff) | `pursuits_lead_requests_read` |
| Who may open one card, by role | `card_roles_read`, `card_roles_set` (admins and staff; the whole list each time) |

Release is what lets the client's own people open a pursuit. Before telling anyone a pursuit is ready, release it and check that the people who should see it can.

## Research one person

| Job | Tool |
|---|---|
| A checked work email for one named person | `research_email_find` |
| One public LinkedIn profile | `research_linkedin_read` (can take two minutes) |

One person at a time. Never guess an email.

## Leads (one record per person, wherever they came from)

| Job | Tool |
|---|---|
| Find leads | `leads_find` |
| One lead in full, or a page of the Leads list | `lead_read`, `lead_page_read` |
| Lead batches and Signals | `leads_batches_read`, `signals_read` |
| Saved segments | `segments_read` (a saved group is not an approved audience) |
| Block and VIP marks | `leads_marks_read` |
| Pipelines, from the CRM or saved in Columnline | `leads_pipelines_read` |
| What waits on a person's yes (batches, same-person checks) | `leads_needs_review_read` |
| Park, block, list, mark, follow up, archive, pipeline moves, notes | `leads_actions` (each action is its own tool on ChatGPT and Codex, e.g. `leads_park`, `leads_pipeline_place`, `leads_note_add`) |
| Add people to a campaign | `leads_campaign_actions` |
| Promote a lead to the client's CRM | `leads_outside_actions` (split: `leads_crm_promote`) |
| Bring in a list the client handed over | `leads_client_list_import` (admins and staff; preview, confirm, receipt) |
| Many people or signals at once | `leads_bulk_import` |
| Signals: save, batch, submit, decide, link | `signals_actions` |

## Lists

| Job | Tool |
|---|---|
| Read Lists | `leads_lists_read` |
| Make, rename, delete one List | `list_create`, `list_rename`, `list_delete` (delete previews how many things come off it; nothing else is deleted) |

## Reviews (samples, campaigns, replies before they go out)

`pursuits_reviews` (split: `pursuits_review_capabilities`, `pursuits_reviews_list`, `pursuits_review_get`, `pursuits_review_inspect`, `pursuits_review_submit`, `pursuits_review_submit_enrichment`, `pursuits_review_decide`, `pursuits_review_execute`, `pursuits_review_recover`). Read the exact revision before deciding. Approving and executing are two separate instructions from the person.
