# Ordinary functions at the three auxiliary levels

In the rank-four Case II comparison, put $L=FK$ for the CM field on a fitted tower with totally real part $F$. The following calculations apply to the definite unitary group of rank $n$, in particular to $n=4$ and to the rank-two constituent. Use the split places over $\ell$, the split tame type places, and a split distinguished place $v_0$ of odd prime norm $p\ne\ell$ with $p\nmid D_L$. The congruence level at $v_0$ is the kernel of reduction modulo $p$. At the tame places fix the free coefficient lattice realizing the specified type. The comparison uses its given action in forming functions. Identifying the Weil–Deligne parameters cut out by this type is an additional local representation-theoretic input. [Ordinary datum at the three levels][road] · [Comparison on the auxiliary tower](ORDINARY_HECKE_GENERALIZATIONS.md#claim:OHG1)

## The ordinary summand of the space of functions

<!--
% BEGIN OAL1
-->

<span id="claim:OAL1"></span>Let $A$ be a complete Noetherian local $O$-algebra with finite residue field of characteristic $\ell$, including the weight ring $O[[w_1,\ldots,w_{n[F:\mathbf Q]}]]$. At each coefficient place impose upper integral unipotent invariance and the inverse of the chosen continuous character of the compact diagonal torus. Away from $\ell$ impose the tame type and indicated level. Functions are adically continuous and modulo every precision invariant by lower unipotents of sufficiently high depth. Put $z=(\operatorname{diag}(\varpi_v^{n-1},\ldots,1))_{v\mid\ell}$ and write $N_+$ for the product of the upper integral unipotents. Act on functions by
$$
 U f(g)=\sum_{u\in N_+/zN_+z^{-1}} f(guz).
$$
The factorial powers $U^{m!}$ converge on each function at every coefficient precision to an idempotent $e$. Its image consists of the functions fixed modulo every precision by some positive power of $U$. This image and its specified simultaneous residual Hecke summand are finite free over $A$. [Original ordinary projector and freeness][ord]

Here are the level details. A double-coset stabilizer at any fixed compact full level is finite by discreteness of the rational points and compactness at infinity of the definite group. Its conjugate at $v_0$ belongs to $1+pM_n(\mathbf Z_p)$, a torsion-free group for odd $p$, by the convergent $p$-adic logarithm and its inverse. Thus the stabilizer is trivial. In particular all coefficient coordinates on the finite double-coset set can be prescribed independently. At precision $j$ choose $c\ge1$ killing the diagonal character on the torus congruent to one at depth $c$. Iterating $U$ gives the same sum with $z^a$ in place of $z$, since the upper coset partitions refine successively. For large $a$ it is invariant at that precision under the lower group of depth $c$. In fact for $y$ in this lower group, Iwahori factorization of $yu$ permutes the upper cosets modulo $z^aN_+z^{-a}$, with a diagonal correction congruent to one modulo depth $c$ and a lower correction still of depth $c$. Conjugating the latter past $z^a$ multiplies the $(i,j)$ coordinate, $i>j$, by $\varpi_v^{a(i-j)}$. This brings it into the invariance group of the original function. The permutation can also be seen by writing the finite quotient of cosets with Iwahori factors upper, diagonal and lower, and replacing only the upper group by $z^aN_+z^{-a}$. Left multiplication permutes its cosets. The terminal finite-level module is $U$-stable by the same calculation. Its values lie in the finite ring $A/\mathfrak m^j$. An endomorphism of a finite module has a stable image, acts invertibly there, and kills its complementary kernel after sufficiently many iterations. Factorial powers give the projection. The projections at successive precisions commute with reduction. [Original lowering of the level][level] · [Evaluation at fixed precision][structure]

Write $Y=e\mathcal F$, and $V_j$ for functions all of whose values lie in $\mathfrak m^j$. At precision one choose the finite coset representatives just described, including all coefficient coordinates. Evaluation gives $i:Y\to A^t$. Extend any assigned coordinates to functions and apply $e$, obtaining $\sigma:A^t\to Y$. To extend over $A$ when the diagonal character has deeper conductor than its reduction, use representatives for the lower-unitriangular factor at depth $c$ and assign values by the prescribed diagonal covariance. Iwahori factorization and the trivial stabilizers make this extension well defined, linear in its assigned values and congruent modulo $\mathfrak m$ to the finite-level extension. At higher precision the same procedure works with its own depth $c$. For $f\in Y$, one has $\sigma i(f)\equiv f\bmod V_1$ since $f$ is represented at that level and $ef=f$. If $f\in Y\cap V_j$, evaluate it at precision $j+1$ and lift using the projected higher-level extensions. Its values, and hence the coefficients of this expression, all lie in $\mathfrak m^j$. Replace each projected extension in the expression by $\sigma i$ applied to it. This changes the result by $V_{j+1}$. Thus every such $f$ agrees modulo $V_{j+1}$ with $\sigma(a)$ for some $a\in\mathfrak m^j A^t$. Starting at degree zero or degree $j$ and summing successive corrections shows $\sigma$ surjective and $Y\cap V_j=\mathfrak m^jY$. Nakayama and finite generation make $\sigma i$ an automorphism. Hence $i$ splits and $Y$ is free over the local ring $A$. The commuting good Hecke and ordinary torus operators generate a finite commutative algebra inside $\operatorname{End}_A Y$. Its local factors split by idempotents over the complete local base. The simultaneous summand at the prescribed system is a direct summand, so it too is finite free. [Original evaluation and lifting argument][abstract] · [Roadmap B6.48cb][freeroad]

<!--
% END OAL1
-->

## The diamond action and its integral norm

<!--
% BEGIN OAL2
-->

<span id="claim:OAL2"></span>At each split auxiliary place of residue cardinality $Q_j$ use the maximal compact, the upper Iwahori, and the subgroup of the Iwahori on which the diagonal residue has trivial image in its maximal $\ell$-power quotient. The deep cover of the Iwahori level has deck group
$$
       \Delta=\prod_{j,i}\mathbf Z/\ell^{v_\ell(Q_j-1)} .
$$
The ordinary module at the deepest level, including its common residual and prescribed ordered-root summand, is free over $A[\Delta]$. Coinvariants identify by the norm with its invariants, the matching Iwahori summand. In particular the norm requires no inverse of $|\Delta|$.

For the proof take a section of the deep cover on a finite double-coset set using principal level at $v_0$. Its translates are disjoint and exhaust that covering. Extend the sheet indicators to coefficient functions using the compact transformations at $\ell$, so multiplication by each indicator preserves the space of adic functions. This may be done on any one common Iwahori level at $\ell$ and then pulled back to all deeper levels. Let $e_1$ be multiplication by one sheet indicator followed by the ordinary projector at $\ell$, restricted to ordinary functions. The projector commutes with $\Delta$, whose action is away from $\ell$. Thus $\sum_{d\in\Delta} d e_1 d^{-1}=1$ on the full ordinary module $Y_1$. Consequently the action map $A[\Delta]\otimes_A Y_1\to Y_1$ has the $A[\Delta]$-linear section
$$
           v\longmapsto\sum_{d\in\Delta}d\otimes e_1(d^{-1}v).
$$
OAL1 makes its source free over the group ring. The commuting residual and root idempotents on the deepest level are $\Delta$-equivariant, so their images are projective as well. The finite group ring is local, since reduction gives the group algebra of an abelian $\ell$-group over a field of characteristic $\ell$ with nilpotent augmentation ideal. Projectivity gives freeness. On the regular module the norm takes the coinvariant basis vector to the invariant basis vector $\sum_d d$. This remains an isomorphism on free modules and their summands. Since $\Delta$-invariant functions descend to the Iwahori level, the norm gives the claimed description of augmentation. Scalar extension in the added variable $s$ preserves it. [Original sheet projection and norm][sheets] · [Three-level calculation][sheetroad]

<!--
% END OAL2
-->

## Integral maps from spherical to ordered Iwahori vectors and back

<!--
% BEGIN OAL3
-->

<span id="claim:OAL3"></span>At one split place write $M,V$ for the spherical and Iwahori modules at the same away level. Write $i:M\to V$ for inclusion and $T:V\to M$ for the unnormalized coset sum. Let $u_1,\ldots,u_n$ be the Bernstein root operators, with the elementary symmetric functions acting on spherical vectors by the signed coefficients of their monic Hecke polynomial. Let $D$ be its ordered splitting algebra over the spherical coefficient ring $B$, with roots $x_i$. There are maps $D\otimes_B M\rightleftarrows V$ compatible with the root operators whose composites in both orders are multiplication by
$$
            f_Q(x)=\prod_{a\ne b}(x_a-x_b)(x_a-Qx_b).
$$
They are defined integrally including at coincident roots.

The forward map is $p\otimes v\mapsto p(u)i(v)$. For the reverse map put $\Delta(x)=\prod_{a<b}(x_b-x_a)$ and $H=\prod_{a<b}(x_b-Qx_a)$. In the polynomial representation of the affine Hecke algebra the spherical sum $E=iT$ acts by
$$
            E(p)=\Delta^{-1}\sum_{\sigma\in S_n}\operatorname{sgn}(\sigma)\,\sigma(Hp).
$$
Indeed the Iwahori Bruhat cells give $E=\sum_\sigma T_\sigma$ for Iwahori volume one. The adjacent simple generator in these root coordinates acts by $T_s p=Q s(p)+(Q-1)x_a(p-s(p))/(x_a-x_{a+1})$. The relation $T_sE=QE$ makes the output symmetric. In the permutation expansion over the rational function field the coefficients are therefore all translates of the identity coefficient. Only the longest word contributes to its own permutation, and its reduced word crosses every pair once, giving coefficient $w_0(H/\Delta)$. This determines the asserted sum. The Bernstein basis and the triangular expansion in permutations with nonzero leading coefficients make the polynomial representation faithful. The alternating numerator is divisible by $\Delta$, so these formulas give integral polynomial identities before specializing. [Haines–Kottwitz–Prasad, Bernstein presentation][hkp] · [Original integral comparison][hk]

For each subset $A$ of the pairs $a<b$ put $a_A=\prod_{(a,b)\in A}x_b$ and $c_A=\prod_{(a,b)\notin A}(-x_a)$. Then
$$
 \sum_A a_A\sigma(c_A)=\prod_{a<b}(x_b-x_{\sigma(a)})
 =\begin{cases}\Delta,&\sigma=1,\\0,&\sigma\ne1.\end{cases}
$$
For a nonidentity permutation take $a$ with $\sigma(a)>a$. The preliminary reverse map is $v\mapsto\sum_A a_A(x)\otimes T(c_A(u)v)$. It intertwines the root actions: in the tensor with two lists of roots of the same universal polynomial, $(x_i-y_i)\sum_A a_A(x)c_A(y)=0$. To check this identity substitute every permutation of $x$ for $y$. The ordered splitting algebra is free by successive monic root adjunction and becomes the product over those permutations over the generic fraction field, so the substitutions detect the identity integrally. On $V$, the subset identity gives $\sum_A a_A E c_A=H$. On $p\otimes m$, the same alternating sum applied to $Hc_A p$ gives $Hp\otimes m$, using that each finite simple generator acts by $Q$ on $m$. Both composites thus multiply by $H$. Multiply the reverse map by $f_Q/H$, a polynomial, to obtain the stated multiplier. At several places repeat the calculation in the commuting local Hecke algebras. Intertwining with the away and root operators lets the resulting maps restrict to the two matching localized summands. [Original multivariable maps][multi] · [Roadmap B6.48i][hkroad]

<!--
% END OAL3
-->

## The determinant acting on ordinary functions

<!--
% BEGIN OAL4
-->

<span id="claim:OAL4"></span>Let $T$ be the subalgebra of endomorphisms of the residual ordinary module generated by the weights, good spherical operators and unit chamber operators above $\ell$. Use algebraic weight zero. We require the following arithmetic input on their constituents. Definite unitary base change gives the indicated polarized cuspidal constituents with the base-change twists. Their Galois representations have the spherical polynomials at good inverse Frobenii. At split coefficient places they are potentially semistable, with the local toral Weil polynomials and the labelled filtration jumps of their algebraic normalization. The tame types select diagonal inertia with the prescribed characters and zero monodromy on the cuspidal factors. Then the spherical and chamber data give the action of the universal polarized ordinary determinant ring $B_0$ on the base module $M_0$. The same construction at auxiliary level allows ramification at the auxiliary places. The compact types, strong transfer, power of the local norm and separated-place comparisons on these constituents are verified in [OBC1–4](ORDINARY_LOCAL_TYPES_AND_TRANSFER.md#claim:OBC4). The argument below explains why one flag at each coefficient place satisfies all the translated trace tests simultaneously. [Original determinant action][core] · [Original ordinary relations][relations] · [Classical inputs and their use][classroad]

For a finite-character specialisation $x:A\to O'$ into the integers of a finite extension, there is a coefficient map $j:O'\otimes_A Y\to Y'$, where $Y'$ is the ordinary space for $x\theta$. Each precision-one coordinate extension of OAL1 specializes to an extension of the same residual coordinates. Projecting commutes with specialization by the finite-sum construction. Write $w_i$ for the projected extensions over $A$, and $e_i$ for evaluations. The reverse map $f'\mapsto\sum e_i(f')(1\otimes w_i)$ composes with $j$ in either order to give an automorphism: in one order this is the base change of $\sigma i$ from OAL1, and in the other it is an endomorphism lifting the identity on the residual ordinary space. Nakayama applies to the finite free modules on both sides. This proves scalar control. Because $x\theta$ has finite order, choose a single depth $c$ killing its diagonal congruence subgroup exactly. The contraction in OAL1 implies every ordinary function is lower-invariant at this depth modulo every precision, hence lower-invariant there integrally. Such functions form a classical space of finite-level functions with the prescribed compact torus action. Projection to its ordinary part gives $Y'$; every classical ordinary function conversely satisfies the defining ordinary condition of OAL1. This establishes the control needed here for weight zero. [Original scalar base change][bc] · [Arithmetic-weight comparison][controlroad]

Work at finite-character specialisations with the unit characters at each fixed $v\mid\ell$ pairwise different. These separate the weight ring, a power series domain on independent coordinates for the free part of the units. Indeed all finite characters together separate its completed group algebra by Fourier inversion at each finite quotient after extending scalars. Fix a free generator at each $v$. In the completed group algebra multiply the element being tested by the product of all pairwise differences of the character values on those generators, including the fixed twists. At a collision this product vanishes. At every other specialisation vanishing follows from the test. The product is nonzero by independence of the coordinates, hence can be cancelled. The OAL1 basis then detects an endomorphism by its matrices over those fibres. In the classical decomposition the ordinary projection injects each local ordinary space into its upper-unipotent Jacquet module: the kernel consists of sums of unipotent differences, killed by averaging over a sufficiently large compact upper unipotent. On integral-unipotent invariants that average, followed by translation, is a nonzero scalar times a power of the invertible ordinary operator. The ordered unit characters in the image are distinct. Principal series with these characters is irreducible since no pair is an unramified norm twist, and only one permutation in the Jacquet filtration has this ordered restriction to units. Hence the ordinary chamber operators act by scalars on each constituent, including on its multiplicity space. Good spherical operators are scalar there as well. These classical characters separate $T$. At auxiliary level the extra root operators can have nilpotent parts, which are treated in OAL6. [Original separation][separation] · [Bernstein–Zelevinsky, geometric lemma][bz] · [Zelevinsky, irreducibility][zel]

For $0\le i<n$, prescribe $\psi_{vi}\varepsilon_\ell^i$ by the inverse compact diagonal character in coordinate $i$ and by $U_{v,i+1}/U_{v,i}$ on the reciprocity lift of a uniformiser, where $U_{v,0}=1$. The unit condition gives finite image modulo every precision, so local reciprocity gives a continuous character. At a selected fibre let $\omega_i$ denote the smooth Weil character in algebraic normalization ordered by its unit restriction. The chamber with $j$ initial uniformisers has upper-unipotent index $q_v^{j(n-j)}$. Its normalized action is $\prod_{i<j}\omega_i(\varpi_v)q_v^{-i}$. With these normalizations the rank-one comparison gives $\kappa_i=\psi_{vi}$ in the fibre the Weil character $\omega_i$ and labelled jumps $h_{i,\tau}=i$. The assumed local comparisons use this same normalization.

The inertia isotypic lines in the Weil–Deligne space are distinct and each inertia character extends to the Weil group. Comparing traces of a Frobenius times an inertia element identifies its scalar on each line, by independence of the inertia characters. Monodromy commutes with inertia and acts nilpotently on each line, hence vanishes. Twist by $\kappa_0^{-1}$. The first line of the period module has trivial Weil character and Newton number zero. All labelled jumps of the ambient filtration are nonnegative, so its induced Hodge number is nonnegative. Weak admissibility bounds this number above by zero. Every labelled jump of the line must therefore vanish. Over a semistabilizing extension the line is weakly admissible, and the filtered-module equivalence produces a subrepresentation. Full faithfulness descends its inclusion, giving the trivial subrepresentation of the twist. Untwist, take the quotient with its quotient filtration, and repeat with its least remaining labelled jump. This constructs the flag. Ordered multiplication of the deviations $r(g_i)-\kappa_i(g_i)$ takes the last flag space down successively to zero. Left multiplication by $r(h)$ and trace give every translated ordinary relation. [Colmez–Fontaine, Theorem A][cf] · [Ordered local flag][flagroad]

Embed $T$ in the product of the classical fields given by separation. Its image is closed since $T$ is finite over a compact coefficient ring. The characteristic coefficients of the product Galois representation lie in $T$ on good Frobenii and hence on all group elements by continuity and Chebotarev density. Amitsur's integral formula for a determinant on a sum expresses its coefficients through characteristic coefficients of words. Thus the determinant law takes values in $T$, also after extension of its scalar argument; the same density argument identifies its residual law. The polarization, tame-kernel and translated ordinary relations hold in $T$ by the individual representations and the separation just proved. The universal property gives the required action. Its kernel on the base module is precisely $J_0=\operatorname{Ann}_{B_0}M_0$. For $M_0=0$ the annihilator is the unit ideal. [Chenevier, Lemma 1.12(ii)][ch] · [Original construction of the integral law][det]

<!--
% END OAL4
-->

## Comparing at a specified weight precision

<!--
% BEGIN OAL5
-->

<span id="claim:OAL5"></span>Fix a common auxiliary system and its maps from the group used to define $R$ to the groups of each finite level. Assume their augmentation maps on determinant data and ordered local characters are compatible with forgetting the auxiliary places, and that in every fixed finite quotient of the base group the auxiliary inverse Frobenii eventually have the images of the chosen $s_j$. Here and below eventual agreement can be taken along the ultrafilter used in OHG1. Then OAL2 and OAL3 supply the two $R$-linear maps required there at every fixed augmentation precision.

Indeed, put $\Lambda=O[[s,w_1,\ldots,w_d]]$, with maximal ideal $\mathfrak l$. Extend $M_0$ by the scalar $s$. Modulo $\mathfrak l^k$ this is a finite module. The image of the local coefficient ring $B_0[[s]]$ in its endomorphisms is a finite local Artinian ring if the module is nonzero, so some power of its maximal ideal kills the module. By continuity there is a finite quotient of the base group determining the characteristic coefficients on this module. Take the levels where the auxiliary Frobenii have the required images in that quotient. The two lists of monic splitting equations on the module now have the same coefficients. Successive monic adjunctions identify the two splitting modules by sending each ordered root to the root in the same slot. The residual factors agree since finite algebras over the complete local base lift idempotents uniquely. Equivalently, at the truncated precision both root constructions are the same algebra over the finite image ring, with the same factor selected. Thus the spherical splitting module in OAL3 becomes the fixed $X/\mathfrak l^kX$ of OHG1. OAL2 identifies its Iwahori partner with $M_N/(Y+\mathfrak l^k)M_N$. The maps already commute with weights, away Hecke coefficients and ordered root operators. OAL4 and the common-cover compatibility on determinant and character data give equivariance for the other coefficient action: on good polynomials the action is spherical, on ordinary characters it is given by units and the chamber operators, and the continuity and integral determinant formula of OAL4 extend this equality to the group-algebra coefficients. The $y_{ji}$ act by zero on both sides. Since $Q_j\equiv 1\pmod {\ell^N}$ the product multiplier $f_N=\prod_jf_{Q_j}$ becomes $f=\prod_{j,a\ne i}(x_{ja}-x_{ji})^2$ at this precision. The resulting maps compose to multiplication by $f$ in each direction. The congruences on norms and the simultaneous matching of Frobenii are requirements on the chosen system of auxiliary primes. [Original finite-free truncations][freeq] · [Original augmentation comparison][comparison] · [Common auxiliary group and matching][matchroad]

<!--
% END OAL5
-->

## The trace relation before taking the patching limit

<!--
% BEGIN OAL6
-->

<span id="claim:OAL6"></span>Use the auxiliary-place local compatibility for each classical constituent: the ordered Frobenius and diamond eigencharacters in its upper-unipotent Jacquet module match its local Weil–Deligne parameter. Use the injection of the deep Iwahori-fixed component into this Jacquet module. Its torus factors are subquotients of the Jacquet filtration of a principal series, hence have at most $b=n!$ successive characters by the geometric lemma. This bound is for one local constituent, so global multiplicity does not change it. The classical coefficient control of OAL4 detects operator identities on the integral free module by testing the full classical fibres.

On a joint generalized eigenspace write $u_{ja}=\alpha_{ja}+e_{ja}$, where $\alpha_{ja}$ is the ordered Frobenius eigenvalue. The commuting $e_{ja}$ satisfy $e_{ja}^b=0$. Diamonds act semisimply, being of finite order in characteristic zero. If two roots coincide, or two have ratio $Q_j$, one factor of $f_N$ is a linear combination of two commuting nilpotents of exponent $b$. The binomial formula gives $f_N^{2b}=0$ there. Otherwise, at every place the Frobenius eigenspaces are lines, monodromy vanishes since it connects roots of ratio $Q_j$, and the tame generator $\tau_j$ acts on line $i$ by $1+y_{ji}$. Thus, writing $\phi_j$ for the chosen inverse Frobenius on the attached representation,
$$
       \prod_{a\ne i}(\phi_j-\alpha_{ja})(\tau_j-1-y_{ji})=0 .
$$
Moreover $(X-u_{ja})^{2b+1}$ is divisible by $X-\alpha_{ja}$, by evaluation at $\alpha_{ja}$. It follows on every constituent, including the coincident cases through the preceding multiplier, that
$$
 f_N^{2b}\operatorname{tr}\!\left(
       \left(\prod_{a\ne i}(\phi_j-u_{ja})\right)^{2b+1}
           (\tau_j-1-y_{ji})\right)=0 .
$$
The formula for the unpowered translated tests used in the limit works as well. Write $r_N$ for any test obtained by placing a group element $h$ on the left of the unpowered product inside the trace, or on the left of $\prod_a(\phi_j-u_{ja})$. In the second case substituting the Frobenius eigenvalues gives the characteristic polynomial evaluated on Frobenius itself, hence zero. At a noncolliding point replacing all $u_{ja}$ by $\alpha_{ja}$ gives zero, by the line identity before taking trace. Consequently $r_N$ belongs there to the ideal generated by the $e_{ja}$, with the determinant trace scalars fixed on this constituent. If there are $q$ places this ideal has zero power $1+nq(b-1)$, by counting exponents in any monomial. Choosing $E=\max(2b,1+nq(b-1))$ proves $(f_Nr_N)^E=0$ uniformly, and classical control proves this integrally. The polarisation, ordered ordinary and tame-kernel tests already vanish by OAL4. [Original polynomial identity][polynomial] · [Original nilpotence at auxiliary level][nil] · [Local relation on the Hecke module][local]

To apply this to an element $r$ of the defining set of relations in the limit ring $R$, one needs the following stronger common-cover comparison before augmentation. At each maximal-ideal precision $c$, the lifts of the group elements occurring in that test, the ordered roots, tame generators, local characters and cyclotomic factors must give a lift of the finite-level annihilator $(f_Nr_N)^E$ congruent to $(fr)^E$ modulo $\mathfrak m_R^c$ on an eventual set. This is a condition on finite quotients of the common covering group and its level maps. This includes the translated traces of $[k]-1$ for elements $k$ of the kernel defining the limiting group: in the fixed quotient the approximating relation is the trace of a difference acting trivially at that level. OAL5 tests only the augmented modules.

Here is why this precision suffices. At augmentation, $X/\mathfrak l^kX$ is finite, so some $\mathfrak m_R^d$ kills it. The two maps of OAL5 imply $f\mathfrak m_R^d M_N\subseteq(Y+\mathfrak l^k)M_N$ at those levels. Raising this ideal containment to the $a$-th power on the module gives
$$
       f^a\mathfrak m_R^{ad}M_N\ \subseteq\ (Y^a+\mathfrak l^k)M_N .
$$
Use the comparison at $c=ad$. Multiplying the difference between $(fr)^E$ and its finite-level annihilator by $f^a$ makes it zero at this truncated precision. This conclusion holds for every $k$, with the same $a$ and $E$. Hence $f^a(fr)^E$ kills the sequence module $L_a$ of OHG1. Inverting $f$ kills $r^E$ as an operator on each localized $L_a$, and then on their inverse limit. This proves the radical inclusion needed for ordinary Hecke support. The surviving arithmetic inputs are the common-cover finite-quotient matches, the definite base change and the stated local Galois and type comparisons. The dimension and Selmer hypotheses on the marked curves enter separately in OHG2–OHG5. [Original comparison at arbitrary maximal-ideal precision][patch] · [Arithmetic finite-level relations in the Roadmap][annroad]

<!--
% END OAL6
-->

[ord]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeckeAlgebras/OrdinaryHeckeCharacters/OrdFree.lean#L441-L481
[level]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeckeAlgebras/OrdinaryHeckeCharacters/UOpLevel.lean#L70-L93
[structure]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeckeAlgebras/OrdinaryHeckeCharacters/OrdFree.lean#L295-L437
[abstract]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeckeAlgebras/OrdinaryHeckeCharacters/OrdFree.lean#L106-L242
[sheets]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeckeAlgebras/OrdinaryHeckeCharacters/OrdProj.lean#L379-L499
[hk]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/AlgebraTools/HkDualEx.lean#L14-L41
[multi]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/NilpotentLevelLowering/MultiTwo.lean#L174-L314
[core]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/OrdCoreH.lean#L20-L61
[relations]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/HeckeDeterminantSatisfiesDeformationRelations.lean#L15-L35
[separation]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TCoreSep.lean#L37-L66
[det]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TCoreDet.lean#L291-L322
[bc]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeckeAlgebras/OrdinaryHeckeCharacters/OrdBCMapOrd.lean#L198-L232
[freeq]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/AnnihilatorBaseChange/FreeNQuot.lean#L29-L44
[comparison]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/AnnihilatorBaseChange/EventuallyExistsPatchedModuleQuotientMaps.lean#L193-L239
[polynomial]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/ReductionOfPolynomialElementPow.lean#L105-L130
[nil]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/TheoremsMuLinked/NilpotentHeckeOperators/NilKill.lean#L130-L151
[local]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/LocOkLevelModuleOfThetaData.lean#L118-L153
[patch]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/AnnihilatorBaseChange/PmodEx.lean#L69-L94
[road]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L13806-L13830
[freeroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39242-L39252
[sheetroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39282-L39293
[hkroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39190-L39217
[classroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39254-L39278
[flagroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39219-L39228
[controlroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39301-L39324
[matchroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39468-L39478
[annroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39493-L39500
[hkp]: https://www.math.umd.edu/~tjh/IHA.apr.09.pdf
[bz]: https://www.numdam.org/articles/10.24033/asens.1333/
[zel]: https://www.numdam.org/articles/10.24033/asens.1379/
[cf]: https://www.imo.universite-paris-saclay.fr/~fontaine/CF.pdf
[ch]: https://doi.org/10.1017/CBO9781107446335.008
