---
name: handling-snapshot-questions
description: See a client's open questions, answer them, and record them as answered with where and how. Use for "what open questions do we have", "answer this question", "mark it answered", question intake and the Questions prep worker.
---

# Client questions: see them, answer them, mark them answered

## In plain English

A client question is something a person at a client wants to know. It lives in the Questions list (Planning, Pipeline, Questions). The whole job is three steps. the owner, Dec 3, 2026: "just let us record if we've answered the question, and then where and how we've answered the question... answer, then mark it answered. Easy."

1. **See what is open.** `snapshot_questions_list` with the client's `tenant_id`. With nothing else it returns one short row per open question: who asked, when, the question, the draft, and a link to the original message. For one question's full background use `snapshot_question_get`.
2. **Answer it.** Use the normal skill for wherever the answer should go: `slack` (or the client's own Slack skill), `google-workspace` for email, Quo for a text. The answer does not have to go back where the question was asked. A W-9 asked for by text goes out by email. Who may send is set by the client reply rules and by the person who owns the work, not by this skill: when the owner or the work owner says "answer it", send it; an unattended run leaves a draft for a person.
3. **Mark it answered.** `snapshot_question_mark_answered` with the `question_id` and `how`: one plain line a person can read later, for example "Emailed the W-9 on Dec 3" or "Told them on the Tuesday call". Add `reply_href` when there is a link. Up to 50 in one call. Each question gets its own result, and one bad item never blocks the others. It sends nothing.

That is all. No preview step, no matching the answer to the original thread, no version stamp. `dry_run: true` shows what would close if you want to look first.

## When someone says it was already answered

Mark it answered with what they told you ("the owner answered in the thread on Nov 5"). You do not need to find the reply first. If you can see the reply, add its link.

## Other tools

- `snapshot_question_register` saves a new question (`mark_seen: false` adds no reaction in Slack). Read the list first so the same question is not saved twice.
- `snapshot_question_update` edits the draft or the short display text.
- `snapshot_question_dismiss` removes something that is not a client question, with a reason.
- `snapshot_question_send` and `snapshot_question_check` are the app's own send. Optional. If Send refuses, answer with the normal channel skill and mark it answered.

## Rules

- A draft is an answer a person could send, or one line naming who must answer and why. Never "I still need to verify".
- Notes on a question are one plain sentence plus links.
- Price, new scope, declines, complaints and bad news are the owner to answer.
- Client-facing voice rule applies to every answer: no apologies, no volunteered faults.
- Mark answered only after the answer has really gone out, or a person says it did. Never mark one answered to clear the list.
- A simple question never becomes a Linear issue. If it is really a request for work, use **Turn into ask** in the app.
- Vendor and agency people are not client questions unless they ask us something. A teammate's message is never a client question.

More background: [the overarching workflow](../driving-work-end-to-end/SKILL.md) and [the Questions reference](../driving-work-end-to-end/reference/questions.md).

Generated from columnline-ops .claude/skills/handling-snapshot-questions; edit the source.
