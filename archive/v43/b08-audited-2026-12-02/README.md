# V43 · PDE: Distributions, Weak Solutions and Elliptic Equations

ReadFlow R1 B-08 · 196 PDF pages · 2026-12-02

- [Reading PDF](V43-B08-ReadFlow-R1.pdf)
- [LaTeX, paired PDF, and review records](V43-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The 13 chapters develop distributions, Sobolev spaces, traces, weak Dirichlet solvability, elliptic comparison, and interior and boundary regularity. The final chapter works through smooth and discontinuous coefficients, including an anisotropic Dirichlet problem. The volume includes 108 exercises with solutions.

Chapters 494–506 are provisional. Volume 40 ends at Chapter 477 in the published series, and the curriculum assigns eight chapters each to Volumes 41 and 42. The range will be checked against the published V42 endpoint. [Volume 40 baseline](https://github.com/Euricotalavan/categorical-mathematics/commit/b3d62604a210a8bd458a89d8cedd6c2547fa6e06)

Independent mathematical review passed for the exact LaTeX and paired PDF in the recorded scope. Layout review covered all 196 pages. The Evans and Gilbarg–Trudinger technical bodies remained unavailable for item-level review. The source audit records the accessible texts and the scope of externally cited estimates.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. Extract the source ZIP and run the following with Python 3 and XeLaTeX. The source ZIP includes the audited PDF byte for byte, the build instructions, and the final review record.

```sh
python3 verify.py
python3 build.py --entry volume --clean
```

The clean rebuild reproduced all 196 page renderings. Its PDF trailer identifier can vary with the workspace path.
