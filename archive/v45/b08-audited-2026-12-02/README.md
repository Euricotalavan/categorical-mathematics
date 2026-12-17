# V45 · Hyperbolic Equations and Conservation Laws

ReadFlow R1 B-08 · 152 PDF pages · 2026-12-02

- [Reading PDF](V45-B08-ReadFlow-R1.pdf)
- [LaTeX, paired PDF, and review records](V45-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The twelve chapters cover the wave equation, finite propagation, energy
methods, local symmetric hyperbolic systems, continuation, shock waves,
entropy conditions, and existence, uniqueness, and stability for scalar
conservation laws. The volume includes 130 exercises with full solutions.

Chapters 515–526 continue from [Volume 44](../../v44/b08-audited-2026-12-02/README.md)
and end immediately before [Volume 46](../../v46/b08-audited-2026-12-02/README.md).

Independent mathematical review and pagewise layout review passed for the
paired LaTeX and PDF within the stated scope. The source records detail
the accessible literature and the manuscript's proofs. Technical-body
comparisons for the designated books by Dafermos, Bressan, and Alinhac
remain open.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. The source archive
includes the byte-identical audited PDF and buildable LaTeX. Extract the
archive, then run these commands from its root.

```sh
sha256sum -c SHA256SUMS
python3 build.py --clean
```

The clean rebuild reproduced all pages, text, bookmarks, and links.
Only the PDF trailer identifier differed. Build requirements are listed
in `README-BUILD.md`, and the final reports are under `book/review/`.
