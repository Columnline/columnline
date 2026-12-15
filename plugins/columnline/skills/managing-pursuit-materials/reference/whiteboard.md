# Whiteboards in Materials: build, read and comment without a browser

A whiteboard is a Materials file, the same as a PDF or a deck: a `.board.json` file that opens in the app's
drawing board (boxes, arrows, text, pictures, a pen and a laser pointer). the model can make one, draw on it, read it
and work through the notes on it through the Columnline connection alone, with no browser. That is what lets
someone say in a meeting "the model, map this workflow on a whiteboard and pull it up" and have it done.

## The tools

| Job | General connection | ChatGPT / Codex (one tool per action) |
|---|---|---|
| Read a board, its notes and where each note points | `materials_read` `action: board_read` | `materials_board_read` |
| Draw on a board | `materials_write` `action: board_edit` | `materials_board_edit` |
| Make a new board | `materials_write` `action: register` with a board file | `materials_register` |
| Leave a note on one box | `annotations_create` with the pin recipe from `board_read` | same |
| Read comments on a PDF or deck, with where each sits | `materials_read` `action: get` | `materials_get` |

Every call is made as the signed-in person, inside what their own seat can open, with saving allowed for writes.

## Make a new board and draw a workflow

1. **Register an empty board** as a draft Material in the right workspace (preview first, then confirm on the
   person's yes, as every register is):
   - `file.name`: `<short-name>.board.json`
   - `file.mimeType`: `application/vnd.columnline.board+json`
   - `file.base64`: the base64 of `{"format":"columnline.board","version":1,"elements":[]}`
   - `kind`: what it is for (`whiteboard` for a working board, which is what the app's own New whiteboard uses; `plan` when it is the plan itself; never `scratch_pad`, which is the one Scratch pad the app makes for each workspace), plus `title`, `purpose`, `idempotencyKey`, `source`.
2. **Draw it in one call** with `board_edit` and one `flow` op. A flow lays a whole process out for you: give the
   steps as `nodes` (a `key` you choose, the words, a `shape`) and the arrows as `edges` (`from`, `to`, an optional
   `label`). It runs left to right (`direction: "right"`, the default) or top to bottom (`"down"`). Each step sits
   one column after the furthest step that leads into it, and an arrow back to an earlier step (a loop) still draws.
3. **Pull it up.** The answer carries `href`: give the person that link. It opens Materials on the board.

```json
{ "action": "board_edit", "tenantSlug": "<workspace>", "source": "managing-pursuit-materials", "materialId": "<id>",
  "ops": [{ "op": "flow", "nodes": [
      { "key": "lead",  "text": "New lead comes in" },
      { "key": "fit",   "text": "Good fit?", "shape": "diamond" },
      { "key": "book",  "text": "Book a call" },
      { "key": "later", "text": "Add to nurture" }
    ], "edges": [
      { "from": "lead", "to": "fit" },
      { "from": "fit", "to": "book", "label": "Yes" },
      { "from": "fit", "to": "later", "label": "No" }
    ] }] }
```

Shapes: `rect` for a step, `diamond` for a decision, `ellipse` for a start or end. Keep each box to a short phrase;
a box grows to fit its words, but a sentence belongs in a note.

A board a person drew on may also hold `step` shapes: small numbered circles the canvas stamps with its Step tool
(the `text` is the number). `board_read` returns them and `update`, `move`, `connect` and `remove` work on them; a
step keeps its one size. These tools do not add one: use `rect` for a process step you draw.

## Change a board that already exists

1. `board_read` first. It answers every element (boxes with their words and position, arrows with the two boxes they
   join), the board's `hash`, and whether this version is `locked`.
2. `board_edit` with `base` set to that `hash` and a list of `ops`, applied in order:
   - `add_node`: a box. Place it with `after` (an id or key) and `side` (`right`, `bottom`, `left`, `top`), or with
     `x` / `y`; left out, it goes to the right of what is there. Nothing is placed on top of something else.
   - `add_text`: words straight on the board (a heading, a note to the side). `size` `s`, `m`, `l` or `xl`.
   - `connect`: an arrow from one box to another, with an optional `label`.
   - `update`: change one element by `id` (its words, shape, colour, size or position; `label` on an arrow).
   - `move`: shift `ids` by `dx`, `dy`. `remove`: take `ids` off (an arrow to a removed box keeps a loose end, as in
     the app). `clear`: empty the board.
   - `flow`: as above; its edges may also join boxes already on the board.
   Give a new element a `key` and later ops in the same call can point at it; the answer maps each key to its id.
3. Read the answer's outline back to the person in a line or two, and give the `href`.

**Rules that keep people's work safe**
- An edit names `base`. If someone changed the board since you read it, the edit is refused and nothing is saved:
  read it again and redo the edit on what is there now.
- `board_edit` saves on the first call, like a comment: a draft board is changed back by the next edit just as
  easily. Say what you are about to draw before you do it. `dryRun: true` answers what the board would hold and saves
  nothing.
- With no `revisionId`, the edit goes on the newest draft version (the one being worked on).
- **An approved board is locked.** Never change it in place. `newVersion: true` starts a new draft version (the app's
  own "New version") and edits that; the approved version stays exactly as it was.
- A whole call is all or nothing: one bad op (an id that is not on the board) refuses the call, names which op, and
  saves nothing.
- Pictures are added in the app, not through the connection.

## Comments know where they are

A comment is only useful when it points at the thing it is about. Every comment the connection answers says where it
sits, so a short note like "make this a decision" is enough to act on.

- **On a PDF:** `materials_get` gives each pinned comment `pdfLocation` (page from 1; `x`, `y` from 0 to 1 across
  and down) and `place`: the same spot in words ("Page 3, 40% across and 25% down").
- **On a slide deck:** the same `pdfLocation`, where `page` is the slide number, and `place` adds the slide's title
  and layout ("Slide 4 ("Why now"), 50% across and 10% down"). Open that slide in the deck file and change it.
- **On a whiteboard:** comments are Select notes. `board_read` returns each note with `anchor` (its spot as a share
  of the board each way, the same shape the annotations tools use), `at` (the same spot in board units) and
  `at.element`: the id, type and words of the element under the pin (`onElement: false` means the nearest box close
  by). New notes are also labelled with what they sit on ("Whiteboard: Good fit?"). Change that element with
  `board_edit` `update` and its `id`.

**To leave a note on a box,** use `annotations_create` with `page_path` and `element_selector` from `board_read`'s
`pin`, and that box's `anchor_x`, `anchor_y` and `element_label` from `pin.anchors[<box id>]`. To comment on a PDF
or a slide, use `materials_comment` with `pdfLocation`.

**Working through notes:** read them (`board_read` or `materials_get`), go to the place each names, make the change
(a board edit, or a new version of the PDF or deck), then resolve the note and say in one line what changed.

## When a whiteboard is the right file

A whiteboard is for something worked out together, live: mapping a client's process, sketching a flow on a call. A
deck is for something talked through; a PDF is for something read alone. A finished process map that goes to a
client for a yes is usually rebuilt as a plan PDF or deck once the whiteboard has settled it.
