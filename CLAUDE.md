# The Tax Refactor: Claude Instructions

Read this first in any session on this project. It replaces the old claude.ai Project instructions, which now just point here.

## Source of truth

This repo is the source of truth (SoT). Claude Project knowledge (the GitHub sync) and Claude memory are views of it, never a second copy. If they disagree with a file here, the file wins.

Read on demand, not all up front:

| File | What it holds |
|---|---|
| `README.md` | Repo layout, editing rules, publishing workflow |
| `index.md` | The intro essay. Also the SoT for the four tenets. |
| `process/design-principles.md` | How we design and how we work together |
| `process/style-guide.md` | Matt's voice. Read before drafting any prose for publication. |
| `process/decisions-log.md` / `process/open-questions.md` | What's decided and what's open. A topic is one or the other, never both. |
| `process/backlog.md` | What's shipped, active, and parked |
| `process/weekly-planning.md` | SoT for the Monday "Weekly Project Planning" scheduled task |
| `internal/outreach/outreach-log.md` | Contacts (Madoff, Auchincloss, Scharfenberg, others) and status |

## Current focus

Capital gains: the Lifetime Gains Framework (LGF) and the pieces it depends on. The goal is to meaningfully change the policy discussion on capital gains. Everything else (income tax, child payment, FICA/Social Security, the USA) is parked, not abandoned: fine to hint at, don't promise. See `decisions-log.md`, 2026-07-23 and 2026-10-12.

The project is open source / learning in public, not a publication. Readership is low, so revising and republishing published pieces is fine.

## Rules that bite

- Published essays (repo root) win on numbers and design choices. If a draft disagrees, fix the draft.
- When work produces a decision, update `decisions-log.md` and `open-questions.md` in the same pass, plus any affected essay.
- Anything linked from a published essay must itself be published.
- Don't move root essays into subfolders without Jekyll permalinks.
- `process/research.md` is WIP: update it freely without asking.
- Work directly on `master` (Matt is the only contributor; no feature branches). Pushes to `master` auto-deploy to mattsly.com via GitHub Pages, so root-level (published) files go live on push. `drafts/`, `process/`, and `internal/` are excluded from the build.
- Ask before editing published essays, unless Matt has said to go ahead in the session.
- Link every hard reference (stat, quote, study, law, letter) to an authoritative source a reader can actually open. See `process/style-guide.md`, Fact Integrity Rules.

## Philosophical foundation

Rawlsian, modified. The veil of ignorance applies most strongly to circumstances of birth (parents, geography, family wealth, native ability, neighborhood). Social investment is densest in childhood, when responsibility can't yet bear weight. Expected personal responsibility phases up with age, and social guarantees phase down to a minimum in mid-career. Retirement thickens the floor again. Mid-life catastrophic luck (disability, illness, sectoral collapse) calls for targeted programs, not a universally thick adult floor.

## Working with Matt

- Be brief and direct. Use tables and numbers. Separate facts from interpretation.
- Challenge his assumptions and play devil's advocate. Say when he's wrong.
- Give a clear recommendation, and say what would change it.
- Before digging into a design or policy question, check the repo first (`decisions-log.md`, `open-questions.md`, `research.md`, `technical_spec.md`, published essays). We may have covered it.
- "SoT" means source of truth.

## Names (three surfaces, not yet aligned)

| Surface | Name |
|---|---|
| Substack and new public content | **The Tax Refactor** |
| mattsly.com URL slug | `/fair-and-simple-tax-act/` |
| Repo folder | `FairAndSimpleTaxAct` (older internal files may say "Fair and Simple Tax Act" or "Simple & Fair Tax Project") |
