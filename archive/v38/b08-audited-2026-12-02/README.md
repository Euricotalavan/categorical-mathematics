# V38 · Ordinary Differential Equations and Difference Equations

ReadFlow R1 B-08 · 210 PDF pages · 2026-12-02

- [Reading PDF](V38-B08-ReadFlow-R1.pdf)
- [LaTeX source, paired PDF, and review record](V38-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The twelve chapters develop initial-value problems, linear systems, boundary-value problems, stability, planar and periodic dynamics, and discrete evolution. The final chapter compares exact sampling with numerical updates. The book has 141 worked examples and 138 exercises with solutions.

Chapters 450–461 are provisional pending the published endpoint of Volume 37. The published series baseline ends at Chapter 437 in Volume 36, as checked at commit `4ad06aeb2b0417c1f9d81db799410ddef5ec1a22`. [V36 edition](../../v36/b08-audited-2026-12-02/README.md)

Independent mathematical review covered all twelve chapters. The source ZIP preserves the exact reviewed text, figures and ReadFlow layout. It contains the same PDF as the reading download and a public mathematical review record.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. Extract the source ZIP and run the following with Python 3 and XeLaTeX.

```sh
python3 verify.py
python3 tools/check_structure.py
python3 build.py --entry volume --clean --release
```

The source ZIP includes the reviewed PDF at `pdf/V38-B08-ReadFlow-R1.pdf` and the review record at `records/B07-review.md`.
