# The integral cusp lattice of the fitted component

## The upper marking in the section estimate

<!--
% BEGIN FCL1
-->

<span id="claim:FCL1"></span>Fix an admissible marked point on the tied core of [GRT103](GOOD_ROOT_TOWER_COMPARISONS.md#claim:GRT103), and an interior layer $j=i+1<m$. The short theta sections of the minimal-level comparison can be taken on the actual upper marked moduli used by the height estimate, with the same coefficient field, component and flag frames. This applies at every such layer on the sized good covers of the point. [Original quantifiers of the theta comparison][minimal] · [The fitted weight on the given component][fitted]

Indeed the datum of the point supplies its core and the laws for its polarized lattice, level and original orthogonal marking. Its two signature ranks are $k+j-1$ and $m-j$, both positive. Write $F_0$ for the coefficient field of this core, $L$ for the logarithmic size parameter, $n=k+m-1$, and $f=[E:\mathbf Q]/2$ for the CM field $E$. At the threshold of GRT103 the split primes $3,5$ and $(15,g_0g_1)=1$ permit the complementary half-ideal at depth $e=\lfloor3L/\log 3\rfloor$. Keep the resulting order ideal, polarization pairing and half-level basis as part of the moduli problem. Its upper integer level is
$$
 M'=M_2=g_0g_1\,15^e,\qquad A_2=1 .
$$
The ray-class construction takes the compositum $F'$ of $F_0$ with the indicated ray field of $\mathbf Q(\sqrt{-d})$ of modulus $M_2$. Its Weber values give algebraic closure of the coefficient field in the component function fields, and the bound is $\log[F':\mathbf Q]+\log\operatorname{rd}(F')\le391(fnL)^2$. The covering correspondence is formed using the upper moduli at this very half-level and the field $F'$. In its matched presentation the starting unitary frame is the original core's frame restricted along the coefficient inclusion. The construction keeps the covering correspondence, field inclusions and moduli fixed when making this choice. This uses the small-field and core hypotheses of the [selected marked origin](PERIOD_SELECTED_MARKED_ORIGIN.md), including the ray-class input. [Construction over the compositum][ray] · [The prescribed orthogonal marking][match]

Now denote this upper presentation by $Y$ and choose one of its components $Z$ over $F'$. In the minimal-level theta calculation the good cover $Y$, including its uniformization, is an argument fixed **before** the theta weight and the short sections. Its conclusion puts the sections in the lattice of rules on $Y$ and evaluates them at every component of $Y$. Thus we use $Y$ itself in that calculation. The additional unimodular lattices used to index the theta kernels index forms on these moduli. Varying one of them does not replace the target. In particular evaluation retains the actual half-level label of a point above the lower moduli. The argument also works on any already specified good presentation with its own uniformization. For exact agreement with the original orthogonal marking one chooses the matched presentation above at the outset. [The sections and their targets on the fixed cover][theta] · [Brox's construction of the good cover at this level][brox]

<!--
% END FCL1
-->

## Projection onto a component at every finite place

<!--
% BEGIN FCL2
-->

<span id="claim:FCL2"></span>Let $V(u)$ be the $F'$-space of cusp rules of row weight $u$ on $Y$ and $M(u)$ its original lattice. Thus $s\in M(u)$ means that the value of $s$ in every prescribed integral frame has nonnegative valuation at every finite coefficient place. Write $V_Z(u)$ and $M_Z(u)$ for the rules supported on $Z$ with the same cusp and integral conditions. There is an integral projection $e_Z$ of $M(u)$ onto $M_Z(u)$, and
$$
 M_Z(u)=M(u)\cap V_Z(u)=e_ZM(u),\qquad V_Z(u)=e_Z V(u).
$$
In particular component restriction incurs no denominator at a prime dividing the number of components or the upper level. [The original two cusp lattices][lattices] · [Integral restriction on the actual framed points][restriction]

The marked moduli in characteristic zero are smooth. Their finitely many irreducible components are disjoint, since a regular local ring is a domain. Consequently $Z$ is open and closed over $F'$. Pull its characteristic idempotent back to a framed test point. This gives a natural weight-zero rule, independent of the frame. On a test with field of fractions as coefficient ring its value is $1$ if the point lies on $Z$ and $0$ otherwise. On a disconnected test scheme it is the idempotent of the open and closed inverse image. Multiplication by this rule preserves the weight law. Its analytic reading on each connected component is constant, so it also preserves cuspidality. The resulting rule equals $s$ on every tested point in $Z$ and vanishes off $Z$. A rule supported on $Z$ is fixed by this operation. These assertions follow either by splitting each test by its idempotent or by evaluating on the dense generic frames on every component. [The characteristic rule and its test values][indicator] · [Support as the fixed space of the projector][support]

For a finite place $v$ of $F'$, take an original integral test with valued fraction field $K$. The generic framed point lands in exactly one component. Evaluation of $e_Zs$ is evaluation of $s$ itself or is zero. With $v_K(0)=+\infty$, all the original inequalities for $s$ therefore imply those for $e_Zs$. For a supported rule, conversely, every inequality away from $Z$ is automatic, and the remaining inequalities are exactly the tests over $Z$. This proves all three equalities. It applies at the bad primes as well because the selection was made on the field-valued generic point of each integral test. It needs no extension of the projector to a chosen compactification in mixed characteristic. In particular projecting a rational spanning family in $M(u)$ gives an integral family spanning $V_Z(u)$ over $F'$. To generate $M_Z(u)$ integrally one must still allow its full lattice, including sections integral at every test that are fractional linear combinations of the given family. [All-place test restricted to the component][tests] · [Integral values of the projected rule][finite]

<!--
% END FCL2
-->

## From marked readings to the columns of the fitted system

<!--
% BEGIN FCL3
-->

<span id="claim:FCL3"></span>For $u=u_1$ or $u_2$, evaluate each rule of $V_Z(u)$ on the framed open of the flag variety over $Z$. This identifies $M_Z(u)$ with the original integral evaluation lattice in that space of sections. If $s_1,\ldots,s_N$ generate $M_Z(u)$ over $\mathcal O_{F'}$, the ideal generated by their readings in any integral test frame is independent of this generating family. On the generic flag the ratios of a family spanning $V_Z(u)$ over $F'$ generate the field of the complete cusp linear system. [The line, the evaluation map and injectivity on the supported space][chart] · [The coordinate lattice at both fitted weights][coordinate]

To see the identification, choose an ordered frame of the two Hodge flags over a flag chart. The rule gives a scalar in this chart. On changing the frame by a triangular matrix the scalar is multiplied by the character of the diagonal specified by $u$. This is the transition function of the row-weight line, so the readings glue and their products respect addition of weights. If all readings on the marked open of $Z$ vanish, then the rule vanishes there in every frame by the same transformation law. On every other component it vanishes by support. The generic framed evaluations determine an algebraic rule, proving injectivity. FCL2 tests integrality using its values in the *original integral frames* over $Z$. This describes the image lattice without choosing an integral basis for the cusp space or a projective integral model of the boundary. [Multiplication of the chart readings and definition of the cusp section][chartmult]

For any $F'$-basis $b_1,\ldots,b_r$ of $V_Z(u)$ write $s_i=\sum_a c_{ai}b_a$. Then the coordinate lattice is $\sum_i\mathcal O_{F'}(c_{ai})_a$. The expression follows in both directions by applying the basis isomorphism and its inverse to an integral linear combination. More intrinsically, at an integral test $y$ with valuation ring $R$ and trivialized row-weight line, the image ideal is
$$
 I_y=\sum_i R\,s_i(y).
$$
Every element of $M_Z(u)$ evaluates into this ideal. If $s'_1,\ldots,s'_{N'}$ is a second integral generating family, the integral matrices expressing each family through the other give both inclusions between the ideals. Thus its order is $\min_i v_R(s_i(y))$, also when every value vanishes. A change of integral line generator multiplies the ideal by a unit. This proves equality at the level of evaluation lattices, including at primes where a mere $F'$-spanning family could give a smaller ideal. [Embedding the short generators into coordinates][basis]

Finally choose a nonzero column $s_i$ on the generic flag. Every quotient of two sections in the full system is a quotient of linear combinations of the $s_k/s_i$. Conversely each such column ratio comes from that full system. On a modification where its fixed divisor is removed, division of all readings by the same local equation leaves these ratios unchanged. Hence the birationality conclusion of [GRT116](GOOD_ROOT_TOWER_COMPARISONS.md#claim:GRT116), with its geometric hypotheses, applies to any generating frame of this full lattice whenever the lattice spans $V_Z(u)$ over $F'$. It then distinguishes the generic sheets of the upper member. The assertion about ratios uses the full upper system in FCL1. Measuring each column by the conditional component Petersson norm and producing generators with a common bound are the analytic and arithmetic parts of the frame estimate. [Fitted section after removal of the fixed divisor][coordinate]

<!--
% END FCL3
-->


## The boundary condition and the degree-zero adjoint space

<!--
% BEGIN FCL4
-->

<span id="claim:FCL4"></span>Take the smooth projective characteristic-zero toroidal flag compactification $X$ of the marked component in FCL1, with its canonical extension of the Hodge flags, its marked period uniformization, and reduced boundary $D$, in the original degree range $f=[E:\mathbf Q]/2>2$. Assume the logarithmic Kodaira–Spencer comparison on these charts as in [GRT116](GOOD_ROOT_TOWER_COMPARISONS.md#claim:GRT116). Write $d_X=\dim X$ and $\mathcal L_u$ for its row-weight line. For the fitted weights and all the dominant row weights $w_j=k_{\rm can}+u_2+(d_X+j)u_1$ used in the cut, restriction to the marked open identifies
$$
 H^0(X,\mathcal L_{w_j}(-D))=V_Z(w_j).
$$
The identification uses cuspidality at every rational isotropic direction on every marked analytic component. It holds over the cover field $F'$ and concerns the generic fibre. The finite-place lattice in these spaces is the one in FCL2. [The two inclusions at the actual good member][both] · [Boundary-vanishing sections][boundary]

For the inclusion from cusp rules to boundary-vanishing sections, first use FCL3 on the open flag. In a local generator of the extended row line its reading is a rational function regular on that open. Inspect each boundary prime $B$ after base change to $\mathbf C$. Choose a smooth point of $B$ outside the other components, poles and zeros of the residual unit, and a holomorphic disk there transverse to $B$ with parameter $t$. If the reading has order $a$ along $B$, its restriction at such a point is $t^a$ times a holomorphic unit. We claim that this reading tends to zero. In the marked toroidal period chart the degeneration of the semiabelian family around this disk has nonzero torus part. After a finite cyclic base change the period monodromy is unipotent. Its logarithm comes from the toric period pairing, whose nonzero rational isotropic image supplies a cusp direction. In an upper half-plane coordinate $t=\exp(2\pi i w)$ for the disk, the height of this direction grows at least as $c\,\operatorname{Im}w$ up to an additive constant, with $c>0$. In period coordinates this is the nonzero positive part of the monodromy pairing multiplied by $\operatorname{Im}w$. The flag frame is taken in a chart where it extends and its graded determinants are units. Expressing the invariant point norm in this frame costs at most $C(1+\operatorname{Im}w)^b$ for some $b$. The periods of an extending semiabelian eigenframe grow at most linearly in $w$ and their limiting blocks span. The bounds on the minors and their reciprocals then give this polynomial bound for each fixed weight. These are the arc and frame estimates of the original uniformization. [Passage from a marked boundary arc to its period and frame bounds][arclift]

In this rational isotropic direction the vanishing zero Fourier–Jacobi coefficient and the positive frequencies give exponential decay of the invariant cusp norm as the cusp height increases. Multiplying by the polynomial frame bound still gives a bound of the shape $C'(1+\operatorname{Im}w)^b\exp(-c'\operatorname{Im}w)$ with $c'>0$. Triviality of the marked weight character and equivariance of the flag frame give the same modulus for the algebraic reading on the disk. Thus its limit is zero. The finite base change multiplies its order by a positive ramification index. It follows that $a\ge1$ before the base change. Doing this for each boundary divisor suffices: on the smooth variety the local rings are normal, so a rational section with these orders is regular as a section of $\mathcal L_{w_j}(-D)$ even where several boundary divisors meet. The orders can be tested after extending scalars to $\mathbf C$, since a pole or a nonzero boundary restriction over $F'$ remains so after a faithfully flat field extension. [Exponential cusp decay compared with the frame growth][decay] · [Extension by boundary arc tests][extend]

Conversely a section of $\mathcal L_{w_j}(-D)$ gives a supported algebraic rule on the open by the framed evaluation, extended by zero outside $Z$. At a good complex embedding its reading is holomorphic and has the row-weight transformation law. Test a rational isotropic direction at an arbitrary remaining period and flag point of its Fourier–Jacobi chart. The marked cusp parameter gives a Laurent-series point over $\mathbf C((q))$ with centre in the boundary. In a canonical line generator an extending section vanishing on $D$ has its series in $q\mathbf C[[q]]$. The moving frame is the extending Lie flag frame, up to a unit after the allowed cusp-width base change. The row weight has primitive theta-line exponent zero. The Koecher principle in this degree range gives totally nonnegative Fourier–Jacobi frequencies. Every nonzero such frequency has strictly positive pairing with the chosen positive period direction. Thus the zero frequency is the only contribution to the constant coefficient in the primitive frame. The vanishing on the boundary proves that coefficient is zero at every value of the remaining variables. Replacing $q$ by $q^h$ for the width $h>0$ preserves its constant coefficient. If the generic point belongs to another component its supported reading is zero already. This checks every isotropic direction. The holomorphic transformation law and Koecher growth theorem, together with the vanishing of the zero coefficients, give the bounded cusp reading in the original analytic space. [The Laurent arc and its constant coefficient][fj] · [Construction of the supported analytic cusp rule][fjback]

In particular let $\pi:\widehat Z\to X$ be the common smooth projective principalisation of the two fitted systems. Let $B_1$ be the fixed divisor of the pulled-back first system, $b_1$ its section, $L_1=\pi^*\mathcal L_{u_1}(-B_1)$ and $H=\pi^*\mathcal L_{u_2+d_Xu_1}$. The determinant of logarithmic Kodaira–Spencer and of the relative flags gives $\mathcal L_{k_{\rm can}}=K_X(D)$ in the original frame. The equality $\pi_*K_{\widehat Z}=K_X$ follows because a pulled-back regular top form is regular, and a rational top form regular upstairs has no pole at any downstairs prime divisor, where a proper birational morphism to a smooth variety is an isomorphism at the generic point. Normality finishes the converse. The projection formula for the pulled-back row lines and the boundary equality above now give
$$
 A_0:=H^0(\widehat Z,K_{\widehat Z}\otimes H)=V_Z(w_0),
 \qquad b_1^j A_j\subseteq V_Z(w_j),\quad
 A_j=H^0(\widehat Z,K_{\widehat Z}\otimes H\otimes L_1^j).
$$
Multiplication by $b_1^j$ undoes $-jB_1$, so the inclusion commutes with multiplication by the moving cutting sections when they are read in the original weight. At degree zero the multiplier is one, giving the reverse inclusion as well. This is the degree-zero equality needed to select the residue columns from the entire short list, including at components where a fixed divisor occurs in one of the fitted systems. [The two degrees of the original adjoint comparison][squeeze]

<!--
% END FCL4
-->

[minimal]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ExistsGoodCoverAtMinimalLevel.lean#L20-L32
[fitted]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsCuspFrameWeights.lean#L84-L110
[ray]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsGoodCoverOverSizedField.lean#L111-L160
[match]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Divisors/NormNegCmConstantEqAtAllEmbeddings.lean#L501-L515
[theta]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ExistsGoodCoverAtMinimalLevel.lean#L43-L69
[lattices]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Foundations/IsProbabilityMeasureMuPart.lean#L570-L588
[restriction]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsCuspOnRestrict.lean#L42-L57
[indicator]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Foundations/ExistsFlatSecRankZero.lean#L225-L252
[support]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/FoundationProofs/MemSuppOnIffIdemMulOfNatural.lean#L36-L56
[tests]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Foundations/ExistsFlatSecRankZero.lean#L253-L288
[finite]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/GenericRegularity/ExistsCuspRestrictCompInt.lean#L20-L48
[chart]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Divisors/BarCompSubsetClosure.lean#L333-L377
[chartmult]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Divisors/BarCompSubsetClosure.lean#L379-L411
[coordinate]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Divisors/NonemptyCuspFrame.lean#L186-L205
[basis]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ExistsLatFrameOfIsShortGen.lean#L19-L59
[brox]: https://github.com/JoseBrox/GRH_distillation/blob/cb86f1ca250903bd5930a3d2116c74344691e883/paper/shared/geometry-arithmetic-frontier-member.tex#L532-L563
[both]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ExistsWeightHodgeBundleGenerated.lean#L23-L53
[boundary]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Divisors/BarCompSubsetClosure.lean#L385-L405
[arclift]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/ArcZeroCuspSec.lean#L34-L71
[decay]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/IwasawaDecomposition/TendstoPowMulExp.lean#L46-L65
[extend]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/CuspFormsExtendVanishCompactifiedFlagSpace.lean#L25-L35
[fj]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/VanBdLeSpace.lean#L79-L106
[fjback]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/VanBdLeSpace.lean#L114-L124
[squeeze]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/HodgeBundleSandwichBound.lean#L24-L53
