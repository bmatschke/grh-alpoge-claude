# From a tower attachment to the fixed imaginary quadratic field

The Hilbert modular seed starts on a field assembled with the moving primes. The trace count uses one imaginary quadratic field for the entire window. We explain why the original solvable descent permits that change of field. Only a weak attachment is needed here: at almost every finite place the normalized Satake polynomial must give the Frobenius polynomial of the specified representation. Local–global compatibility for the resulting polarized cuspidal representation then gives the local data used in RAS6–7. [Counting on one field](RANK_FOUR_AUTOMORPHIC_SUPPORT.md#claim:RAS6)

## Keeping irreducibility on a common quadratic extension

<!--
% BEGIN OQD1
-->

<span id="claim:OQD1"></span>Let $r$ be an $n$-dimensional characteristic-zero representation of $G_{\mathbf Q}$. Let $K_0,K_*$ be imaginary quadratic fields on each of which the restriction is absolutely irreducible. There is an imaginary quadratic field $K_b$ split at $\ell$ such that the restrictions to $K_0K_b$ and $K_*K_b$ are both absolutely irreducible. The original choice allows a list of $4n^2+1$ independent candidates to serve any one representation. [Original auxiliary field family and count][third]

Here is the count. For any irreducible $s:H\to\operatorname{GL}_n$ over an algebraically closed field of characteristic zero there are at most $n^2$ distinct characters $\delta$ with $s\simeq s\otimes\delta$. Each contributes a nonzero eigenline to conjugation on $\operatorname{End}(s)$; eigenvectors for distinct group characters are linearly independent. For an index-two subgroup $H_0=\ker\delta$, reducibility of $s|_{H_0}$ forces such a self-twist. Indeed the sum of all simple $H_0$-submodules is nonzero and $H$-stable, so the restriction is semisimple. Frobenius reciprocity and the decomposition of the permutation representation give
$$
 \dim \operatorname{End}_{H_0}(s)
    =\dim\operatorname{End}_H(s)+\dim\operatorname{Hom}_H(s,s\otimes\delta).
$$
A reducible semisimple restriction has endomorphism dimension greater than one. The same formula proves the converse when $\delta$ is nontrivial on $H$.

Take distinct primes $p\equiv-1\bmod 8\ell$ away from the two discriminants and form $\mathbf Q(\sqrt{-p})$. They split at $\ell$, and their quadratic characters are distinct by their ramification. At most two rational quadratic characters can have a given restriction to $G_{K_0}$, since the kernel of restriction has order two. At most $2n^2$ candidates therefore give a self-twist on $G_{K_0}$, and at most $2n^2$ on $G_{K_*}$. One of $4n^2+1$ candidates avoids both lists. For the rank-four application this is 65 candidates. The bridge field may depend on the point; the destination $K_*$ is prescribed. [Original quadratic restriction argument][third] · [Roadmap, change of imaginary quadratic field][acrossroad]

<!--
% END OQD1
-->

## Descent with the specified Galois representation

<!--
% BEGIN OQD2
-->

<span id="claim:OQD2"></span>Consider a cyclic step of prime degree $M/D$ in an abelian CM tower over $\mathbf Q$ with $D$ CM. Suppose $r$ extends to $G_{\mathbf Q}$ with the rank-four similitude $\nu$ of the marked datum. Fix the coefficient embedding $\iota$. Assume $r|_{G_M}$ absolutely irreducible and weakly attached to a regular algebraic cuspidal $\pi_M$. Then $r|_{G_D}$ has a weak regular algebraic cuspidal attachment for the same $\iota$. The two published inputs are cyclic base change and descent for $\operatorname{GL}_4$, including its character-twist fibres, and Galois attachment for regular algebraic polarized cuspidal representations of a CM field. [Arthur–Clozel, Chapter 3][ac] · [Published polarized attachment and normalization](SPHERICAL_GALOIS_ATTACHMENT.md#claim:GSPH1) · [Original solvable descent][down]

At conjugate good places of $M$ the normalized Satake polynomials agree, since $r$ extends across the cyclic step. Strong multiplicity one makes $\pi_M$ invariant. Cyclic descent gives a cuspidal $\pi_D$ with that base change. Its infinitesimal characters are inherited from the embeddings upstairs, hence are regular algebraic. To apply the Galois attachment theorem downstairs we must supply the polarization. At a good place write the geometric Frobenius roots as $q^{3/2}\beta$. The pairing on $r$ identifies this multiset with its inverse times $\nu(\mathrm{Frob}^{\rm geom})$, and the rational origin of $r$ gives the same multiset at the conjugate place. Thus the conjugate Satake multiset of $\pi_M$ is its dual times $q^{-3}\iota\nu(\mathrm{Frob}^{\rm geom})$. The scalar is the norm pullback of a Hecke character of $D^+$: $\nu$ is a cyclotomic power times a finite rational character and $q^{-3}$ is a norm power. Consequently $\pi_D^c$ and the corresponding twist of $\pi_D^\vee$ have the same cuspidal base change. Their difference is a character of $\operatorname{Gal}(M/D)$. Extend it to $\operatorname{Gal}(M/D^+)$ trivial on complex conjugation. This is possible because that group is abelian and splits as the product of the kernel and the group generated by complex conjugation. Via reciprocity the extension restricts by norm to the required discrepancy on $D$. We may adjust the polarizing character on $D^+$ by the quadratic character of $D/D^+$, whose norm pullback to $D$ is trivial, to arrange the required positive sign in rank four at every real place. The signs were uniform since the tower is abelian over $\mathbf Q$ and the original multiplier comes from $\mathbf Q$. Strong multiplicity one now gives a polarization on $\pi_D$. [Polarization in the source descent][pol] · [Cyclic descent in the comparison manuscript][polroad]

Let $R_D$ be the semisimple Galois representation of $\pi_D$. Compatibility and the cyclic Satake rule at good places identify $R_D|_{G_M}$ with $r|_{G_M}$ by Chebotarev and Brauer–Nesbitt. Here semisimplicity of the restriction follows by normality and finite index, or directly from irreducibility of its semisimplification. Schur's lemma puts $\operatorname{Hom}_{G_M}(R_D,r)$ on one line. The action on that line factors through $\operatorname{Gal}(M/D)$ and every nonzero intertwiner on it is invertible. Twisting $\pi_D$ by the corresponding finite character, matched by reciprocity in the same Frobenius convention, gives exactly $r|_{G_D}$. This last identification keeps track of the choice among cuspidal descents. [Original descent to the given representation][down] · [Comparison on the intertwining line][polroad]

<!--
% END OQD2
-->

## The destination for the moving Case II family

<!--
% BEGIN OQD3
-->

<span id="claim:OQD3"></span>Fix the initial imaginary quadratic field $K_0$ of the constructed tower. Let $L/K_0$ be its final abelian CM extension, and suppose the arithmetic Hecke specialization gives a weak attachment of the irreducible rational point on $L$ after undoing its prescribed character twist. Suppose $r|_{G_L}$ is absolutely irreducible. Then $r|_{G_{K_0}}$ admits a weak regular algebraic cuspidal attachment by successive applications of OQD2. Every intermediate restriction contains $G_L$ and is absolutely irreducible. The same holds for $r|_{G_{K_*}}$ at any prescribed imaginary quadratic $K_*$ where the restriction is irreducible.

For the last assertion choose $K_b$ by OQD1. Base change from $K_0$ to $K_0K_b$ stays cuspidal: a failure of cuspidality would give a quadratic self-twist whose good polynomials give the same self-twist of $r|_{G_{K_0}}$, impossible by irreducibility on $G_{K_0K_b}$. This base change is weakly attached to the restricted representation by the power rule at good places. Descend to $K_b$ by OQD2, base change to $K_bK_*$ with the same argument, and descend to $K_*$ by OQD2. For an already equal pair of fields the corresponding pass can be omitted. All four comparisons use the original $\iota$ of the upstairs attachment. [Original transfer between quadratic fields][third] · [Descent along the tower][down] · [Comparison with B6.49][acrossroad]

In the Case II application the irreducibility condition on the final tower can be checked before descending. The initial field of RTF1 is abelian over $\mathbf Q$. Its separated marking $t$ fixes $L_{\rm init}(\mu_{\ell^\infty})$ by RTF2. Passing to a fitted $\ell$-power enlargement only requires replacing this element by an $\ell$-power, which preserves its four distinct prime-to-$\ell$ residual eigenvalues. On $G_L$ the four residual character restrictions are therefore distinct. If a rational absolutely irreducible $r$ became reducible on this normal subgroup, its restriction would be semisimple. A lift of the simple-spectrum marking prevents repeated constituents. The abelian quotient would permute the resulting two or four constituents transitively, giving a nontrivial character self-twist through the quotient as in OCS1. The character can be taken quadratic, so on a coset where it is $-1$ every trace would vanish. For a representative $g$ of that coset evaluate at $gt^j$ for $0\le j<4$ (with $t$ the powered marking). Reduction gives four sums $\sum_i\bar d_i(g)\bar d_i(t)^j$. The Vandermonde determinant is nonzero and all four coefficients $\bar d_i(g)$ are units, a contradiction. This is also the argument on the fixed $K_*$ in RAS6 using its own separating element. Thus for that family the arithmetic datum still needed for this descent is the Hecke attachment upstairs at the promoted point. [Cyclotomic marking](RANK_FOUR_CASE_TWO_FIELDS.md#claim:RTF2) · [Original irreducibility on restriction][res] · [Counting field](RANK_FOUR_AUTOMORPHIC_SUPPORT.md#claim:RAS6)

<!--
% END OQD3
-->
## Consequence for the three moving signs

<!--
% BEGIN OQD4
-->

<span id="claim:OQD4"></span>Fix a character and a finite set of exceptional odd primes as in RAS5. Work with the host, marked presentation and three nontrivial signs on the moving quadratic inertia groups specified in RAS5. Use the published ordinary and local–global results in OBC1–4, OHR1–2, OTS3 and OSE2–3, with their given normalization. For every twist $e\ge2$ in this branch the three hypotheses of the rank-four length estimate hold, and the strict length, normalized as in RAS5, has a bound polynomial in $Ne$ at the fixed primes. Here $N$ is the original host level. The degree of the auxiliary cyclotomic layer may vary with the point. [Original inequality taking these hypotheses as inputs][orbit] · [The estimate on one host](RANK_FOUR_AUTOMORPHIC_SUPPORT.md#claim:RAS5)

Indeed apply the construction separately to an allowed full-span point and to the nonsplit companion of an allowed full-block point, for both coefficient characteristics. The fitted layer exists by ODT4. In OCC5 the three polynomial lines of OTP3 join the residual points. The irreducible curves on them satisfy the spectral and tangent estimates OCS1–4 and OCH5. OBC1–4 establish the local and transfer inputs at the classical detection points. OAS1–4 realize the auxiliary primes for the whole finite family and match the relations before diamond augmentation. With these inputs, OHG5 carries the ideal through all the required smaller primes; OHR1–2 give the rank-two ordinary refinements and away inertia for the Hilbert seed. OTS3 puts its corrected attachment on both original Hecke modules, OSE3 proves regularity at the seed, and OTP5–6 take that support back to the chosen valuation point. [Common auxiliary system](ORDINARY_COMMON_AUXILIARY_SYSTEM.md#claim:OAS4) · [Seed support](ORDINARY_TWISTS_AT_THE_SEED.md#claim:OTS3) · [Seed regularity](ORDINARY_TANGENT_AT_THE_SEED.md#claim:OSE3) In equal characteristic the ordinary inertia weights are constant at the chosen point. The radical containment in OTP4 therefore makes the characteristic-polynomial coefficients constant on the tower subgroup. OFC2–3 give the first hypothesis, finiteness over the coefficient DVR of the entire weight-zero algebra. In characteristic zero, OAP1–2 give the normalized good polynomials at the companion. The two block determinant exponents differ by exactly two, contradicting the strict pure-root inequality of OFC4. This gives the second hypothesis, exclusion of a full block. Finally OAP2 and OQD3 bring an irreducible point to the single field of RAS6. This gives the third hypothesis, the weak cuspidal attachment for the specified rational representation. [End of the original propagation][acrossroad] · [Irreducible component comparison](ORDINARY_TOWER_PROPAGATION.md#claim:OTP6)

At that fixed field the tangent and trace estimates RAS4 and RAS7 apply. The intersection inequality RIM4 bounds the negative cotangent length by twice the sum of separating trace valuations, and RSL3 bounds the strict Selmer length by that cotangent length. The good split prime, the count of eigensystems and the trace product in RAS7 depend only on the original level and twist in the stated polynomial bound. This is where the descent to a single field removes the varying auxiliary degree from the estimate. The restriction to $e\ge2$, and to the indicated signs and exceptional primes, is part of this conclusion. [Integral intersection](RANK_FOUR_INTERSECTION_MULTIPLICITY.md#claim:RIM4) · [Fixed-field trace count](RANK_FOUR_AUTOMORPHIC_SUPPORT.md#claim:RAS7)

<!--
% END OQD4
-->

[third]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/AutomorphyLifting/QuadraticCharpolySplitting/QuadFamSplit.lean#L135-L190
[acrossroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40409-L40423
[down]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/AutomorphyDescentSolvableCMToImaginaryQuadraticA.lean#L14-L42
[pol]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/AutomorphicForms/BcPolar.lean#L29-L59
[polroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L37186-L37196
[res]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/ProjectiveLineFlags/TraceOfCp.lean#L17-L74
[ac]: https://doi.org/10.1515/9781400882403
[orbit]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/GaloisRepIneqOfAllIrreducibleNonvanishing.lean#L141-L186
