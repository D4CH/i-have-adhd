# CS:APP 3e — measured profile and status

Source: `Computer Systems- A Programmer's Perspective, Third Edition -- Randal E. Bryant & David R. O'Hallaron & Manasa S. & Mohit.pdf` (the international/recomposed edition in the user's folder). 1121 pages, 612 x 792 pt, rotation 0.

## Shipped deliverables (as of 2025-11-29)

- `Computer Systems 3e - 12.4 Shared Variables (ADHD-readable).pdf` — section 12.4 only (book pages 1028-1031).
- `Computer Systems 3e - Chapter 12 ADHD-readable (12.1, 12.2, 12.4-12.7).pdf` — original page indices 1007-1020 + 1027-1065 (53 pages).
- Transformed: 12.1, 12.2, 12.4, 12.5, 12.6, 12.7. Still original: 12.3 (threads, page indices ~1020-1027), 12.8 (Summary, from index ~1065), chapter opener prose. The 12.4 content is reusable verbatim for any combined build.

## Geometry

| Item | Value |
|---|---|
| Verso column (even book pages) | x 161.8 - 508.5; running head top-left, x0 78.1, y 103.1-112.5 |
| Recto column (odd book pages) | x 103.5 - 450.2; running head top-right, x1 533.9 |
| Text top | y 126.9 |
| Text bottom | usually 675; some pages to ~681 (compute per page) |
| Body | TimesTen-Roman 10 pt, pitch 12.0, justified, first-line indent ~18 pt |
| Body color | 2301728 = (35,35,32) on some pages, 0 = black on others (per page) |
| Baseline delta | 7.506 |

## Block signatures

- Section heading: number in StoneSans-Bold 12.2 + title in StoneSans-Semibold 12.0, color 44783 = (0,174,239). Subsections: Semibold 10.5 + 10.0, black.
- Code figure: lines between two black rules (w 0.5); line numbers StoneSans 7 pt color 44783; `code/conc/...` label TimesTen-Italic 9.
- Caption: "Figure 12.x" in StoneSans-Semibold 9 (label part blue).
- Practice Problem: header StoneSans-Semibold 10.7; some boxes have a light-blue band (stroke w 12.95, color (0.779,0.918,0.986)) and a thin blue bottom rule (w 0.5, color (0.0,0.681,0.938)); other boxes have no rules. Tables inside practice boxes are mono text (classify as code-keep, but they belong to the exercise zone).
- Aside: "Aside" + title in StoneSans-Bold 10.2 / StoneSans 10; body TimesTen-Roman 9.5; no background fill in this edition.
- Unnumbered code displays (select, sem_init, P/V wrappers): mono 9.5 + "Returns: ..." in TimesTen-Roman 8.5.
- Run-in bullet lists: ZztexOrnaments 3.5 pt bullet + ordinary roman 10 (>= 60% body chars, so they classify as prose).
- Math inline in prose: MTMIZ / MTSYN spans.
- Diagrams: vector line art + small label blocks (classified keep as "other").

## Fonts

Subsets: `MEDAHE+TimesTen-Roman`, `MEDAIF+TimesTen-Italic`, `MEDAJI+ZztexMono-Regular`. Extract from any page in range via `doc.extract_font(xref)`. Glyph gaps: no ASCII apostrophe (use U+2019); no `^` and no `>` in roman (mono has both); hyphen extracts as U+00AD.

## Figure numbers verified on transformed pages

12.1-12.6 (processes, select), 12.14-12.29 (threads, sharing, badcnt/goodcnt, progress graphs 12.19-12.21, mutex graph 12.22, producer-consumer 12.23, Sbuf 12.25, readers-writers 12.26, prethreaded server 12.27-12.29), 12.30-12.36 (parallelism, psum variants, Figure 12.36 = speedup/efficiency table), 12.38-12.45 (thread safety, races, deadlock graphs 12.44/12.45). `goodcnt`'s run output is plain mono text with no figure number.
