# Verification record

Paper: *A counterexample to the long-time existence of maximal slicings of asymptotically flat vacuum spacetimes*, version 1.0, 31 December 2026.

**Status.** The proof is complete at the level of a normal mathematics paper. It has been checked by AI models from two vendors. It has not been peer reviewed, and nothing has been formalised in Lean.

## Dependence on the companion paper

The construction of the vacuum region in Proposition 2.1 builds on *Naked singularities from smooth asymptotically flat vacuum initial data* ([repository](https://github.com/SRestia/smooth-vacuum-naked-singularity), [Zenodo](https://doi.org/10.5281/zenodo.25821021)), version 1.0. That preprint is not peer reviewed. If its construction of the interior region fails, the theorem here fails with it. The interface is Proposition 2.1. From the companion paper we use the two cylinders, the finite-truncation construction of an outer cap with an exactly Schwarzschild end, and the chain of small diamonds. Section 2 passes the outer cap to the same limit as the interior. Its construction at null infinity (Sections G.3–G.7) is not used.

## How it was checked

1. *Before writing.* GPT was asked to refute the plan. It found no fatal gap. It required, among other things, that the barriers stay inside the region that is known to embed in the maximal development, that area maximality of late leaves be proved globally and not only near the leaf, and that the outer cap of the companion paper be passed to the same limit as the interior. It also wrote out independent proofs of the time estimate (Section 6) and of the sweeping argument (Section 7).
2. *Drafting.* GPT drafted Sections 2 and 3 from the companion paper, with equation numbers. Claude wrote Sections 1 and 4–7 and reviewed all sections.
3. *Review of the complete text.* Two GPT readers, one for Sections 1 and 4–7 and one for Sections 2–3 against the companion paper. Both reports: accept after minor corrections (14 and 8 items). The most substantial items were the treatment of focal points in Lemma 4.2, and the order of choices: the strength of the source in Section 3.6 has to be prescribed block by block, independently of the lengths of the blocks. All items are included.
4. *Final reading.* GPT read the revised text once more. It found a further correction to the dependence of the constants in Lemma 5.2 and several smaller corrections to the parameter choices, the terminology and the description of the scope; all are included. No further gap was found in the deduction of Theorem 1.2 from the cited construction of the companion paper.

## Where to look first

1. Proposition 2.1: the outer cap and the two-sided collar are assembled from several places of the companion paper, and the collar has to have a relative width that does not depend on the frequencies or on the depth.
2. Lemma 3.1, the family $`P_\lambda`$: strictly positive mean curvature at every position and for every $`\lambda`$, with constants that are fixed before the $`C^0`$ accuracy of the vacuum metric.
3. Lemma 4.1: the area comparison uses only the values of the metrics; the lower surface may have null tangent planes.
4. Section 6.2: the trace estimate must not lose the factor $`W^{-1}`$, because no bound for the tilt $`W`$ uniform over the late leaves is assumed.

## Limits of the checks

- The analytic construction of the companion paper was not checked again here, only the places that are quoted.
- Two standard external results are quoted without proof: Bartnik's regularity theorem for variational maximal surfaces and the positive mass theorem.
- The 1981 article of Moncrief and Eardley was available to us only through its abstract and later quotations. The conjecture is used in the form given by Beig and Ó Murchadha.
- The prior-art search (arXiv, INSPIRE, Crossref, OpenAlex, Zenodo, GitHub, 31 December 2026) found no earlier counterexample or proof. Subscription-only and unindexed work may have been missed.
- All reviewers were AI models. Reviewers can miss the same error.
