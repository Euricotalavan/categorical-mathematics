# V48 · Optimal Control and Hamilton–Jacobi Equations

ReadFlow R1 · Chapters 547–554 · 172 PDF pages

- [Reading PDF](V48-B08-ReadFlow-R1.pdf)
- [Buildable LaTeX, paired PDF, and audit records](V48-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The volume develops bounded deterministic control, the normal maximum
principle, dynamic programming, value estimates and verification,
viscosity solutions, and comparison. Separate worked models treat
time-optimal control and linear-quadratic regulation. The final chapter
solves the same two-well control problem from reachable endpoints and
from the maximum principle. It includes an inferior normal extremal,
the corner tests, and the movement of a tie under a smooth terminal
perturbation.

The eight chapters include 80 worked examples and
114 exercises with full solutions. Numbering starts after
[Volume 47 at Chapter 546](https://github.com/Euricotalavan/categorical-mathematics/blob/b5ea28bb032de98a20948039be37acdf1a83b3a6/archive/v47/b08-audited-2026-12-02/README.md).

The final paired source and PDF passed independent mathematical review,
a clean rebuild and whole-volume visual review. The archive contains the
scope, coverage and mathematical dispositions. Full Fleming–Soner
chapter coverage and unread parts of the Bressan–Piccoli text remain
open. The volume's stated results use checked sources and direct proofs.

## Verify and rebuild

Check the outer downloads against the adjacent checksums. After extraction,
run the second check in the source archive root and build with the bundled
fonts and XeLaTeX.

~~~sh
sha256sum -c SHA256SUMS
python3 build.py --clean
~~~

See `README-BUILD.md` in the source archive for the build and page-review
commands.
