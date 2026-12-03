# V49 B-07 independent mathematical review

**Review date** 2026-12-03, Asia/Taipei  
**Review role** Sole independent mathematical reviewer for the B-07 gate  
**Scope** Volume 49, Chapters 555–566, B single-Work workflow

## Fixed evidence

- The first read used the 20-file immutable B05 r2 snapshot with manifest SHA-256 `df483fdf49f9280f664526ff3639bfc04388c00ac0a4967313e37811c78de108`. Chapters were read in order, including proofs, worked examples, and exercise solutions, before consulting the lead's repair ledger.
- The final repaired source is the 20-file set in `B07-final-source.sha256`, manifest SHA-256 `fe15dfa2dc20854225f09d63446db1acbb2c50f4f784718409d6e2ca0d4608b0`. All 20 listed digests were independently recomputed and matched.
- The reviewed final PDF is `.build/B06-release/volume49.pdf`, with 196 physical pages, 910771 bytes, and SHA-256 `56aa42cead5b0d5bd4b8f54c5f46d618efb69df4bf0c69c3b52b4a63f39464aa`. I independently verified the PDF digest and the three-pass XeLaTeX receipt against all 20 manifest entries. The receipt reports zero hard diagnostics and zero overfull boxes.

## Mathematical findings by chapter

| Chapter | Checked mathematics | Repair disposition |
| --- | --- | --- |
| 555 | The data domain for Hadamard well-posedness, target factorization through the data, closed range and least-squares attainability, Picard coefficients, the Volterra singular system, and stable scalar targets. | M01–M02 resolved. Local continuity now uses a defined inverse on a declared data set. The unattainable constant Volterra datum is treated as a failure of continuous extension. |
| 556 | Exact uniqueness versus local stability, separation by linear tests, the weak boundary identity, the Fourier argument and its dimension hypothesis, the derivative lower bound, global monotonicity, and atomic moment inversion. | No repair required. |
| 557 | The inverse modulus and compact-prior argument, deterministic midpoint lower bounds, weighted interpolation, algebraic and logarithmic rates, finite observation ambiguity, and the sharp two-mode certificate. | M03 resolved. Norms in the omitted-mode example now use a nonnegative amplitude. |
| 558 | General bounded Hilbert-space Tikhonov, coercivity and the gain bound, singular-coordinate filters, residual limits, reference and feature penalties, and the limiting-fit dichotomy. | M04 resolved. The limit of the visible residual sum is distinguished from the total residual floor. |
| 559 | Strictness and endpoints of the residual curve, full Morozov rule including the zero return, weak-to-strong convergence, interval and model-budget estimates, leave-one-out, GCV and examples. | M05 resolved. The scalar spectral measure and its kernel atom are introduced before their use. |
| 560 | Spectral source ball, separate a priori and discrepancy rate assumptions, the noise/bias lower bounds, saturation, operator perturbation identity and projection consistency. | No repair required. |
| 561 | Harmonic flux moments and invisible sources, the disk singular system, deterministic aliasing, fixed-frequency and open-band far fields, and terminal heat transfers and their rates. | M06–M08 resolved. Three observation models are introduced. Real and complex moment ranges are explicit. The heat measurement names its forward transfer and allows missing modes. |
| 562 | Bar resistance, the finite-observation obstruction, primitive differentiation and its lower bound, internal division, positivity comparison, adjoint sensitivities, forced response and layer inversion. | No repair required. |
| 563 | Quotient trace space, weak current map and energy identity, ellipticity and derivative bounds, the bilinear complex Fourier identity, radial instability, and exact layered-disk retrieval. | M09–M12 resolved. The weak identity states uniform positivity, the Fourier inversion step states its hypotheses, the radial formula includes the full disk while the exponential consequence requires a smaller disk, and the layered example refers to angular modes. |
| 564 | Outgoing Green kernel and forward uniqueness in the declared small-contrast class, Born formulas and their error, angular aperture identifiability, real-valued kernels, obstacle comparison, and the grid error budget. | M13–M14 resolved. The derivative's domain and the exact source/material normalization are explicit. |
| 565 | Gram-coordinate transformation, spectral filtering, Landweber response and residual strictness, augmentation and feature penalties, the direct operator perturbation bound, and inner-solve certification. | M15–M16 resolved. The descent direction and the norm of the iterate difference are explicit. A certified lower bound can be used in the eigenvalue estimate. |
| 566 | Chord-to-Abel map, compactness and the exact range criterion, exact cell-integral matrix, uniform grid approximation, coupled convergence, restricted data, and the non-range example. | No repair required. |

The sixteen corrected mathematical blocks and surrounding uses were re-read after the initial sweep. I also independently re-read the four final presentation changes P01–P04. Chapters 560 and 561 received local breaks before the final two exercises. The shorter statements in Chapters 564 and 565 preserve the measurable selection, the Born error budget and the distinction between residual and model sensitivity. The block inventory has 100 proof blocks, 124 worked examples and 101 exercises paired with 101 solutions. Structural inspection found no duplicate chapter-text labels or missing `ref`, `eqref` or `pageref` targets. The four responsibility tables contain 111 rows. Their 155 explicitly named loci resolve to the chapter source. Prose locators identify named sections, comparison records or earlier source anchors.

An independent standard-library computation reproduced the two-cell reconstruction table, all four mesh-refinement rows, the intermediate vectors for $N=4$, and the unequal-cell residual floor (0.02058195). It also reproduced the Landweber residuals at steps 28 and 29 (0.06075913 and 0.05892476), confirming the stated threshold crossing. The Abel convergence argument was checked independently of the numerical illustration.

## Matching PDF checks

The final PDF contains all 12 chapter destinations and 101 exercise and solution pairs in source order. The table of contents agrees with the destinations. Chapters 555–566 begin on physical pages 8, 23, 38, 52, 67, 80, 92, 108, 126, 141, 157 and 174. The extracted text of every page matches the final-layout second pass byte for byte.

I visually checked the cover, contents and selected mathematical pages during the review. In the final-layout second pass I inspected physical pages 91, 107, 147–148 and 165–166, then independently rerendered those six pages from the exact final PDF and verified identical rasters. Pages 91 and 107 contain both closing exercise and solution pairs. The Chapter 565 example ends intact on page 165. An inline formula in Chapter 564 continues from page 147 onto page 148 with its symbols intact. This minor page break leaves the formula and paragraph readable.

## Source and scope limits

The statements rely on the identified public text and on proofs given within the volume. The commercial Kirsch, Engl–Hanke–Neubauer, and Colton–Kress editions remain catalogue or preview records where full text was unavailable. The approved Q01 catalogue is visible and its reader requires borrower access. The coverage records therefore retain the unavailable scan as unverified. Q02's bibliographic identity was confirmed independently and the linked Auburn author copy supplies the article evidence. The linearized and layered-disk EIT arguments are kept within their precise models. Acoustic material reconstruction uses the bounded-contrast and measured-band hypotheses stated in the text. The Abel capstone is a straight-chord radial model with the declared weighted physical geometry. These boundaries leave no mathematical release blocker in the delivered scope.

**B-07 independent mathematical disposition — PASS.** Chapters 555–566 pass for the precise source and PDF pair above. All sixteen mathematical repairs were confirmed, the four presentation adjustments were rechecked, and no mathematical release blocker remains.


## B-08 handoff

Use the paired final source and PDF identified above, together with `B07-repairs.diff`, `B07-repair-ledger.md`, `B06-presentation.md`, and the retained build evidence. Verify each digest and preserve the chapter boundaries and source-access status when assembling the authorized release. A substantive change in the approved source returns the affected dependencies to B-07 review.
