# Writing a slide deck for Materials

A slide deck in Materials is one small JSON file named `<something>.slides.json`. Materials opens it in its own
slide viewer (one slide at a time, a strip of every slide, speaker notes, Present full screen, comment pins on a
slide) and downloads it as PowerPoint or PDF. The app draws every slide in one fixed look: white slides, black
section slides, copper accents, mono labels, a footer with slide numbers. **A deck carries only words and
structure; the app supplies the design.** So a deck looks good when its words are short and its layouts are
chosen well. That is the whole job.

Use a deck for something someone will **talk through** (a call, a kickoff, a plan review, a pitch). Use a PDF for
something someone will **read alone**.

## Never a different kind of deck

Any request for slides, a deck, a presentation or a pitch deck for Columnline or a client is this file type,
registered in Materials. Do not answer it with a chat artifact, an HTML page, a `.pptx` made by another tool, a
Google Slides file or a PDF. The person gets PowerPoint and PDF from the deck's own Download button. If they ask
for a PowerPoint file, make the deck first; the PowerPoint comes from it.

## The file

```json
{ "format": "columnline.slides", "version": 1, "title": "Leasing follow-up plan",
  "client": "Acme Properties", "date": "2026-12-14",
  "slides": [
    { "layout": "title", "eyebrow": "Plan review", "title": "Every lead gets a reply in five minutes",
      "summary": "What changes in the leasing office, what the agent does, and what we measure.",
      "facts": [ { "label": "Starts", "value": "Jan 5" }, { "label": "Owner", "value": "Leasing team" } ],
      "preparedFor": "Acme Properties", "preparedBy": "Columnline", "notes": "Open with the 4-hour average today." },
    { "layout": "stats", "eyebrow": "Today", "title": "Most leads wait hours for a first reply",
      "stats": [ { "value": "4.2h", "label": "Average first reply", "note": "Last 90 days, all properties" },
                 { "value": "31%", "label": "Never get a reply" } ] },
    { "layout": "closing", "title": "Next steps", "steps": [ "Pick the two pilot properties", "Connect the leasing inbox" ],
      "contact": { "name": "Columnline", "email": "hello@columnline.com" } }
  ] }
```

`client` shows small in every footer; `date` is `YYYY-MM-DD`. Every slide may carry `notes` (speaker notes, shown
only to the presenter and carried into PowerPoint). A deck holds 1 to 80 slides.

## Layouts

| Layout | Use it for | Fields (limits in characters) |
|---|---|---|
| `title` | the first slide | `eyebrow` 80, `title` 120, `summary` 700, `facts` up to 4 (`label` 40, `value` 80, `accent`), `preparedFor`, `preparedBy` 160 |
| `section` | a black divider between parts | `eyebrow` 60, `title` 120, `subtitle` 300 |
| `statement` | one sentence, very large, alone on the slide: the takeaway, the ask | `eyebrow` 60, `text` 160, `dark` (true makes it a black slide) |
| `points` | 1 to 6 points | `eyebrow`, `title` 140, `intro` 400, `points` (`title` 120 and `body` 400, both required), `numbered`, `aside` (`quote` 320, `who` 80) |
| `columns` | 2 to 4 options side by side | `eyebrow`, `title`, `intro` 300, `columns` (`eyebrow` 40, `title` 80, `body` 400, `points` up to 6 of 160) |
| `stats` | 1 to 4 big numbers | `eyebrow`, `title`, `intro` 300, `stats` (`value` 16, `label` 60, `note` 160), `footnote` 240 |
| `quote` | one line worth saying alone (black slide) | `quote` 420, `who` 80, `role` 80 |
| `flow` | a process map, 1 to 3 lanes of 1 to 6 steps | `eyebrow`, `title`, `lanes` (`label` 40, `steps`: `label` 60, `note` 110, `tag` 30, `kind` = person, system, agent, decision, start, `exit` 20 = the word on the arrow out of it, `other` 40 = a decision's other way out, drawn under it), `caption` 300 |
| `table` | a comparison, 2 to 5 columns, 1 to 8 rows | `eyebrow`, `title`, `intro` 300, `columns` (40 each), `rows` (one cell per column, 160 each) |
| `timeline` | 2 to 6 dated steps | `eyebrow`, `title`, `items` (`date` 24, `title` 80, `note` 160, `status` = done, now, next) |
| `image` | a picture with up to 4 points, or one picture as big as the slide allows | `eyebrow`, `title`, `src` (a base64 PNG, JPEG or WebP data address only, never a web link), `alt`, `caption`, `points` up to 4 of 200, `size: "full"` (fills the room under the headline; takes no points) |
| `closing` | the last slide | `eyebrow`, `title`, `body` 400, `steps` up to 5 of 200, `contact` (`name`, `role`, `email`, `phone`) |

A field the table does not name is refused. The limits are hard limits, not targets: the craft rules below keep a
slide well under them.

## Two words: file type and Type

Every Material has a **file type** (how it is stored: PDF, Slides, Doc, Link) and a **Type** (what it is for:
Plan, Proposal, Report, SOP, Meeting deck and so on). A deck is **file type Slides**. Its Type is what it is for:
"Meeting deck", "Kickoff", "Plan review", "Pitch". "Plan" is a Type, not a format: a plan can be a PDF or Slides.

## What makes a deck good

**A deck is for talking through. A PDF is for reading alone.** A slide holds what the room needs to look at; the
talk lives in the speaker notes. Most weak decks are a document cut into pages.

### Writing rules

**1. The title is the claim.** A full sentence with a verb, ten words or fewer: "Booked calls doubled after the
new form", not "Form results". Read only the titles, top to bottom: they should tell the whole story. Put the
qualifier in the `eyebrow` ("Today", "The plan", "Proof").

**2. One idea per slide.** If the title needs "and", it is two slides.

**3. Show the thing.** A number (`stats`), a process (`flow`), a sequence (`timeline`), a choice (`columns`,
`table`), a picture (`image`) or a quote beats bullets. `points` is the last resort: never two in a row, never more
than a third of the deck.

**4. Real specifics.** Names, dates and numbers from the source. Every number traces to where it came from (put the
source in `note` or `footnote`). Never invent a number, a quote or a client result to fill a layout; pick a
different layout instead.

**5. End on the ask.** The `closing` slide holds the one decision or next step, with an owner and a date.

**6. Notes carry the talk track:** two to five sentences in `notes` on every content slide, written the way the
presenter would say them. Anything cut from a slide for length goes here.

**7. Client decks follow the client voice rule:** no apologies, no volunteered faults. State, resolve, move.

### Shape of a deck, by Type

| Type | Slides | Arc |
|---|---|---|
| Meeting deck | 6 to 12 | title, where things stand (stats), one to three topics each a claim plus its proof, decisions needed, closing with next steps |
| Kickoff | 10 to 16 | title, why now, the process today (flow), the process after (flow), what we build, timeline, what we need from you, closing |
| Plan review | 8 to 14 | title, the outcome, today vs after (flow tagged SAME / CHANGES / NEW / GOES AWAY), phases (timeline), price or effort (table), the yes we need |
| Pitch | 8 to 12 | title, the problem in their words (quote), the cost of it (stats), how it works (flow), proof, the offer, closing |

### Rhythm

- Open with `title`. Close with `closing`.
- **Never three slides in a row with the same layout.**
- **A dark slide at least every five or six** (`section`, `quote` or a `statement` with `dark: true`). Dark slides
  are the pauses. With no real quote to use, a `section` divider or a dark `statement` is the dark slide; never make
  up a quote to get one.
- **A `statement` is for the one sentence the room should remember**: the takeaway after the proof, or the ask
  before the closing. One or two per deck, never two in a row.
- About one slide per minute of talking. A 20 minute meeting is not a 30 slide deck.

### Word budgets

The schema limits in the layouts table are hard limits, not targets. These budgets are what a good slide fits in.
The `check` command (repo: `scripts/slides.ts check`) warns on each one; fix every warning before the deck is shown.

| Item | Budget |
|---|---|
| Headline (`title`) | 70 characters, two lines at most |
| Whole slide, not counting notes | 60 words (`flow` and `table`: 80) |
| A point | `title` 40 characters, `body` 140 |
| A column's `body` | 160 characters; use its `points` for the rest |
| A stat | `value` 1 to 6 characters (`4.2h`, `31%`, `$18k`), `label` 28, `note` 60 |
| A `quote` | 180 characters, real words from a real person |
| A `statement` | 90 characters (12 to 15 words) |
| A table cell | 40 characters |
| A flow step | `label` 32, `note` 60, `exit` 14 |
| Notes | on every content slide (`title`, `section` and `closing` may skip them) |

### Colour and accents

- **The first stat on a `stats` slide is drawn in copper, so put the one that matters most first.**
- A fact with `accent: true` is copper too. Accent one thing per slide, not several.
- **Agent steps are orange.** In a `flow`, mark the steps our agents do `kind: "agent"`, a choice
  `kind: "decision"`, where it starts and ends `kind: "start"`. Everything else is a plain step. Never use orange
  for emphasis.

### Flow slides

- At most 5 steps a lane across 3 lanes, or 6 steps in one lane.
- On a plan review, tag each step SAME, CHANGES, NEW or GOES AWAY in its `tag`, the words the plan PDFs use. The
  app colours them as the plan PDFs do: SAME grey, NEW and CHANGES blue, GOES AWAY dashed and struck through, with a
  legend. An agent step keeps its orange box and only its tag is coloured. Any other tag is a plain label.
- Put the answer on the arrow: `exit: "Yes"` on a decision labels the arrow to the next step, and `other: "No:
  nurture list"` names its other way out under the diamond. `exit` works on any step ("Next morning").
- Bigger than that? Do not cram it. Split it: one overview slide, then one slide per stretch or per role.
- Loops back and crossing arrows do not fit a flow slide; say them in the notes.

## Register it

Register the `.slides.json` file like any other Material. Its file type (Slides) is read from the file. Its Type goes
in `kind` (until the Types list changes, a deck is registered with `kind: slide_deck`; say its Type, such as
Meeting deck, in the title or description).
Through the Columnline connection that is `materials_write` with `action: register`, the owning `tenantSlug`,
`kind`, a `title`, `source`, `idempotencyKey`, and `file` = `{ "name": "<name>.slides.json", "mimeType":
"application/vnd.columnline.slides+json", "base64": "<the file, base64>" }`. The first call is a preview; call
again with the confirm word it gives. The server checks the deck and refuses a broken one with every problem
named by slide and field, and nothing is saved: fix the words and register again. A correction is a new version of
the same Material (`materialId`), never a new Material.

After it is saved, open its Materials link and look at every slide before you hand it over. Words that run long
are the usual fault; shorten them in a new version.
