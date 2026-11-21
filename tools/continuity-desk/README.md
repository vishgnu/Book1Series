# Continuity Desk

A story-bible tracker that runs in the browser. It keeps a book series' characters, plot lines, scenes, story-time events, character changes and secrets in one place, and checks them for continuity errors on every edit.

**Status:** first draft. Tested in headless Chromium (see "What has been tested"). Not yet used on a real work.

## Open it

1. Clone the repo, then open `tools/continuity-desk/index.html` in **Chrome or Edge**. No install, no build, no server.
2. The first time, it opens a sample project with invented data. The sample has deliberate continuity errors, so the Checks page has something to show.
3. To keep a work's bible in the repo, choose **File → Open project folder** and pick the work's folder (for example `mirrorface/`). The desk reads `storybible.json` there, or offers to create it, and from then on writes every edit to that file.
4. Commit `storybible.json` with the drafts.

Firefox and Safari don't let a page write to a folder. There the desk still works, but the project lives in the browser: use **Download JSON** and **Import** to move it in and out of the repo.

## What it tracks

The unit is the **project** (a series or a standalone), not the single book. Characters, plot lines and secrets run across books, and the continuity errors that matter most in a series sit across book boundaries: a scar that moves, a secret one character "already knew".

| Thing | What it holds |
|---|---|
| **Books** | Title, number in the series, status |
| **Scenes** | Book, position (reading order), story time, POV, place, who is on stage, plot lines it moves (with a beat note each), status, word count, path of the draft file |
| **Characters** | Names and aliases, role, birth and death dates, fixed facts (eye colour, the car they drive) |
| **Changes** | Character evolution. A change anchors one movement to the scene where it happens: a goal, a belief, a relationship, a condition, a status, what they learn |
| **Plot lines** | Main plot, cases, series arcs, subplots, relationships. Kind, status, colour, the scene that resolves it |
| **Events** | Things that happen in story time but not on the page (backstory, the crime before chapter one), or inside a scene |
| **Secrets** | A hidden truth, its clues and red herrings by scene, the scene where the reader learns it. Which characters know it comes from "learns a secret" changes |
| **Places** | Nested: town, house, room |

## Views

- **Overview.** Per-book progress, POV split, top continuity problems, and where the project is saved.
- **Books & scenes.** Each book's scenes in reading order. Reorder with the arrows.
- **Characters.** Each character's page shows facts, age on the page, appearances per book, and the **arc**: every recorded change, grouped by what changed, in reading order ("Polite, guarded → Suspects he is hiding something → Trusts him, carefully").
- **Plot lines.** Each line's beats across all books.
- **Plot grid.** Plot lines (or characters) against every scene. Shaded cells mark where an open plot line goes quiet for too long (the threshold is in Project settings).
- **Timeline.** A chart of reading order against story time, where flashbacks and time running backwards show as dips. Below it, the full chronology of scenes and events in story order, filterable by character and plot line.
- **State at a scene.** Pick a scene and see everything true at that point: each character's latest goal, belief, relationships, condition, what they know, their age, where they were last seen, and which secrets the reader knows. Switch between reading order and story time; the difference matters for flashbacks.
- **Secrets & clues.** Each secret with its clues in order and a fair-play verdict.
- **Checks.** Everything the desk found.

## What the checks catch

- A character on stage after their death date, or before their birth date.
- The same character in two places at the same story time.
- Story time running backwards inside a book, in a scene not marked as a flashback.
- An open plot line that goes quiet for N or more scenes (N is set per project, default 10).
- A plot line marked resolved that comes up again later.
- A secret revealed to the reader with no real clue before it (red herrings don't count). This is the business plan's "each book's mystery has been checked for fair clues".
- Two characters with the same first name.
- Dates it can't read, calendar dates mixed with day numbers, and links to things that no longer exist.

What they **don't** catch: anything in the prose. The desk only knows what is recorded in it. A draft that gives Ilse brown eyes when the bible says grey passes every check until someone notices. The Lektorat still has to.

## Story time

Two formats, one per project:

- **Calendar dates:** `2024-10-03` or `2024-10-03 21:30`. Ages and weekdays are worked out.
- **Day numbers,** for invented calendars: `12`, `Day 12`, `Day -3650` (ten years before day 0), `Day 3 21:00`.

Anything else is kept as text but can't be placed on the timeline. A scene with no time is treated as happening when the scene before it did (shown as "≈"), unless it follows a flashback.

## The file format (for Claude sessions)

`storybible.json` is plain JSON. A Claude session can read it, and can update it after writing or revising chapters, instead of keeping a separate continuity sheet. The desk reloads the file when it changes on disk. If you also have unsaved edits open in the desk, it asks which version to keep.

```json
{
  "format": "storybible",
  "version": 1,
  "project": { "id": "proj-…", "title": "…", "kind": "series", "summary": "…", "dormantGap": 10 },
  "books":      [{ "id": "b-1", "title": "…", "number": 1, "status": "idea|outlining|drafting|revising|done", "summary": "…" }],
  "characters": [{ "id": "c-wren", "name": "…", "aliases": ["…"], "role": "protagonist|antagonist|major|minor|mentioned",
                   "summary": "…", "born": "1988-04-02", "died": "", "facts": [{ "key": "eyes", "value": "grey" }] }],
  "threads":    [{ "id": "t-case1", "name": "…", "kind": "main|mystery|arc|subplot|romance|theme",
                   "status": "open|resolved|dropped", "color": "#3b6fd8", "summary": "the question it asks", "resolvedIn": "s-…" }],
  "locations":  [{ "id": "p-office", "name": "…", "parent": "p-city", "summary": "…" }],
  "scenes":     [{ "id": "s-1-01", "book": "b-1", "title": "…", "chapter": "1", "status": "planned|drafted|revised|final",
                   "pov": "c-…", "characters": ["c-…"], "location": "p-…", "when": "2024-10-03 06:15", "whenLabel": "",
                   "flashback": false, "words": 2810, "file": "drafts/book1/01-….md", "summary": "…",
                   "threads": { "t-case1": "what moves for this plot line here" } }],
  "events":     [{ "id": "e-…", "title": "…", "when": "…", "scene": "", "characters": [], "threads": [], "location": "", "summary": "…" }],
  "changes":    [{ "id": "x-…", "character": "c-…", "scene": "s-…",
                   "aspect": "goal|belief|relationship|knowledge|condition|status|whereabouts|trait|other",
                   "target": "c-… for relationship, k-… for knowledge", "topic": "optional sub-thread, e.g. job",
                   "value": "the new state, in a few words", "note": "why or how it shows" }],
  "secrets":    [{ "id": "k-…", "title": "…", "truth": "…", "thread": "t-…", "revealScene": "s-…",
                   "clues": [{ "scene": "s-…", "kind": "clue|red herring", "note": "…" }] }]
}
```

Rules for editing it by hand or from a Claude session:

- **Order is meaning.** Within a book, the order of `scenes` in the array is reading order. Books are ordered by `number`.
- **Give every new item an explicit, readable `id`** (`c-wren`, `s-2-14`) and never change an existing one: other items point at it. The desk generates ids for items that lack one, but a file can't reliably refer to an id it hasn't written.
- **Anchor every change to the scene where it happens.** That is what makes the arc and the State view work.
- **Use one time format** per project.
- Empty fields can be left out. The desk fills in defaults, and it accepts a few loose shapes (a scene's `threads` as a plain list of ids, `aliases` as a comma-separated string), which it rewrites into the normal form on its next save.
- The desk writes the file with stable key order, short lists on one line and empty fields dropped, so `git diff` shows what moved in the story.

**File → Markdown bible** produces a readable snapshot of the whole bible: books and scene tables, characters with their arcs, plot-line beats, the chronology, secrets and the current checks. It can go into a prompt or be read on paper. It is generated output: edit the JSON, not the Markdown.

## Design decisions

- **One HTML file, no dependencies, no network.** It matches a repo that has nothing to build, and it works offline. Fonts are system fonts, so nothing is fetched from anywhere.
- **JSON, not a folder of Markdown files.** A folder of Markdown files with front matter would read better in Obsidian and diff more prettily. But it needs a YAML parser and loses typed links (a scene's cast is a list of ids). JSON keeps the app small and the links checkable. The Markdown bible covers reading.
- **The browser copy is a cache; the file is the record.** The desk keeps a copy in the browser so it opens instantly and survives a closed tab, but the linked file wins. It never overwrites a file that changed on disk since it last read it without asking first.
- **Reading order and story time are both first-class.** Each scene has a position (when the reader meets it) and a story time (when it happens). The structure chart, the "time runs backwards" check and the State view's two modes all come from keeping them apart.

## Known limits

- Folder and file linking works only in Chrome and Edge (and other Chromium browsers that haven't switched the File System Access API off; Brave has).
- One person at a time. Two browsers writing the same file get the "changed on disk" prompt, not a merge.
- No custom calendar arithmetic (a 13-month year, "Third Age 3019"). Use day numbers.
- No drag-and-drop reordering, no relationship graph, no per-book character snapshots beyond the State view, no import from Scrivener, Plottr or Aeon Timeline.
- Undo history lasts until the page is reloaded. Git history is the long-term undo.

## What has been tested

In headless Chromium, through Playwright:

- Every view rendered, with no script errors.
- Edits saved, undone and reloaded.
- No horizontal page scroll at 390 px width, in dark mode.
- Hand-written JSON with missing ids and loose shapes imported.
- Against the browser's private file system standing in for a real folder: creating `storybible.json` in a folder, autosaving to it, scanning drafts for word counts, reloading a file changed on disk, and the conflict prompt when there are unsaved edits.

Not tested: reconnecting to a folder after the browser restarts. That path stores the folder handle in IndexedDB, and the headless test browser crashes on that step even without this app. Not tested in Firefox or Safari.

Existing tools that cover parts of this, for comparison: Plottr (plot grid), Aeon Timeline (timeline, character ages), Campfire and World Anvil (series bibles), Scrivener (manuscript). The reason to have this one is that its record is a plain file in this repo, which a Claude session can read and update.
