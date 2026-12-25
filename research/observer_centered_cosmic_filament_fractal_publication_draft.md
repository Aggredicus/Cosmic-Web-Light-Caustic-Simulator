# Radial Evolution of Effective Fractal Dimension in Observer-Centered Cosmic Filament Networks

**Status:** Research-ready manuscript draft / publication scaffold  
**Prepared by:** ChatGPT  
**Date:** 2026-04-15

---

## Abstract

We propose and formalize a shell-based framework for measuring how the effective fractal dimension and branching complexity of the cosmic filament network vary with comoving distance from Earth, using modern public spectroscopic survey catalogs. In an observer-centered redshift survey, concentric spherical shells naturally correspond to increasing lookback time. This makes it possible to estimate a radial profile of cosmic-web complexity, provided that survey masks, completeness, angular systematics, and tracer-selection effects are explicitly modeled. We define a practical program for estimating shell-wise geometric and topological descriptors of the cosmic web, including box-counting dimension, correlation dimension, branch-point density, filament length spectrum, and angular anisotropy diagnostics. We recommend using DESI DR1 large-scale-structure catalogs as the primary dataset because they include more than 18 million useful spectra and explicitly provide large-scale-structure and mock-catalog resources, with supplementary use of SDSS and 2MASS for lower-redshift and Zone-of-Avoidance-aware cross-checks. We do **not** claim a new measurement in this manuscript draft; rather, we provide a publication-ready methods paper and analysis plan that can be executed once the full catalogs are downloaded and processed.

---

## 1. Introduction

Modern redshift surveys reveal that galaxies occupy a connected cosmic web of filaments, nodes, walls, and voids rather than a spatially uniform Poisson field. SDSS popularized this picture at survey scale, and DESI now provides much larger spectroscopic resources for precision large-scale-structure work. SDSS educational and survey materials explicitly note that the survey maps reveal a web-like pattern of cosmic filaments, clusters, and voids. citeturn1view5turn2view2

Fractal and multifractal descriptions have long been used to characterize clustering and self-similarity in the cosmic web. Gaite's review emphasizes that cosmic-web geometry, hierarchical clustering, and halo descriptions can be understood within a fractal-geometric framework, while Einasto's 2025 review argues that pattern-sensitive statistics are needed because standard correlation measures alone do not fully capture web morphology. citeturn1view3turn2view4

The specific question addressed here is not whether the universe is globally fractal without a homogeneity scale, but whether an **effective, finite-scale filament complexity measure** varies with radius in an observer-centered catalog. Because increasing distance corresponds to increasing lookback time, a concentric-shell analysis is equivalent to a time-stratified morphology analysis, after selection effects are corrected.

---

## 2. Why this question is scientifically legitimate

A visual cross-section of a galaxy-and-quasar map centered on Earth can tempt one toward over-interpretation. Earth lies at the center only because the survey is observer-centered; missing wedges often arise from survey geometry or Galactic obscuration rather than physical absence. 2MASS documentation explicitly notes the challenge and scientific importance of the Milky Way's Zone of Avoidance, while DESI documentation emphasizes footprint boundaries, incompleteness, and angular systematic treatment in its large-scale-structure products. citeturn1view6turn1view2

Therefore, any claim that filament complexity changes with time must distinguish among at least four effects:

1. **Real structure growth** through nonlinear gravitational evolution.
2. **Tracer evolution** because different galaxy or quasar populations dominate at different redshifts.
3. **Selection-function evolution** due to magnitude limits and target selection.
4. **Angular masking and systematics** from footprint geometry, Galactic extinction, and fiber-assignment effects.

This makes the problem difficult but not ill-posed. DESI DR1 is especially suitable because it ships both large-scale-structure catalogs and mock catalogs, enabling proper null tests and covariance estimation. citeturn1view1turn1view2

---

## 3. Public datasets to use

### 3.1 Primary dataset: DESI DR1

DESI DR1 is currently the strongest public starting point for this project. The DR1 documentation states that it contains spectra for more than 18 million unique targets from May 2021 to June 2022, including more than 13 million galaxies and more than 1.5 million quasars in the main survey summary table. The release page also points directly to Large-Scale Structure catalogs and LSS mock catalogs. citeturn2view2turn1view1

Recommended DESI products:
- LSS catalogs for BGS, LRG, ELG, and QSO tracers
- corresponding random catalogs
- LSS mock catalogs
- angular systematics and completeness documentation

### 3.2 Secondary dataset: SDSS

SDSS remains important for lower-redshift continuity, historical comparison, and method validation. SDSS educational materials summarize that the survey measured distances to more than a million galaxies and quasars and showed large-scale web-like structure. citeturn1view5

### 3.3 Auxiliary dataset: 2MASS

2MASS is useful as a low-redshift, near-infrared complement that helps with the Zone of Avoidance. Its documentation states that one of its scientific objectives was an unprecedented census of galaxies behind the Milky Way plane. citeturn1view6

---

## 4. Research objective

We seek to estimate a radial effective complexity profile

\[
D_{\mathrm{eff}}(r)
\]

for the filamentary cosmic web and, optionally, an angularly resolved profile

\[
D_{\mathrm{eff}}(r,\theta,\phi),
\]

where:
- \(r\) is comoving radius from Earth,
- \(\theta,\phi\) are sky angles,
- and the profile is measured within concentric spherical shells corresponding to increasing lookback time.

We also define a companion branching-topology profile

\[
B(r),
\]

measured from the skeletonized filament graph.

The central scientific question is:

> After correcting for survey geometry and selection effects, does the effective fractal dimension or branching complexity of the observed cosmic web change systematically with lookback time?

---

## 5. Hypotheses

### Null hypothesis H0
After correction for mask, completeness, tracer selection, and smoothing scale, the shell-wise effective fractal dimension is statistically consistent with a stationary value over the analyzed radial range, within tracer-specific uncertainty.

### Alternative hypothesis H1
After correction, the shell-wise effective fractal dimension and/or branching complexity exhibits a statistically significant radial trend consistent with evolving nonlinear structure growth and/or tracer-dependent cosmic-web morphology.

---

## 6. Coordinate construction

For each object with right ascension \(\alpha\), declination \(\delta\), and redshift \(z\), define the comoving radial distance

\[
\chi(z)=c\int_0^z \frac{dz'}{H(z')}.
\]

Then convert to Cartesian coordinates:

\[
x = \chi \cos\delta \cos\alpha,
\quad
y = \chi \cos\delta \sin\alpha,
\quad
z = \chi \sin\delta.
\]

A shell is then

\[
r_i \le \chi < r_i+\Delta r.
\]

The shell thickness \(\Delta r\) must be chosen so that each shell contains sufficient objects after masking and weighting.

---

## 7. Filament extraction strategy

A single estimator is not enough. I recommend a multi-method skeletonization program:

### Method A: Smoothed density ridge extraction
1. Deposit galaxies onto a 3D grid using CIC or TSC assignment.
2. Apply completeness weighting.
3. Smooth with Gaussian kernel of scale \(\sigma\).
4. Identify ridges via Hessian eigenstructure or a ridge-finding algorithm.
5. Skeletonize the ridge set to obtain a filament graph.

### Method B: Delaunay / alpha-complex cosmic web reconstruction
1. Construct Delaunay tessellation of shell points.
2. Estimate local density and adjacency.
3. Build an alpha-complex or related simplicial representation.
4. Extract persistent filament backbones.

### Method C: MST-derived sanity check
1. Build a minimum spanning tree on shell points.
2. Prune short noisy branches and isolated leaves.
3. Use resulting graph as a topology-sensitive cross-check rather than the main physical estimator.

Using multiple estimators is crucial because measured fractal dimension can be method-sensitive.

---

## 8. Fractal and topology metrics

### 8.1 Box-counting dimension
For a binary filament mask \(S\) within a shell cross-section or volume, let \(N(\epsilon)\) be the number of boxes of size \(\epsilon\) needed to cover the set. Then

\[
D_B = -\frac{d\log N(\epsilon)}{d\log \epsilon}.
\]

In practice, estimate \(D_B\) as the slope over the scaling window where the log-log relationship is approximately linear.

### 8.2 Correlation dimension
For points or skeleton nodes, define the correlation sum

\[
C(\epsilon)=\frac{2}{N(N-1)}\sum_{i<j} \Theta(\epsilon-\|x_i-x_j\|).
\]

Then

\[
C(\epsilon) \propto \epsilon^{D_2},
\]

so \(D_2\) is the slope of \(\log C\) versus \(\log \epsilon\).

### 8.3 Radial mass-scaling dimension
For counts within radius \(R\),

\[
N(<R) \propto R^D.
\]

This is useful for diagnosing the approach to homogeneity but is less morphology-sensitive than skeleton-based measures.

### 8.4 Branching-topology metrics
Given filament graph \(G_r\) in shell \(r\), compute:
- branch-point density \(J(r)\)
- degree distribution \(P(k\mid r)\)
- total filament length per unit volume \(L(r)\)
- mean branch length \(\bar{\ell}(r)\)
- tortuosity \(\tau(r)\)
- persistence across smoothing scales \(\Pi(r)\)

These metrics capture branching complexity even where a single fractal dimension is too crude.

---

## 9. Shell-based analysis design

### 9.1 Concentric shells
Partition the survey into shells in comoving distance or redshift bins. Because the survey selection function changes with redshift, binning should be tracer-specific.

### 9.2 Cross-sections through shells
Your original idea asked for the variation in fractal dimension "along the cross section of a growing sphere originating from Earth." Operationally, that means:

1. Choose a shell.
2. Intersect it with one or more planes or narrow slabs.
3. Measure 2D skeleton geometry in that cross-section.
4. Repeat over shells.

A stronger design uses both:
- full 3D shell measurements, and
- repeated 2D slab measurements for interpretability and visual diagnostics.

### 9.3 Angular sectoring
Because footprint geometry is anisotropic, divide shells into angular sectors and compute:

\[
D_{\mathrm{eff}}(r,\Omega_j)
\]

for sectors \(\Omega_j\). This helps separate real radial evolution from angular incompleteness.

---

## 10. Corrections and controls

This section is the heart of the paper.

### 10.1 Random catalogs
For every shell and tracer, compare data against random catalogs with the same angular mask and radial selection function. This isolates morphology from mere footprint geometry.

### 10.2 Mock catalogs
DESI DR1 provides LSS mock catalogs; these should be used to estimate covariance and to determine whether any measured radial trend is consistent with \(\Lambda\)CDM expectations under realistic survey conditions. citeturn1view1turn1view2

### 10.3 Tracer stratification
Run the analysis separately on:
- BGS
- LRG
- ELG
- QSO

A pooled analysis should only be attempted after demonstrating that mixing tracers does not generate a spurious dimension trend.

### 10.4 Systematics modeling
DESI's documentation explicitly discusses fiber-assignment incompleteness and imaging systematics that can alter clustering amplitudes if not corrected. Those same issues can distort morphology metrics. citeturn1view2

### 10.5 Zone of Avoidance handling
Low-latitude masks should be treated explicitly. 2MASS can be used as a cross-check at low redshift where Galactic obscuration matters most. citeturn1view6

---

## 11. Statistical inference

For each shell \(r_i\), estimate
- \(D_B(r_i)\)
- \(D_2(r_i)\)
- \(J(r_i)\)
- \(L(r_i)\)
- \(\bar{\ell}(r_i)\)

Then fit a hierarchical model such as

\[
D_{\mathrm{eff}}(r_i,t,\sigma,\mathrm{tracer})
= \mu(r_i) + \alpha_t + \beta_\sigma + \gamma_{\mathrm{tracer}} + \epsilon_i,
\]

where:
- \(t\) indexes estimator type,
- \(\sigma\) indexes smoothing scale,
- tracer indexes galaxy sample,
- and \(\epsilon_i\) incorporates shell covariance estimated from mocks.

A simpler first-pass fit is

\[
D_{\mathrm{eff}}(r) = D_0 + D_1 r + D_2 r^2,
\]

with evidence for evolution assessed through posterior support for \(D_1\neq 0\) or \(D_2\neq 0\).

---

## 12. Expected outcomes

### Conservative expectation
After proper correction, much of the naive radial change seen in visualization images will weaken because survey depth and mask effects are strong confounders.

### Plausible physical expectation
At lower redshift and smaller comoving distance, the web may appear more sharply developed and topologically richer due to nonlinear growth. However, the sign and amplitude of this trend may depend strongly on tracer population and smoothing scale.

### Failure mode to avoid
A monotonic decline of apparent fractal dimension with radius can easily be produced by incompleteness, changing tracer bias, or visualization smoothing. No such trend should be interpreted physically without mocks and randoms.

---

## 13. What can and cannot be claimed now

### What can be claimed honestly
- The scientific question is valid.
- Public datasets exist to test it.
- DESI DR1 is an appropriate primary dataset because it includes LSS catalogs, mock catalogs, and documented systematics. citeturn2view2turn1view1turn1view2
- Fractal and pattern-sensitive descriptions of the cosmic web are well grounded in the literature. citeturn1view3turn2view4

### What cannot be claimed honestly in this draft
- A new measured value of the shell-wise fractal dimension.
- A detected time evolution in the filament branching hierarchy.
- Any contradiction of standard cosmology.

Those claims require full-catalog download, preprocessing, mask application, random catalogs, mock comparisons, and actual computation.

---

## 14. Minimal reproducible pipeline

### Inputs
- DESI DR1 LSS catalogs
- DESI DR1 random catalogs
- DESI DR1 mock catalogs
- optional SDSS and 2MASS comparison catalogs

### Pipeline
1. Download catalogs and metadata.
2. Select tracer and quality flags.
3. Convert redshift to comoving coordinates.
4. Apply survey mask and completeness weights.
5. Bin into radial shells.
6. Reconstruct density field per shell.
7. Extract filament skeletons at multiple smoothing scales.
8. Compute \(D_B\), \(D_2\), and graph metrics.
9. Run random-catalog null tests.
10. Run mock-catalog covariance tests.
11. Fit radial trend model.
12. Produce visualization panels and robustness tables.

### Recommended outputs
- radial profile plots of \(D_B(r)\) and \(D_2(r)\)
- branch-point density and length-spectrum plots
- angular anisotropy heat maps
- comparison of data vs random vs mock
- robustness against smoothing scale and tracer choice

---

## 15. Suggested paper structure for final submission

### Title options
1. **Radial Evolution of Effective Fractal Dimension in Observer-Centered Cosmic Filament Networks**
2. **Shell-Based Fractal and Topological Analysis of the Cosmic Web in DESI DR1**
3. **Do Cosmic Filament Complexity Measures Evolve with Lookback Time? A Shell-wise Analysis Framework**

### Section outline
1. Introduction
2. Data
3. Coordinate and shell construction
4. Filament extraction methodology
5. Fractal and topological estimators
6. Masks, randoms, mocks, and systematics
7. Results
8. Robustness tests
9. Discussion
10. Conclusions

---

## 16. Draft conclusion

A rigorous measurement of how the effective fractal dimension of the cosmic filament network varies with radius from Earth is feasible in principle and timely in practice. The key conceptual move is to reinterpret an observer-centered large-scale-structure map not as a statement of cosmic centrality, but as a shell-resolved morphology problem in comoving space. DESI DR1 now provides the public survey scale, tracer diversity, and mock-catalog infrastructure needed to attempt this seriously. The central methodological challenge is not the definition of fractal dimension itself, but the separation of real cosmic-web evolution from survey geometry, tracer bias, and incompleteness. A successful analysis should therefore report not a single scalar dimension, but a family of shell-wise geometric and topological complexity measures with explicit random- and mock-catalog controls.

At present, without full numerical execution on the public catalogs, the correct status of this manuscript is that of a research-ready methods paper rather than a discovery paper. The next step is straightforward: implement the shell pipeline on DESI DR1 LSS catalogs, propagate completeness and mask corrections, and test whether any residual radial trend in cosmic-web complexity remains once survey artifacts are removed.

---

## References

1. DESI Data Release 1 overview and public access documentation. citeturn2view2
2. DESI Early Data Release LSS catalog documentation. citeturn1view0
3. DESI Y1 / DR1 LSS catalog and systematics summary guide. citeturn1view2
4. SDSS survey educational overview describing web-like large-scale structure revealed by SDSS maps. citeturn1view5
5. 2MASS documentation on the Zone of Avoidance and extended-source science objectives. citeturn1view6
6. Gaite, J. *The Fractal Geometry of the Cosmic Web and its Formation* (2019). citeturn1view3
7. Einasto, J. *Fractal Properties of the Cosmic Web* (2025 review article). citeturn2view4

---

## Author's note

This file is intentionally honest about scope. I have written the publication scaffold and identified the public data and literature needed to carry it out, but I have **not** fabricated results that were not actually computed. To turn this into a true submission-grade discovery paper, the next stage is computational execution on the underlying catalogs.
