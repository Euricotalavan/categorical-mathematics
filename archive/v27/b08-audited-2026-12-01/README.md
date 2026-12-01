# V27 · Nonlinear and Probabilistic Potential Theory

ReadFlow R1 B-08 edition · Chapters 333–340 · 212 PDF pages · 2026-12-01

- [Reading PDF](V27-B08-ReadFlow-R1.pdf)
- [LaTeX source, dependencies, paired PDF, and review records](V27-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The volume contains 54 worked examples and 94 exercises with complete solutions. It develops nonlinear energy, capacity, the p-harmonic equation, weak comparison, Markov paths, harmonic measure, and Dirichlet forms. The final chapter compares variational and probabilistic potentials on finite graphs, balls, and annuli.

The final edition passed independent whole-volume mathematical review and layout review. A clean rebuild matched the paired PDF on every page at 144 dpi, including text and navigation.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` next to both downloads. Extract the source ZIP and run the following commands with Python 3.10 or later, XeLaTeX, TeX Live, and fontconfig.

```sh
python3 verify.py
python3 build.py --full --name release-rebuild
```

The rebuilt PDF is `.build/release-rebuild/volume27.pdf`. The exact reviewed PDF is under `paired/`. The independent review and the layout recheck are under `evidence/B07/`, and the source coverage index is under `evidence/B05/`.
