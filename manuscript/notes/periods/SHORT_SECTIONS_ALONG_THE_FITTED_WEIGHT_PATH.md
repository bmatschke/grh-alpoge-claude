# The three section radii on the original fitted weight path

Let $Y$ be the good cover of [FCL1](FITTED_COMPONENT_CUSP_LATTICE.md#claim:FCL1) on an admissible interior layer, and $Z$ a component over $F'$. We use its actual integral readings and its Petersson norms at the embeddings of $F'$. The short-generator comparison on this member gives a uniform constant $C$ and, for an allowable weight $u$ of size $S(u)=\sum_{\tau,k}|u_{\tau,k}|$, a generating list of log radius at most $C(Z_0^3 S(u)+Z_0^5)$. Here $Z_0=fnL$, where $f$ is the number of CM labels on one side, $n=p+q$ the rank and $L$ the logarithmic field and level parameter. The same $C$ applies throughout the family on the core, flat-line, good-cover and short-theta hypotheses. [Short generators in the original lattice](SHORT_GENERATORS_AT_THE_FITTED_WEIGHT.md#claim:FSG5) · [Original comparison for a general allowable weight][gen]

<!--
% BEGIN FCW1
-->

<span id="claim:FCW1"></span>Let $d=f\binom n2$ be the flag dimension, $T>d$ the chosen target degree and $\kappa$ the size of the original weight. Write $w_j=k_{\rm can}+u_2+(d+j)u_1$ for $0\le j\le T$. On each original sized good member there are integral lists spanning the full component cusp space over $F'$ in **all** these weights. Their log Petersson radii are at most $P_*\kappa$ at every embedding. At $w_0$ a list has the sharper log radius $dP_*(\kappa/T+1)$. The thresholds are uniform in the component, the admissible layer and the degree $j$. [Original all-degree bound][path] · [Sharper initial radius][zero]

To check the hypotheses for the short generators, note first that the canonical weight has every adjacent gap at least $-2$, the gaps of $u_2-u_1$ are nonnegative, and the fitted $u_1$ has gaps at least $d+3$. Thus every adjacent gap of $w_j$ is at least $(d+j+1)(d+3)-2$. The rows are decreasing and the gap at the join exceeds $8fn+10$, since on these layers $n\ge100$, $f\ge8$ and $d=f\binom n2\ge9fn$. These are the dominance and middle-gap conditions in the short comparison. [Adjacent gaps on the path][gap]

The size bounds on the original family are
$$
 S(u_1),S(u_2)\le Z_0^2(\kappa/T+1),\qquad
 S(w_j)\le Z_0^2\kappa,\qquad Z_0^{12}\le P_* .
$$
Here $L\ge1$, $\log(fn)\le L$, $\log\kappa\le2L$ and $\kappa\ge1$. In particular $\log S(w_j)\le 2\log(fn)+2\log L+2L\le 6L$, within the $10L$ range of the generator comparison. For $w_0$ each entry of $k_{\rm can}$ has absolute value at most $n$, so $S(k_{\rm can})\le fn^2\le Z_0^2$. The triangle inequality in the displayed expression for $w_0$ now gives $S(w_0)\le (d+2)Z_0^2(\kappa/T+1)\le3dZ_0^2(\kappa/T+1)$. [The two different size bounds in the original family][size] · [Canonical weight and initial size][small]

With the first estimate for $S(w_j)$ in terms of $\kappa$, the generator bound is at most $2C Z_0^5\kappa$. With the last estimate for $S(w_0)$ it is at most $4C d Z_0^5(\kappa/T+1)$. Since $Z_0\ge L$, take a common threshold with $L\ge4C+1$. Then $4C Z_0^5\le Z_0^{12}\le P_*$, proving both bounds. Original integral generators span the rational space because the component lattice is full. One may select an $F'$-basis from each list with the same archimedean bounds when only a spanning list is required. The choice of a sublist never changes the coefficient lattice used to measure integrality. [Numerical absorption with the original majorant][absorb] · [Full lattice and span on the component][pathspan]

<!--
% END FCW1
-->

<!--
% BEGIN FCW2
-->

<span id="claim:FCW2"></span>At each original admissible interior member on the stated good-cover and size hypotheses, the short-section inputs of the finite-degree component determinant may consequently be taken with
$$
 J=dP_*(\kappa/T+1),\qquad \log\Lambda_d=\log\Lambda_T=P_*\kappa .
$$
Here $e^J,\Lambda_d,\Lambda_T$ are **upper bounds** for the radii of integral spanning lists in weights $w_0,w_d,w_T$. They are used together with the generating frame of the full integral $u_1$ lattice and its component Bergman bound. [The exact three uses in the component proof][use]

Indeed specialize FCW1 at $0,d,T$ on the already fixed $Z$. Independence of coordinate vectors in the section spaces and their original archimedean norms are preserved when one uses their readings in the fitted flag frame. Choosing a basis of the rational vector space from an integral spanning list uses only the nonvanishing of a minor and keeps each selected column in its original lattice. Hence each of the three lists meets exactly the field-span, integrality and metric conditions of the component calculation. The choices use the common family threshold in FCW1. One may use a splitting field for the geometric cut while keeping every selected column in the original coefficient lattice, as proved in [the cut calculation](CUT_SECTIONS_IN_THE_FULL_FITTED_LATTICE.md#claim:FCJ3). The two birational systems, adjoint comparison, degree and height of the component, and identification with the eventual period lattice have their own geometric hypotheses. [Conversion of the original field-spanning lists to the three bases][use] · [Component Chow determinant at its prescribed degree](../geometry/CHOW_DETERMINANT_AT_THE_TARGET_DEGREE.md)

<!--
% END FCW2
-->

[gen]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ShortGeneratorNormComparison.lean#L23-L37
[size]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/SizeBoundsForFamilyStatement.lean#L25-L26
[small]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/LatticeBasisPeterssonFirst.lean#L40-L80
[gap]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/LatticeBasisPeterssonSecond.lean#L41-L64
[absorb]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/LatticeBasisPeterssonFirst.lean#L87-L119
[zero]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ShortVectorsSpanCuspLattice.lean#L76-L115
[path]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ShortVectorWeightBound.lean#L79-L101
[pathspan]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ShortVectorWeightBound.lean#L85-L101
[use]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ExistsDegreeParametersBound.lean#L44-L70
