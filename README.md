# A counterexample to the long-time existence of maximal slicings of asymptotically flat vacuum spacetimes

**Status:** complete proof with a verification record. Reviewed by AI models from two vendors, not peer reviewed. No Lean formalization. The proof uses the interior vacuum construction and the outer-cap construction of our companion preprint [*Naked singularities from smooth asymptotically flat vacuum initial data*](https://github.com/SRestia/smooth-vacuum-naked-singularity), which is not peer reviewed either.

> [Project difficulty · v2](https://github.com/SRestia/ai-for-math-research/blob/main/docs/scoring-v2.md)　 6-medium ── **115.3** ── 6-high　 ·　 Near the 114 boundary · filed under **6-high** (Claude 113.1, GPT 117.5)

Moncrief and Eardley ([1981](https://doi.org/10.1007/BF00764275)) conjectured that asymptotically flat vacuum initial data with vanishing mean curvature can always be evolved in the maximal slicing gauge up to arbitrarily large values of the time at infinity, whether or not singularities form. In this gauge every time slice has zero mean curvature and the lapse tends to 1 at spatial infinity. The paper gives a counterexample.

**Theorem.** There are $`C^\infty`$, complete, one-ended vacuum data $`(h,K)`$ on $`\mathbb R^3`$ with $`\mathop{\mathrm{tr}}\nolimits  K=0`$ and a number $`\tau_{\ast}\lt \infty`$ such that every maximal slicing with these initial data has length at most $`\tau_{\ast}`$. Outside a compact set the data are induced on a hypersurface of a Schwarzschild spacetime of mass $`m\gt 0`$, with $`h=(1+\frac{m}{2\rho})^4\delta+O_\infty(\rho^{-4})`$ and $`K=O_\infty(\rho^{-3})`$.

The slicing may cover only a part of the maximal globally hyperbolic development, and no uniform control of the leaves is assumed.

**Previously known and scope:**
- *The conjecture.* We use the statement given by Beig and Ó Murchadha ([gr-qc/9706046](https://arxiv.org/abs/gr-qc/9706046), Section 1); the problem is also listed by [Bartnik (1989)](https://maths.anu.edu.au/files/CMAProcVol19-Bartnik.pdf) and [Coley (arXiv:1710.02105)](https://arxiv.org/abs/1710.02105). We had access to the abstract of the 1981 article and to later quotations from it, not to its full text. The data in the theorem are smooth and asymptotically flat to all orders, so the answer does not depend on the regularity or decay one has in mind.
- *Maximal slices and singularities.* Eardley and Smarr ([1979](https://doi.org/10.1103/PhysRevD.19.2239)) observed for dust collapse that maximal slices need not avoid a singularity that is not hidden.
- *New here:* a complete maximal Cauchy surface in a vacuum region that contains a timelike chain approaching a singularity, although the vacuum metric is close to the reference metric only in $`C^0`$; a time estimate for maximal slicings from the positive mass theorem and radial traces; and a sweeping argument that excludes maximal slices bending around the singularity.
- *Not covered:* the result is about single data sets. It does not address generic data, the maximal length of the slicing, how it breaks down, or the cosmological (constant mean curvature) version of the conjecture.

[Zenodo (DOI 10.5281/zenodo.25822113)](https://doi.org/10.5281/zenodo.25822113) · [Paper (PDF)](paper/maximal-slicing-counterexample.pdf) · [Manuscript (Markdown, by section)](manuscript/) · [Verification record](verification/README.md)

## Outline

1. **The vacuum region (§2).** From the companion paper we take a smooth vacuum metric around a singular point (the tip), close in $`C^0`$ to a spherically symmetric Einstein–massless Vlasov solution, with an exactly Schwarzschild exterior.
2. **Reference graphs (§3).** Ordinary differential equations give a complete maximal graph $`S_{\ast}`$ of the reference metric that passes below the tip, and a family of graphs $`P_\lambda`$ with small positive mean curvature that run into the tip as $`\lambda\to0`$.
3. **A barrier argument in $`C^0`$ (§4).** An area-maximising surface for the vacuum metric cannot touch a strict barrier of the reference metric. The proof is a flux comparison and does not use derivatives of the vacuum metric.
4. **The initial surface (§5).** Area maximisation between two barriers gives a smooth complete maximal surface $`S_0`$ in the vacuum region. Its data are the data of the theorem.
5. **Time at infinity (§6).** On every leaf, a conformal change and the positive mass theorem bound $`\int(|\nabla N|^2+N^2|K|^2)`$ by $`16\pi m`$. Radial traces then show that a leaf of large $`\tau`$ has passed a fixed distant sphere.
6. **Sweeping (§7).** Such a leaf would lie to the future of all $`P_\lambda`$, and so to the future of a chain of small causal diamonds that accumulates at the tip. The chain would have a common future event, which its geometry excludes.

## What has and has not been checked

See [verification/README.md](verification/README.md). A first GPT reader tried to refute the plan of the proof and found no fatal gap; its corrections went into the text. The complete paper was then reviewed by Claude and, in two parts that together cover all sections, by GPT. Both GPT reports were "accept after minor corrections", and all corrections are included here. The weakest places are listed in the verification record. The analytic construction of the companion paper was not reviewed again.

Reviews by AI models do not replace peer review. Independent checking is welcome.

## Contributors

| | Contribution |
|---|---|
| **Shuo Zhang** (author, [ORCID 0009-0001-3612-7703](https://orcid.org/0009-0001-3612-7703)) | Selected the problem, designed the research process and its acceptance standards, and made the strategic decisions |
| **Claude** (Anthropic; Opus 5.6) | Design of the proof (the sweeping argument, the exact Schwarzschild end, the Dirichlet construction); §§1 and 4–7; integration, review and release |
| **GPT** (OpenAI; GPT-6.3 Astra) | Earlier conditional reductions, including the time estimate of §6, the reference maximal graph and the area argument with $`C^0`$ barriers; first drafts of §§2–3; prior-art search; independent review |

## How to cite

Shuo Zhang, *A counterexample to the long-time existence of maximal slicings of asymptotically flat vacuum spacetimes*, preprint, version 1.0, Zenodo, 2026. [doi:10.5281/zenodo.25822113](https://doi.org/10.5281/zenodo.25822113) (all versions: [doi:10.5281/zenodo.25822112](https://doi.org/10.5281/zenodo.25822112)).

## Building the PDF

`paper/build.py` typesets the sections in `manuscript/` with pandoc and XeLaTeX.

    python paper/build.py
