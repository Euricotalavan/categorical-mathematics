# V46 · Dispersive and Nonlinear Evolution

ReadFlow R1 B-08 · 178 PDF pages · 2026-12-02

- [Reading PDF](V46-B08-ReadFlow-R1.pdf)
- [LaTeX, paired PDF, and public review records](V46-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The eight chapters cover linear dispersion, Strichartz estimates, local
well-posedness, stability, conservation and continuation, small-data
global theory, scaling, and scattering. The volume includes 66 worked
examples and 103 exercises with full solutions.

Chapters 527–534 are provisional. The [Volume 44 release](../../v44/b08-audited-2026-12-02/README.md)
ends at Chapter 514 and the curriculum allocates twelve chapters to
Volume 45. The final numbering depends on Volume 45's published endpoint.

Independent mathematical and pagewise layout review passed for the
paired LaTeX and PDF. The source archive includes the public coverage
and review records. The Cazenave and Linares–Ponce books remained
unavailable for full-text checking.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. The source archive
includes the byte-identical audited PDF and its buildable LaTeX.
Extract the archive and run the following inside its root directory.
The dependencies and optional verifier setup are in `README-BUILD.md`.

```sh
sha256sum -c SHA256SUMS
python3 build.py --clean
```

The clean rebuild reproduced the paired PDF with only a different
PDF trailer identifier.
