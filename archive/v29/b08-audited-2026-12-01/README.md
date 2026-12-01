# V29 · Real-Variable Harmonic Analysis and Function Spaces

ReadFlow R1 B-08 edition · Chapters 353–365 · 206 PDF pages · 2026-12-01

- [Reading PDF](V29-B08-ReadFlow-R1.pdf)
- [LaTeX source, paired PDF, and review records](V29-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The volume contains 149 worked examples and 156 exercises with complete solutions. It develops maximal functions, interpolation, Calderón–Zygmund estimates, and weighted inequalities, then uses Littlewood–Paley analysis to study Sobolev, Hardy, BMO, and Besov spaces. The final chapter applies this framework to the heat equation.

The fixed PDF and its LaTeX manuscript passed independent whole-volume mathematical review. All 206 pages were rendered and inspected. The published source package includes the exact reviewed PDF and public copies of the source and audit records.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. Extract the source ZIP, then run the following commands with Python 3.10 or later and a working XeLaTeX installation.

```sh
python3 verify.py
python3 build.py --name release-rebuild
```

The rebuilt PDF is `.build/release-rebuild/volume29.pdf`. The exact reviewed PDF is under `paired/`. The mathematical and layout reviews are under `evidence/B07/` and `evidence/B06/`.
