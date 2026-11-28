# The Petersson metric and the upper Bergman bound at the fitted weight

Fix a nonterminal layer $j$ of an admissible marked member. Its two signature ranks are $p=k+j-1$ and $q=m-j$, with $r=p+q$. Write $E$ for the CM field, $2f=[E:\mathbf Q]$, $F'$ for the coefficient field of the good cover $Y$, $M$ for its principal level and $L=L_x$ for the size parameter. Work on the good cover admitted for this very layer by [GRT103](GOOD_ROOT_TOWER_COMPARISONS.md#claim:GRT103). Its principal-level uniformization, unitary frame dictionary and level-volume comparison are the geometric inputs used below. The calculation concerns all upper-level cusp forms, including those varying along the fibres of a level transition.

## Restriction to a marked component

<!--
% BEGIN FPM1
-->

<span id="claim:FPM1"></span>Let $\mu$ be the invariant **probability** on the adelic quotient for the given level, $\Omega_Z$ the classes whose frames lie on the algebraic component $Z$, and $p_Z=\mu(\Omega_Z)$. At each embedding of $F'$, use the representative of its conjugate pair prescribed by the marked quadratic root. The Petersson norm used in the fitted arithmetic lattice is the norm for the conditional measure $d\mu_Z=\mathbf1_{\Omega_Z}d\mu/p_Z$ on components of positive mass. In particular, for the extension by zero $\widetilde s$ of a cusp form on $Z$,
$$
       \|\widetilde s\|_{\mathrm{Pet}}^2
           =p_Z\|s\|_{2,Z}^2,\qquad
       \|\widetilde s\|_\infty=\|s\|_{\infty,Z}.
$$
These equalities use the same pointwise line metric on both sides. [Petersson norms at the coefficient embeddings][norm] · [Mass identity for component-supported forms][mass]

Indeed the frame uniformization expresses $\Omega_Z$ as a union of whole analytic components. The holomorphic, transformation and cusp conditions hold on each analytic component separately, so extending there by zero gives a cusp form at the original level. On orthonormal frames the pointwise norm is the modulus of its scalar value, times the fixed Lie normalization of its weight. The factor is identical before and after extension. Integrating the squared norm over the disjoint union proves the formula. The same representative of the conjugate embedding is used for evaluations, scalar multiplication and the norm. Positive rank gives positive mass since a nonzero supported section in a positive definite Petersson space has positive squared norm. [Component union in the uniformization][components] · [Positive mass for positive rank][positive]

In particular a pointwise bound $H$ for a whole-level section yields $\|s|_Z\|_{2,Z}\le H$. A bound on its whole-level Petersson norm alone gives the direct restriction estimate with factor $p_Z^{-1/2}$. For the converse use of the mass identity, namely exporting a whole-level pointwise inequality to a component-supported cusp form, the factor in the *squared* inequality is $p_Z\le1$. This direction is needed in FPM3.

<!--
% END FPM1
-->

## Evaluation in the charts of the upper level

<!--
% BEGIN FPM2
-->

<span id="claim:FPM2"></span>Let $u$ be a nonincreasing fitted row, $S=\sum_{\tau,i}|u_{\tau i}|$, and put $w=2[E:\mathbf Q]S+1$. For the scalar sections on the flag this bounds the sum of the spreads of the model weights, since each spread is at most twice the sum of the absolute entries, with the prescribed permutations of the embeddings and rows. On the given cover, for every cusp form $s$ of this weight at a good embedding, one has
$$
       \|s\|_\infty^2 \le C\,\|s\|_{\mathrm{Pet}}^2 .
$$
If $\log\max(1,S)\le20L$, then $1\le C\le \exp(4000(frL)^3)$ at the original family threshold. The argument uses the level of $s$ in all three factors of $C$. [Weight comparison on the good cover][parameters] · [Probability and fundamental-domain volumes][unfold]

Write $D=f\binom r2$, $\Delta=|\operatorname{disc}E|$, and $d_H$ for the positive integer in the original quadratic host. Set
$$
 \epsilon=\min\!\left(1,\frac{\pi}{2M\sqrt{d_H}(fw+2)\log2}\right),
 \qquad \rho=\frac1{200r^3(w+f)},\qquad
 A=\left(1+\frac{2(2fr)^2\Delta}{\epsilon}\right)^{2fr^2}.
$$
For a nonzero bounded cusp form choose a frame where its pointwise norm exceeds half the supremum and orthonormalize it. The norm is unchanged by this change of frame. In the level lattice the majorant at this frame has sum at least $\epsilon$ on every nonzero vector. For a nonisotropic vector the product of the absolute values of its integral Hermitian self-pairing over the real places is at least one. Each is bounded by that place's positive majorant. For an isotropic vector the integral transvection gives a periodic holomorphic function along its complex flow. If the period is $m_0$, its normalization satisfies $m_0 k_0=2M\sqrt{d_H}$. Cuspidality kills its constant term. On the strip of depth $t=(2k_0\epsilon)^{-1}$ available if all the majorants were smaller than $\epsilon$, the weight factor costs at most $2^{w/2}$. The periodic Schwarz bound gives a factor $\exp(-2\pi t/m_0)$. In the coordinate $\exp(2\pi i z/m_0)$ the function vanishes at zero, and the maximum modulus principle applies after division by that coordinate. Since $2\pi t/m_0\ge(fw+2)\log2$, even after the half-supremum factor the ratio is at most $2^{1+w/2-(fw+2)}<1$. This contradicts evaluation at the chosen frame. [The principal-level transvections][level] · [Collar inequality for a cusp form][collar]

The flag ball of radius $\rho$ has complex dimension $D$. The holomorphic submean inequality costs its reciprocal Euclidean volume $D!/(\pi\rho^2)^D$. On this ball the weight potential and the invariant volume density together cost at most $\exp(1/20+1/10)<2$. Passing from the half-supremum frame costs a further factor four for squared norms. At most $A$ arithmetic translates need be counted when integrating the ball over a fundamental set. To see the count, take $r$ independent vectors of the level lattice whose squared majorants are at most $B=(2fr)^4\Delta^2/(4\epsilon)$, by lattice transference for the dual majorant. A returning translate takes each of these vectors into the ball of squared radius $4B$, since $r^2\rho\le1/100$ bounds the distortion there by four. Distinct lattice vectors are separated by $\sqrt{\epsilon}$ in the real majorant space of dimension $2fr$. Packing bounds the number of ordered choices by $(1+2\sqrt{4B/\epsilon})^{2fr^2}=A$. An $E$-linear translate is determined by these $r$ independent images. [Chart submean and density][chart] · [Lattice basis and return count][return]

To convert this chart integral to the global probability, sum the nonnegative integrals on the fundamental sets of all adelic components. Their sum is the squared global Petersson norm times the total fundamental-set volume in the chosen invariant measures. For the original self-dual lattice and these measures the level-volume bound is
$$
 V=(15M)^{2fr^2}
      \bigl(3(2f)^2r^4\operatorname{rd}(E)^2\bigr)^{6fr^2}.
$$
Here the principal-level index is bounded by counting matrices modulo $M$, and the remaining factors are the compact volume and genus-mass majorants. This step uses the original unitary volume comparison in its given normalization. Thus one can take $C=8D!A V/(\pi\rho^2)^D$. The fundamental sets and their relative masses may differ between connected components. Positivity lets one retain a single chart integral in the bound by their sum. [Level-volume majorant][volume] · [Conversion of one fundamental-set integral][unfold]

For the size calculation put $L'=25L/2$. The host bounds give $\log(fr)\le L'$, $\log M\le30L'$, $\log\Delta\le4fL'$, $\log d_H\le4L'$. The bound $\log [E:\mathbf Q]\le3L$ and the hypothesis on $S$ give $\log w\le25L$, including $S=0$. Then $\log(1/\epsilon)\le\log(3fwM\sqrt{d_H})\le 2\log2+35L'$. Using $D!\le D^D$ and $\rho^{-1}\le400r^3fw$, the logarithm of the chart factor is at most $3\log2+14fr^2L'$. Expanding $A$ and $V$ gives respectively at most $(90fr^2+8f^2r^2)L'$ and $130fr^2L'$. Their sum is at most $250 f^2r^2 L'\le4000(frL)^3$. None of these constants involves the mass of $Z$. [Three-factor logarithmic bound][logs] · [Original weight and field range][parameters] The Roadmap computes the same local chart loss in B8.25d. Brox keeps a different upper bound for the total level volume. Here the displayed $V$ and its logarithmic estimate are taken with the original measure normalization. [Roadmap chart comparison][road] · [Brox’s volume factor][brox]

<!--
% END FPM2
-->

## Rank and multiplication at the fitted weight

<!--
% BEGIN FPM3
-->

<span id="claim:FPM3"></span>On the same good member, $u_1$ satisfies $\log\max(1,\sum_{\tau,i}|(u_1)_{\tau i}|)\le7L$ on the original range. With $Z_0=frL$, one may use $\beta=\exp(4000Z_0^3)$ for the component evaluation bound required by the fitted section estimate. At a sufficiently late common threshold $\log\beta\le P_*$, since $P_*\ge Z_0^{12}$ and $Z_0$ tends to infinity. At every coefficient embedding and every positive-rank component,
$$
  \dim_{F'}\bigl(F'\Lambda_{u_1,Z}\bigr)\le\beta,\qquad
  \|ab\|_{2,Z}\le\sqrt{\beta}\,\|a\|_{2,Z}\|b\|_{2,Z}
$$
for $a$ of weight $u_1$ and $b$ of any compatible cusp weight with the prescribed row metric. [Size of the actual fitted row][fit] · [Upper Bergman input to the degree estimate][consume]

For a section on $Z$, apply FPM2 to its zero extension in FPM1. Its squared value is bounded by $Cp_Z\|a\|_{2,Z}^2\le \beta\|a\|_{2,Z}^2$. This proves the upper bound for the squared norm of evaluation, even when $p_Z$ is small. It applies to all holomorphic cusp sections used in the component Bergman supremum. For a section originally given on the whole level, keep exactly its analytic components over $Z$ before applying the argument. The norm for any conjugate embedding is computed at its prescribed representative. [Restriction in the Bergman supremum][comp_eval]

For the rank bound start with any finite $F'$-linearly independent family from the integral cusp lattice. Scalar extension to $\mathbf C$ preserves independence. Its frame evaluations remain linearly independent as complex sections by the good-cover uniformization and the base change of sections. Equivalently one can evaluate an independent rational family at geometric frames and obtain an invertible matrix of values because evaluation separates the rational sections after scalar extension. Orthonormalize the complex span, obtaining $a_1,\ldots,a_v$. In a unitary trivialization of the line the supremum over unit vectors in this span of $|a(y)|^2$ is $\sum_{i=1}^v |a_i(y)|^2$, by Cauchy–Schwarz with equality. Integrating over the conditional probability gives $v\le\beta$. This argument bounds every finite independent family and also covers rank zero. For multiplication the pointwise Hermitian line norm of $ab$ is the product of the pointwise norms, since the row exponents and Lie exponents add. Apply the evaluation bound to $a$, multiply by $|b(y)|^2$ and integrate. Thus the upper Bergman and rank bounds use the very same metric in which the fitted columns must be short. Constructing the integral columns and proving their spanning property are separate steps. [Faithful reading of the algebraic sections and rank comparison][rank] · [Product in the component metric][product]

<!--
% END FPM3
-->

[norm]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Foundations/IsProbabilityMeasureMuPart.lean#L785-L800
[mass]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ComponentsPeterssonOrthogonalAndMasses.lean#L111-L125
[positive]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ComponentRanksDegreesAddWithMasses.lean#L167-L177
[components]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/FockModels/TamagawaPeterssonLambdaSqNonneg.lean#L371-L411
[level]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsSelfDualDataTransvectionPrincipalLevelStatement.lean#L9-L12
[collar]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/ReciprocityTheory/ReductiveGroups/ArithmeticGeometry/FundamentalDomains/MaxBoundPf.lean#L213-L255
[chart]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/SubMeanValueFlagChartInvariantMeasure.lean#L94-L162
[return]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/CardGroupElementsChartReturnLe.lean#L155-L208
[unfold]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/FockModels/TamagawaPeterssonLambdaSqNonneg.lean#L79-L114
[volume]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/WeilBound/RepresentationTheoryGL/TubeMeasures/DisjointTubes/MassLev2.lean#L9-L14
[logs]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/WeilBound/RepresentationTheoryGL/TubeMeasures/DisjointTubes/ConstantSupremum/SupremumConstantLogBound.lean#L28-L96
[parameters]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/IntegralCuspSlopePowerBound.lean#L100-L146
[rank]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/CuspFormRankLeBergmanBoundGoodCover.lean#L153-L188
[product]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/PeterssonNormMulLeSqrtBergmanMulComponent.lean#L79-L120
[fit]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/HilbertSamuelBergmanFrameBound.lean#L112-L141
[consume]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ExistsDegreeParametersBound.lean#L35-L49
[comp_eval]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/FockModels/TamagawaPeterssonLambdaSqNonneg.lean#L412-L446
[road]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L50342-L50354
[brox]: https://github.com/JoseBrox/GRH_distillation/blob/cb86f1ca250903bd5930a3d2116c74344691e883/paper/shared/geometry-bergman-continuation-upper.tex#L31-L64
