# V44 · Parabolic Equations and Evolution PDE

ReadFlow R1 B-08 · 268 PDF pages · 2026-12-02

- [Reading PDF](V44-B08-ReadFlow-R1.pdf)
- [LaTeX, paired PDF, and review records](V44-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The eight chapters cover heat kernels, semigroups, energy solutions, smoothing and regularity, semilinear heat equations, global existence and blow-up, long-time estimates, and stability. The volume includes 106 worked examples and 66 exercises with full solutions.

Chapters 507–514 continue from Volume 43, whose published provisional range ends at Chapter 506. The chapter numbers retain the provisional designation pending confirmation of the V42 endpoint. [Volume 43 baseline](../../v43/b08-audited-2026-12-02/README.md)

Independent mathematical review passed for the paired LaTeX and PDF within the volume's stated scope. Layout review covered all 268 pages. The review records identify the exact source responsibilities and limits. The Friedman and Henry books remained unavailable for full-text checking. Only the specified Lieberman passages were checked.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. The source archive includes the byte-identical audited PDF and the fixed LaTeX. Its review records use local paths relative to the archive and omit internal working links.

Extract the source archive, then verify its contents and rebuild using Python 3, XeLaTeX, and the dependencies listed in `README-BUILD.md`.

```sh
sha256sum -c SHA256SUMS
python3 build.py --clean
```

The clean rebuild reproduced the paired PDF except for its trailer identifier, which can vary with the build directory.
