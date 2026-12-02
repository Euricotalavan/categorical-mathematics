# V35 · C*-Algebras and Noncommutative Geometry

ReadFlow R1 B-08 · 177 PDF pages · 2026-12-02

- [Reading PDF](V35-B08-ReadFlow-R1.pdf)
- [LaTeX source, paired PDF, and review records](V35-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

Chapters 414–425 follow the published Volume 34, which ends at Chapter 413. The chapter boundary was checked against `main` at `38193dc00c56f6f288eef83c3f7e9084c47deed2`. [V34 edition](../../v34/b08-audited-2026-12-02/README.md)

The volume develops C*-algebra foundations, states and GNS representations, spectral triples, differential forms, spectral distance, and index pairings. It works through two points, the circle, and the noncommutative torus. Its 67 sections contain 62 worked examples and 78 exercises with solutions.

The fixed manuscript and paired PDF passed independent whole-volume mathematical review, including rechecks of all 20 repairs. The public package contains the exact reviewed manuscript and PDF, the adopted ReadFlow R1 files, and the final mathematical and layout reviews. Three internal intake and recovery records remain in the private handoff.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. Extract the source ZIP and run these commands with Python 3 and XeLaTeX.

```sh
python3 verify_release.py
cd book
python3 layout/build-v35.py --source main.tex --name volume --pdf-out V35-ReadFlow-R1.pdf
```

The exact reviewed copy is `pdf/V35-B08-ReadFlow-R1.pdf` in the archive. The signed reviews are `records/B07-independent-audit.md` and `records/B07-repaired-layout.md`.
