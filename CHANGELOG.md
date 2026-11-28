# Changelog

All notable changes to Trilium Symbiont. The version is the system version `#sbVersion` (in
`skeleton.md` and on the umbrella `_Schema` note); it follows [semantic versioning](https://semver.org):

- **patch / minor** (`1.0.1`, `1.1.0`): backward-compatible — `git pull`, then `/sb-sync` brings an
  existing instance up to date;
- **major** (`2.0.0`): not compatible with existing instances — see [docs/install.md](docs/install.md#e--updating).

Each release lists what changed and, under **Upgrade**, what you have to do. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1.0] — 2026-11-28

**Trilium's own journal features work with the Symbiont.** The sidebar *Calendar*, *Open Today's Journal
Note*, *New Note* and the Trilium Web Clipper create notes in Daily; the agent now finds, marks and fills
them, and builds the journal the way Trilium does.

### Added
- **Inbox notes become captures:** the Day template carries `#child:sbUntriaged`, so every note created
  under a day note — by *New Note*, `Ctrl+Alt+P`, the tray menu, the Trilium Web Clipper or the agent —
  gets its own `#sbUntriaged` and shows in Cockpit / Untriaged. Daily `_Schema` §4 names these ways in;
  web clips move to Sources at triage. The Obsidian Web Clipper is not supported.
- **Two Trilium options are a setup step:** *First day of the week* = Monday, *First week of the year* =
  *First week contains first Thursday (ISO 8601)*. `/sb-init` asks for them at the end of its run; the
  `_README`, the README and `docs/install.md` list them.
- **`/sb-lint`** reports week notes that don't match their ISO week, duplicate week notes, week notes
  directly under a year (old chain), children of day notes that carry no capture mark, and an `#inbox`
  label within the spaces.
- **`/sb-triage`** also offers unmarked children of day notes as probable captures.
- **`/sb-sync`** syncs the template attributes listed in `skeleton.md` (new scope item), so existing
  instances get `#child:sbUntriaged`.

### Changed
- **Journal chain year → month → week → day,** as Trilium builds it (Daily `_Schema` §3). The agent no
  longer copies the chain of older day notes, uses ISO weeks (`{year}` is the ISO week-year, so
  2027-01-01 is in `2026-W53`), clones a week that spans two months under both months, and sets `#sorted`
  on new week notes like Trilium.
- **A day note Trilium created still gets filled:** `/sb-daily` runs the stand-up roll-over and offers the
  previous week's review also for a found day whose stand-up fields are still empty. It writes only into
  empty fields.
- **No own icons on journal notes:** day and week notes get their icon from the Day and Week templates;
  year and month notes have none, as when Trilium creates them.
- **Claude Desktop ZIPs on every release:** publishing a GitHub release builds the 12 skill ZIPs from its tag
  and attaches them (`.github/workflows/release.yml`). Claude Desktop users download them and need no clone
  or build; `docs/install.md` (section C) and the README point there.
- **README:** screenshots of the Kanban Board and a day note; links to the talk "Knowledge Management and AI"
  (video on YouTube, slides as PDF in `docs/`).
- **CI:** current major versions of the GitHub actions (Node 24 runtime) and Node 24 for the Node twins.

### Fixed
- **`/sb-daily` and `/sb-capture` take today's date from the system clock**, not from the conversation.
  A resumed conversation can carry a date that is days old, so the skills used to open or create the
  wrong day note. Without a clock, they state the date they assume and ask before creating a day note.
- **Umbrella `_Schema` §6: date and time come from the clock** for every skill — log timestamps, "this
  week", due dates — never from the conversation and never estimated. Without a clock, the agent states
  what it assumes and asks before writing.

### Upgrade
- **Before 2026-12-28:** in Trilium's options (language and region section) set *First week of the year*
  to **First week contains first Thursday (ISO 8601)** and check that *First day of the week* is
  **Monday**. Until then both week rules give the same week numbers for 2026; from 2026-12-28 on they
  differ, and Trilium does not renumber week notes it has already made. If you have already clicked a
  day from 2026-12-28 on in the calendar, delete that test day and its week note before switching.
- Run `/sb-sync`: it updates the rulebooks, the `_README`, the `Daily` description, `#sbVersion` and adds
  `#child:sbUntriaged` to the Day template.
- Old week notes directly under a year (made by 1.0.0) keep working; `/sb-lint` lists them, and you move
  them under their month only if you want to.
- Kiro and Claude Code: the skills are linked to the repo; `git pull` is enough.
- Claude Desktop: re-upload the ZIPs of `sb-init`, `sb-sync`, `sb-daily`, `sb-capture`, `sb-lint` and
  `sb-triage`.

## [1.0.0] — 2026-11-12

**Initial release.** Trilium Symbiont turns a Trilium instance into an agent-assisted personal knowledge
base: an AI agent maintains the wiki and workspace through Trilium's built-in MCP server, and you edit
and override at any time — inspired by Andrej Karpathy's LLM Wiki.

### What's in it
- **Four spaces** under the Trilium root — Daily (journal and captures), Cockpit (Kanban Board, saved
  searches, proposals), Hubs (topics with areas, projects, tasks, syntheses, concepts, Principles) and
  Sources (immutable foreign material) — plus the system notes `_README` (user guide) and `_Schema`
  (rulebook). `/sb-init` builds them from `skills/sb-init/assets/skeleton.md`.
- **Twelve skills:** `/sb-capture`, `/sb-triage`, `/sb-task`, `/sb-daily`, `/sb-query`, `/sb-research`,
  `/sb-ingest`, `/sb-hub`, `/sb-review`, `/sb-lint`, and for setup and maintenance `/sb-init` and
  `/sb-sync` (one-way repo → instance update within a major version).
- **A steering file** for natural-language routing, the scope boundary and the end-of-run status marker.
- **Three clients:** Kiro, Claude Code and Claude Desktop, on Windows and Linux/macOS.
- **Installation** by agent prompt (README) or by `scripts/install.sh` / `scripts/install.ps1`; every step
  by hand in `docs/install.md`.
- **Security by Trilium:** sensitive notes get `#excludeFromLlm` and never reach the agent or the AI
  provider; `/sb-lint` counts likely secrets in visible notes without displaying them.
- **For contributors:** rules in `AGENTS.md`, their reasoning in `docs/adr/` (0001–0008), and the
  maintenance scripts `check_repo` and `build_dist` in Python and Node, checked by CI on every push.

### Requirements
- **Trilium ≥ 0.107.0** with the built-in MCP server enabled and an ETAPI token.

### Getting started
- Follow *Installing* in the README, then run `/sb-init` on an empty Trilium instance.
