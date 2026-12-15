---
name: running-outreach-campaigns
description: Prepare and review permission-based email campaigns using Columnline and its connected tools, including Instantly.AI. Use for an opted-in audience, a paused campaign, suppression checks, campaign results or requested follow-up. Requires documented recipient permission before audience preparation or sending; does not run unsolicited bulk outreach.
---

# Running Outreach Campaigns

## In plain English

Use this to organize a campaign for people who agreed to receive it, or to review an existing campaign. It works through the user's authorized Columnline connection and existing campaign tools, including Instantly.AI where connected. Check recipient permission and opt-outs first. Then prepare the audience and draft, show the exact changes, and keep the required human decision before loading or sending.

Every Outreach tool, by job (campaigns, mailboxes, batches, Library, calendar, comments and replies to people who wrote back), is mapped in [reference/tools.md](reference/tools.md).

## Recipient permission comes first

This skill does not create or run unsolicited bulk email campaigns. Do not use it to scrape or buy contacts for unsolicited sequences, replenish a cold-email list, or scale messages to people who have not agreed to receive them. A user's instruction to launch, a relevant job title, a public work address, a verified email, or successful delivery is not recipient permission.

For each campaign recipient, require a source-backed permission record showing who agreed, when, how, and what messages they agreed to receive. Preserve a source link or provider record ID and the permitted purpose. An existing customer relationship alone is not permission for a new marketing campaign. A direct inquiry can support a relevant reply to that inquiry, not an unrelated sequence.

Missing, withdrawn, expired or out-of-scope permission means exclude the person. Honor unsubscribe requests, objections, provider suppression and prior-contact holds before any load or send. Never re-enroll an opted-out person from another list or account. If permission cannot be established, keep the work to read-only results, draft copy or a synthetic test; explain the gap and stop audience preparation and sending.

## The shape of a push

- **Push:** one offer, sent to one or more groups at the same time. Recorded as one Outreach **batch**.
- **Campaign:** one per group. Same copy, different list. Three groups (for example mechanical, electrical, architects) means three campaigns in one batch.
- **List:** the people in one group. Saved in Columnline Leads first, so nobody is paid for twice.
- **Goal:** deliver the relevant update or follow-up the recipients agreed to receive, then handle their responses.

## Step 0: Check the account and permitted purpose

1. `columnline_whoami`. Confirm the person, the workspace (tenant) and that Outreach and Pursuits are enabled.
2. Read the workspace's own campaign rules from Knowledge before planning anything. Search its outbound knowledge base for "campaign rules", "who we target", "offer" and "copy rules". These rules (company size, titles, industries, offer, copy limits, sending limits) are the workspace's, not this skill's. If none exist, say so and ask for them once.
3. Read what is already running: `outreach_batches_read`, then `outreach_campaign_read` for each relevant campaign. Confirm its purpose, provider campaign ID, connected sender account, schedule, recipient permission and suppression state. Do not infer that an existing active campaign is cleared for more recipients.
4. Read the existing audience through `pursuits_leads` or the authorized provider. Reuse only records with permission covering this campaign. If the records lack evidence, request that evidence once; do not source replacement strangers.

## Using Instantly.AI and other existing tools

Discover and describe the actual connected actions before using them. Columnline may expose an Instantly campaign through its own governed tools; use those tools and the existing provider campaign ID so records stay together. Read the real tool schema rather than inventing endpoints or parameters. A provider is not required to be connected merely because this skill names it.

When the operator uses another already-authorized campaign integration, keep the same permission, suppression, preview and human-decision requirements. Start new campaigns paused or in draft. Do not copy credentials, create extra mailboxes, rotate identities, evade provider controls or bypass a refusal with another integration. Do not present a provider's sending capacity as a reason to enlarge the audience.

## Step 1: One upfront approval

Write one short plan and get one yes. Do not ask five separate questions later. The plan names:

- The groups (one campaign each) and the fit rule for each: company size, titles, industry, area.
- The permission source and allowed purpose for each group, plus how opt-outs will be excluded.
- The offer in one sentence, and the copy for each step (see Step 4).
- How the leads will be found, the sample size (10), the full size per group, and the **spending ceiling** in dollars across all tools.
- How deep verification goes (verified email required for saving contact samples; phone optional), which audience checks apply to every included row, and which fit checks are sampled. Separate hard exclusions from useful but optional research.
- What needs a human decision: sample fit, the exact full audience and load confirmation, the batch record, and launch.

A yes to this plan covers checking, enriching and saving the permission-cleared records up to the ceiling. It does not supply recipient permission, approve an unseen full audience, replace a tool's required load confirmation, or permit sending. Reuse approvals that actually cover the unchanged decision; do not ask for the same decision twice. If the plan changes (new group, higher spend, different offer), ask again.

## Step 2: Sample, then prove fit

1. Start from the agreed permission-cleared audience or the user's own permission records. Use enrichment only to check those existing identities and needed fields. Preserve each source ID and permission reference; exclude missing permission, wrong fit, duplicates and contradicted identities. Do not acquire a list of strangers for a campaign or broaden the audience merely because a provider can return more records. When those permission-cleared records arrive as a file or a CRM export, bring them in with `leads_bulk_import` ([Working Columnline Leads](../working-columnline-leads/SKILL.md)): a preview, the person's yes, then a receipt of created, merged and rejected rows.
2. Default to ten eligible, permission-cleared rows. When fewer than ten remain, use all eligible rows and report the actual count. Show opt-outs and missing-permission exclusions separately; never replace them with strangers. If the person chooses a larger permission-cleared import followed by filtering, agree the import limit, cost policy and research time limit first. Freeze the sample before detailed fit review; retain the raw count, rejects and reasons. Do not replace failed sample members to inflate its pass rate. A previously failed sample stays failed; a method change is not a retroactive pass.
3. Research companies once, using supplied descriptions and estimates first. Use one supported estimate when that meets the brief; do not require independent corroboration of every provider field. Missing phone, LinkedIn, a fresh buying trigger or extra project research does not fail a lead unless the brief makes it required. Stop at the agreed research limit and retain unresolved cases separately. Known wrong fit stays excluded. Required numeric headcount and credible conflicting evidence remain governed by the brief.
4. Show the exact sample and its actual size with a one-line fit reason per row, uncertainty, raw-to-filtered yield, actual cost and effort. At least 80% of the eligible sample must meet the agreed fit rule (eight of ten when the sample has ten). Every included person must meet the permission gate. If the fit threshold fails, refine once using only the existing permitted audience and actual authorization, then stop dependent scaling after a second failure. Do not require every optional field or call unchecked full-list contacts individually proven.
5. Find/verify work emails for the useful shortlist, then save with `pursuits_source_samples` (`begin → append → complete → get`, at most 25). Keep candidates missing required save fields in private preparation files; do not invent email addresses to satisfy storage. Cheap batch exclusions can run early; deeper sending-history checks may wait until audience preparation. This staging choice never grants send clearance.
6. Inspect the saved source and submit its exact revision with `pursuits_reviews`: `action: submit`, `tenantId`, `kind: sample`, `sourceId`, `expectedRevision`, a UUID `requestId`, and `context: {channel, sessionRef, skill?}`. **Omit `workspace` on submit**; it is a list filter. Preserve the same request UUID only for an identical request after uncertainty, and read the existing review before retrying. `get` uses `reviewId`; saving or automatic review creation is not explicit submission. Read back the review ID/state. Record an actual human approval against that revision without asking the person to repeat an unchanged approval. Submit and approval never send.

## Step 3: Full list

1. Prepare the full permission-cleared list for each group, staying within the approved purpose, audience and ceiling. Recheck opt-outs and provider suppression immediately before loading.
2. Save it with `pursuits_source_runs` (`begin → append → complete → get`, `alreadyAcquired: true`). One run holds **1 to 1,000 people**; this is a storage limit, not a campaign target or permission to scale. Use the `partIdempotencyKey` the `begin` call returns; never invent one.
3. If enrichment is part of the plan (for example a casual company name), run it on 10 to 20 first, show the result, fix the prompt, then run the rest. Keep the research that backs each value.
4. Read the saved full audience and its review state. **ready means storage complete, not fit or audience approval.** Preserve individual fit evidence, unchecked records, suppression, prior outreach and active-client/open-Pursuit holds. A sample approval does not clear the full list. Pending, unchecked or unresolved people stay out of a load until the governing review clears them; never count an observed email as fit or clearance.
5. Present the exact eligible audience and exclusions for the full-audience decision required by the discovered action. Record the actual human decision against that revision or hash and read it back. If the supported load preview combines audience approval with loading, its human confirmation may record both; the sourcing-plan yes cannot substitute for it.

## Step 4: Campaign

Where each Outreach screen, route and tool lives is in operating-outreach.

**Start with this workspace's Outreach SOP.** Each workspace keeps a short SOP for how it uses the Outreach page, in its own Materials library: kind `sop`, tagged `module:outreach` (`materials_read` with `action=list`, then `get`). Read it before working Outreach for that workspace; it holds that workspace's own review shape, sources and checks. When it and this skill disagree on that workspace's process, the SOP wins; correct it as a new version of the same Material. A draft SOP is still under review: use it, and say it is a draft. If none exists yet, say so and follow this skill.

When a client reviews the copy in a doc, follow keeping-client-copy-in-sync: one doc per campaign group, a map of which campaign and step holds each email at the top, and its checker passing before anyone calls the campaign ready. Any split, merge or swap of emails updates that doc the same day.

Write within the recipients' permitted purpose and requested frequency. Workspace copy rules cannot override recipient permission or opt-outs:

- Use only the number and timing of messages the audience agreed to. Do not invent an automatic follow-up sequence for an inquiry.
- Identify the real sender and business. Keep subject lines and personalization truthful; do not imply a previous conversation that did not happen.
- Provide a working opt-out in campaign messages and honor it across connected lists and tools.
- Keep copy short and relevant. Use one variation when a comparison is requested.
- Every variable used in the copy exists on every lead, with the exact same key.

Use a discovered, described action or the matching same-role Platform control to create one **draft** or **paused** campaign per group within the agreed plan. Use its supported audience/load path only for the cleared, approved audience. For a batch loader, preserve its exact current approved hash and required review. For `leads_outside_actions`, preview without `confirm`, show the actual audience, exclusions and effect, then wait for the person's explicit yes before calling with the returned confirm word and unchanged arguments. Never answer that confirmation for the person. Read the load receipt and campaign membership back, including counts, variables on three random leads and the next sending window. A saved source batch is not proof of loading. The load preview and its receipt name the campaign's `provider`; a provider that cannot be loaded from Columnline yet is refused there in plain words, and the people go on a List instead.

If no governed create/load action or same-role app control is available, report that exact gap and retain the prepared draft and audience receipts. Do not replace the missing action, a refusal, or a required confirmation with a direct sending-provider API call or internal credential. After an uncertain load, inspect the saved receipt and provider membership through the supported read path. Follow the described action's bounded recovery: `leads_outside_actions` permits at most one further call with the same confirm word and unchanged arguments after that read-back. Never preview again or generate a new retry identity to resolve an uncertain load. If it remains uncertain, stop and report that some people may already have been loaded.

## Step 5: Batch record

Make the batch with `outreach_batch_create`: name, the approach in one line, and every campaign's `platformCampaignId`. Read the name, approach and campaigns back and get a clear yes first. Keep the `request_id` you generated. A batch can be planned ahead with a proposed launch day, renamed, given other campaigns or deleted later by a workspace admin or Columnline staff; use only a batch tool discovery returns, and never treat an edit or delete as a launch or a pause. A batch is persistent, and what is in it changes over time: use `outreach_batch_members` to add a campaign or a workflow in another tool (for example a GoHighLevel workflow, by the id its program row carries), to mark one off with its date, or to move one to another batch. Marked off stays listed in the batch; nothing is deleted, and nothing is written to the sending tool.

## Step 6: Launch gate

Launching sends real email. Before it, and before each later send window, run the copy sync check when a client reviewed the copy in a doc. Before it, recheck permission and suppression for the exact audience and show each campaign, recipient count, copy, opt-out, sender account and first sending time. Launch only on an explicit "launch it" from the person, then read the campaign state back. A review approval, a draft, or a batch is not a launch. Human approval never clears an audience that fails the recipient-permission gate.

## Step 7: Watch it

- After the first sending window, read delivery, failures, opt-outs, complaints and provider pauses. If permission is disputed or a provider raises an abuse warning, stop further sends through the supported control and report it. Never work around that warning.
- Do not automatically replenish or widen the audience. A new audience needs its own permission evidence and the relevant human decisions.
- Handle replies within what the person requested. Stop marketing follow-up when the recipient declines or opts out.

## Ideas before a campaign: which tool does which job

An idea for a push is planned on the Outreach Pipeline before any list or copy is built. The idea tools carry the same names and arguments as Content's and Ads'; only the first word changes.

| Job | Tool |
|---|---|
| Add ideas (up to 20, each in one line) | `outreach_ideas_add` |
| List ideas, or open one with its comments and history | `outreach_ideas_read` |
| Move one idea a stage (develop, submit, approve, reject, return, reopen) | `outreach_idea_move` |
| Approve, Park or Kill (up to 25 at once, each with an optional reason) | `outreach_ideas_decide` |
| Write the copy and audience on a draft | `outreach_idea_save` |
| Record the copy, audience and launch approvals | `outreach_idea_approval` |
| Comment, reply, resolve | `outreach_idea_comment`, `outreach_idea_comment_reply`, `outreach_idea_comment_resolve`, `outreach_idea_comment_reopen` |

Every save previews first: call once without `confirm` to see what would happen, then again with the confirm word to save. Approving an idea makes its draft. It sends nothing, loads no lead and starts no campaign, and an approval is only a record of who said yes. Only Columnline staff write and decide ideas; a client's approver decides one that was sent to Review.

## Working efficiently

- Read each unchanged evidence revision once and keep it. Re-read consequential state before a write or after uncertainty; do not repeat research to fill optional fields. Batch company classification and deduplication before paid email enrichment.
- Check a vendor's credit balance once before a paid run and once after, not per contact. Per-contact checks hit hourly limits.
- Run independent groups in parallel.
- Save files and receipts in one working folder per push, named for the push.

## Stop and ask only when

- A step would spend past the approved ceiling.
- The sample fails twice.
- The exact sample/full-audience decision, load preview confirmation, or a batch's creation, edit or deletion, needs the person's yes.
- Anything would send email or load leads into a live campaign.
- A tool refuses with a permission error. Report the exact message to the workspace admin; do not work around it.

## Never

- Run unsolicited bulk messaging, harvest recipients for it, or treat business relevance or user approval as recipient permission.
- Evade opt-outs, suppression, provider limits, abuse warnings or spam controls.
- Send, launch, or add people to a live campaign without the explicit go in this conversation.
- Store leads only in the sending tool. Save them in Columnline first.
- Repeat an uncertain write with a new key. Read the saved state, then retry with the same key.

Generated from columnline-ops .claude/skills/running-outreach-campaigns; edit the source.
