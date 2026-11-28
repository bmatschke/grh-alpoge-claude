# The even-order sign at a varying resonant prime

Let $N=\operatorname{lcm}(2^{h+2},f)qd$ be the original host modulus. Fix an exponent $2\le e<t$ and an odd coefficient prime $\ell$ outside the fixed exceptional set with $\ell-1\mid 2e$. We work sufficiently far along the original window that $2t+1<q,d$. In particular $\ell\ge5$, $\ell\nmid N$, and $\ell$ does not divide the host degree, which divides $2^{h+2}o$. Let $\theta$ be a host character of even order and parity $(-1)^e$. It may be trivial on both moving inertia groups.

## Two elements for the ordinary construction

<!--
% BEGIN RCW1
-->

<span id="claim:RCW1"></span>For this character the Case II field of RTF1 supplies both a separating element on the full cyclotomic kernel and a local element at which the residual representation and its cyclotomic twist have disjoint spectra. The existence of both elements depends only on the order and conductor conditions above. [Choice of the original field][tower] · [Original residual marking][elts] · [Local intertwiner test][inter]

Indeed $\theta_P=\theta$ and $\kappa=1$ in RMD1. The image of $\theta$ is cyclic of even order, so choose a unit modulo its conductor with value $-1$. Prescribe that unit on the conductor and the identity on $\mu_{\ell^\infty}$. These prescriptions are compatible since $\ell\nmid N$. In the notation of RTF1 prescribe also $(\phi,\eta,\eta')=(-1,1,1)$ at the three fresh quadratic conductors. All of these choices can be made in the product of the local cyclotomic unit groups. The resulting Galois element fixes $L=FK$ because $\bar\Psi=\phi$ and $\eta=\eta'=1$ there. Write $z$ for its $\bar\xi$-value. We can multiply it by a unit supported at two with coordinate $5^{2^b}$, where $b=v_2(\operatorname{cond}\theta_2)$. This unit fixes the specified characters and has $\xi$-value of order $2^{n-2-b}\ge16$ for the Case II modulus $2^n$ of RMD1. If $z^2=1$, the product therefore has $z^2\ne1$. The four residual entries at the resulting element are $-z,-1,z,1$. The sign can thus come from the fixed conductor or from the dyadic character even when both moving signs are trivial. [Field and full cyclotomic mark](RANK_FOUR_CASE_TWO_FIELDS.md#claim:RTF2)

For the local element, choose inertia at $\ell$ with Teichmüller value generating $\mathbf F_\ell^\times$ and take its square. Its value under $\omega$ has order $(\ell-1)/2>1$ and its value under $\omega^e$ is one. All the finite characters $\theta,\xi,\phi,\eta,\eta'$ are unramified at $\ell$. Thus this square fixes $L$ and has residual diagonal $(1,1,1,1)$, whereas its cyclotomic twist has one different eigenvalue of multiplicity four. Passing to a further Galois extension of $\ell$-power degree inside the fitted tower only requires taking an $\ell$-power of the element. The two residual spectra are still disjoint, since the order of $\omega$ is prime to $\ell$. The resultant argument of OCS4 works also for a residual matrix with a nontrivial unipotent part. The separate fourth-power test on Frobenius for the two ordinary refinements follows from RTF2 with precisely the same dyadic modulus. [Fourth-power test at the two seed places][fourth] · [Twisted Hom group](ORDINARY_CURVE_SPECTRA.md#claim:OCS4)

<!--
% END RCW1
-->

## Specializing the three-line ordinary argument

<!--
% BEGIN RCW2
-->

<span id="claim:RCW2"></span>For every even-order $\theta$ above, the weight-zero algebra of the marked rank-four problem is finite over the coefficient DVR, there is no allowed characteristic-zero point of full span on a separated diagonal block, and each absolutely irreducible characteristic-zero point has weak cuspidal attachment on the fixed imaginary quadratic field of UTC2. Here we invoke the transfer, local compatibility and adjoint theorems with the normalizations used in the Case II ordinary argument. [Original three arithmetic inputs to the length inequality][orbit] · [Original tower for Case II][tower]

To check the specialization, the marked set $T$ of RMD2 is just $\{\ell\}$ since $\theta$ has order prime to $\ell$. RMD2 supplies the marked Frobenius and the denominator units for the flag, while RMD3 kills all six cross-block residual classes with these local conditions. The two target entries of character $\Psi^{-1}$ are unchanged. Over $F$ the quadratic field cut out by $\bar\Psi$ is $Fk_0/F$, split at the places over two and $\ell$, and unramified at all finite places by RTF1. At the two $\ell$-adic places of the real quadratic field, RTF2 gives the finite-character separation for the two different ordinary stabilizations. Hence the mixed-weight lift of RHS1–3, the induced lattice and two flags of RHS4–5 and the two local refinements of OHR1–2 apply. The induction uses an element of the full cyclotomic kernel that interchanges the two embeddings of the real quadratic seed. RCW1 supplies it for every character here, since its value under $\phi$ is $-1$. [Marked data and vanishing](RANK_FOUR_MARKED_DATUM.md#claim:RMD3) · [The two induced flags](RANK_FOUR_HILBERT_SEED.md#claim:RHS5)

Apply these constructions to a full-span point, or to the nonsplit companion of RBC2 for a separated block of full span. The degree and the number of auxiliary primes can be chosen afresh for each point. ODT1–4 first absorb their ramification and then supply the two strict dimension inequalities of OCC5. The separating element persists on the full cyclotomic kernel after the auxiliary extensions of $\ell$-power degree, by raising it to their degree. RCW1 verifies the local twisted Hom test. The remaining curve criteria use the same high-order dyadic inertia and the ordinary weight separation of the Case II presentation. Thus the three lines of OTP3 have the component chains of OCC5 and the one-block estimate of OCH5. The three lines share the same auxiliary Hecke system by OAS4. OHG5 propagates its ideal along each chain, OTS3 identifies its specialization on the Hilbert seed, and OSE3 gives regularity there. OTP6 consequently puts the chosen point on the ordinary Hecke support. None of these steps requires counting the fitted fields. [Propagation on the three lines](ORDINARY_TOWER_PROPAGATION.md#claim:OTP6) · [Ordinary comparison at the seed](ORDINARY_TANGENT_AT_THE_SEED.md#claim:OSE3)

In equal characteristic, the restricted inertia weights are constant, so the radical containment of OTP4 makes the Galois polynomials constant on the tower subgroup. OFC2 excludes the full-span point and the full block of the companion. OFC1 and OFC3 give integral finiteness for the whole weight-zero algebra. In characteristic zero OAP2 supplies the good polynomials of the companion, and OFC4 excludes its two block determinants with exponents two apart. For an irreducible point RAS1 applies to the field of the induction by the separating element of RCW1. The cyclic descent of OQD2–3 gives the desired attachment on any quadratic destination for which the irreducibility test holds, hence on the field of UTC2. Its coefficient embedding is the one used to evaluate the original point. [Integral finiteness and the two determinants](ORDINARY_FINITE_COEFFICIENTS.md#claim:OFC4) · [Cyclic descent](ORDINARY_QUADRATIC_DESCENT.md#claim:OQD3) · [The common quadratic destination](RESONANT_UNIFORM_TRACE_COUNT.md#claim:UTC2)

<!--
% END RCW2
-->

## The original strict length

<!--
% BEGIN RCW3
-->

<span id="claim:RCW3"></span>Write $L_{\ell,e,\theta}$ for the length over $O$ of the character strict group with coefficient $\Psi^{-1}$ and $e_O$ for the absolute ramification index of $O$. For the entire even-order part of the nonexceptional resonant window we have
$$
 \frac{L_{\ell,e,\theta}}{e_O}\log\ell
       \ \le\ C_\chi\,\ell^{132}N^{65}(e+1)^9 .
$$
Indeed RCW2 gives all three arithmetic hypotheses in UTC4. RAS2 puts the allowed tangent in the finite local conditions and RAS3–4 apply on the single field of UTC2. RSL3 embeds the strict module into the torsion-valued dual of the cotangent quotient and RIM4 bounds its length by twice the trace valuation summed over the allowed rational orbits. Upon division by $e_O$ every uniformizer valuation becomes $v_\ell$. Enlarging $O$ for $\xi$ multiplies both the strict length and $e_O$ by the relative ramification index, so the bound holds over the original character ring. UTC4 now counts those traces on the original host. In particular this estimate also covers the even-order characters at small dyadic conductor. [Original orbit inequality][orbit] · [Fixed-field trace product](RESONANT_UNIFORM_TRACE_COUNT.md#claim:UTC4) · [Coefficient extension](RANK_FOUR_MARKED_DATUM.md#claim:RMD1)

<!--
% END RCW3
-->
[tower]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/ExistsTameTowerOkTwo.lean#L22-L59
[elts]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FrobeniusFields/Elts2.lean#L19-L52
[inter]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/ProjectiveLineFlags/ContinuousLinearClosed.lean#L97-L111
[fourth]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FrobeniusFields/ExistsDecompositionElementAtLXiPowFourNeOne.lean#L82-L121
[orbit]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/GaloisRepIneqOfAllIrreducibleNonvanishing.lean#L141-L186
