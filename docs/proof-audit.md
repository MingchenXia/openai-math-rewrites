# Proof review

The audit compares the revised manuscripts with the second edition and with the pinned OpenAI Math sources. Each entry records which arguments were traced, what changed, and any dependencies that remain. A later readability revision restructured every manuscript and simplified several proofs without changing any result; the final paragraph of each entry describes it.

## 038 Fujita

All four argument files read. Reconstructed the lattice equality and exceptional-restriction case, normalized minimizer compactness on a fixed SNC resolution, threshold specialization, tangent variation and slice-growth inequalities with the order m → ∞ followed by l → ∞, rational polytope support, ideal-order minimum and strictness, and the two adjoint lifts.

Gave the threshold-ideal localization proof using the truncated monomial basis in the completed local ring, and verified explicitly why the adapted basis preserves the minimum. Uses log-resolution, threshold semicontinuity, and Kawamata–Viehweg as external results.

Readability revision. The two Kawamata–Viehweg liftings and the descent lemma are merged into one lifting lemma, and both applications were rechecked. The equality case of the ordinary-order gap uses the explicit exponents g(1 + n e_ℓ), so that on each chart of the exceptional divisor one generator is a monomial with all exponents g and threshold 1/g. The tangential perturbation gives the fibre parameters weight zero: it is a monomial valuation along a component of {x = y = 0} lying over y, and the first-variation formula becomes exact. Monomial valuations and strata are defined once, and the parameter-order table is removed. Results and external citations are unchanged. Checked Demailly–Kollár (2001) at source: Lemma 3.2 is the classical-topology semicontinuity used for closedness, and the proof of Theorem 3.1 is the generic-resolution stratification used for constructibility.

## 039 Nagata

All proof sections read. Checked the common incidence exceptional set and cyclic product, rational family of plane equations and frame transitions in the normal limit, square-case torsion and displacement argument, coefficient spaces and degree, theta multipliers and normalized convergence, collision ideal, irrational endpoint parameters, exact polygon slices and rounding, and final substitutions.

The earlier migration had corrupted the array subscript in the displayed limiting matrix. Restored the exact row and column indices; the surrounding proof had the correct sets. Checked the same delimiter pattern across the twelve pinned sources.

Readability revision. All parameters are fixed once in a standing-assumptions subsection, the nine-point cubic material is grouped in one section, and the introduction sketches the strategy. The normal-limit proof no longer checks frame transitions, the square case uses one degree computation, and the τ-uniform common chart is removed: the jets are taken at the origin of entire functions, so a chart for each fixed τ suffices. The exponent windows are given by one formula, and the identity for the size of the exponent set is now proved. The interpolation lemma and the limiting-matrix formula are unchanged. Checked Stacks Project Tag 0C1Z (Lemma 53.17.1): Pic(X)[n] ≅ (ℤ/n)^{2g} for n invertible, so the torsion of Pic⁰ of a curve is countable, as used in the square case.

## 039 Seshadri higher dimensions

All argument sections read. Checked lexicographic flag and division, finite positive exposing weights, row-product inclusion, compression, nodal branch degree via parametrization, lattice interval and order of three heights, fixed smaller interior, CRT jets, singular curve lengths, and upper volume bound.

Explained why the blow-up of the embedded curve is the strict transform via the Rees algebra map.

Readability revision. One least-term degeneration lemma with exposing weights now serves the flag, compression and node transfers. Openness of jet separation lets the test points avoid the coordinate axes, which replaces the torus-point asymptotics. The reshaping proof is split into planar and node lemmas, with the primitive direction fixed as (i, 8); the interval length 8T/(1+T) > 2 uses T = d²H ≥ 6. The very general locus is one countable union. The interpolation support is unchanged. Checked the cited Propositions 3.2 and 3.4 and Lemma 4.3 of the upstream surfaces preprint at the pinned commit.

## 039 Seshadri positive characteristic

All argument sections read. Checked the jet matrix over the truncated power-series ring, including distinctness of formal centers and passage from the nonempty rank locus to rational points. Checked the Hensel node also in characteristic two, the nonconsecutive compressed rows, all interpolation/positivity steps, and the geometric generic point.

Spelled out field base change of global sections and completed the nef boundary claim in the introduction.

Readability revision. Openness of the jet locus is stated once and used for both the formal transfer and the geometric generic tuple. The least-exponent lemma has a direct echelon proof, and the iterated reshaping is a separate corollary. The node parametrizations and the weighted-degree bound 1/A + 1/B ≤ 5d/6 are written out. The abstract no longer mentions Hasse derivatives, which the text does not use. The interpolation support and all checked constants are unchanged. Checked the cited Sections 2–4, Proposition 4.1 and Lemmas 5.1–5.2 of the upstream higher-dimensional preprint at the pinned commit.

## 039 Seshadri surfaces

All argument sections read. Checked nodal divisor from the very ample square on the blow-up, intersection on the transverse branches, finite weighted transfer, diagonal slice compression, triangle width and order, subgroup averaging, exact determinant range, principal parts, effective perturbation, and field descent.

Restored the pushforward explanation with the local exceptional order and normality. Standard algebraic geometry is used at the stated references.

Readability revision. The reduction to equal-multiplicity jet tests now comes first and isolates the existence of jet tests as a theorem; the field-descent corollary is stated in the introduction. The quadrilateral threshold is explicit (T = d²H), the two cases of the exponent bound merge into one Minkowski-sum step, and the slice compression is an explicit global biholomorphism with limits polynomial in the parameter. Results and cited references are unchanged.

## 058 bounded domains

All argument sections read. Checked finite-sheet root polynomial and the maximum argument, proper intrinsic metric, generic joint offset limits, independent supporting covectors, analytic-disc contraction and radial derivative, noncollapse, both directions of rescaled set convergence, normal families and bounded realization.

Made the line restriction in the zero-free Jacobian limit explicit. Verified the three actions, divisibility convention and zero-block convention against Vey, pp. 479–481. [Vey’s paper](https://www.numdam.org/item/10.24033/asens.1200.pdf)

Readability revision. Both peak-function properties now follow from the identity log|h_a| = Φ_a − Φ_a(p) − |q − p|², and the peak functions are normalized so that the conormal computation disappears. The support inequalities are derived on the model by rotation averaging, a quantitative inverse-function lemma serves both ball arguments, and the Kobayashi distance of a relatively compact subdomain replaces explicit disc chains. The sheet polynomial uses Riemann's extension theorem. The Vey statement, the divisibility and zero-block conventions, and the line restriction in the Hurwitz step are unchanged.

## 058 semialgebraic universal covers

Read the preparation, localization, window induction, quotient, group and compact-factor sections and the applications. Traced the box/accuracy order, full projective fibres versus a parametrizing open subset, actual incidence and local psh trace, compact inverse charts, deck stabilizers, fibrewise Albanese and polarization.

Made uniform seed membership at a moving center explicit before the matrix square root in the recentering ratio. The compact special abelianity and log abundance theorems are independent research inputs; their proofs are not part of this paper. Several cited analytic preparations remain a dependency audit rather than a reproof.

Readability revision. The introduction states Theorem A, a new Corollary B (Remmert reduction, Stein and quasi-projective criteria) and a five-step proof sketch, and names the external inputs once. The window, localization, incidence and cutoff proofs are split into stated steps. The duplicated tower lemma is removed; its unused Kobayashi-completeness claim is kept as a remark. The Remmert-reduction statement no longer depends on the chosen decomposition, because the fibres of the projection are exactly the maximal compact connected analytic subsets. Corrected the introduction, which attributed the finite-étale abelian-cover statement to the classification alone; it also needs Claudon–Höring–Kollár and log abundance. Compact special abelianity remains a cited research input. Checked at the pinned upstream commit: the special abelianity Theorem 1.1 (a connected smooth compact special Kähler manifold has virtually abelian fundamental group) covers both uses, on smooth connected very general core fibres and on the manifold itself when its core is a point; the log abundance Theorem 1.1 gives semiampleness of a nef K_Y for smooth projective Y, the premise used for Claudon–Höring–Kollár.

## 087 general Mahler

Reconstructed the projection normalization, Gaussian covariance and entropy bounds, the spectral threshold identity, the weighted commutator estimates and the strictness argument. Traced the quantitative inputs to the analytic interpolation, tail bounds, and width cases in the two scalar sections. Checked the distinction between a positive-length segment and a coincident endpoint in the equality argument.

Corrected three instances where earlier typesetting treated a variable or a defect functional as the exponential constant. Added the moment integrability step to the entropy–transport corollary. All ten finite arithmetic programs passed when run from fresh inputs. The programs verify the specified finite inequalities. The analytic estimates and the geometric-to-functional and entropy–transport implications have separate proofs or cited theorem inputs.

Readability revision. The introduction sketches the proof by ideas. The cone inequality and its equality case are stated as a theorem and proved explicitly with the main theorem. The normalization, log-Jacobian and linear-field proofs are split into lemmas, and a missing link from the appendix lemmas to the scalar input is added. Existence of the Santaló point now uses a uniform boundary estimate, and the covariance matrix equation is solved directly. Every decimal constant in the scalar and segment sections is unchanged, and `verification/` was not modified. Checked the entropy–transport corollary against the published Fradelizi–Gozlan–Zugmeyer chapter (High Dimensional Probability IX, 2023). Its Theorem 1.3 states ET_n(c) ⟺ IS_n(c) and credits Gozlan (IMRN 2022), whose paper supplies the direction IS ⇒ ET used here. The citation now names both sources and drops the "author manuscript" qualifier. The hypotheses (full-dimensional log-concave measures with essentially continuous densities) and the constant −n log(e·e²) = −3n match. Corollary 1.2 of the upstream symmetric Mahler preprint is the even functional inequality with constant 4ⁿ, as cited.

## 087 symmetric Mahler

All argument sections read. Checked the lens convexity and boundary distribution, homogeneous flux and d! normalization, minor mass and radial Fatou bounds, boundary ties, simplex maximizers and approximation, product-neighborhood deficit passage, common supporting witness, uniform endpoint comparison, three-ball criterion and Hanner recursion.

Wrote the support-function normalization and separation explicitly in the median step. The proof uses the finite-dimensional classification in Hansen and Lima, Corollary 7.4. [Hansen and Lima](https://doi.org/10.1007/BF02392457)

Readability revision. The lens map is univalent because Re F′ > 0 on the disc, and its image is identified with the region between the computed boundary graphs by a connected-component argument; this replaces the tangent-angle and argument-principle proof. The no-extra-ties lemma is now a real-variable argument using λ″ < 0 and two applications of Fubini's theorem. Polytope approximation is factored into one lemma, and the median step is written with the forced distances. Fixed an equation reference that pointed to the integral formula instead of the definition of the feasible union. External inputs are unchanged. Checked at source: Gross's §3.2 (arXiv:1905.00852v1) gives ψ(z) = −(8/π²) Σ z^{2k−1}/(2k−1)², and F(w) = iψ(iw); his boundary values and derivative agree with the lens lemma. The symmetric entropy–transport corollary (c = 4) now cites Gozlan (IMRN 2022) with Fradelizi–Gozlan–Zugmeyer, Theorem 1.3, which covers the symmetric case.

## 087 symmetric polar products

All proof sections read. Verified radial and angular derivatives, uniform endpoint bound and constants, fixed order of Moser choices, flow direction, radial pullback, strict monotonicity on common horizontal intervals, symplectic rescalings, nonsqueezing cylinder and volume consequences.

Fixed mismatched embedding symbol, stale step reference and broken capacity sentence. Compared the exact strict hypotheses and the closed-source convention of the optional packing corollary with the pinned upstream packing theorem. Its independent proof is outside these twelve manuscripts.

Readability revision. The holomorphic-ball proof is split into radial-model, regularized-maximum and Moser lemmas, and the slice estimate into tip and endpoint-integral lemmas. T and the inclusion of the lens in the disc are read off the defining series. The phase map is an embedding of the whole strip domain because its horizontal slices are convex, and the auxiliary parameter η is removed: the support bound h_K(p) < S_k uses τ < 1 directly. No results changed. Checked F(w) = iψ(iw) against Gross's §3.2 (arXiv:1905.00852v1). At the pinned upstream commit, Section 3 of the companion symmetric Mahler preprint is the lens section with the same half-width. The packing corollary matches the upstream ball-packing Theorem 1.1, whose balls B^{2n}(R) are closed and whose embeddings are defined on neighbourhoods with disjoint images.

## 091 logarithmic Brunn–Minkowski

All proof sections read. Compact moment construction, uniform coercivity and local ellipticity, adjoints and parity, cutoff powers and L² splitting, tensor trace invariance and symmetrization, joint Hilbert-space estimate, slab limits, Wulff and Lₚ deductions.

Clarified cutoff estimates. Replaced the density classification argument by convolution with uniform measure on a ball and outer dilations, valid for singular measures. Berman–Berndtsson Theorem 1.1, Klartag Proposition 2/Remark 1, Wang Corollary 2.3, Saroglou Theorem 3.1, and local elliptic regularity checked at source. The published books and papers are used as theorem inputs.

Readability revision. The corollaries are stated in the introduction with a proof sketch, and the standing notation is collected once. The gradient identity for the test fields follows from the commutator [∂_l, ∂_k*] = τ_kl. The density cutoff estimates are unified in one Caccioppoli inequality, and the density proof ends with "an even, centred affine function vanishes". The tensor normalization is an index-type invariance argument. Fixed a missing backslash that printed "qquad" in the L_p proof. Cited inputs are unchanged.

## 166 Erdős distinct distances

Checked the least-dimension reduction, the endpoint selection, the global and local evaluation parameters, and the sampling rank inequality. Read through the isolated-component interpolation, positive-characteristic multiplicity compression, common regular equations, degree and tangent constraints for evaluation flats, the two rich-motion counts, terminal-curve deletion, and rank propagation at common and separated scales. In particular, traced where strict exponent margins are required and where the proof instead uses regularity and curve lifting.

Made explicit why distinct retained neighbors supply distinct local flats. Checked the Guth–Katz incidence statement with its plane cap and k ≥ 3 threshold against the published theorem. Our review of the long scale and incidence arguments was a check of the manuscript’s proof. [Guth–Katz, Theorem 4.5](https://annals.math.princeton.edu/wp-content/uploads/annals-v181-n1-p02-p.pdf)

Readability revision. The introduction states the theorem first, explains why only a constant-factor loss is allowed, and sketches the four parts of the proof. The sparse-cones theorem is stated once. Five copies of the envelope rank-propagation argument and two copies of the separator-counting induction are now single lemmas, and two inline re-derivations cite the existing polar-curve and Sylvester-minor lemmas. The Guth–Katz input and all finite constants are unchanged.

## Reproducible checks

- All twelve LaTeX projects were built with pdfLaTeX and Biber, with resolved references and citations and zero errors from the house TeX checker.
- After the readability revision, all twelve projects were rebuilt from a clean directory with TeX Live 2023 and Biber 2.19, with no errors, no undefined or multiply defined references, and no overfull boxes. The style file is unchanged, no bibliography entries were removed, and the committed PDFs match fresh builds. The family 039 interpolation checks were rerun and pass.
- Bibliography links to OpenAI Math preprints are pinned to commit 3344da5, at which every cited theorem, lemma and section number in those preprints was checked.
- The ten general Mahler programs were run in a fresh directory with Python assertions enabled and SymPy 1.14.0. The archive contains the programs, their input hashes, and instructions.
- The interpolation implementation was checked on 132 finite-field jet examples and 90 horizontal-row examples. These are spot checks of the interpolation formulas.
- Where upstream Lean entries were available, the review compared the theorem statements and solution entry points. This review did not execute the upstream Lean checks.

The mathematical review follows the implications in the revised manuscripts and checks selected source statements where hypotheses matter. The cited results remain inputs. In particular, the abelianity and log abundance papers used by the semialgebraic universal-cover theorem and the separate packing theorem used by the optional symplectic corollary were not re-proved in this review. [Pinned OpenAI Math catalogue](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/CONTENTS.md)
