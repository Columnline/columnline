# Content and Ads: which tool for which job

Every name is a real tool. Read its exact fields with `columnline_describe_tool` before the first call. On ChatGPT and Codex each action of a multi-action tool is its own tool (for example `content_approve`); on other apps it is the parent (`content_transition`) with that action.

Most saves here are two calls: the first saves nothing and returns what would happen plus a confirm word; the second, only after the person's clear yes, saves. Nothing here publishes or spends unless its own description says so.

## Content: posts and blogs

| Job | Tool |
|---|---|
| Read the queue (ideas, drafts, review, approved, published) | `content_read` |
| Start a piece | `content_create` |
| Move a piece through its states | `content_transition` (split: `content_develop`, `content_update`, `content_submit`, `content_approve`, `content_approve_copy`, `content_approve_hero`, `content_reject`, `content_return`, `content_schedule`, `content_cancel`, `content_reopen`, `content_unpublish`, `content_correct`) |
| Say how a post is made (agent or hand, music, send mode, test) | `content_making_set` |
| Run the workspace's checks on a post (last, on the final words and files: a social post cannot go to Review until every check passed on its current version) | `content_checks_submit` |
| A blog post's header photo | `content_hero_upload` |
| Photos and video for a post | `content_media_upload_open`, `content_video_upload_open`, `content_media_add` |
| A post that went out by hand | `content_posted_by_hand` (split: `content_posted_by_hand_record`, `content_posted_by_hand_live_day`, `content_posted_by_hand_undo`) |
| A post a person scheduled outside the app | `content_scheduled_by_hand` |
| Take a published post down | `content_removal_inspect`, then `content_removal_execute`, then `content_removal_status` |
| Put posts, batches or Library rows on a List | `content_lists_set` |

Approving, scheduling and publishing are a person's decisions.

## Ideas (the same in Content, Ads and Outreach)

| Job | Content | Ads |
|---|---|---|
| Add and read ideas | `content_ideas_add`, `content_ideas_read` | `ads_ideas_add`, `ads_ideas_read` |
| Move an idea | `content_idea_move` | `ads_idea_move` |
| Decide many at once | `content_ideas_decide` | `ads_ideas_decide` |
| Decide one (approve, take back, park, bring back, kill) | `content_idea_decide` (split: `content_idea_approve`, `content_idea_take_back`, `content_idea_park`, `content_idea_bring_back`, `content_idea_kill`) | |
| File an idea onto a card | `content_idea_file` | `ads_idea_file` |
| Tag a draft (To do, In progress, Ready for review) | `content_idea_draft_tag` | `ads_idea_draft_tag` |
| Change an ad idea's words | | `ads_idea_words` |
| Pull an ad idea out with what it was built from (its files, words, hooks, angles, batch and source files) | | `ads_ideas_read` with `item_id` |
| Change which hook or angle an ad idea points at, or add a new one | | `ads_idea_concepts` |
| Staff: the Slack channel sweep that files ideas | `ideas_sweep_read`, `ideas_sweep_save` | |

Approving an idea makes its draft. A draft is not reviewed, sent or published.

## Batches (the same in Content, Ads and Outreach)

| Job | Content | Ads |
|---|---|---|
| Read batches and what is in one | `content_batches_read`, `content_batch_members_read` | `ads_approvals_read`, `ads_batch_members_read` |
| Make a batch | `content_batch_create`, `content_batch_make` | `ads_batch_make` |
| Reword or delete | `content_batch_change` (split: `content_batch_edit`, `content_batch_delete`) | `ads_batch_change` (split: `ads_batch_edit`, `ads_batch_delete`) |
| Add, mark off, move, take out one thing | `content_batch_members` (split: `content_batch_member_add`, `content_batch_member_mark_off`, `content_batch_member_move`, `content_batch_member_unlist`) | `ads_batch_members` (split: `ads_batch_member_add`, `ads_batch_member_mark_off`, `ads_batch_member_move`, `ads_batch_member_unlist`) |
| Rules a batch carries | `content_rule_add`, `content_rules_read`, `content_batch_rules` | `ads_rule_add`, `ads_rules_read`, `ads_batch_rules` |

A thing marked off stays listed with its date. Nothing is deleted from a batch.

## Library (one per workspace, shared by Content, Ads and Outreach)

| Job | Tool |
|---|---|
| Find photos and videos | `content_library_files` |
| Find concepts (angles, hooks, bodies, calls to action) | `content_library_concepts` |
| Add a concept or a source file | `content_library_add`, `content_library_source_add` |
| Link a finished piece to the concepts it used | `content_library_tag` |
| Tag concepts for Outreach | `content_library_outreach_set` |

Consent on a file is a person's call. Never set it on a guess.

## Ads

| Job | Tool |
|---|---|
| Ad accounts and the last saved day | `ads_accounts_read` (start here) |
| Campaigns, ad sets and ads with the platform's numbers | `ads_lists_read` |
| One campaign, ad set or ad, day by day | `ads_entity_read` |
| What waits for approval | `ads_approvals_read` |
| Creative for an ad idea | `ads_media_upload_open`, `ads_video_upload_open`, `ads_media_add` |
| Staff: the ads plan (Core and Testing split, test rules) | `ads_plan_read`, `ads_plan_save`, `ads_plan_history` |
| Staff: put an ad idea in Meta paused, and turn it on after approval | `ads_meta_read`, `ads_meta_send`, `ads_meta_turn_on` |
| Staff: Columnline's own records (a verdict, a batch's wording, a push budget mark) | `ads_verdict_save`, `ads_batch_record`, `ads_batch_mark` |

The ad platform's numbers and Columnline's tracked count are different. Never add them together. No tool here touches a campaign, an ad set or a budget. The three `ads_meta` tools are for Columnline staff: they put an ad idea that is in Review into Meta as one paused ad, and turn that one ad on after approval. Each previews first; follow the tool's own words.

## Comments on a post or an ad idea

People comment on posts and ads with Select: read those first with `annotations_list` (the workspace's `tenant_id`, `module: "content"` or `"ads"`) and `annotations_get`. For the older record threads: `content_discussion_read` first, then `content_discussion_add`, `content_discussion_reply`, `content_discussion_resolve`, `content_discussion_reopen`. A comment or reply cannot be edited or removed: confirm the words first.
