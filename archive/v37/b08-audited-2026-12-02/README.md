# V37 · Topological Groups and Abstract Harmonic Analysis

ReadFlow R1 B-08 · Chapters 438–449 · 231 PDF pages · 2026-12-02

- [Reading PDF](V37-B08-ReadFlow-R1.pdf)
- [LaTeX, paired PDF, and review records](V37-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The twelve chapters cover topological groups, Haar measure, modular functions and convolution, Pontryagin duality, Fourier inversion and Plancherel, compact group representations, Peter–Weyl, type I decomposition, and Plancherel weights. The book contains 60 sections and 115 exercises with solutions. Chapter 438 follows Chapter 437 of [V36](../../v36/b08-audited-2026-12-02/README.md).

Four independent mathematical reviews passed on the paired source and PDF. All 231 pages were visually checked. A clean build reproduced the page text, renderings, bookmarks and links. The public review records point to publisher pages for the two checked third-party entry points. The audited book source and PDF are byte-identical to the sealed edition.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. Extract the source ZIP and run the following from its root with Python 3.10+, XeLaTeX, TeX Live, Fontconfig, Noto Sans and DejaVu Sans Mono.

```sh
python tools/verify_snapshot.py
python tools/build.py --stage B06
```

The original reviewed PDF is at `pdf/V37-B08-ReadFlow-R1.pdf` in the ZIP. The review and source access notes are under `records/`.
