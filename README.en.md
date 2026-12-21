<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-banner-en-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-banner-en.svg" />
    <img src="./assets/hero-banner-en.svg" alt="vision-guard — evidence-mined, stress-tested project vision" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <strong>English</strong>
</p>

<p align="center">
  <a href="https://agentskills.io"><img alt="Agent Skills" src="https://img.shields.io/badge/Agent%20Skills-package-2F6F4E?style=flat-square" /></a>
  <a href="#what-it-needs"><img alt="Harness" src="https://img.shields.io/badge/harness-any-52525B?style=flat-square" /></a>
  <a href="./LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-52525B?style=flat-square" /></a>
</p>

---

Your repo has values. They are in the two hundred PRs you merged, the features you quietly declined, the bug you fixed at the root instead of the symptom.
They are just not written down - so every contributor, every coding agent, and every future you re-litigates them from scratch.

`/vision` is an [Agent Skill](https://agentskills.io) that mines **what you actually build**, drafts your project's vision as a **testable acceptance policy**, then stress-tests it with hard hypotheticals - tempting-but-off-mission features, principle collisions, slippery slopes - whose answers only you can give.
You answer them on an interactive review board, and the reasoning behind each verdict is reflected in the writing, until the vision is **sufficient on its own** for an accept/resist test.

| Feature | What it means |
| :--- | :--- |
| **Evidence over vibes** | Every principle cites real merged PRs or commits; generic engineering virtues are banned. If your history is unreadable, the skill refuses rather than inventing your values. |
| **Stress-tested, not brainstormed** | 8-12 fault-line hypotheticals per vision, both sides steelmanned; if your answer is predictable, the question gets replaced. |
| **A house-style review surface** | The package ships a stylesheet and a board template the agent fills rather than rewrites: black ink on white paper set like literature, your full latest draft always visible, hypotheticals dealt one at a time from a stack of cards; a verdict flips the card and reveals the next. |
| **One alignment surface** | The vision (`VISION.md`, or the Vision section of `STRATEGY.md`) is what a reviewer uses; board transcripts stay ephemeral and are never committed next to the vision. |
| **Hands off the rest** | In `STRATEGY.md` the skill writes only its Vision section and leaves every other byte alone; where another section repeats the vision, it proposes a pointer or deletion and applies it only on your yes. |

For what the result looks like, see [firstmate's VISION.md](https://github.com/kunchenguid/firstmate/blob/main/VISION.md) - produced by exactly this process.
The complete agent contract lives in [`skills/vision/SKILL.md`](./skills/vision/SKILL.md).

---

## How It Works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/pipeline-flow-en-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/pipeline-flow-en.svg" />
    <img src="./assets/pipeline-flow-en.svg" alt="/vision pipeline: learn the pattern, pick the target, mine evidence, draft, design hypotheticals, review board, ending in an author-approved vision document" width="100%" />
  </picture>
</p>

1. **Pattern** - learn the stable anatomy of a vision: an identity opener ("X exists so that ... It owns exactly one thing: ..."), 3-6 principle sections, explicit non-goals, and a closing pair of accept/resist tests.
2. **Target** - look for `VISION.md` at the repo root on the default branch, otherwise use the Vision section of `STRATEGY.md` (see "Where the vision lives" below).
3. **Evidence** - read the README, architecture and test discipline, then the author's merged PRs via `gh` or `gh-axi` (falling back to default-branch git commit history), and build a private evidence sheet: value -> supporting PRs, commits or files.
4. **Draft** - every line maps to the evidence sheet; 40-70 lines, declarative present tense, no roadmap and no marketing voice.
5. **What-ifs** - 8-12 concrete change proposals aimed at the draft's fault lines, each quoting the principle it tests and steelmanning both sides.
6. **Review** - the board opens through `npx -y lavish-axi`; you give a verdict per card, the agent turns each verdict into a named edit in the draft and replies with a changelog line, and the loop runs until you approve.

When the repo **already has a vision**, the run switches to **delta mode**: the existing vision is the approved baseline, and the skill proposes only evidence-backed line edits newer than it, each independently acceptable - never a competing document.
If a `VISION-ANSWERS.md` or similar answers file exists, its reasoning is folded into the vision before drafting, and the file and every pointer to it are removed.
The agent never approves on your behalf and never treats silence as approval.

---

## Install

```sh
# install (global recommended)
npx skills add jiangan-code/vision-guard -g
```

Ships as an [`npx skills`](https://github.com/vercel-labs/skills) package; once installed, invoke it in your agent as `/vision`.

### What it needs

- Read access to the repo and its history: merged PRs via `gh` or `gh-axi` when accessible, falling back to default-branch git commit history otherwise.
- The review board runs on [lavish-axi](https://www.npmjs.com/package/lavish-axi), launched directly through `npx -y lavish-axi` - nothing to install; a blocker is reported only if the launch itself fails.
- Any harness: no host-specific agent tools.

---

## Quick Start

```sh
# in your agent, inside the target repo
/vision

# or name the repo
/vision owner/repo
```

| Invoke | Example |
| :--- | :--- |
| Slash | `/vision` (in repo) or `/vision owner/repo` |
| Natural language | "help me write a vision for this project" |

The agent should auto-invoke when asked to write, refine, or stress-test a project vision or contribution-acceptance criteria.

---

## Where the vision lives

`/vision` looks only at the repo root on the default branch, by these exact names; the first match decides:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/target-picker-en-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/target-picker-en.svg" />
    <img src="./assets/target-picker-en.svg" alt="Where the vision lives: the whole VISION.md when it exists; otherwise the Vision section of STRATEGY.md; otherwise a new STRATEGY.md" width="100%" />
  </picture>
</p>

- **`VISION.md` exists** - the whole file is the vision document. A `STRATEGY.md` next to it is read as background evidence only; the skill never edits it and makes no proposals for it.
- **Only `STRATEGY.md`** - the vision is its `## Vision` section. If there is none, one is added right after the title block, before the first other `##` section; nothing else moves.
- **Neither** - a new `STRATEGY.md` holding only `# {project} Strategy` and the Vision section, with no frontmatter.

When writing into `STRATEGY.md`, every draft heading moves down one level (`# Vision` becomes `## Vision`) and `<!-- vision: author-approved YYYY-MM-DD -->` goes on the section's first line.
Before writing, the agent lists each line elsewhere that repeats the vision with the smallest edit - delete it or replace it with a one-line pointer - and applies only the ones you say yes to.

---

## Package layout

```
skills/vision/
  SKILL.md                   # the complete agent contract, self-contained
  assets/
    review.css               # the house-style review surface, used as-is
    review-template.html     # the board template; agents fill slots, never restyle
```

---

## Development

```sh
# edit the skill
$EDITOR skills/vision/SKILL.md

# smoke-test discovery locally
npx skills add ./ -l

# install from this checkout
npx skills add ./ -g -y
```

The animated diagrams in this README are SVGs (SMIL animation) under `assets/`, in Simplified Chinese / English and light / dark variants; GitHub picks the one matching the reader's theme.

---

## Acknowledgments

Built upon the open-source project [vision](https://github.com/kunchenguid/vision) ([MIT License](./LICENSE)), with thanks to the original author.
