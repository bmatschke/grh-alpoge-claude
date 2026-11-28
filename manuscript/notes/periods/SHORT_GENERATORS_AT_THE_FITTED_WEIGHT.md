# Short integral generators at the fitted weight

Fix an admissible nonterminal member of the original family and its chosen good marked cover $Y$ as in [FCL1](FITTED_COMPONENT_CUSP_LATTICE.md#claim:FCL1). Write $M'=g_0g_1 15^e$ for its level, $F'$ for its coefficient field, $E$ for its CM field, $f=[E:\mathbf Q]/2$, and $r=p+q$ for its row rank, with $p,q>0$. Write $Z$ for one of its components. Use the original core laws, good uniformizations, flat-line degree bound and field and level size bounds at this member. In the notation of the window, $L=L_x\ge1$, $Z_0=frL$, $\log M'\le30L$, $\log(fr)\le L$ and $o=\log[F':\mathbf Q]+\log\operatorname{rd}(F')\le391Z_0^2$. The norm on the component is its Petersson norm with the conditional probability measure of [FPM1](PETERSSON_NORMS_ON_THE_FITTED_COMPONENT.md#claim:FPM1). All bounds below hold for the same algebraic columns at every embedding.

## The theta span at the level of the member

<!--
% BEGIN FSG1
-->

<span id="claim:FSG1"></span>Let $u$ be a nonincreasing integral row at every embedding, with wall gap at least $8fr+10$ between the last of the first $p$ entries and the first of the last $q$. Put $S=\sum_{\tau,k}|u_{\tau k}|$ and suppose $\log S\le10L$. A shifted theta weight whose cusp space is spanned by the original level-$M'$ theta rules is obtained as follows. Put $m=fr+1$, $h=8m$, and, in zero-based indices, $b_\tau=1+4m-u_{\tau,p-1}$. The entries $u_{\tau k}+b_\tau$ are at least $4m+1$ above the wall and at most $-4m-1$ below it. After subtracting $h/2=4m$ from their absolute values the two partitions give the highest weights of the harmonic polynomial. Its degree $D$ and the size $S'$ satisfy
$$
 S'=\sum_{\tau,k}|u_{\tau k}+b_\tau|,\qquad
 D=S'-4mfr,\qquad frh+D\le2S',\qquad
 S'\le(1+r)S+fr(4m+1).
$$
The last estimate follows by summing $|b_\tau|\le4m+1+|u_{\tau,p-1}|$. These inequalities and the window bounds imply $\log S'\le20L$. The positive terminal partition entry supplies the cuspidality condition in the original spanning argument. [Formal row shift and bounds][shift] · [Original level and cuspidality checks][totalspan]

Here the level characteristics run over $h$-tuples generating the half-level quotient of **this** $Y$. The definite unimodular Hermitian lattices are locally standard at its level and prescribed bad primes. At a distinguished complex embedding the good uniformization gives the common arithmetic group and period normalization, its prescribed principal congruence subgroup and the trivial stabilizer character for the dominant weight. These are the level hypotheses of the following kernel calculation. Use Weil's absolutely convergent unitary Siegel–Weil formula for this doubled space with its level test functions. The space being doubled has rank $r$, the doubled space has rank $2r$, and the definite theta space has rank $h>4r$, in Weil's convergent range. The formula identifies the finite genus sum with the Eisenstein kernel up to a common nonzero normalization. To insert the harmonic weights, one uses the invariant harmonic bidifferential on the doubled heat kernel. The heat equation identifies its value at zero auxiliary variable with derivatives of the scalar identity in the period matrix. This gives the finite sum of products with their paired harmonic weights. [Weil, *Sur la formule de Siegel dans la théorie des groupes classiques*](https://doi.org/10.1007/BF02391774) A nongraph isotropic term has a nonzero isotropic kernel on one side. For each character $\eta$ occurring in the restricted level test choose $v_\eta$ with $\eta(v_\eta)\ne1$. The translations commute on this isotropic subgroup, so $\prod_\eta(T_{v_\eta}-\eta(v_\eta)I)$ annihilates the test. Its coefficient sum is $\prod_\eta(1-\eta(v_\eta))\ne0$. Evaluation at the origin on the nongraph term is unchanged by those translations, since after the Weil transformation they are modulations. Hence the term vanishes. On a graph the congruence characteristics pair only for the prescribed level action. The remaining kernel on lattice indices has positive constant diagonal. For equal-covolume lattices of relative index $a$, its entries divided by the diagonal have modulus at most $a^{-h/2}$ by the vacuum pairing on the $h$ columns. There are at most $a^{2[E:\mathbf Q]r}$ such neighbors. The off-diagonal row sum is bounded by $\sum_{a\ge2}a^{-2}<1$, since $h=8fr+8$. Thus the normalized kernel is invertible on bounded families by its Neumann series. [Level tests and graph expansion][roadkernel]

The archimedean harmonic kernel on the thin slab reproduces a holomorphic form of this weight up to a nonzero scalar. Apply it to the inverse image of a bounded cusp family under the preceding matrix. Absolute integrability of the slab kernel and summability of the lattice row justify unfolding one stabilizer domain for each rational orbit. Substituting the doubled theta expansion expresses the original cusp form in the complex span of the genus theta functions, with the full level characteristics. For descent take the algebraic rules with these readings. The raw rule includes the nonzero lattice scalar of the evaluation formula. The identity-level chart and linearity of the rule in its harmonic polynomial give the same algebraic span when the harmonic space is generated by bounded integral polynomials. Here we use the quantitative harmonic-polynomial estimate for a unimodular Hermitian lattice standard at the specified bad primes. After short-vector reduction on that lattice, the integral minor-products span the harmonic space with coefficient norm at most $\exp(20000 Z_0^2 S')$ simultaneously over the embeddings. The reading at the distinguished embedding carries an $F'$-independent family of algebraic sections to a complex-independent family. If the field-span were proper, adjoining a cusp form outside it to a basis of the span would contradict the complex spanning result. The original algebraic theta construction, including equality of the readings on the identity-level charts, is used here at $(Y,M')$. [Descent by independence of analytic readings][descend] This argument uses the level tests on $Y$ throughout. [Slab reproducing integral][reproduce] · [Bounded polynomials, algebraic rules and their span][span] · [Unfolding and coefficient bound][roadspan]

<!--
% END FSG1
-->

## One finite and archimedean normalization

<!--
% BEGIN FSG2
-->

<span id="claim:FSG2"></span>The theta cusp space in FSG1 has an $F'$-spanning family of integral columns whose normalized pointwise norms at every complex embedding, and hence whose Petersson norms on every $Z$, are at most $\exp(C_G Z_0^2S')$ for an absolute $C_G$. The scalar for a column is chosen once in $F'$. [Original construction of the integral columns and both norms][scaled]

For a moving Hermitian lattice $A$, write $A_0=A\cap\mathcal O_E^h$ and $I=[A:A_0]$. The index ideal $\mathfrak a=[A:A_0]_{\mathcal O_E}$ has absolute norm $I$. The ratio of the determinant ideals of $A_0,A$ at an embedding $\tau$ is $\tau(\mathfrak a)$. Multiply these ratios in $F'$ with their row multiplicities $m_\tau$. The resulting integral ideal $B$ has $N(B)^{1/[F':\mathbf Q]}=I^{r/2}$. Indeed conjugate multiplicities add to $r$, and taking the ideal norm averages the chosen embeddings with their conjugates. Minkowski's convex-body theorem on $B^{-1}$, with intervals and complex disks of common radius, gives $s\ne0$ in $B^{-1}$ with $\max_\sigma|\sigma(s)|\,I^{r/2}\le e^o$. In particular $sB\subseteq\mathcal O_{F'}$. This one choice both compensates the $I^{r/2}$ in the raw pointwise theta estimate and clears the moving determinant ideal. [Reflex ideal and simultaneous small scalar][scalar] · [Pointwise norm after scaling][raw]

Take the positive integer
$$
 Z_{\rm int}=(M')^{frh+D}|\operatorname{disc}(E)|^D,\qquad N_a=Z_{\rm int}^2.
$$
At a prime dividing $M'$ the lattice $A$ is standard, so $s$ is integral there. The Fourier indicator and the degree-$D$ differential have their respective denominators cleared by the level and different factors. The original valuation estimate uses one factor of $Z_{\rm int}$ at a prime exactly dividing $M'$, and two at a prime whose square divides $M'$. This includes arbitrary allowed depths at $3$ and $5$. Away from $M'$, in the adapted isogeny formula the determinant of the change of frame has the local order of the ratio of the two determinant ideals. After multiplication by $s$ its total order is nonnegative. The primary kernel count cancels the primary part of the averaging index, and the different factor clears the remaining differential loss. Thus the original all-valuation test places $N_a s\theta$ in the integral rule lattice. The assertion concerns the raw algebraic rule with its lattice scalar as in FSG1. [Three finite-place cases][finite] · [Adapted coprime-level evaluation][coprime]

Since $frh+D\le2S'$ and $\log|\operatorname{disc}(E)|\le7fL$, we have $\log N_a\le134Z_0^2 S'$. Use the uniform estimate for cuspidal theta derivatives of harmonic degree $D$ at the orthonormal frame, including the Lie normalization and the Fourier characteristic of the actual level. Its hypotheses $r\le h$, $D\le S'$ and $frh\le2S'$ follow from FSG1. This estimate, transported by the weight factor, bounds the normalized pointwise norm by $I^{r/2}\exp((20000+C_B)Z_0^2 S')$, with $C_B$ absolute. Multiplication by $N_a s$ gives the assertion with $C_G=20000+C_B+134+391$, since $S'\ge1$. Integration of the squared pointwise bound against the probability measure on $Z$ gives exactly the same upper bound for the component norm, even if that component has small mass in the whole level. Each rescaling is nonzero, so the rescaled rules still span over $F'$. [Denominator estimate][denom] · [Pointwise estimate and integral normalization][roadspan] · [Uniform estimate for cuspidal theta derivatives][derivatives]

<!--
% END FSG2
-->

## Returning to the unshifted component

<!--
% BEGIN FSG3
-->

<span id="claim:FSG3"></span>In the original row weight $(u,0)$, the component cusp space has an $F'$-spanning family in its full integral lattice with Petersson log radius at most
$$
 C_2(Z_0^3S+Z_0^5).
$$
Project the columns of FSG2 using the component idempotent of [FCL2](FITTED_COMPONENT_CUSP_LATTICE.md#claim:FCL2). This projection is onto the rational component cusp space and preserves every integral evaluation inequality. Now use the two twisting sections on this same component. The determinant section $t_1$ is the $m$-th power of the key unit. It removes the $4m$ in the second weight coordinate. The flat section $t_2$ has constant row $-b_\tau$ at each embedding and removes the remaining row translation. Their product therefore sends the projected columns into $(u,0)$. Both sections are invertible on the generic component, including in the cusp transformation law, and their lower finite orders are nonnegative. Multiplication is consequently an isomorphism of rational cusp spaces and takes integral columns to integral columns. Only this direction of integral containment is required. [Two weights and multiplication on $Z$][twist] · [Projection, integral membership and surjectivity][product]

The first factor has pointwise multiplier $(2\pi)^{2frm}$. For the second, let $c_1$ be the scalar in the original flat-line degree bound, $|c_1|\le9rL$, and let $\mathcal B$ be the bad primes of the good cover. At every embedding its log multiplier is bounded by
$$
 (|c_1|+q\log\operatorname{rd}(E))\sum_\tau |b_\tau|
 +\sum_{v\in\mathcal B}\log v
 +\tfrac12\log\operatorname{rd}(F')+1 .
$$
The first term is the cost of the parallel row twist. The bad-prime term comes from rounding the local orders to integral lower bounds, and the discriminant term from choosing a single scalar for all the embeddings. The good-cover estimates give $\sum_{v\in\mathcal B}\log v\le37L$ and $\log\operatorname{rd}(F')\le391Z_0^2$. Use $\sum |b_\tau|\le S+f(4m+1)$, $\log\operatorname{rd}(E)\le3L$, and the bound for $S'$ in FSG1. Adding the two log multipliers to $C_G Z_0^2 S'$ gives the displayed radius, for example with $C_2=11C_G+537$ in the indicated window normalization. The projectors and twisting scalars are fixed algebraically before evaluating the norms. [Multipliers and numerical estimate][productcost] · [Explicit constants on the component][roadcost]

<!--
% END FSG3
-->

## Generating the whole integral lattice

<!--
% BEGIN FSG4
-->

<span id="claim:FSG4"></span>Let $F'$ have degree $a$, let $V$ have dimension $v$ over $F'$, and let $L_V\subset V$ be a finitely generated $\mathcal O_{F'}$-module. Suppose an $F'$-spanning family in $L_V$ has seminorm at most $H$ at every embedding, with scalar action $N_\sigma(cs)=|\sigma c|N_\sigma(s)$. Then $L_V$ has at most $2av$ additive generators, each of seminorm at most $\max(1,a^4v\operatorname{rd}(F')H)$ at every embedding. In particular the possible index of the module generated by the spanning family contributes no factor to the radius. [Original finite-lattice construction][sat] · [Roadmap B8.25f][roadsat]

Use the Euclidean metric $\sum_\sigma|x_\sigma|^2$ on $F'\otimes\mathbf R$, counting both complex embeddings. The dual of $\mathcal O_{F'}$ is the inverse different, conjugated in complex coordinates. For nonzero $y$ in the inverse different the ideal $(y)\mathfrak D_{F'}$ is integral, so $\max_\sigma|\sigma y|\ge\operatorname{rd}(F')^{-1}$. Banaszczyk's Euclidean transference inequality $\lambda_a(L)\lambda_1(L^*)\le a$ gives $a$ rationally independent integers $\omega_i$ each bounded by $a\operatorname{rd}(F')$ at all embeddings. Choose an $F'$-basis $s_j$ from the given short family. The $av$ products $e_{ij}=\omega_i s_j$ are a rational basis in $L_V$. Choose any additive basis $z_k$ of $L_V$, which is free of rank $av$ as a finitely generated torsion-free abelian group of that rational span. Express $z_k=\sum c_{ij,k}e_{ij}$ and subtract $\sum\lfloor c_{ij,k}\rfloor e_{ij}$. The resulting $av$ remainders still belong to $L_V$. Together with the products they generate all the $z_k$, and each remainder has seminorm at most $av\,a\operatorname{rd}(F')H$ by the triangle inequality. This implies the stated, looser source bound. In rank zero take the empty family. [Euclidean transference theorem](https://doi.org/10.1007/BF01445125) · [Original construction from a rational basis][sat]

<!--
% END FSG4
-->

## The frame used in the height calculation

<!--
% BEGIN FSG5
-->

<span id="claim:FSG5"></span>Let $u_1$ be the first fitted weight of the chosen nonterminal good member. If $v$ is its component cusp rank, the lattice on $Z$ has a frame of at most $2[F':\mathbf Q]v$ additive generators with radius $\Lambda$ in the original component Petersson metric. For the original $P_*$ and all sufficiently late windows,
$$
 \log\max(1,\#\mathrm{columns})\le P_*,\qquad
 \log\Lambda\le P_*(\kappa/T+1).
$$
The columns are in the same $F'$-space, with the same rational evaluations and line metrics, as the Hilbert–Samuel frame. [Fitted weight hypotheses and frame conversion][fit] · [Original consumer][consume]

Indeed the flag dimension is $d=f\binom r2$. The fitted construction gives adjacent gaps at least $(d+3)(\binom{d+1}{2}+4r+d+3)$. On the original late range $r\ge100, f\ge8$ this is at least $8fr+10$, since $\binom r2\ge9r$. The actual rounding estimate is $S=\|u_1\|_1\le Z_0^2(\kappa/T+1)$. Using $fr\le e^L$, $L\le e^L$, $\kappa\le e^{2L}$, and $T\ge1$ gives $S\le e^{7L}$. Thus FSG1–3 apply with their original weight range. On the good component its lattice is finitely generated, and its Petersson norms are homogeneous seminorms. Apply FSG4 with $H=\exp(C_2(Z_0^3 S+Z_0^5))$. For $v>0$, the component rank bound is $\log v\le C_b Z_0^3$, while $\log a,\log\operatorname{rd}(F')\le391Z_0^2$. Hence the logarithm of the number of columns is at most $C Z_0^3$, and their logarithmic radius is at most $C'(Z_0^3 S+Z_0^5)\le 2C'Z_0^5(\kappa/T+1)$. Both constants are absolute. The late-window bound $P_*\ge Z_0^{12}$ absorbs them. The rank-zero case has radius one. [Component rank and point evaluations](PETERSSON_NORMS_ON_THE_FITTED_COMPONENT.md#claim:FPM3) · [Goodness and the rank and radius estimates][rank] · [Absorption into the actual $P_*$][budget]

To use the frame, choose any rational basis of the component cusp space and write these generators as its coordinate columns. The $\sigma$-Gram matrix in this basis gives precisely their original Petersson norm, and their additive span equals the full integral coordinate lattice. Their $F'$-span equals the complete generic cusp system. Thus under the geometric hypotheses of [GRT116](GOOD_ROOT_TOWER_COMPARISONS.md#claim:GRT116) their projective ratios have the same function field as that system and distinguish its generic sheets. This proves the short-frame input on the good member. Construction of the good marked member from the starting family and the subsequent section and determinant estimates have their own hypotheses. [Coordinate frame at every embedding][coordinates]

<!--
% END FSG5
-->

[shift]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ShortSpanCompositionClosed.lean#L29-L69
[totalspan]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/PolynomialCoefficientEmbeddingNormLeOfL1Bound.lean#L399-L470
[reproduce]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/SiegelThetaTransformation/SetIntegralCompOfStable.lean#L268-L344
[span]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/PolynomialCoefficientEmbeddingNormLeOfL1Bound.lean#L188-L238
[scaled]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ExistsGoodCoverAtMinimalLevel.lean#L20-L57
[scalar]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsSmallScalarReflexIdealSelfDualLattice.lean#L65-L152
[raw]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/NormPhiHatIndPhi.lean#L325-L339
[finite]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsBoundedIntegerGoodCoverThetaSeriesIntegral.lean#L31-L116
[coprime]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ClearingIntegerShortSeriesIntegralCoprimeLevel.lean#L30-L159
[denom]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/LogShortThetaSeriesDenominatorBoundLe.lean#L102-L172
[twist]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ShortSpanCompositionClosed.lean#L68-L109
[product]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsSpanningFamilyMulTwistingSection.lean#L97-L134
[productcost]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ShortSpanCompositionClosed.lean#L110-L154
[sat]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsShortGeneratorsOfShortSpanningFamily.lean#L13-L152
[fit]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/HilbertSamuelBergmanFrameBound.lean#L57-L82
[budget]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/HilbertSamuelBergmanFrameBound.lean#L112-L173
[rank]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ShortGeneratorNormComparison.lean#L29-L102
[consume]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ExistsDegreeParametersBound.lean#L36-L49
[coordinates]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsLatFrameOfIsShortGen.lean#L19-L59
[descend]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/SiegelThetaTransformation/CuspFormsLeSpanShortThetaSeries.lean#L47-L67
[derivatives]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L52010-L52061
[roadkernel]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L51641-L51665
[roadspan]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L51708-L51721
[roadcost]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L51732-L51738
[roadsat]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L51811-L51822
