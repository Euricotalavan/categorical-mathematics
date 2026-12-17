# V40 · Functional Equations and Stability

ReadFlow R1 B-08 · 179 PDF pages · 2026-12-02

- [Reading PDF](V40-B08-ReadFlow-R1.pdf)
- [LaTeX, paired PDF, and review records](V40-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The eight chapters cover Cauchy-type, multiplicative and composite functional equations, iteration and regularity, pathological solutions, equations on groups and semigroups, approximate solutions, and stability and counterexamples. The 76 numbered sections include 142 worked examples and 126 exercises with solutions.

Chapters 470–477 follow the fixed B-08 edition of Volume 39, whose LaTeX and PDF end at Chapter 469. Its source ZIP SHA-256 is `ab8a1b5ceeb5deb2d6d5ece53efeba941309a84bd6ba408b549072f9ceae2361`.

The independent mathematical review passed on the exact paired LaTeX and PDF. All 179 pages were checked for layout, and an independent build reproduced the text, page renderings, bookmarks, and labels. The public source ZIP preserves the audited manuscript and paired PDF, plus the review records, bibliography, and build instructions.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. Then extract the source ZIP and run from its root with Python 3.11+, PyMuPDF, and XeLaTeX.

```sh
python3 tools/verify_book.py --pdf pdf/V40-B08-ReadFlow-R1.pdf --hashes SHA256SUMS
python3 tools/build_book.py book/main.tex --jobname V40-ReadFlow-R1
```

The ZIP includes `records/b07-final-audit.md` and `records/b07-r2-engineering.md`. The paired PDF in the ZIP is byte-identical to the standalone reading PDF.
