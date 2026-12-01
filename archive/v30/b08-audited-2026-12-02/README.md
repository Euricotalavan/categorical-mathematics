# V30 · Time-Frequency Analysis, Wavelets, and Frames

ReadFlow R1 B‑08 edition · Chapters 366–373 · 266 PDF pages · 2026‑12‑02

- [Reading PDF](V30-B08-ReadFlow-R1.pdf)
- [LaTeX source, paired PDF, and review records](V30-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The volume starts with the short-time Fourier transform and uncertainty estimates, then develops multiresolution analysis, orthogonal and biorthogonal wavelets, frames, rectangular Gabor systems, and modulation spaces. The final chapter tests reconstruction and stability on a reproducible finite signal. There are 69 worked examples and 136 exercises with complete solutions.

The paired manuscript and PDF passed independent whole-volume mathematical review. The final page checks use direct visual inspection and, for unchanged page bodies, exact comparison against the earlier inspected pages. The source package records the literature windows actually read, the finite-example calculations, and the review evidence.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. Extract the source ZIP, then run these commands from the extracted directory with Python 3.9 or later and a working XeLaTeX installation.

```sh
python3 verify.py
python3 build-v30.py
```

The rebuilt PDF is `.build/main.pdf`. The exact reviewed PDF is under `paired/`. Review evidence is in `evidence/`, with the final mathematics, page review and source-coverage records under `evidence/B07/`.
