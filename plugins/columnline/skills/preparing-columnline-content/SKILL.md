---
name: preparing-columnline-content
description: Prepare or revise Columnline Content using the tenant’s approved strategy, formats and review process. Use for content ideas, social drafts, articles, review queues or publishing status.
---

# Preparing Columnline Content

## In plain English

Prepare or revise Columnline Content using the tenant’s approved strategy, formats and review process. This follows the work your account can access and shows what the evidence actually proves.

### References follow an idea into production

Keep examples, swipe files and alternative treatments in References. Only selected final media belongs in the ad or post. An idea can stand alone, belong to a group or be a hook for a concept. On an opened social idea, check only files for the actual post or ad before making its draft. On a social draft use **Move media to References**. With Content access, read the current revision and call `content_update` with `patch.fields.moveMediaToReferences` set to a list of exact saved media URLs on that idea or draft. Send this instruction separately. Read back both the references and ordered media before moving on. Never upload a reference board as a carousel card.

Choose an ad platform before making the draft. Before marking an ad Ready, read back its platform, format, final copy, actual files and placement sizes, feed headline, saved button and HTTPS destination. Submit the current workspace checks and resolve failed or missing results first. Never record a pass simply to move a draft forward. An organic social draft is held to the same rule: `submit` is refused (`POST_CHECKS_OPEN`) until the workspace's post checks are submitted with `content_checks_submit` on its current words and files with none failed, so run the checks as the last step before Review, after the final edit. When examples or production notes are mixed with copy, preserve the original notes on the brief as `ideaNotes` before writing the final copy.

Use **Skip ahead to Review** only for complete work when review is requested. It saves the draft first and uses the same review rules. Read back the result. A refusal can leave a draft. Prefer a named batch for ads and record the intended ad set, owner, audience and proposed day. Review and approval never imply permission to publish, change spend or activate ads.

## Workflow

Every Content and Ads tool, by job (posts, ideas, batches, Library, ads, comments), is mapped in [reference/tools.md](reference/tools.md).

**Start with this workspace's Content SOP.** Each workspace keeps a short SOP for how it uses the Content page, in its own Materials library: kind `sop`, tagged `module:content` (`materials_read` with `action=list`, then `get`). Read it before working Content for that workspace; it holds that workspace's own review shape, sources and checks. When it and this skill disagree on that workspace's process, the SOP wins; correct it as a new version of the same Material. A draft SOP is still under review: use it, and say it is a draft. If none exists yet, say so and follow this skill.

Discover the tenant's Content tools with `using-columnline`. Read the destination, current item, revision, supported actions and approval state. Before drafting, retrieve the complete current governing strategy and approved format through authorized Knowledge and Materials. Follow citations to the actual source. A partial search excerpt does not prove the strategy was read.

Use that tenant's intended audience, claims, tone, channel and required evidence. If approved direction is missing or contradictory, make the narrow gap clear and prepare only work that does not depend on guessing it. Never take client-specific material from the public plugin or another tenant.

Preserve the item identity, linked destinations and source revision when revising. Discover the current create/update/submit schema rather than guessing a payload. Show or save the requested draft under the existing review process. Normal creative review, the client posting decision, scheduling and publication retain their own boundaries; access to a preparation tool grants none of them. the owner removed the clinical authority/approval and medical sign-off workflow on November 3, 2026. Check facts and safety as ordinary production QA; do not assign a medical approver or recreate the gate under another name.

## Batches

A batch is one time-bound push: a name, the one question it is trying to answer, a proposed launch day, the posts in it, and later its lesson. Organic and paid are two kinds of the same content, not two systems. A batch does not approve, schedule or publish anything by itself; each post is still approved one at a time. A post is in at most one batch, and it can carry a saved proposed day.

A batch is no longer written once. A workspace admin or Columnline staff can rename it, change its why line and its proposed launch day, and delete it. Deleting removes only the batch: its posts stay, with no batch. A batch that holds a saved lesson is not deleted. A batch of ads never changes its ask (what it adds, the daily spend, the start day), and one that anyone said yes against cannot be deleted. Its status (Planned, In progress, Out, Read) is worked out from its posts, never typed. Some tool descriptions may still say a batch is written once; the database allows these edits now, in the app.

Through the Columnline tools, `content_batches_read` lists a workspace's organic batch rows (never a batch's posts, never a batch of ads). Columnline staff make a batch with `content_batch_make`: it previews first, makes the batch (`name`, `why`, `launch_on`) and files the posts in `item_ids` in it, or files posts in a batch that is already there (`batch_id`). Anyone else gets "Batches are not available yet" and nothing is saved. `content_batch_change` rewords or deletes a batch, and previews first too. The older `content_batch_create` still makes an empty batch with no preview, and `content_create` can still file a new post in a batch as it makes it (`batch_id`, `proposed_on`). Read each tool's current description before relying on this.

## Making a post through the tools: the same steps as an ad

Content and Ads make things the same way. The tools take the same arguments and answer the same receipt; only the first word of the name changes. Every tool that saves is for Columnline staff, needs Allow saving, and previews first.

| Step | Content | Ads | What differs |
|---|---|---|---|
| 1. Put the source files in the Library | `content_library_source_add` | the same tool | Nothing. The Library is one table. |
| 2. Add the idea | `content_ideas_add` | `ads_ideas_add` | Nothing. |
| 3. Add the finished pictures or video, linked to its sources | `content_media_upload_open` or `content_video_upload_open`, then `content_media_add` | `ads_media_upload_open` or `ads_video_upload_open`, then `ads_media_add` | Nothing. A Content name takes a post, an Ads name takes an ad idea, and each refuses the other's and names the right tool. |
| 4. Write the words | `content_transition`, action `update` | the same tool | Nothing. |
| 5. Move it to Draft | `content_idea_move`, verb `develop` (or approve it with `content_ideas_decide`) | `ads_idea_move`, verb `develop` (or `ads_ideas_decide`) | Nothing. |
| 6. Make a batch | `content_batch_make` | `ads_batch_make` | A batch of ads is one ask to one person (`goes_to`), holds only ready Drafts, and never asks for new spend. A content batch is a record: it can be empty, has no `goes_to`, and needs a `request_id`. |
| 7. Send for review | `content_idea_move`, verb `submit`, one post at a time | the batch sends its ads together | A post keeps its own review. An ad reaches Review only inside its batch. |
| 8. A person says yes | none | none | Approval is a person, in the app, always. |
| Reword or delete a batch | `content_batch_change` | `ads_batch_change` | The same arguments. A batch of ads can never change its ask. |

A post or an ad idea with a file is a Processed row in the Library. `source_asset_ids` on the media step says which Library files it was made from, and each source then shows the use. Find those files with `content_library_files`: by words, List, property or topic, and photo or video, each with its id, what it shows, its consent and link; files not sorted yet stay hidden unless asked for. On the media step `replace: true` makes the files sent the whole set: the new ones go on first, then the old ones come off. Nothing in these steps schedules, publishes or sends a post.

**Prefer a named batch for Ads review.** Match the workspace, test angle, owner and proposed day first. For a new group use `ads_batch_make`. For an existing group use `ads_batch_member_add` (or `ads_batch_members` with add). Both can move Drafts to Review. Stop at Draft or Ready when requested. Submit singly only when intended. Read the saved members back and compare unique item IDs with Review. A repeated date heading is not proof of a new batch. Verify the proposed day separately from approval and launch.

**What is in a batch changes over time.** A batch is persistent, and a thing can be in several batches at once. Use `content_batch_members` (a post), `ads_batch_members` (an ad or an ad idea) or `outreach_batch_members` (a campaign, or a workflow in another tool) with `action`: `add`, `mark_off`, `move` or `remove`. An `add` can carry up to 25 things in one call: send `members` (a list of `member_kind`, `member_ref` and optional `member_name`) in place of the single fields. Each goes to the call's `batch_id` unless it names its own `batch_id`, so one call can fill several batches in the same workspace. There is one preview that names each thing and one yes, and the receipt says what happened to each. A thing already in the batch is left as it is. The arguments are the same on all three: `batch_id`, `member_kind`, `member_ref`, and `member_name`, `note` or `to_batch_id` where they apply. Marking off does not delete: the thing stays listed in the batch as off, with both dates. Use it when the thing ran here and that history matters. `remove` takes it off the batch's list when it should not be listed there at all; the record is still kept, and the read lists removed things only when asked (`state: removed`). A move marks it off in the old batch and adds it to the new one, both or neither. A member is a Columnline record only: nothing is written to GoHighLevel, a sending tool or an ad platform. To see what is in a batch, each thing active or off with its dates, call the same name with `_read` on the end (for example `outreach_batch_members_read`); for now it answers Columnline staff or an admin of the workspace. If a workspace cannot save members yet, the call says so in one sentence and saves nothing.

**A batch can carry rules beside its angle.** A rule is a Library concept, for example "Day 7: off if over $300 a booking". Add one with `content_rule_add`, `ads_rule_add` or `outreach_rule_add` (a short name, the rule in words, and optional fields: a day, a flag, and up to four conditions). Read them with the matching `_rules_read`. Say which rules a batch carries with `content_batch_rules`, `ads_batch_rules` or `outreach_batch_rules`: `rule_ids` is the batch's whole list of rules, at most 6, and its concepts are kept as they are. A batch needs its angle first. A rule is words on paper: nothing runs it, and nothing is turned on or off. Each save previews first and needs the person's yes.

**A batch is defined by its angle.** When you make or reword a batch, name what it is about: `concept_ids` is the list of Library concepts, in order, and at least one must be an angle (find them with `content_library_concepts`; add a missing one with `content_library_add`). `description` is another name for the batch's `why` line; send one of the two. The same two arguments work on `content_batch_make`, `ads_batch_make`, `content_batch_change` and `ads_batch_change`. On a change, leaving `concept_ids` out leaves the concepts alone and an empty list clears them. Each batch read answers `angle` (the concepts and the description) and `conceptsStored`. If a workspace cannot save concepts yet, a call that sends `concept_ids` is refused in one sentence before anything is made: send the batch without them and say so to the person.

## The ideas pipeline: which tool does which job

Content, Ads and Outreach ideas work the same way through the tools: the same five jobs, the same argument names. Learn it once here; the Ads and Outreach names only swap the first word.

| Job | Tool | What to send |
|---|---|---|
| Add ideas (one or a brain dump of up to 20) | `content_ideas_add` | `request_id`, and for each idea its one line (`subject`), optional `more` and `links`, and the destination `card_id` |
| List the ideas bank, or open one idea with its comments and history | `content_ideas_read` | nothing for the bank; `stage`, `search`, `list_id` to narrow; `item_id` and `card_id` to open one |
| Move one idea a stage | `content_idea_move` | `item_id`, `card_id`, `expected_revision`, and `verb`: develop, submit, approve, reject, return or reopen |
| Approve, Park or Kill (up to 25 at once) | `content_ideas_decide` | for each: `item_id`, `card_id`, `expected_revision`, `decision`, and an optional `becomes` and `reason` |
| File the batch or Library concept an approved idea became | `content_idea_file` | `item_id`, `card_id`, `request_id`; `name`, `why` and `kind` only to replace the idea's own words |
| Comment, reply, resolve | `content_discussion_read`, `_add`, `_reply`, `_resolve`, `_reopen` | `card_id`, `item_id`, and the words |

**Every save previews first.** Call it once without `confirm`: nothing is saved, and the answer says in one sentence what would happen and gives a confirm word. If that is exactly what the person asked for, call again with the same arguments plus `confirm`. If it kills an idea, or is not what they asked, tell them and wait for a clear yes. The word lasts 10 minutes and fits that one request. Keep the same `request_id` for the confirm call and for any retry.

**Approve is the commitment.** An approved idea becomes a draft at once and leaves the ideas bank; a draft is not reviewed, scheduled or published. `becomes` says what else it can be: `batch` (a push of several posts) or `concept` (an angle or a way of saying something, for the Library). Those are marked approved and wait; file them with `content_idea_file`, which makes the batch or the concept from the idea's own words and writes the link back on the idea. Leave `becomes` out and the Type already picked on the idea decides. Park takes a note of what it waits on. Kill cannot be undone: show the person the list and get a clear yes first.

Add and decide answer row by row: created, already_here (the same source was filed before, so nothing new was made), done, refused (with the reason), uncertain or not_tried. A refused row does not stop the others. Read the ideas again before retrying a row that came back refused or uncertain. On a website blog or a registered account an idea cannot be parked and a kill needs a reason; that row comes back refused with the sentence. Filing a batch or a Library concept is Columnline staff only for now, and everyone else is told so.

Older names still work: `content_read` reads every Content item (not only ideas), `content_transition` makes every move including schedule and the draft stage tag, and `content_create` and `content_idea_decide` handle one idea without a preview. The older argument names `expectedRevision` and `note` are still read.

## Ideas, verdicts and the screen

On the screen an idea has three decisions on one row: Approve, Park, Kill. What the idea is (Post, Batch or Concept) is picked first, in the Details group at the top of its page. Approve on a post makes its draft at once and it leaves the ideas bank. Approve on a batch or a concept marks it approved; it waits there until the batch or the Library concept is filed through the tools (`content_idea_file`), since no button files it. Taking that approval back clears it. Park is not now and comes back; Kill is for good. Reject is for a draft turned down in Review, and keeps its reason.

After a post has been out 7 days it is judged against its own account's usual for that kind of post, in five words: Repeat, Send to ad test, Retry, Retire, No read. Picking Send to ad test files one ad idea on the Ads side; it builds no ad and spends nothing. Until a pending database change is applied, only Repeat and Retire can be saved; the others say so. Older saved words still show: more reads Repeat, stop reads Retire, keep reads Keep (an earlier word). Nothing rewrites a saved verdict.

In the app, every workspace sees the same Content page with three tabs: Posts, Batches and Library. The views of Posts (the staged board, called Pipeline, plus a list and a calendar) are picked in the small view menu beside the tab, never as tabs. Under the tabs is the one bar every module shares: Active or Archive, Lists, Filter, Search, and a small Updated stamp. Archive holds what a person set aside, in two columns: Parked and Rejected. A killed post is kept but not shown yet. A post waiting in Review is an Inbox item, not a tab. On the Batches tab, Archive holds batches whose lesson is written. The Library is one table for Content and Ads: media, concepts (angle, hook, body, call to action) and sounds, each tagged for Content, Ads or both.

A draft carries a stage the team sets on its own page: To do, In progress or Ready for review. It is a tag: it moves nothing, and Review is still reached by Submit. Under the stage, one line per person says who marked it; a second person adds their name by pressing the same stage. The board's Filter has a Draft status group. Through the tools, a stage is saved on a social post or an ad draft with `content_transition`, action `update`: read the item first, then send its WHOLE brief back with `draftStage` set to `todo`, `doing` or `ready` (an update replaces the brief, so a brief sent in part loses the rest). The server writes who marked it, as the signed-in person; a list sent in the request is ignored. In the Library, a file a camera named is shown by what it shows, with its own file name under it; nothing is renamed.

Ads tools, where a person has the Ads area, read saved campaigns, ad sets and ads and their daily numbers, and read the ad ideas bank (`ads_ideas_read`). Columnline staff can also work ad ideas with the same five idea tools under the `ads_` name (add, move, approve, park or kill, and file a Library concept), add an ad's finished pictures or video and link them to their Library sources (`ads_media_add`), and send ready Draft ads for a person's yes in a batch with no new spend (`ads_batch_make`); an ad idea is a plan, never an ad. A source file (raw footage, a photo) is added to the shared Library with `content_library_source_add`: a record of a file that already has a link, never the file itself. Nothing in Columnline creates, changes, starts or stops an ad or a budget on the ad platform. An approval of ads or of a spend change is a record of who said yes; a person still makes the change in the ad platform.

## Blogs: how a post goes out, and setting one aside

Each website's blog has one setting for how its posts go out, in Settings, Publishing (workspace admins): posts go out on their own, a person approves and the app picks the day, a person approves every post, or off. The same screen says when the site's last post went out and how many wait for a yes. A site that waits on a person stops posting when nobody approves, so check that screen first when a blog has gone quiet.

A blog item is set aside by rejecting it with a reason (`content_transition` with `reject` and `patch.reason`). That works on an idea, a draft and a post in review. It then waits in Archive under Rejected and `reopen` brings it back as a draft. A scheduled or approved post is sent back with `return` or stopped with `cancel`; a live post comes down with `unpublish`.

A person's `submit` runs the site's checks and says the first one that fails: the keyword's words must all be in the title, the header picture needs a description, the post must link to two other pages on the site and cite one source outside it. Fix what it names; never invent a source. `approve` with `patch.scheduled_at` a few minutes ahead sends a reviewed post out at that time; without a time it takes the site's next open day.

## Publishing

If the user explicitly requests publishing and the authorized tool supports it, read the current revision and required approvals before executing. Verify the exact destination and publication receipt afterward. Approval is not publication, and calendar removal is not removal of a live post. For paired destinations, verify each requested result independently. On an uncertain external result, read back before considering a retry.

Generated from columnline-ops .claude/skills/preparing-columnline-content; edit the source.
