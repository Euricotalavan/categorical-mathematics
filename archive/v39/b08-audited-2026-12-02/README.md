# V39 · Bifurcation, Delay, and Functional Differential Equations

ReadFlow R1 B-08 · 195 PDF pages · 2026-12-02

- [Reading PDF](V39-B08-ReadFlow-R1.pdf)
- [LaTeX, paired PDF, and review records](V39-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

Chapter **462** follows Chapter **461** in the [published V38 archive](../../v38/b08-audited-2026-12-02/README.md), verified at commit `f050b7d5bdb21e89bb4d671f478cd948f4d1b9aa`. The V38 archive marks its numbering as provisional pending V37. V39 retains that status for Chapters 462–469.

The volume develops local and periodic bifurcations, history-space evolution for retarded delay equations, differential inclusions, and convex subgradient flows. The delay cases connect characteristic roots, nonlinear Hopf conditions, and long-time estimates. Its 68 sections include 75 worked examples and 72 exercises with solutions.

The independent mathematical audit covers the exact eight-chapter manuscript and reading PDF. The layout review covered all 195 pages and rechecked the three pages affected by the final mathematical revisions. The source ZIP preserves the audited book, template and paired PDF bytes. It includes the final mathematical and layout records. The bibliography links to the authors' and publishers' records.

## Verify and rebuild

With both files downloaded, run `sha256sum -c SHA256SUMS`. In the extracted source folder, use Python 3.10+ and XeLaTeX with the packages listed in the source README.

```sh
python3 tools/verify_release.py
python3 tools/build_book.py book/main.tex --output build/rebuild
```

The archived PDF is in `pdf/`. The independent signatures and layout evidence are in `records/b07-final-audit.md`, `records/b06-layout.md`, and `records/b07-layout-recheck.md`.
