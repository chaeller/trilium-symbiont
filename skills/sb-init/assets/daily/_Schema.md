# Daily — _Schema (space rulebook)

> `#sbType=schema` · Rules for the **Daily** space: the Trilium journal and the inbox for your own
> captures. The umbrella `_Schema` (the top-level `#sbType=schema`, file
> `skills/sb-init/assets/_Schema-umbrella.md`) applies first.
> Tracked source: `skills/sb-init/assets/daily/_Schema.md`. Live node: the `#sbType=schema` note within
> the Daily root (`#sbSpace=daily`).

## 0. Purpose

Daily is ordered by **time**. It is your journal (one note per day, grouped by year, month and week) and the
place where your own quick captures land first — what comes to mind belongs to a day before it belongs to
a topic. Foreign material (web clips, research) does **not** go here; it goes straight to Sources.

## 1. Structure

```
Daily                     #sbSpace=daily #calendarRoot #enableWeekNote #weekPattern #datePattern
│                         #sorted #sortDirection=desc ~dateTemplate ~weekTemplate
├── _Schema               #sbType=schema #readOnly         (this note)
├── _Templates            #top                              template container
│   ├── Day               #template #child:sbUntriaged      → ~dateTemplate
│   └── Week              #template #sbControl=auto         → ~weekTemplate
└── 2026                  #yearNote
    ├── 11 - November     #monthNote
    │   └── 2026-W49      #weekNote                         week note = weekly review
    │       ├── 2026-11-30 Monday   #dateNote=2026-11-30    day note
    │       │   └── a capture       #sbUntriaged            your input, one note per capture
    │       └── …
    └── 12 - December     #monthNote
        └── 2026-W49      (the same note, cloned)           a week spanning two months
            └── 2026-12-01 Tuesday …
```

A week note that spans a month or year boundary is **one** note, cloned under every month it touches;
Trilium never makes a duplicate.

Day and week notes carry no `#sbType`; Trilium's own labels (`#dateNote`, `#weekNote`, `#yearNote`,
`#monthNote`) identify them. Their content is **yours** (effective control `manual`), except the week
note, whose `#sbControl=auto` comes from the Week template so the agent may write the weekly review.

## 2. Journal configuration (read it, don't assume it)

The journal is configured **on the Daily root**, and every skill reads the configuration from there
instead of assuming values. Defaults set by `/sb-init` (see `skeleton.md`):

| Label / relation on Daily | Default | Effect |
|---------------------------|---------|--------|
| `#calendarRoot` | — | Daily is the Trilium journal |
| `#enableWeekNote` | — | a week level between month and day |
| `#weekPattern` | `{year}-{shortWeek3}` | week title, e.g. `2026-W44` |
| `#datePattern` | `{isoDate} {weekDay}` | day title, e.g. `2026-11-01 Sunday` |
| `#monthPattern`, `#yearPattern` | not set: Trilium defaults `{monthNumberPadded} - {month}`, `{year}` | month title e.g. `11 - November`; the month level always exists |
| `#sorted`, `#sortDirection=desc` | — | newest first |
| `~dateTemplate` → `_Templates/Day` | — | template for new day notes |
| `~weekTemplate` → `_Templates/Week` | — | template for new week notes |

You may change any of these in Trilium; the skills follow the live values.

**Trilium options (prerequisite).** Two application options decide how Trilium numbers weeks. Set them
by hand once (Options, language and region section); the agent can't read them over MCP:

| Option | Required value |
|--------|----------------|
| First day of the week | **Monday** |
| First week of the year | **First week contains first Thursday (ISO 8601)** |

The install default of the second option, *First week contains first day of the year*, is not ISO: it
puts 2026-12-28 into `2027-W01` instead of `2026-W53`. With the ISO option, Trilium's week notes match
§3 exactly. Trilium does not renumber existing week notes, so change the option only while no week note
after week 52 exists.

## 3. Finding or creating a day note

**Find:** `search_notes` for `#dateNote=YYYY-MM-DD` with `ancestorNoteId = <Daily root>`. If Trilium
created the day (the calendar, *Open Today's Journal Note* or *New Note*), it is found here — use it, and
fill it if it is still unfilled (below).

**Create (only if not found).** The agent rebuilds what Trilium would create, so a later click in the
calendar finds the same note:

1. **Level chain.** Trilium always builds **year → month → week → day** when the Daily root has
   `#enableWeekNote`, and **year → month → day** without it. Use that chain for every note you create; do
   not copy the chain of older day notes (older instances may hold week notes directly under a year,
   which `/sb-lint` reports).
2. **Parents.** Find each existing parent by its label within Daily, wherever it sits, and create only
   the missing levels:
   - **Year:** `#yearNote=YYYY`.
   - **Week:** the ISO week of the date (Monday to Sunday, the week with the year's first Thursday is
     week 1). Find it by `#weekNote` with that value; reuse it even if it sits directly under a year. In
     `#weekPattern`, `{year}` is the **ISO week-year**: 2027-01-01 belongs to `2026-W53`.
   - **Month:** `#monthNote=YYYY-MM`. A **new** week note goes under the month (and year) of its Monday.
     If the week also holds days of another month, **clone** it (`clone_note`) under that month too,
     creating the month (and year) if it is missing. Never create a second week note for the same week.
   - Without a week level, the day goes directly under its month.
3. **Titles** come from the patterns on the Daily root (`#yearPattern`, `#monthPattern`, `#weekPattern`,
   `#datePattern`; Trilium defaults where a pattern is missing: `{year}`, `{monthNumberPadded} - {month}`).
   `{weekDay}` and `{month}` are English names.
4. **Labels** on each created note: the Trilium label of its level with the value in the format already
   used by existing notes of that level (look at one first; defaults: `#yearNote=2026`,
   `#monthNote=2026-11`, `#weekNote=2026-W44`, `#dateNote=2026-11-01`). Set no `#iconClass`: day and week
   notes get their icon from the template, year and month notes have none, as when Trilium creates them.
5. **Templates:** set `~template` on a new day note to the target of the Daily root's `~dateTemplate`, on
   a new week note to the target of `~weekTemplate`, and seed the content from that template note.
6. **Sorting:** set an own, non-inheritable `#sorted` (empty value) on every new week note, as Trilium
   does. If the Daily root's `#sorted` is **not** inheritable (check the attribute with `get_attributes`),
   also set `#sorted` and `#sortDirection=desc` on every year, month and week note you create.

**Fill a new or unfilled day.** A day note counts as **unfilled** when you just created it, or when it
was found (for example created by Trilium's calendar, *Open Today's Journal Note* or *New Note*) and both
Daily Stand-Up fields, "What I did yesterday (last working day):" and "My plan for today:", are still
empty. For an unfilled day:

7. **Roll-over from the last working day.** The Daily Stand-Up fields live under **📅 Meetings → ⏰ Daily
   Stand-Up**. From the most recent earlier day note, copy as starting drafts (postfix ` (draft, copy from
   previous day)`, verbatim, never summarized; empty source → empty target):
   - its **"My plan for today:"** → the new day's **"What I did yesterday (last working day):"**;
   - its **"⏭️ For tomorrow"** section → the new day's **"My plan for today:"**.
   Write only into empty fields; never overwrite what is there. The new day's own **"⏭️ For tomorrow"**
   starts empty; it is filled during the day and consumed into the next day's plan. The previous plan is
   not copied into the new plan. A found day may be open in the user's editor: if its `dateModified` is
   recent, say so before writing, and re-read it afterwards (umbrella `_Schema` §6, concurrent edits).
8. **Offer the previous week's review** when the day's week note is **new**: you just created it, or it
   was created today and its body is still only the empty Week template. The week that just ended may
   never have been summarized: find the immediately preceding week note (the `#weekNote` before this one,
   by date); if it exists and its review is still unwritten (its body is only the empty Week template),
   **offer** to write it (§6) — never write it unprompted. Skip the offer when that week note is missing
   or already holds a review.

Never create a second note for a date that already exists. Report the path you created.

## 4. Captures (the inbox as a view, not a place)

- A capture is a **child note of the day note** (not text in the day's body), so it can be moved and
  linked on its own. Title: short, proposed by the agent and stated.
- Every capture carries **`#sbUntriaged`** until it is processed. The Day template's
  `#child:sbUntriaged` gives it to every note **created** as a child of a day note, so the agent's
  captures and Trilium's inbox get it alike.
- **Trilium's inbox is a way in.** Without an `#inbox` note (the Symbiont sets none), Trilium puts every
  note created without a location under today's day note: *New Note* in the launch bar, `Ctrl+Alt+P`,
  *New note* in the tray menu, the **Trilium Web Clipper**, and *Create note* in Jump to or the command
  palette. These are captures. A web clip is foreign material: triage moves it to Sources (§5). The
  Obsidian Web Clipper has no connection to Trilium and is not a way in.
- `#child:sbUntriaged` only marks **new** children. A note moved or cloned under a day keeps its own
  labels; a child of a day note with none of `#sbUntriaged`, `~sbAbout` or `status` is a probable unmarked
  capture (`/sb-triage` offers it, `/sb-lint` reports it). An `#inbox` note anywhere in the instance
  would redirect all inbox notes away from the journal.
- A thought or idea also gets **`#sbMaturity=seed`** (not a to-do, link or fact).
- `#sbOrigin` is omitted for your own input (`human` is the default for Daily).
- **Cockpit / Untriaged** is the saved search over all open captures of every day.
- Appending to a capture you just made in this conversation ("add this too"): append with a short divider
  instead of creating a new note. Never guess a capture from an earlier conversation.

**Temporary notes (not captures).** Short operational jottings tied to the day itself — above all
**time-recording** entries (e.g. a time-recording start/stop) — are **not** captures: they go
into the day note's **⏱️ Time tracking** section (a line in the day body), carry **no `#sbUntriaged`**,
and are **never triaged**. They are ephemeral day context, not durable input. Only make a child capture
when the input is something to process later (a to-do, an idea, a reference); when it is a mere
operational marker for the day, write the line into Time tracking instead. When unsure which it is, ask.

## 5. Triage of a capture

Each capture ends up in exactly one of these, and `#sbUntriaged` is removed in every case:

| Outcome | What the agent does |
|---------|---------------------|
| **Belongs to a topic** | move it under the hub, area or project (it becomes part of the topic) |
| **A task** | move it under its home (hub, area or project) and clone it onto the Board — or, without a topic, move it directly onto the Board; set `status` to the Board's first column (Cockpit `_Schema`) |
| **Stays in the journal** | leave it under the day and set `~sbAbout` → the hub it relates to |
| **Foreign material** | move it to Sources (Sources `_Schema`) |
| **Discard** | delete it — only after your explicit confirmation |

**Task vs. note:** make a capture a **task** only when it names a concrete action to *do* with real
commitment; information about a tool or thing, a link, a reference, or a soft "I should try this sometime"
**stays a plain note** under the topic. When the intent is soft or unscheduled, default to a note and ask
before making a task (a task + Board clone is not cleanly reversible over MCP).

Offer an existing fitting destination; never create a hub, area, project or grouping node on your own.
Moves into Hubs are logged in `Hubs/_Log`, into Sources in `Sources/_Log`. Daily has no `_Log`.

## 6. Weekly review (the week note)

On request (`/sb-daily`, "weekly review"), the agent writes the review **into the week note** — only if
its effective control is `auto` (from the Week template). The agent also **offers** this review when a new
week rolls over and the just-ended week was never summarized (§3 step 8); the offer is a prompt, never an
automatic write. Content, all with clickable links:
- the days of the week (links only),
- tasks done or moved and projects touched (from the Board / `status` changes),
- hubs touched (captures with `~sbAbout`, moved captures, new notes),
- captures still untriaged,
- thoughts of the week — **link and date only, no paraphrase** (umbrella principle 6),
- open questions / next week (from your day notes; ask what you can't infer).

Write in the sections of the Week template; append rather than overwrite what you wrote there yourself.

## 7. Golden rules (Daily)

1. Day notes are your journal: fill sections from what you tell the agent; never invent content.
2. Never duplicate a date; find before you create; follow the live journal configuration.
3. Captures are child notes with `#sbUntriaged`; the inbox is the view Cockpit / Untriaged.
4. Foreign material goes to Sources, not into the journal.
5. Reference, don't copy: the day links to tasks and notes in their places.

## Appendix — finding the notes

| To find… | How |
|----------|-----|
| Daily root | `#sbSpace=daily` |
| this `_Schema` | `#sbType=schema` within Daily |
| templates | `_Templates/Day`, `_Templates/Week` (title + position), or the targets of `~dateTemplate` / `~weekTemplate` on the Daily root |
| a day note | `#dateNote=YYYY-MM-DD` within Daily |
| the week of a day | the day note's parent carrying `#weekNote` |
| the month of a week | a parent of the week note carrying `#monthNote` (two for a week spanning months) |
| open captures | `#sbUntriaged` within Daily (= Cockpit / Untriaged) |
