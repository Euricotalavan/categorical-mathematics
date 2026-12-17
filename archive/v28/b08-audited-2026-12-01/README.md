# V28 · Special Functions and Asymptotic Analysis

ReadFlow R1 B-08 edition · Chapters 341–352 · 235 PDF pages · 2026-12-01

- [Reading PDF](V28-B08-ReadFlow-R1.pdf)
- [LaTeX source, dependencies, paired PDF, and review records](V28-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The volume contains 102 worked examples and 124 exercises with complete solutions. It develops Gamma and Beta functions, Bessel and hypergeometric functions, orthogonal polynomials, and integral representations. The later chapters use saddle-point methods, singular perturbation, and matched expansions to establish quantitative Stirling, Airy, and Bessel estimates.

The edition passed independent whole-volume mathematical review and layout review. A clean rebuild matched all 235 pages at 144 dpi, with matching text, bookmarks, page labels, and links. The source ledgers record which reference passages were available for review.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. Extract the source ZIP, then run the following commands with Python 3.10 or later, XeLaTeX, TeX Live, and fontconfig.

```sh
python3 verify.py
python3 build.py --full --name release-rebuild
```

The rebuilt PDF is `.build/release-rebuild/volume28.pdf`. The exact reviewed PDF is under `paired/`. The mathematical audit, layout recheck, and volume coverage reports are under `evidence/B07/`.
