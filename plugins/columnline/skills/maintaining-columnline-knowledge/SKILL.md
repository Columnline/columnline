---
name: maintaining-columnline-knowledge
description: >-
  Route durable facts, decisions, corrections, source files, and wiki changes
  to the right authorized Columnline knowledge base without duplicating live
  CRM, Linear, finance, code, or memory truth. the model MUST LOAD this
  whenever a user says
  remember this, save this, capture this, add this to the wiki, update or
  correct the knowledge base, we decided, from now on, this replaces the old
  rule, preserve this file or voice note, which wiki does this belong in, or
  wants a founder, teammate, client, research, pattern, or platform wiki to
  learn something. Also use when a teammate wants to contribute to a shared
  wiki or when maintaining a wiki purpose manifest. Uses the real authorized
  Agent Console curator and returns a truthful receipt; never invents a second
  knowledge store. For designing a
  new knowledge system, involve its authorized administrator. For read-only context
  questions, use using-columnline-knowledge.
---

# Maintaining Columnline Knowledge

## In plain English

This is the traffic cop for information worth keeping. It decides whether the
new information belongs in the CRM, Linear, a wiki, the code repo, or nowhere
permanent. When a wiki is the right home, it calls the authenticated Knowledge
MCP's simple save tool so the write has permissions, sources, history, and a
receipt. It works through the same authenticated connection across supported AI clients.

**Module map:** every Knowledge job, the tool for it, its answer size, the
operator scripts, update windows, adjacent modules and live checks are in
building-knowledge-bases/reference/module-map.md. Read it before
changing or testing the module. Two size facts that bite: `knowledge_search`
stays inside `max_chars`, but `knowledge_get` returns every citation outside
`max_chars`, and `columnline_whoami` repeats every base.

## The outcome

A person should be able to say “we decided this,” “remember this,” or “update
the wiki” without understanding collections, revisions, or ingestion. The
session still has to preserve three truths:

1. One system owns each changing value.
2. Each person acts under their own permissions.
3. AI-written knowledge goes through the real Knowledge agent, not a hidden
   side path.

This skill operates an existing knowledge base. To design or provision a new one, identify the needed sources and audience and involve the authorized administrator. This package does not provision infrastructure.

## Discover the current save action

Every Knowledge tool, by job (save, review suggestions, history and restore, sections and pages, access, comments), is mapped in [reference/tools.md](reference/tools.md).

Start with `using-columnline` to verify the signed-in identity and discover the
current Knowledge save action. Describe its schema and use the write runner
when the action is not directly loaded. The `knowledge_save` names below are
action examples, not a requirement that every tool be initially visible.
Apply the returned destination capabilities and saving consent before writing.

## First decide whether anything should be saved

Persist the input when it is likely to matter beyond this conversation:

- a confirmed decision, correction, policy, definition, or durable fact;
- research or a reusable pattern with a named audience;
- a source file, recording, or message that establishes something important;
- a standing instruction or repeatable way of working;
- a change that would mislead the next person if it were lost.

Do not persist casual brainstorming, a one-off drafting preference, or a fact
the user explicitly says not to save. An idea or hypothesis may enter an
observation layer, but it must not silently become curated truth.

## Route truth to its owner

One event can create links in several systems, but only one system owns the
changing value.

| Information | Authoritative home | What the wiki may hold |
|---|---|---|
| People, companies, contact fields, relationships, relationship owner, deal stage | The tenant's CRM (Attio for Columnline today) | Durable interpretation, history, and links; never a shadow contact or pipeline record |
| Work, owners, status, due dates, commitments, approvals, blockers | Linear | Durable rationale, lessons, and links; never a shadow task board |
| Code, schemas, configuration, and deployed behavior | GitHub plus the verified runtime | Architecture explanations and links; never a claim that unverified code is live |
| Invoices, payroll, balances, and financial state | QuickBooks, bank, or the named finance system | Policy, definitions, and analysis; never copied balances as current truth |
| Exact email, Slack, meeting, document, image, or recording | Its source system or the wiki's admitted source custody | Citations and derived Facts subject to the source's access boundary |
| Durable decisions, policies, patterns, research, definitions, and reference context | The authorized wiki named by its purpose manifest | Primary home |
| How an agent or automation performs repeatable work | A repo skill or protected Agent configuration | Human explanation only; the wiki cannot change runtime behavior |
| Temporary continuity or a personal conversational preference | Session or user memory | Nothing shared unless the person explicitly promotes it |

Existing Account Operating Context documents remain authoritative until their
owner explicitly migrates them. Do not move or duplicate them merely because a
new wiki exists.

### When one statement affects two homes

Update the live owner first or in the same operation, then add only the durable
context to the wiki.

Example: “A different teammate owns the weekly client one-pager now.” Linear owns the Work
owner. The wiki may record why the operating model changed and link to the Work,
but it must not become the place that future sessions read for the current
assignee.

## Choose the wiki without spraying

Only consider knowledge bases the current identity is allowed to discover.
Never reveal a forbidden wiki's name, page count, or contents.

Choose in this order:

1. The user explicitly names the wiki or page.
2. The current tenant and named client, Work, research lane, or product context
   identify one authorized wiki.
3. One authorized purpose manifest clearly admits the input.
4. Otherwise ask one short question: “Should this go in Founder, Platform,
   Pattern Library, or the client wiki?” Offer only destinations the current
   identity can actually use.

Never write the same teaching to several wikis “just in case.” Cross-wiki
relationships are links, not copies. Read
[the wiki manifest contract](reference/wiki-manifest.md) when selecting or
maintaining a manifest.

## Classify the input before invoking the agent

| Input | Default treatment |
|---|---|
| Confirmed human fact or decision | Call `knowledge_save` with capture intent. It becomes durable and searchable immediately; Page curation may happen later. |
| Idea, hypothesis, rumor, or unresolved contradiction | Fact/observation only until confirmed; label uncertainty and provenance |
| Correction or retraction | Name the page and call `knowledge_save`. The server preserves history and performs the revision check. |
| Exact page plus exact user-authored replacement text | Manual edit path is allowed if the user's grant has that write target; preserve the returned revision receipt |
| AI-authored synthesis or “fit this into the wiki” | Governed proposal or the manifest's real curator Agent; never bypass revision, citation, or approval rules |
| New page, merge, rename, delete, or hierarchy change | Structure proposal and approval; never silently reshape the wiki |
| “From now on,” “always,” “never,” or a recurring behavior rule | Standing instruction on the responsible Agent, not a knowledge fact |
| A better way to perform an existing workflow | Skill or protected Agent instruction proposal, not a wiki fact |
| File, voice note, email, meeting, or image | Preserve the source according to the manifest's admission/source policy, then derive cited Facts |

Sources, Facts, and Pages are the current vocabulary. Older collection ids,
tools, and migrations may still contain `bronze`, `silver`, or `gold`; treat
those as compatibility names, not the words used in new guidance. A knowledge
base may use one collection or the full staged pattern. Follow its manifest and
preserve whatever lineage it requires.

## Read the page before you change it

A page in a well-built knowledge base states, near the top, what it is for and
what a good version of it looks like. That block is a contract with every
future editor, human or agent. It is the only thing standing between a curated
base and a pile of loosely related paragraphs six months from now.

**So: read the target page before writing to it.** Not the search snippet, the
page. `knowledge_get` on the document id returns the content and the active
revision; use both. Then check three things.

1. **Does this change belong on this page at all?** If the page says what does
   not belong there and the change is that thing, it goes somewhere else. A new
   page is a structure proposal, not a silent creation.
2. **Does the change fit the page's stated purpose and shape?** Match the
   existing headings and voice rather than appending a differently-shaped block
   to the end.
3. **Are you about to overwrite the contract itself?** Replacing a whole page
   usually rewrites its "what this page is for" block as a side effect. That is
   the failure this rule exists to prevent.

**Changing a page's stated purpose is allowed, and is a decision.** When the
purpose is genuinely wrong or the page has outgrown it, rewrite it deliberately
and say in the receipt that you did. What is never acceptable is losing it by
accident, or writing a replacement page as though the contract had never been
there.

**Pass the revision id you read.** `knowledge_save` with `expected_revision_id`
fails rather than clobbering someone else's newer edit. A save that skips it is
a save that can silently destroy work.

This applies to every knowledge base reached over MCP, including from the
published Columnline plugin, which is generated from this skill.

## Use the real write path

### Over MCP from any the model session

the owner standing rule: **company operating knowledge — processes, SOPs,
decisions, current states, ideas — is recorded in the Columnline knowledge
base through its MCP connection.** Not crammed into Linear, not written as
repo markdown, not minted as a skill nobody needed. Pure work and
implementation detail stays in Linear; that split is the whole test.

The ordinary mechanics are deliberately short:

1. **Identify the authorized destination.** Use `knowledge_list_bases` only
   when the user's words or the session do not already identify one. If the
   connection has exactly one valid destination, use it. Never reveal a hidden
   tenant or base.
2. **Call `knowledge_save` once.** Send the teaching or requested change plus
   the base or page name the user supplied. Add source links and `as_of` when
   they exist. Use capture for a confirmed teaching, propose for uncertain or
   major semantic changes, and direct for exact user-authored page content when
   the surfaced capability permits it. Do not manufacture collection IDs, a
   request key, a revision ID, a full replacement page for a small teaching,
   processing-policy wiring, curator runs, canary checks, or maintenance jobs.
   **Do what the person said. It should feel this simple:**

   | The person says | Use | What happens |
   |---|---|---|
   | "Remember this" (a fact) | `knowledge_save`, intent `capture` | Saved as a sourced fact. No page changes. |
   | "Make a suggestion for this page" | `knowledge_save`, intent `propose`, with the page | A suggestion is filed and the answer names who decides it. Send only the change, as a short note with its source. |
   | "Edit this page" / "make that change", and they can edit it | `knowledge_save`, intent `direct` | **Replaces the whole page.** Read it with `knowledge_get`, make the change inside its full text, send the complete page with its revision id. From a person's own the model, ChatGPT or Codex the first call returns a preview with a `confirm` code; their ask is the yes, so send the same arguments plus `confirm` right away and tell them what changed. Ask first only when the edit goes beyond what they asked (a rewrite, removed sections). |
   | "Edit this page", but they cannot edit it | `knowledge_save`, intent `direct` | The server files it as a suggestion in the same call and the answer names who decides it. Tell them: "You can't edit this page, so it went in as a suggestion. Pat decides it." No second step. |

   Never edit or suggest a change nobody asked for, and never send `confirm`
   in a scheduled or unattended run: such a run only suggests. A direct edit
   that would cut most of a page is refused; never get around that by sending
   `allow_shorter` unless the person said the page should shrink.
3. **Report the receipt.** Say Saved, Proposed, Needs a destination, Needs
   review, or Not authorized. Include only the base, saved fact or page,
   revision/proposal identifier, and safe link the receipt returns.
   **On Proposed, always say who decides it.** The receipt's `approvers` and
   `next` name the page owner, the base owner and the backup steward. Tell the
   person in one line ("Pat decides this; you can message Pat if it is
   urgent") and offer to draft that message. Never just say "it waits for an
   approver".

### Every suggestion needs someone to decide it

Suggestions only work when a named person decides them. On one day, 40 sat
undecided across 8 bases for up to ten weeks, and over half were filed by AI
sessions under one operator's sign-in when the operator could have just made
the edit. (Anyone who can edit a page may accept their own suggestion for it.)

- **Look before you suggest.** `knowledge_list_bases` shows each base's
  `owners` (owner and steward). If the base has none, say so plainly before
  filing, and tell the person who to ask to name one.
- **A suggestion is filed for a person, not as a parking place.** File one
  only when the person in this session asked for the change, or clearly
  agreed to it. Never file one to record your own idea, a cleanup you noticed,
  or a guess. Tell the person instead, or put it on the base's work item.
- **Never under the operator's name with nobody to decide it.** When this
  session runs on a Columnline operator's sign-in (owner-wide access across
  clients), do not file suggestions to a client base on your own judgment. If
  the operator asked for the change and may edit the page, edit it (`direct`).
  If it truly needs the client's decision, file it only when the base has a
  named owner who is not the operator, and name that owner in the receipt.
- **Scheduled and unattended runs** never file a suggestion to a base with no
  named owner, and never file the same change again while an earlier one is
  still waiting: add to the waiting one or report it in the run's receipt.
- **One person, one connection.** A teammate files under their own sign-in,
  never under the operator's, so the suggestion shows who really asked and the
  operator can still approve it.

### Naming a base's owner

Every live base names two people, saved on the base (not in code):

| Role | Who | Set with |
|---|---|---|
| owner | The person at the client who decides suggestions on this base | `knowledge_access_manage` action `set_owner`, `owner_role: owner`, `recipient` (email), `name`, optional `contact` |
| steward | The Columnline person who backs them up | the same, `owner_role: steward` |

A page can also name its own owner in its first line (`**Owner:** … ·
**Status:** …`); that person comes first for suggestions on that page.
The answer says `canApprove`. When it is false, the named person cannot
decide anything yet: give them edit rights (`grant`, role `page_editor` or
`editor`) in the same sitting. `clear: true` removes a name. Read it back
with `knowledge_list_bases`.

### Reviewing suggestions

A person who can edit a page decides the suggestions for it. Their assistant
does the reading; the person does the deciding.

Where the connection lists one tool per action, the same actions are named
`knowledge_proposals_review`, `knowledge_proposal_approve`,
`knowledge_proposal_reject` and `knowledge_proposals_list`.

1. **Notice.** When `columnline_whoami` or `knowledge_list_bases` shows
   `knowledgeProposalsWaiting`, tell the person how many are waiting and offer
   a brief. Do not start deciding.
2. **Read everything in one call.** `knowledge_proposal_manage` with action
   `review`. It returns every waiting suggestion with its text, who suggested
   it and when, its sources, a `stale` tag when the page was edited after it
   was suggested, and the current page.
3. **Brief.** A short list, one line per suggestion: the page, what would
   change in plain words, who suggested it, and whether it is stale. Then ask
   which go in and which do not.
4. **Do what the person decided.**
   - Going in: write the complete page with every accepted change for that
     page folded in. Call `approve` once per page with `proposal_ids` (all the
     accepted suggestions for that page), `merged_content` and
     `page_revision_id`. `merged_content` is the whole page, never only the new
     words. A suggestion is never accepted as it is: it is usually a memo about
     a change, not the page.
   - Not going in: `reject` with `proposal_ids` and the person's `comment`.
   - Stale: fold it into the page as it reads now, or reject it with the reason.
5. **Report.** What went in, what did not, and the page links. A decision
   closes the suggestion and is kept with who decided and their comment;
   `list` with `show` set to `decided` reads them back. A page edit can be
   undone from the page's history.

**The weekly check (recommended for every owner).** An owner asks their own
the model once: "Every Monday at 8 am, check my Columnline knowledge bases for
suggestions waiting on me. If there are any, give me a short list (page, what
would change, who suggested it, how old) and wait for my decisions. Never
approve or reject on your own." The run only reads and briefs. Deciding stays
with the owner, in a live conversation. Give the scheduled check an end date
or a review date, and stop it when the person stops owning the base.

`needs_destination` is not a reason to investigate. Present only the allowed
choices returned by the tool. `needs_merge` means another writer changed the
page; show the current revision and ask for the intended merge. Exact request
replay is handled by the server.

The Agent Console conversation path below remains fully valid — it is the
same door with a chat interface. This section exists so a coding session
never has an excuse to write company knowledge anywhere else.

### Inside an Agent Console conversation

Use the tools the server provides; the server, not the model, decides authority:

- durable taught fact: `capture_learning_signal`;
- correction or retraction: `rollback_learning` or the target's revision-safe
  page tool;
- standing behavior: `set_standing_instruction`;
- workflow method: `propose_skill_edit`;
- semantic wiki maintenance: `read_knowledge_page` then
  `update_knowledge_page` with its expected revision;
- structural change: `propose_knowledge_structure_change`.

### From the model outside the Console

1. Identify the authorized destination, using `knowledge_list_bases` when
   needed.
   For private evidence on a page, call `knowledge_save` with `intent: propose`, `page_id`,
   `protected_source_url`, and what the source supports in `teaching`. Reuse the same
   `request_id` for a retry. Keep the URL out of the claim. Use `source_links` only
   for public citations visible to page readers. To open a protected source, use
   `knowledge_get` with `knowledge_base_id`, `document_id`, and `source_reference`.
   Give the person their proposal ID for follow-up and their individual save receipt.

2. Call `knowledge_save` with the teaching, optional base/page hint, source
   links, `as_of`, and intent.
3. Report the returned receipt. If no authenticated write path exists, say
   **not saved**. Do not query the database directly, borrow the owner token, or
   claim success.

Use a proposal for AI judgment about a major merge, delete, hierarchy change,
or real semantic conflict. Scheduled Extractor/Organizer/Writer machinery is
an operator concern for bases that deliberately use it; it is never part of an
ordinary save conversation.

Do not route every wiki through the Librarian. The manifest names the curator
for that particular knowledge base.

## Team and service identities

- Each teammate authorizes their own connection. Never use the owner credential
  to make a teammate's write appear to be the owner.
- A member with direct authority may publish according to the collection's
  write policy.
- A contractor or propose-only member creates a pending proposal.
- An outsider, unverified sender, or service without write authority contributes
  an observation at most.
- A downstream automation uses a separate read-only service identity scoped to
  only the Pages it needs.
- Private raw Sources are never exposed through a Page or Fact grant.

The live decision is the intersection of the current identity, tenant
membership, collection/page grant, Agent binding, requested action, and expiry.
A token's old scope is not evidence that access still exists.

## Receipt required

After an ordinary Knowledge save, report:

- disposition: Saved, Proposed, Needs a destination, Needs review, or Not authorized;
- Knowledge base and page, captured fact, or proposal;
- revision/proposal identifier and safe link;
- the one next action only when blocked.

If those fields are unavailable, say exactly what was and was not proven. A
model response, local file, green test, or HTTP success alone is not a saved
knowledge result.

## Safety checks before finishing

- The selected wiki admits this material and the current identity may act.
- The live system still owns changing operational state.
- The source's access boundary did not widen in Facts or Pages.
- A major AI-authored revision was based on the current page.
- Concurrent edits use revision checks rather than last-write-wins.
- Structural changes wait for the required approval.
- The response includes a real receipt or says not saved.

## Read first

Use [Using Columnline Knowledge](../using-columnline-knowledge/SKILL.md) when the task requires existing context before a save.

Generated from columnline-ops .claude/skills/maintaining-columnline-knowledge; edit the source.
