# i-have-adhd — fork with the **adhd-ebooks** skill

This is my fork of [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) (MIT). Upstream gives agents an ADHD-friendly *output style*; this fork adds the next step: turning whole **e-books** into ADHD-friendly copies.

The original README describing the upstream skill is in the repo history (commit `bc3cc3c`) and lives at the [parent repository](https://github.com/ayghri/i-have-adhd).

## What this fork changes

One addition, nothing removed:

- **New skill: [`adhd-ebooks`](skills/adhd-ebooks/)** — transform a text-based PDF e-book into an ADHD-readable copy. The prose gets rewritten in the ADHD style; everything else stays pixel-identical. Added in commit `c72275f`:
  - [`SKILL.md`](skills/adhd-ebooks/SKILL.md) — the workflow and the authoring rules
  - [`REFERENCE.md`](skills/adhd-ebooks/REFERENCE.md) — the full pipeline method (page profiling, block classification, two-pass text flow, redaction, a six-check verification gate)
  - [`csapp-3e-profile.md`](skills/adhd-ebooks/csapp-3e-profile.md) — a measured worked profile for *Computer Systems: A Programmer's Perspective, 3e*
  - [`README.md`](skills/adhd-ebooks/README.md) — the skill's own README

Everything else (the original `i-have-adhd` skill, LICENSE, evals, install docs) is untouched from upstream.

## What adhd-ebooks does

Given an e-book PDF, the skill produces a copy where:

1. The **body prose is rewritten** — point-first paragraphs, numbered procedures, the core rule stated and restated, concrete `Next:` pointers.
2. **Everything else is pixel-identical** — figures, code listings, exercises, asides, headings, page numbers, and the typography itself (the new text is typeset with the book's own embedded fonts, size, leading, and justification).
3. The output is **verified against the original** — a pixel diff must show zero differences outside the rewritten zones before the copy ships.

The rewrite density is tuned to about 70% of the original prose volume: shorter than the source, but complete enough that the pages still look and read like the book.

**Proven on:** CS:APP 3e chapter 12 — six sections transformed (concurrent programming with processes, I/O multiplexing, shared variables, semaphores, parallelism, and thread safety/races/deadlocks).

## Install

With the [skills CLI](https://skills.sh/):

```bash
# the new e-book skill (from this fork)
npx skills add D4CH/i-have-adhd@adhd-ebooks

# the original output-style skill (upstream)
npx skills add ayghri/i-have-adhd@i-have-adhd
```

Or copy [`skills/adhd-ebooks/`](skills/adhd-ebooks/) into your agent's skills folder (`~/.vibe/skills/`, `~/.agents/skills/`, or your project's skills directory). Needs Python 3.10+ with `pip install pymupdf`.

The two skills compose: `i-have-adhd` shapes the agent's replies; `adhd-ebooks` shapes the books.

## Credits & license

- The ADHD style and authoring rules derive from [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) (MIT) — all credit to the original author for the idea and the rules.
- The `adhd-ebooks` skill texts (pipeline, profile, READMEs) are original to this fork.
- License: MIT, as upstream.
