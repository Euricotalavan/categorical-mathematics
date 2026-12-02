# V34 · Scattering, Continuous Spectrum, and Resonances

ReadFlow R1 B-08 · 229 PDF pages · 2026-12-02

- [Reading PDF](V34-B08-ReadFlow-R1.pdf)
- [LaTeX source, paired PDF, and review records](V34-B08-ReadFlow-R1-Source.zip)
- [SHA-256 checksums](SHA256SUMS)

Chapters 402–413 follow the published V33 edition, which ends at Chapter 401. The chapter boundary was checked against `main` at `248395e10064328694905419f8af583f59d56edc`. [V33 edition](../../v33/b08-audited-2026-12-02/README.md)

The volume covers continuous spectrum, wave operators, one-dimensional scattering and resonances, local time expansions, and concrete multichannel models. Its 50 sections contain 77 worked examples and 64 exercises with solutions. General many-body results and higher-dimensional extensions are cited with their scope and hypotheses.

The fixed manuscript and its paired PDF passed independent whole-volume mathematical review. The final review rechecked all three repairs, and the page checks covered all changed pages and verified the unchanged page bodies against the earlier inspection. The source archive includes the reviewed manuscript, unchanged paired PDF, build dependencies, and review evidence. Two internal intake documents remain in the private handoff. The final mathematical audit records those inputs by checksum.

## Verify and rebuild

Run `sha256sum -c SHA256SUMS` alongside both downloads. Extract the source ZIP and run these commands with Python 3.10 or later and XeLaTeX.

```sh
python3 v34-work/verify_release.py
cd v34-work/book
python3 build-v34.py --entry volume --clean
```

The rebuilt PDF is `v34-work/book/.build/volume/entry.pdf` relative to the extracted root. The signed review is `v34-work/records/b07-audit.md`. The exact reviewed PDF is inside the archive under `v34-deliverables/`.
