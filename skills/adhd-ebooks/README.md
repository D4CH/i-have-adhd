# adhd-ebooks

Turn a technical e-book into an ADHD-friendly copy: the same book, page for page, with only the prose rewritten so an ADHD brain can act on it.

## What it does

Given a text-based PDF e-book, the skill produces a copy where:

- **The prose is rewritten in the ADHD style** — point-first paragraphs, numbered procedures, the section's core rule stated once and restated where it is applied, and a concrete `Next:` pointer to close each section.
- **Everything else stays pixel-identical** — figures, code listings, exercises, asides, headings, running heads and page numbers are untouched, and the new text is typeset with the book's own embedded fonts at the original size, leading, justification, margins and color.
- **The result is verified against the original** with a six-check gate, including a pixel diff that must show zero differences outside the rewritten zones.

The transformed PDFs are personal derivative copies; keep them for yourself.

## How the pipeline works

1. **Profile the source** — measure body font, size, leading, baseline delta, text columns per page parity, colors, and the signatures of everything to keep (headings, captions, code boxes, exercises, asides, diagrams).
2. **Map the pages** — classify every text block as prose-to-replace or keep, and compute the free flow regions between kept elements.
3. **Author at the ADHD density** — roughly 70% of the original prose volume, in the original layout order so text lands beside the figures it references.
4. **Build** — redact the replaced zones, re-typeset the authored text with the book's own font subsets (PyMuPDF).
5. **Verify** — pixel diff, authored-word completeness, kept-structure probes, original-fragment removal, overlap checks, glyph ink tests. All six checks must be green in one run.

Full method: [`REFERENCE.md`](REFERENCE.md). A worked, measured profile for one real book ships as [`csapp-3e-profile.md`](csapp-3e-profile.md).

## Proven on

*Computer Systems: A Programmer's Perspective, 3e* (Bryant & O'Hallaron) — chapter 12, six sections transformed and shipped: concurrent programming with processes, I/O multiplexing, shared variables, semaphores, parallelism, and thread safety/races/deadlocks.

## Install

With the [skills CLI](https://skills.sh/):

```bash
npx skills add D4CH/i-have-adhd@adhd-ebooks
```

Or copy this directory (`skills/adhd-ebooks/`) into your agent's skills folder, e.g. `~/.vibe/skills/` or `~/.agents/skills/`. Once installed, ask your agent to "make this PDF ADHD-friendly" or run `/adhd-ebooks`.

## Requirements

- Python 3.10+ with PyMuPDF (`pip install pymupdf`) — the pipeline toolset
- The source book as a text-based PDF (digital typeset, not scanned images)

## Credits

- The ADHD output style and the authoring rules derive from the [i-have-adhd](../i-have-adhd/) skill in this repository (MIT), which this fork builds on.
- The example profile documents CS:APP 3e; the skill's own texts (pipeline method, profile, README) are original.

License: MIT, same as the repository.
