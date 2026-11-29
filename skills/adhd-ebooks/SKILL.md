---
name: adhd-ebooks
description: Transform an e-book PDF into an ADHD-friendly copy - rewrite the body prose in the ADHD style (point-first, numbered steps, restated rules, Next-pointers) while figures, code listings, exercises, headings and typography stay pixel-identical to the original pages. Load when the user asks to make a book, PDF or ebook ADHD-friendly or ADHD-readable, or to transform more of a book already processed this way (for example CS:APP chapter 12).
---

# ADHD-friendly e-books

Turn a technical e-book into a copy that is the same book - same pages, same figures, same fonts - with only the prose rewritten so an ADHD brain can act on it. Built and proven on *Computer Systems: A Programmer's Perspective, 3e* (chapter 12, six sections shipped).

## The bar

Done means: the output PDF is pixel-identical to the source everywhere except the rewritten prose, the ADHD text is complete and in reading order, and every check in the verification gate (step 5) is green. A build that fails one check is not done; fix and rebuild.

## Workflow

**Step 1 - Profile the source.** Identify the book's body font, size, leading (line-top pitch), baseline delta (span origin y minus bbox top), text columns per page parity, body color, page text top/bottom, and the visual signatures of things to keep (headings, captions, code boxes, exercises, asides, diagrams). If a profile file for this book exists in the skill directory, load it and skip measuring. Completion criterion: you can name the column x-range for any page and the leading to one decimal, and you have listed every block kind you will keep versus replace.

**Step 2 - Map the pages.** Classify every text block on every in-scope page, compute keep-rects and the free flow-regions between them, and print a per-page report for review. The exact classification rules and region math live in `REFERENCE.md` (sections "Classifying blocks" through "Regions and text flow") - read them before writing any code. Completion criterion: the report shows sensible regions for every page; boxes that span page breaks are covered; no body-prose block sits inside a keep-rect.

**Step 3 - Author the ADHD text.** Rewrite each segment (the prose between two kept headings) under the authoring rules below, in the original layout order, at roughly 70% of the original prose volume. Completion criterion: a dry-run fit reports zero leftover words for every segment.

**Step 4 - Build.** Redact the replaced zones and typeset the authored text with the book's own embedded fonts, then save as a new PDF. The build details - redaction parameters, typesetting constants, the two-pass flow - are in `REFERENCE.md` ("Fonts", "Redaction", "Regions and text flow"). Keep build scripts in a scratch directory inside the working folder and delete them when the task ends.

**Step 5 - Verify.** Run the six-check gate from `REFERENCE.md` ("Verification gate"). All six must be green in the same run. If a check fails, fix the cause (not the check) and rebuild.

## Support files

- `REFERENCE.md` - the full pipeline method: classification rules, font-subset reuse, region and flow math, redaction, the verification gate, and the bug list of things that already went wrong once. Read it before building; consult it whenever a check fails.
- `csapp-3e-profile.md` - the measured profile and shipped-deliverable status for CS:APP 3e. Reach for it only when transforming that book.

## Authoring rules (the ADHD density)

The rewritten prose follows the i-have-adhd shape, tuned for textbook reading:

1. Lead with the point. Every section and paragraph opens with what the reader can act on, not with context or history.
2. Number every multi-step procedure. One bounded action per step; the fewest steps that work.
3. State the section's core rule once in bold terms, restate it where it is applied, and end sections with one concrete `Next:` pointer (an exercise that really sits nearby, or the next subsection).
4. Target ~70% of the original prose volume. That density shipped and was approved; ~40% leaves pages visibly gutted even when the layout engine distributes text evenly.
5. Keep technical terms and identifiers verbatim, set in the book's mono font. Verify figure and exercise numbers before citing them. Keep every reference to a kept element working.
6. Open rewritten paragraphs with fresh phrasing. An opening that mirrors the book's own first words defeats the "original prose gone" check and reads as a copy.
7. Keep the book's boxed asides and exercises untouched - they are already skippable tangents, which is the point.

If the i-have-adhd skill is active in the session, it shapes your chat replies; the rules above shape the text you typeset into the book.

## Reproduce the pipeline

The proven toolset is PyMuPDF (`pip install pymupdf`) driving: block extraction and classification, redaction with images and line-art preserved, re-embedding of the book's own font subsets via `TextWriter`, a custom word-wrapping flow engine, and pixel-diff verification. `REFERENCE.md` documents each stage, including the two bug classes that cost the most debugging time (fit-check-before-consume in the wrapper; outward-keep padding).
