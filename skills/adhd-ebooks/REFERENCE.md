# REFERENCE — pipeline method for adhd-ebooks

Method proven on CS:APP 3e chapter 12. Toolset: PyMuPDF (tested on 2.1, Python 3.14). Where a number is book-specific it is marked *example*; the profile file for your book holds the measured values.

## Measuring a new book (Step 1)

Sample body pages with `page.get_text("dict")` and measure:

- Body font + size: the dominant span font on prose pages.
- Leading: the modal delta between consecutive line-top y values (CS:APP: 12.0).
- Baseline delta: span `origin[1]` minus `bbox[1]` on a body span (CS:APP: 7.506). Place text at `line_top + delta`.
- Columns: min x0 / max x1 of body blocks. Check BOTH page parities - this book differs (verso 161.8-508.5, recto 103.5-450.2) and mirrored layout is the norm, so parity, not proximity, decides a missing column on figure-only pages.
- Text top/bottom: most pages start at a fixed top (126.9); compute bottom per page as max(body y1) + small margin - some pages run deeper than the norm (to ~681).
- Body color: dominant span color per page; it can differ between pages of the same book (35,35,32 on some pages, black on others).
- Keep-signatures: section headings (font + size + color + a number-prefix pattern like `^\d+\.\d+\s`), captions ("Figure N" + a smaller head font), code boxes (rules/labels/line numbers), exercises (a named header like "Practice Problem" plus any bar/rule decoration), asides (label + smaller body size, sometimes a shaded fill), diagrams (vector art + small label blocks).

Store the profile as a support file next to this one; then future runs skip Step 1.

## Classifying blocks (Step 2)

Classify whole blocks, never spans. Join a block's per-line texts with spaces - PyMuPDF concatenates lines without separators, and without the space a `^\d+\.\d+` heading test fails silently.

Order matters; first match wins:
1. Exercise-header prefix ("Practice Problem") → exercise zone start.
2. Number-prefix text + head font at or above heading size → section heading (also a flow-segment boundary).
3. "Figure N" + head font below body size → caption.
4. Mono characters > 50% of the block → code listing. The threshold, not "any mono span": prose with inline code would be misclassified and kept unchanged.
5. Body-font characters >= 60% of the block → body prose. This catches bullet run-ins (small ornament-font bullets) and prose with inline mono/math spans that look "mixed" span-wise.
6. Aside label prefix → aside; aside bodies are a smaller roman size → keep.
7. Everything else (diagram labels, "Returns:" annotations, code labels, line numbers, opener art) → keep.

Exercise zones: start at the header, end at the LAST thin decorative rule before the next heading/caption/aside - boxes can contain internal rules (a practice table's rules truncated a box mid-problem once). Some boxes have no rules at all; then the next boundary ends the zone. Boxes can span a page break: if a zone reaches the page bottom, keep the continuation zone on the next page (up to its first rule or boundary). A block whose kind is body but which intersects any keep-rect gets protected as keep and is never redacted.

Keep-rects: header band, all headings, captions, code, labels, line numbers, asides, exercise zones, ALL drawing rects, image blocks. Pad rects OUTWARD: `Rect(r) + (-2,-2,2,2)`. `Rect + (2,2,-2,-2)` SHRINKS - that bug let text crowd figures silently.

## Regions and text flow (Step 2/4)

Flow regions = vertical gaps between merged keep-intervals, at least ~20 pt tall, inside the per-page text band. Anchor each region's top to the original body block's y0 inside it (preserves the book's text-start rhythm); region bottom = next keep top minus ~6 pt (at page bottom: page bottom minus ~1 pt).

Typesetting constants (CS:APP values; measure per book): 10 pt body, 12.0 pitch, 18 pt paragraph first-line indent, def items first line +10 / hang +36, num items first +18 / hang +36, +4.7 pt vertical gap before def/num items, justification gap capped at 2.6x the natural space.

Wrapping: custom word-wrap with `Font.text_length`; justify by distributing slack across inter-word gaps; never split a word.

Two flow bugs to never reintroduce:
- Check vertical fit BEFORE consuming words into a pending line. Consume-then-reject silently drops the pending line's words (this lost a word for a full build cycle).
- Segments must not share regions: text between heading A and heading B flows only through regions between those headings. Overflow into the next segment's region collides with that segment's first lines.

Distribute, don't pack. Greedy fill stuffs the first bands and leaves later pages redacted-but-empty - visibly broken. Two-pass flow: measure total lines greedily, then give each band a proportional share (`share = total x band_cap / total_cap`, last band takes leftovers). Paragraphs then break across bands like the book's own pagination. Item order must follow the original layout order so content lands beside the figures it references.

## Fonts (Step 4)

Reuse the book's embedded font subsets: `doc.extract_font(xref)` → `pymupdf.Font(fontbuffer=...)` → write with `TextWriter`. This reproduces the book's typography far better than base-14 fallbacks.

Glyph gaps in subsets are real: the CS:APP subsets lack the ASCII apostrophe (use curly U+2019 - auto-replace in the content parser), and lack `^` and `>` in the roman face (put them in mono, or rephrase). The hyphen renders fine but extracts as U+00AD - normalize in checks. Check coverage word-by-word against the style that word will render in (roman/italic/mono); checking every character against all three fonts floods you with false positives.

## Redaction (Step 4)

`page.add_redact_annot(rect)` per replaced body block (bbox + ~2 pt), then `apply_redactions(images=PDF_REDACT_IMAGE_NONE, graphics=PDF_REDACT_LINE_ART_NONE, text=PDF_REDACT_TEXT_REMOVE)` with getattr fallbacks for older PyMuPDF. Redaction removes any text intersecting the rect - keep >= 5 pt clearance from kept elements. Redact only regions of segments that have authored content; everything else stays original by construction.

## Verification gate (Step 5)

All six, same run, all green:

1. Pixel diff between source and output at ~150 dpi, sampled: 0 differing pixels OUTSIDE the replaced zones. This check catches every misclassification. Renderer jitter can produce a stray pixel run-to-run - re-run once before chasing a phantom.
2. Every authored word (len >= 3) present in the output text (normalize U+00AD, fi/fl ligatures).
3. Kept-structure probes present: heading numbers, caption labels, exercise headers, code-label probes.
4. Original prose gone: first-few-word fragments of each replaced block absent. Two false-positive types: your own replacement may contain the fragment ("1. Return..." contains ". Return...") - skip fragments that appear in the authored text; and an opening that mirrors the book's own phrasing trips the check honestly - rephrase.
5. Overlaps: placed lines versus keep-rects, and placed lines versus each other.
6. Ink test for suspect glyphs (hyphen): render the line's clip at 6x and count dark pixels - proves the glyph is not blank.

## Environment gotchas

- The sandbox may block the first invocation of a new command pattern; repeating the identical call gets approved. Plan for one repeat; keep scratch scripts in a temp dir inside the working folder and delete them when done.
- Heredoc-python via bash is denied; write script files. Inline `python -c` is fine.
- Windows console: prefix scripts with `sys.stdout.reconfigure(encoding="utf-8", errors="replace")` or ligatures in extracted text crash cp1252 printing.
- Keep session state (profile values, segment maps, content progress) in the scratchpad or a file - builds span compaction boundaries.
