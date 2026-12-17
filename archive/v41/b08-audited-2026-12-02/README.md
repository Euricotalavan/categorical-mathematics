# V41 · Smooth Dynamical Systems

ReadFlow R1 B-08 · Chapters 478–485 · 193 PDF pages · 2026-12-02

- [Reading PDF](V41-B08-ReadFlow-R1.pdf)
- [XeLaTeX source, paired PDF, and audit records](V41-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The eight chapters treat flows and periodic orbits, local bifurcations, stable manifolds, hyperbolicity, symbolic dynamics, models of chaos, dynamical invariants, and the cat map. The volume includes 86 worked examples and 102 exercises with solutions. It follows [V40, which ends at Chapter 477](../../v40/b08-audited-2026-12-02/README.md).

The independent B-07 mathematical review passed on the exact LaTeX and PDF. The portable rebuild reproduced all 193 pages, page labels, bookmarks, and link destinations. The 167-row coverage table retains named source gaps, including passages from Wiggins and Katok–Hasselblatt and the complete October 2009 Nonnenmacher PDF.

## Verify and rebuild

Download the two files and the checksums into one directory and run `sha256sum -c SHA256SUMS`. The standalone PDF is byte-identical to the copy in the source ZIP. From the extracted ZIP root, run:

```sh
python3 tools/verify_release.py
python3 tools/verify_template.py
python3 tools/build.py --clean --name V41-Rebuilt.pdf
```

See `tools/BUILDING.md` in the ZIP for the XeLaTeX and font dependencies. The exact mathematical sign-off and source/PDF binding are in `records/b07-final-audit.md` and `records/b07-book-inputs.sha256`.
