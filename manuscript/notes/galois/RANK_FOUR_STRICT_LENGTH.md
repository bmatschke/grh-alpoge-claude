# The strict Selmer group in the rank-four cotangent space

Consider one of the three nontrivial quadratic inertia signs of [ETS41](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS41). Fix an odd exceptional prime $\ell$, a twist $e\ge2$ and a character $\psi$ of the original host in Case II. Let $O$ be the coefficient DVR after the finite extension for the marked datum, $K$ its fraction field and $\pi$ a uniformizer. Write $\Psi=\epsilon_\ell^e\psi$, $\lambda=\Psi^{-1}$ and $W=(K/O)(\lambda)$. The auxiliary character $\xi$ enters the diagonal through $\alpha=\epsilon_\ell\omega^{-1}\xi$, where $\omega$ is the Teichmüller character. The scalar line to be estimated still has character $\lambda$. We explain exactly how its integral elementary divisors enter the calculation, given the marked datum and its framed presentation. The construction applies to every Case II character, and to Case III with its own marked datum. The comparison with Roadmap B6.31 concerns its second claim. [Original length comparison][mprime] · [Roadmap B6.31, Claim 2][road]

## Finite representatives with local splittings

<!--
% BEGIN RSL1
-->

<span id="claim:RSL1"></span>Let $S$ be the primes dividing $2\ell Np'$, with $p'=1$ in Case II and $p'=p_1$ in Case III, and put $T=\{\ell\}\cup\{v\in S\setminus\{\ell\}:\ell\mid\#\psi(I_v)\}$. Let $H$ be the group of classes in $H^1(G_{\mathbf Q},W)$ trivial on each $D_v$ for $v\in S$ and on all finite inertia groups. The original group at level $\ell N$ maps into $H$ by the identity on cohomology. At a newly marked prime $p\nmid\ell N$, the coefficient is unramified, and an unramified class is determined by its value at Frobenius modulo $(\lambda(\mathrm{Frob}_p)-1)W$. This quotient is zero: the scalar is a root of unity times $p^{-e}$, hence its difference from one acts surjectively on $K/O$. [Comparison at the original level][level]

Take a finite $O$-submodule $H_0\subset H$ killed by $\pi^n$. The mark $g_0$ satisfies $\lambda(g_0)-1\in O^\times$. Each class $x\in H_0$ therefore has exactly one cocycle representative $z_x$ vanishing at $g_0$. For any representative $y$, the required correction is
$$
 z_x(g)=y(g)-(\lambda(g)-1)(\lambda(g_0)-1)^{-1}y(g_0).
$$
This expression kills precisely the coboundaries. It is $O$-linear in the class and all its values are killed by $\pi^n$. At $v\in T$ write $z_x(g)=(\lambda(g)-1)m_v$ on $D_v$. Put $d_v=\min_{s\in D_v}v_\pi(\lambda(s)-1)$, with $v_\pi(0)=+\infty$. At $\ell$ a cyclotomic inertia element in $\ker\psi$ has infinite image. At every other $v\in T$ the inertia image of $\psi$ is nontrivial. Thus all $d_v$ are finite. Evaluation at an element attaining the minimum gives $\pi^{n+d_v}m_v=0$. Consequently a single modulus
$$
                 b=\pi^{n+\max_{v\in T}d_v}
$$
contains every cocycle and every local witness, using $O/(b)\simeq(K/O)[b]$, $u\mapsto u/b\bmod O$. Write $Z_x$ for the resulting $O/(b)$-valued cocycle. For $v\notin T$ it vanishes on $I_v\cap\ker\bar\rho_0$. Indeed $z_x$ is a coboundary on inertia, and the finite inertial characters of the diagonal have order prime to $\ell$ there, so they are trivial on that kernel. In particular $\lambda=1$ on it. The original construction uses a product of the local differences to clear all witnesses; nested ideals in the DVR give the maximum here. [Normalization and simultaneous witnesses][cocs] · [Local nontriviality][localnontriv]

<!--
% END RSL1
-->

## The two lower entries of the symplectic matrix

<!--
% BEGIN RSL2
-->

<span id="claim:RSL2"></span>Use zero-based indices. The split lift is
$$
 \rho_0=\operatorname{diag}(\alpha\Psi,\Psi,\alpha,1),\qquad
 \nu=\alpha\Psi,\qquad X=E_{20}+E_{31}.
$$
The alternating matrix $J$ has antidiagonal $(1,1,-1,-1)$. Direct multiplication gives $X^tJ+JX=0$, $X^tJX=0$, $X^2=0$ and $\rho_0(g)X\rho_0(g)^{-1}=\lambda(g)X$. There is an exact deformation over the ring $V_b=O[[Y]]/(bY)$:
$$
       \rho_x(g)=(1+Y\widetilde Z_x(g)X)\rho_0(g),
$$
where the tilde means any representative in $O$ of the finite cocycle value. Multiplying by $Y$ makes the choice immaterial. The cocycle law and $X^2=0$ give the group law, and the two identities involving $J$ give similitude $\nu$. The finite cocycle is locally constant, so the representation is continuous. The matrix preserves the two planes with indices $\{0,2\}$ and $\{1,3\}$, hence satisfies the block condition at the distinguished Frobenius. Both matrices at $g_0$ and $g_0^{-1}$ equal their split values. Thus the two marked corner equations for $\rho_x(g_0)+\nu(g_0)\rho_x(g_0)^{-1}$ hold exactly.

At $v\in T$ choose an integral lift $c_v$ of the local cobounding element in $O/(b)$. On $D_v$ the displayed family is the reduction of the following family over the domain $O[[Y]]$:
$$
       (1-Yc_vX)\rho_0(g)(1+Yc_vX).
$$
The coefficient of $Y$ is $(\lambda(g)-1)c_v X\rho_0(g)$, and the quadratic term is zero. This also verifies that the family and its origin lie on a common permitted local domain. The two maps from this domain are evaluation at $Y=0$ and the quotient to $V_b$. At $\ell$ all the ordinary projectors are polynomials in the marked local matrix. Conjugating that matrix conjugates each polynomial and hence preserves its flag and inertia equations. At $v\in T$ away from $\ell$ the conjugation preserves triviality on $I_v\cap\ker\psi$. Off $T$, triviality on $I_v\cap\ker\bar\rho_0$ follows from RSL1 and the same property of $\rho_0$. All relative frame matrices can be the identity. [Local domain and marking conditions][domains] · [Original local conjugation calculation][local] · [The source's finite first-order family][square]

Reduce the family further modulo $Y^2$. It now gives an origin derivation with values in $O/(b)$ on the framed representation algebra. Its local part lifts to an $O$-valued derivation by taking the coefficient of $Y$ in the local families over $O[[Y]]$. The lifted derivative has bidegree $(0,-1)$, the weight of the entries $20,31$, since the local algebras are topologically generated by representation entries and the other entries have zero derivative. On the relative power series variables lift the derivatives of this weight arbitrarily to $O$, and assign zero to all the other variables. Such an extension is possible before imposing the global relations because the relative variables are free over the local base there. The six cross-block equations at each framed place have nonzero first degree. Their integral derivatives vanish, so the extension descends across them to the source ring $R$. Write $R\twoheadrightarrow S_{\mathrm{rep}}$ for its marked representation quotient. Reduction modulo $b$ kills this entire kernel since it comes from the framed family satisfying all its equations. This constructs the required integral lift without any smoothness assumption on the global representation quotient. [Passage through the relative presentation][tower] · [The marked equations and the two surviving entries][marks]

<!--
% END RSL2
-->

## The integral cotangent quotient

<!--
% BEGIN RSL3
-->

<span id="claim:RSL3"></span>Let $A=\bigoplus_j R_{(0,j)}$, let $x_0:A\to O$ be the split point and put $\mathfrak a=\ker x_0$. Write $F_i\in A_{-1}$ for the negative-weight defining relations. The saturated cotangent lattice in weight $-1$ is the image $C_{-1}$ of $A_{-1}$ in $\mathfrak a/\operatorname{sat}_O(\mathfrak a^2)$, where saturation takes elements some nonzero scalar multiple of which belongs to $\mathfrak a^2$. Put $C=C_{-1}/\sum_iO[F_i]$. For every finite submodule $H_0\subset H$ as in RSL1 there is an $O$-linear injection
$$
                H_0\ \lhook\joinrel\longrightarrow\
                \operatorname{Hom}_O(C,(K/O)[b]).
$$

Indeed, restrict the integral derivative from RSL2 to $A$. The product rule kills $\mathfrak a^2$ and torsion-freeness of $O$ then kills its saturation. Reduction modulo $b$ kills $F_i$. We obtain a functional on $C$ with values in $O/(b)$. Its value on a homogeneous lift of the universal $20$ entry at $g$ is $(\alpha\Psi)(g)Z_x(g)$, and on the $31$ entry it is $\Psi(g)Z_x(g)$. The reduced derivative on $R$ factors through $S_{\mathrm{rep}}$. A continuous map out of this marked ring is determined by the representation entries: the relative frames have been set equal to the identity, and the local lifts at the framed places are then the restrictions of the global lift. This is also the uniqueness assertion of the framed universal property. Hence the reduced derivative is independent of the integral lifts. For classes $x,x'$ and $u,v\in O$, the reduced derivatives for $ux+vx'$ and the corresponding linear combination agree on every representation entry by RSL1 and the matrix formula. They agree on the ring, so our assignment is $O$-linear. The $20$ entries recover $Z_x$ since $(\alpha\Psi)(g)$ is a unit. This proves injectivity. [Determination by entries][mprime] · [Saturated cotangent comparison][compare]

If $C$ has finite length, $C^\vee=\operatorname{Hom}_O(C,K/O)$ is finite with the same elementary divisors as $C$. Every finite submodule of $H$ embeds in $C^\vee$. Each continuous cocycle into discrete $W$ has finite image by compactness, so every finitely generated submodule of $H$ is finite. The uniform cardinality bound $|C^\vee|$ now implies $H$ itself is finite. Applying the construction to $H$ embeds it in $C^\vee$. More precisely, for every $j\ge1$ the number of cyclic factors of $H$ of length at least $j$ is at most the corresponding number for $C$. Apply the embedding to $\pi^{j-1}H[\pi^j]$ and take residue-field dimensions. In particular the original length at $\ell N$ is bounded by $\operatorname{length}_O C$. Neither the maximum in RSL1 nor the ramification of $O$ introduces an additive term in this comparison. The intersection calculation bounds this same lattice by the trace differences at the two-sided marked points, under its finiteness and point hypotheses. [Intersection inequality](RANK_FOUR_INTERSECTION_MULTIPLICITY.md#claim:RIM4) [The original inequality][mprime] · [Orbit bound on the same cotangent quotient][orbit]

For example, take the fixed quadratic target of conductor $367$ at $\ell=3$. Every positive odd $e\ge3$ belongs to Case II because $3$ is exceptional and the corrected character has order two. Over $\mathbf Z_3$ its strict group is $\mathbf Z/3$ by SBE6. A finite coefficient DVR $O$ is free over $\mathbf Z_3$, and $(\mathbf Q_3/\mathbf Z_3)\otimes O=K/O$. In any such basis cochains, coboundaries and every local restriction act componentwise. Extension therefore gives $O/(3)$, of $O$-length $v_\pi(3)$ and normalized length one. Thus whenever $C$ has finite length, at least one of its elementary divisors has valuation at least $v_\pi(3)$. In particular the negative relation columns fail to span the saturated cotangent lattice modulo $\pi$ at every one of these twists. This example concerns the fixed quadratic character in the same rank-four construction. [The strict group for conductor 367](STICKELBERGER_BOUNDS_FOR_SELMER_EXPONENTS.md#claim:SBE6)

<!--
% END RSL3
-->

[mprime]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/MPrime.lean#L51-L120
[level]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ValProd.lean#L54-L103
[cocs]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ShaCoc.lean#L108-L157
[localnontriv]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ShaCoc.lean#L165-L197
[local]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ExistsLocalFirstOrderLifts.lean#L188-L218
[square]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ExistsQuotientDerivationOfShaCocycle.lean#L153-L217
[tower]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ExModel.lean#L127-L150
[marks]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ExModel.lean#L495-L520
[compare]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CommutativeAlgebra/GradedModulesLength/Mprime.lean#L38-L80
[orbit]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/GaloisRepIneqOfAllIrreducibleNonvanishing.lean#L141-L155
[road]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38527-L38539
[domains]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/DecompSigmaOrd.lean#L126-L164
