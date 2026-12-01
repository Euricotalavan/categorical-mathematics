# V31 · Oscillatory Integrals and Microlocal Analysis

ReadFlow R1 B-08 edition · Chapters 374–385 · 212 PDF pages · 2026-12-02

- [Reading PDF](V31-B08-ReadFlow-R1.pdf)
- [LaTeX source, paired PDF, and review records](V31-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The volume contains 84 worked examples and 110 exercises with complete solutions. It develops nonstationary and stationary phase, selected degenerate phases, pseudodifferential calculus, wavefront sets, elliptic regularity, Fourier integral operators, and propagation of singularities.

The fixed manuscript and its PDF passed independent whole-volume mathematical review. The nine findings were repaired and rechecked. The layout record accounts for all 212 pages. The public source ZIP preserves the exact TeX and paired PDF, with publication copies of the review records.

The exact publisher-edition full text of Hörmander (2003) and Sogge (2017) remains unverified. The reference records identify the publicly readable texts and primary papers used in the volume. The chapter range follows the V30 allocation of Chapters 366–373.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. Extract the source ZIP, enter `V31-ReadFlow-R1`, and run:

```sh
python3 verify.py
python3 build.py --b05-receipt evidence/B05-Integration.md --out ../v31-rebuild
```

The package README lists the Python, XeLaTeX, and font dependencies. The reviewed PDF is in `paired/`. The mathematical and layout receipts are `evidence/B07-Terminal.md` and `evidence/B07-Layout-Recheck.md`. The public packaging record is `evidence/Public-Archive-Notes.md`.
