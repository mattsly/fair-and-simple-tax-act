# The Tax Refactor

A modular proposal to refactor U.S. federal tax policy. Published essays at [mattsly.com/fair-and-simple-tax-act](https://www.mattsly.com/fair-and-simple-tax-act/), with copies on [Substack](https://taxrefactor.substack.com).

This git repo and `mattsly.com` are the source of truth. Substack is a republishing destination; if anything diverges, this repo wins.

## Workstreams

Three ongoing workstreams, each with exactly one anchor file:

- **Build** (write the content) → `process/backlog.md` — the content pipeline: done, in progress, planned.
- **Sell** (promote the ideas) → `internal/outreach/outreach-log.md` — marketing activity log plus the outreach ideas pipeline.
- **Research** (understand the landscape) → `process/research.md` — topics, sources, news watch. Items graduate to the backlog (essay idea) or the outreach log (pitch target), or get deleted.

A weekly scheduled Claude task reviews all three every Monday morning; its instructions live in `process/weekly-planning.md`.

## Directory layout

The repo has four working areas, plus the usual Jekyll plumbing.

```
.
├── index.md                          # Landing page (uses canonical tenets — sync by hand)
├── *.md (at root)                    # PUBLISHED essays. Live at /:basename.html on the site.
│
├── assets/                           # Images and other binary assets used by published essays.
│
├── drafts/                           # IN-PROGRESS essays. Not in the Jekyll build.
│
├── process/                          # PROJECT DOCS. Not in the Jekyll build.
│   ├── backlog.md                    #   Done · In Progress · Stubs · Planned · Ideas · Pitch list
│   ├── decisions-log.md              #   Why we decided what we decided
│   ├── open-questions.md             #   Unsettled architectural questions
│   ├── proposal-tldr.md              #   Cross-phase integrative reference (state-of-play)
│   ├── style-guide.md                #   Voice and writing rules (Matt's voice)
│   ├── research.md                   #   Research anchor: topics, sources, news watch
│   └── weekly-planning.md            #   Instructions for the Monday scheduled task
│
└── internal/                         # NOT FOR PUBLISHING. Not in the Jekyll build.
    ├── outreach/                     #   One-pagers, pitch docs, contact-specific drafts
    ├── analysis/                     #   Spreadsheets, sensitivity studies, modeling work
    ├── image-specs/                  #   Specs for hero images and infographics
    └── archive/                      #   Superseded drafts, old PR-FAQs, dead-letter docs
```

Everything that's not a published essay is excluded from the Jekyll build via `_config.yml`. Nothing in `drafts/`, `process/`, or `internal/` is ever served.

## Editing rules

### Published essays live at the root, flat URLs

A published essay's URL is `https://www.mattsly.com/fair-and-simple-tax-act/<basename>.html`. **Do not move published essays into a subfolder** — every inbound link breaks. If you need to organize them, add Jekyll permalinks first.

### Tenets live in the intro essay

The tenets live in one place: `index.md` (the intro essay, which is also the version copied to Substack). It is the source of truth. `process/tenets.md` was deprecated on 2026-10-12 and archived as `internal/archive/tenets-superseded.md`.

### Anything linked from a published doc must itself be published

If you add a link from a published essay to a draft, either promote the draft (move it to root, build it out, accept that it's now live) or remove the link. Broken links on a published site are worse than an unfinished essay.

### Published essays are the source of truth

If a draft, process doc, or internal note contradicts a published essay on a number, design decision, or position, the published essay wins. Update the draft or process doc to match — don't quietly change the published essay to fit internal thinking that hasn't shipped. (Live thinking belongs in drafts; once it ships, it is the spec.) If a published number is genuinely up for revision, flag it as an open question and resolve it before shipping the next essay that depends on it.

### Open questions land in `open-questions.md`; resolutions land in `decisions-log.md`

When a new architectural question surfaces in discussion, capture it in `process/open-questions.md` with enough framing (the tension, candidate answers, what's at stake) that future-us can pick it up cold. When a question gets resolved, transcribe the decision and the *why* into `process/decisions-log.md` and remove the entry from `open-questions.md`. The two files should not overlap: a topic is either decided (in the log) or open, never both. If a decided number is still pending external validation (e.g. behavioral modeling), note that in the log entry; don't relist the topic as open.

Three consequences of this rule:

- **Published essays should not contradict anything in `open-questions.md`.** If it's published, we've decided. The exception is when the essay itself explicitly and publicly lists an open question (the LGF flagship's "$2M or $2.5M?" callout is the model). In that case the publicly flagged question can be mirrored in `open-questions.md`.
- **Drafts can freely overlap with `open-questions.md`.** Drafts are work in progress; that's the whole point.
- **When working on an essay produces a decision, update both files in the same pass.** Move the entry from open-questions to decisions-log, and update the essay (or essays) to reflect the decision. Don't leave the file system in an in-between state.

## Publishing workflow

### 1. Promote the draft

1. Drafts live in `drafts/`. When ready, move the file to the repo root. **The filename becomes the permanent URL** (`mattsly.com/fair-and-simple-tax-act/<name>.html`), so pick it before publishing.
2. Delete any draft status block and add frontmatter:

   ```yaml
   ---
   layout: plain
   title: "Essay Title"
   description: "One-line subtitle (also used as the Substack subtitle)"
   image: /assets/<image>.png      # optional; pair with  twitter: / card: summary_large_image
   substack_slug: essay-title      # the part after taxrefactor.substack.com/p/
   substack_synced: YYYY-MM-DD     # date the Substack copy last matched Git
   ---
   ```

   Then the body starts with `# Title`, `## Subtitle`, and `*By Matt Sly*` (the same pattern as `the-deduction-hack.md`).
3. Preview locally: `make serve` (renders at `http://localhost:4000/fair-and-simple-tax-act/`).
4. Bookkeeping in the same pass: `process/backlog.md` (move to Done), `process/decisions-log.md` (positions the essay puts on record), `process/open-questions.md` (anything it opens or closes), `internal/outreach/outreach-log.md` (who to send it to). Link it from `index.md` if the intro has a roadmap section at the time.
5. Commit and push to `master`. GitHub Pages deploys automatically.

### 2. Copy to Substack

1. From the repo root, in Terminal:

   ```bash
   make substack ESSAY=<name>.md
   ```

   This runs `internal/scripts/substack_export.py`, which strips the frontmatter and rewrites relative links (`./foo.md` to that essay's Substack post, `./assets/...` and `#anchors` to mattsly.com). It writes `internal/substack-exports/<name>.substack.md` and prints every link it rewrote. No setup needed beyond `python3`.
2. Open that `.substack.md` file, select all, copy, and paste it into [md-to-substack](https://md-to-substack.netlify.app). Copy the converted output from there.
3. In Substack, start a new post. Type the title and subtitle into Substack's own fields, paste into the body, then **delete the pasted H1, subtitle, and byline** (Substack shows its own). Add images by hand.
   - **Tables don't survive.** Substack has no table element. Use bullets in the essay, or paste an image of the table.
4. Publish (or schedule). Check that the post URL's slug matches `substack_slug`; fix the frontmatter if Substack chose something else.
5. Set `substack_synced` to today's date and commit.

Alternative (skips md-to-substack): `source .venv/bin/activate && make substack-copy ESSAY=<name>.md` renders rich text straight to the macOS clipboard, converts tables to monospace blocks, and writes an HTML preview to `internal/substack-exports/<name>.substack.html`. Pasting raw HTML into Substack does not work.

### 3. Keep Substack in sync

- `make substack-status` lists every essay whose Git version changed after its last Substack sync. After re-pasting an essay, bump its `substack_synced` date.
- Essays without frontmatter (`dear-tech-bros.md`, `gemstone-essay.md`, `trump-accounts-essay.md`, `warren-wealth-tax-oped-v7.md`) keep their slug and sync date in `FALLBACK_META` near the top of `internal/scripts/substack_export.py`. Bump the date there instead.
- Going the other way (Substack to Git), paste the Substack text verbatim. Don't fetch the live page with a web tool; cached renders are often stale.

## Contributing

This is a personal project. The proposal is structural and opinionated; I'm not soliciting community contributions. But: factual errors, broken numbers, or unclear arguments are always worth flagging — open an issue or email **me@mattsly.com**.

## Status

Active. See `process/backlog.md` for the current state of what's published, in flight, and planned.
