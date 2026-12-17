# V36 · Von Neumann Algebras and Modular Theory

ReadFlow R1 B-08 · 232 PDF pages · 2026-12-02

- [Reading PDF](V36-B08-ReadFlow-R1.pdf)
- [LaTeX source, paired PDF, and review records](V36-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

Chapters 426–437 follow Volume 35, which ends at Chapter 425. The chapter boundary was checked at commit `f8e67608b7a079adb017a6ada9ed1bb6607348e7`. [V35 edition](../../v35/b08-audited-2026-12-02/README.md)

The volume develops operator topologies, projection comparison, traces, standard forms, modular theory, crossed products, and the flow of weights. It proves the finite-factor trace theorem and the cyclic and separating vector form of Tomita–Takesaki. The 60 sections contain 81 worked examples and 96 exercises with solutions.

Independent mathematical reviewers signed the exact source and PDF, and the layout review covered all 232 pages. The PDF and LaTeX book inputs are the audited originals. The source ZIP includes the signed review records and public excerpts from the source intake. The bibliography links to author-hosted and publisher records.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. Extract the source ZIP and run the following with Python 3 and XeLaTeX.

```sh
python3 tools/verify_release.py
python3 tools/check_structure.py
python3 tools/build_book.py book/main.tex
```

The source ZIP contains the exact reviewed PDF at `pdf/V36-B08-ReadFlow-R1.pdf`. The review records are `records/b07-final-audit.md` and `records/b06-layout.md`.
