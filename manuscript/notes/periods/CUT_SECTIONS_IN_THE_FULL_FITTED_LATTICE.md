# Cutting the fitted component with short sections in three weights

Fix a smooth characteristic-zero component of dimension $d\ge1$ over the cover field $F'$, with the two birational fitted systems of [GRT116](GOOD_ROOT_TOWER_COMPARISONS.md#claim:GRT116). Write $u_1,u_2$ for the weights, $\mathcal L_u$ for a weight line, and $k_{\rm can}$ for the canonical weight. At degree $j$ the full cusp space $V_j$ has weight $w_j=k_{\rm can}+u_2+(d+j)u_1$. Let $T>d$ be the target index. The determinant at degree $T$ uses short integral spanning lists in $V_0,V_d,V_T$. Here we give the restriction and division argument explaining exactly where these three *full* spaces enter. The argument is over $F'$ and its extensions. The coefficient lattice and archimedean norm on each list are those of the marked component.

## Residues of the full degree-zero space

<!--
% BEGIN FCJ1
-->

<span id="claim:FCJ1"></span>On the marked toroidal model of [FCL4](FITTED_COMPONENT_CUSP_LATTICE.md#claim:FCL4), use its two-sided adjoint description in degree zero and its compatible inclusions at higher degrees. Principalise the two base ideals on a common smooth model $\pi:\widehat Z\to X$. Let $B_1,B_2$ be their fixed effective divisors, $b_i$ their canonical sections, and $L_i=\pi^*\mathcal L_{u_i}(-B_i)$ their moving lines. A general cut by $d$ sections of $L_1$ consists of $\Delta$ reduced points $C$ away from both fixed divisors, where $\Delta$ is the degree of the birational image. Evaluation of $V_0$ at these points maps onto the sum of their fibres after a splitting extension. [Original degree-zero residue map][res] · [Simultaneous filtration at a good cut][flat]

Indeed the moving systems are basepoint free and birational, so each $L_i$ is nef and big. The open where the first map is an isomorphism onto its image and both fixed divisors are absent contains a dense open. The image of its closed complement has dimension at most $d-1$. A general complementary linear space misses that image and meets the smooth part transversely. Thus the $d$ cuts form a regular sequence at the points, and their Koszul complex is exact away from them as well.

Set $H=\pi^*\mathcal L_{u_2+d u_1}$ and $M=K_{\widehat Z}\otimes H$. Use the nefness and bigness of $H$ from the weight hypotheses on this component. Set $A_j=H^0(\widehat Z,M\otimes L_1^j)$. The comparison of adjoint and cusp sections sends $A_j$ into $V_j$ by multiplication by $b_1^j$, and identifies $A_0=V_0$. On a smooth toroidal model the same equality follows if the full cusp system consists exactly of sections of the canonical extension vanishing on the entire reduced boundary. Then $\mathcal L_{k_{\rm can}}=K_X(\partial X)$ identifies removal of that boundary with the adjoint line. The generic scalar identification used for birationality in GRT116 alone gives only the forward map. A proper birational modification between smooth models preserves its space of adjoint sections because pullback of a regular top form is regular, and a top form regular upstairs is regular at each codimension-one point downstairs and therefore extends. Tensoring with a line pulled back from $X$ preserves this equality. The fixed factors in degree $j$ account for the use of an inclusion there. The original symbol calculation uses the equality in degree zero. [Original use of degree-zero equality][symbol] · [Adjoint and cusp weights on the marked chart](GOOD_ROOT_TOWER_COMPARISONS.md#claim:GRT116)

Twist the Koszul resolution of $C$ by $K_{\widehat Z}\otimes L_2\otimes L_1^d$. Its term in exterior degree $p$ is a sum of copies of $K_{\widehat Z}\otimes L_2\otimes L_1^{d-p}$. For $1\le p\le d$ the twist of the canonical line is nef and big. Kawamata–Viehweg vanishing kills its higher cohomology, so the restriction of global sections to $C$ is onto. Multiplication by $b_2 b_1^d$ sends these sections into $A_0$ and is invertible at all the cut points. Thus the full $V_0$ surjects there. A spanning list over $F'$ still spans after extension. Selecting $\Delta$ members with a nonzero evaluation minor over the splitting field selects members of the original list, with their original norms. [Selection of degree-zero columns][cols]

<!--
% END FCJ1
-->

## The last nonzero block of jets

<!--
% BEGIN FCJ2
-->

<span id="claim:FCJ2"></span>Use the identification above to write products in the full spaces $V_j$. Let $\ell_1,\ldots,\ell_d$ denote the moving cutting sections, and $\tilde\ell_i=b_1\ell_i$ their original cusp readings. Put $m=T-d$, let $I$ be the ideal of the cut and define
$$
 W=\sum_{|\alpha|=m}\tilde\ell^\alpha V_d\ \subset V_T,\qquad
 U_a=\{f\in b_1^T A_T+W : \operatorname{ord}_C f\ge a\}.
$$
Here the order condition is membership in $I^a$ in local line frames at every point of $C$. Then $U_m=W$, so its basis may be selected from products of the *full* short degree-$d$ list. This equality places no spanning condition on high-order jets of arbitrary additional members of $V_T$. [Original deepest filtration step][deep] · [Products from the full degree-$d$ space][pick]

First consider $A_i$. For $i\ge d$ twist the same Koszul complex by $M\otimes L_1^i$. All terms of exterior degree $1\le p\le d$ have vanishing higher cohomology, since $H\otimes L_1^{i-p}$ is nef and big. It follows that the kernel of restriction on $A_i$ is $\sum_k\ell_k A_{i-1}$. More generally, for $i-a\ge d$ every section of $A_i$ vanishing to order $a$ is a sum $\sum_{|\alpha|=a}\ell^\alpha f_\alpha$ with $f_\alpha\in A_{i-a}$. For the induction step, write a section vanishing to order $a+1$ in the degree-$a$ form. At the cut, the classes of the monomials $\ell^\alpha$ are a basis of $I^a/I^{a+1}$ after trivializing $L_1$, by regularity of the sequence. Zero symbol forces each $f_\alpha$ to vanish on $C$. The kernel formula expresses it in degree $i-a-1$, and regrouping products increases the monomial degree by one. [Induction on the order of vanishing][ind]

Every member of $W$ vanishes to order $m$. If $b_1^T f+w\in U_m$, the section $f\in A_T$ also vanishes to that order since $b_1$ is a unit near $C$. The induction gives $f=\sum_{|\alpha|=m}\ell^\alpha f_\alpha$ in $A_T$. Multiplying by $b_1^T$ puts $b_1^d f_\alpha$ in $V_d$ and gives the required expression in $W$. This proves the equality even when $b_1^d A_d$ is a proper subspace of $V_d$. [The original enlarged section space][deep]

<!--
% END FCJ2
-->

## Choosing integral coefficients over the original field

<!--
% BEGIN FCJ3
-->

<span id="claim:FCJ3"></span>Let $v=\dim V_T$, let $r=\dim W$ at a general cut, and put $B=\Delta\binom{T-1}{d}$. Short integral spanning lists in the three weights suffice to form a nonzero determinant with $B$, $r$, and $v-B-r$ columns of the three kinds in the [target-degree calculation](../geometry/CHOW_DETERMINANT_AT_THE_TARGET_DEGREE.md). The column choices can be kept over $F'$. In particular, no denominators from interpolation at the cut occur in the coefficients of the determinant. [Original selection of the three groups][cols] · [Dimension after scalar extension][rank]

Work first over the function field of the generic $d$ cutting hyperplanes, then over a finite extension splitting their reduced intersection. By FCJ1 choose $\Delta$ members $s_h$ of the given integral degree-zero list with independent evaluations. Introduce a last independent linear section $z$ nonzero at all the cut points. For $0\le a<m$ and $|\alpha|=a$ take $s_h\tilde\ell^\alpha\tilde z^{T-a}$ with $\tilde z=b_1z$. As $A_0=V_0$, these columns belong to $b_1^T A_T$. Their order-$a$ symbols consist, for each monomial, of the invertible evaluation matrix with rows multiplied by $\tilde z(y)^{T-a}$ in the chosen local frames. Different monomials are independent. Starting at the smallest order in a putative relation proves independence of these $B$ columns modulo $W$. Counting the monomials gives $\Delta\sum_{a<m}\binom{a+d-1}{d-1}$. FCJ2 gives $r$ independent columns in $W$ among $\tilde\ell^\alpha s$ from the supplied degree-$d$ list. Extend their union to a basis using $v-B-r$ members of the given degree-$T$ list. This also proves $r\le v-B$. [Symbols of the evaluated monomials][symbol]

Only the indices of members of finite lists have been chosen. Each choice specifies a column with entries that are polynomials in the original hyperplane parameters over $F'$. A determinant nonzero over the extension is already a nonzero polynomial over $F'$. The chosen nonzero minors persist on a dense open, and ranks agree under field extension. The functions used to prove independence never multiply a selected column. In each polynomial coefficient, multiplication of integral cusp evaluations and addition in the terminal lattice preserve integrality. The coordinate-free determinant takes coefficients in its determinant lattice. The sections on the resolution and the splitting field served to calculate the symbols. Thus the original integral and Petersson estimates for the three lists apply to the columns used in the Chow bound. [Formal use of just the degrees $0,d,T$][consumer]

<!--
% END FCJ3
-->

[res]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/HilbertSamuelDegreeZeroResiduesRangeEqTop.lean#L23-L30
[flat]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/HilbertSamuelFiltrationAtGoodSections.lean#L45-L75
[symbol]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/HilbertSamuelFiltrationSymbolMonomialProduct.lean#L51-L73
[cols]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsShortColumnsDetNeZeroHilbertSamuel.lean#L99-L148
[deep]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/HilbertSamuelVanishingFiltrationDeepestStepSpan.lean#L20-L40
[pick]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsShortColumnsDetNeZeroHilbertSamuel.lean#L84-L97
[ind]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/FilMonoOfKerRes.lean#L24-L58
[rank]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/FinrankDeepestFiltrationStepEqRational.lean#L93-L123
[consumer]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ExistsDegreeParametersBound.lean#L39-L68
