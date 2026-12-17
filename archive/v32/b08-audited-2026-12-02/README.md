# V32 · Nonlinear Functional Analysis

ReadFlow R1 B-08 · 158 PDF pages · 2026-12-02

- [Reading PDF](V32-B08-ReadFlow-R1.pdf)
- [LaTeX source, paired PDF, and review records](V32-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

Chapters 386–393 use the planned V31 endpoint of Chapter 385. The chapter numbers are provisional pending the published V31 numbering. The publication baseline checked for this archive is main at `b1194b82d1a9a649495c1395d09c2bb633c780a5`, through V29.

The volume contains 68 worked examples and 87 exercises with solutions. It develops compact fixed-point methods, topological degree, continuation and local bifurcation, and monotone and variational existence methods. Chapter 393 uses these results to solve the forced zero-boundary p-Laplacian problem with arbitrary dual data. Chapter 389 cites the general global bifurcation alternative as further reading.

The fixed LaTeX and PDF passed independent mathematical final review. Layout reviewers inspected every page and reopened all pages affected by the final repairs. The public source ZIP includes the exact reviewed manuscript and paired PDF, build files, and review records. The original reference-access notes are held in the private handoff. The full text of the assigned ranges in the Teschl draft and Zeidler volume was unavailable during preparation.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. Extract the source ZIP and use Python 3 and a working XeLaTeX installation.

```sh
python3 verify.py
python3 build.py --name release-rebuild
```

The rebuilt PDF is `.build/release-rebuild/volume32.pdf`. The exact reviewed PDF is in `paired/`. The signed mathematical review is in `evidence/B07/Signed-Final-Review.md`. It records the private access ledger as an input to the original audit. The build and layout evidence are in `evidence/B08/Build-Reproducibility.json` and `evidence/B07/layout-regression.md`.
