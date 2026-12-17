# V47 · Calculus of Variations and Convex Analysis

ReadFlow R1 B-08 · 178 PDF pages · 2026-12-02

- [Reading PDF](V47-B08-ReadFlow-R1.pdf)
- [LaTeX, paired PDF, and public review records](V47-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

The twelve chapters cover direct methods, weak compactness, lower
semicontinuity, convex conjugacy and duality, subdifferentials, first
and second variations, weak regularity, relaxation, quasiconvexity, and a
complete nonlinear variational model. The book includes 65 worked examples
and 134 exercises with full solutions.

Chapters 535–546 follow [the published Volume 46 endpoint at Chapter 534](https://github.com/Euricotalavan/categorical-mathematics/blob/114085f1332d9cae44c4af09f4bf437d58bf4d2e/archive/v46/b08-audited-2026-12-02/README.md).
[Volume 45 ends at Chapter 526](https://github.com/Euricotalavan/categorical-mathematics/blob/9a87792bb5a5ba7844f31636af444b35f990b439/archive/v45/b08-audited-2026-12-02/README.md), and Volume 46 covers Chapters 527–534.
The archived review records retain the numbering status recorded during review.

The paired source and PDF passed independent mathematical review. The
layout review covered the full book and the pages affected by subsequent
corrections. The public archive contains the audited LaTeX and PDF and the
coverage and review records. Coverage of the full Dacorogna, Fonseca–Leoni,
and Evans monographs remains open. The book uses five public texts and
contains complete proofs for the selected models.

## Verify and rebuild

Run the first command alongside the downloads. Extract the source archive
and run both commands again inside its root directory to check the
archived files and rebuild the book.

~~~sh
sha256sum -c SHA256SUMS
python3 build.py --clean
~~~

The build and font requirements are in the archive's README-BUILD.md.
An independent rebuild matched all page text, raster images, page labels,
links, and bookmarks. The PDF trailer identifier can vary.
