# The two Gaussian seeds on the prescribed ordinary Hecke modules

Fix the Gaussian CM field $L/F$, the mark, and $P=\bar\Psi$ of [GLE1](GAUSSIAN_LINKED_ENDPOINTS.md#claim:GLE1). Write $\epsilon=\epsilon_\ell$ and $\omega=\bar\epsilon$. Fix one coefficient embedding and the two classical seeds of LOS2–LOS4. We determine the Hecke characters of these seeds, including their values at the places above $\ell$. The values are needed because the support ideal acts on a module localized at an **ordered** residual system.

## From the CM representation to a point of the determinant ring

<!--
% BEGIN LHS1
-->

<span id="claim:LHS1"></span>For $n=2,3$ and either choice of distinguished place $v_*$ in [GLE3](GAUSSIAN_LINKED_ENDPOINTS.md#claim:GLE3), there is a point $x_{n,*}:B_{n,*}\to\overline{\mathbf Q}_\ell$ of the ordinary determinant ring of that level. Its determinant is that of $\rho_n=r_n\kappa_n$ and its ordered flag characters at $v\mid\ell$ are those of $r_n$ multiplied by the **same** $\kappa_n$. Here $r_n$ denotes the untwisted, paired seed on $G_L$, $\kappa_2$ is the character of LOS2, and $\kappa_3=\epsilon^{-1}$. [Original construction of the point from the paired seed][pair] · [The projection from the level group to the frame][levels]

Put $(w_i)=(1,-1)$ in rank two and $(w_i)=(1,0,-1)$ in rank three, with indices starting at zero. The residual polynomial on $g\in G_L$ is
$$
  \prod_i\bigl(X-\bar\kappa_n(g)P(g)^{w_i}\bigr).
$$
The individual factors give the reductions of the **ordered** characters on each local flag by [LOS2](LINKED_ORDINARY_SEEDS.md#claim:LOS2) and [LOS3](LINKED_ORDINARY_SEEDS.md#claim:LOS3). On inertia away from $\ell$, $r_n$ is diagonalizable with characters $(\chi')^{w_i}$, where $\bar\chi'=P$ there. Since $\chi'$ has order prime to $\ell$, it is trivial on $\ker P$ on this inertia. Thus $r_n$ descends to the sign kernel of the linked frame by its inertia quotient criterion. The level group surjects onto this sign kernel, compatibly with conjugation and our local embeddings. The pullback of the character on the level group used for the polarizing twist is $\kappa_n$ on $G_L$. Consequently the pullback of the twisted frame representation is exactly $\rho_n$. Its conjugate pairing has multiplier $\kappa_n\kappa_n^c=\epsilon^{1-n}$. [Frame projection and twist][levels] · [Original inertia factorization][factor]

The restriction of $\rho_n$ to inertia at each type place is diagonal with characters $t_i=\kappa_n(\chi')^{w_i}$ there. Each $t_i$ has order prime to $\ell$, since both factors have this property on inertia away from $\ell$. The equality $t_i=[\bar\kappa_n P^{w_i}]$ follows because a prime-to-$\ell$ root of unity reducing to $1$ equals $1$. In particular $\rho_n$ kills the simultaneous kernels of the prescribed residual inertia characters, including all inertia at $v_*$. The latter lies outside the conductors of the two seeds and of both twists. Finally, write the ordinary flag as $0=V_{-1}\subset V_0\subset\cdots\subset V_{n-1}$, with characters $\psi_i$ on the successive quotients. For independently chosen local elements $g_i$, the operator $\rho_n(g_i)-\psi_i(g_i)$ sends $V_i$ into $V_{i-1}$. Their product in increasing index order annihilates $V_{n-1}$, since its rightmost factor acts first. These are the mixed ordinary relations even when the flag is nonsplit. Continuity and a stable lattice give an integral determinant and integral characters. Polarization, the residual identities, the inertia kernels and the ordered relations now give $x_{n,*}$ by universality, after embedding the finite coefficient extension in $\overline{\mathbf Q}_\ell$. [Integral point and its ordered characters][pair] · [Verification of the tame kernels and reduction][tame]

<!--
% END LHS1
-->

## Vectors at the places away from the coefficient prime

<!--
% BEGIN LHS2
-->

<span id="claim:LHS2"></span>At each distinguished level, the cuspidal attachment $\Pi_n$ of $\rho_n$ admits a definite-unitary descent whose finite part has all the required vectors away from $\ell$. At a type place the coefficient lattice is the dual of the compact type for $\bigoplus_i t_i$ and zero monodromy. The multiplicity of each individual inertia character is retained. [Cuspidal attachments with local witness](LINKED_ORDINARY_SEEDS.md#claim:LOS4) · [Integral type and dual convention](ORDINARY_LOCAL_TYPES_AND_TRANSFER.md#claim:OBC1) · [Original converse from zero monodromy][type]

Indeed $L/F$ is unramified at finite places. The ordinary, prescribed type and distinguished places are all split, and $F$ contains a real quadratic field. Thus the definite unitary group of the indicated rank is available, with quasi-split local groups at finite places. In particular the real degree is even in rank two. Labesse's descent applied to the conjugate self-dual cuspidal $\Pi_n$ gives the definite infinity representation of the prescribed infinitesimal character. All nonsplit finite places are outside the seed conductors, so every corresponding base-change factor is spherical. At these places use the hyperspecial units as matching test functions in the descent trace identity. Their product projects onto the simultaneous hyperspecial invariants, and the spherical base-change side is nonzero. One therefore obtains a constituent spherical at all those places. Split local comparison determines the components at the other finite places. [Definite group and base change](ORDINARY_LOCAL_TYPES_AND_TRANSFER.md#claim:OBC2) · [Labesse, Theorems 4.2, 5.4 and 5.9][lab]

At a split place outside the conductors the Weil parameter is unramified with zero monodromy by the seed's local compatibility. This gives the hyperspecial vector. In particular at $v_*$ the same vector is fixed by the principal congruence subgroup that occurs in this level. At a split type place, [LOS4](LINKED_ORDINARY_SEEDS.md#claim:LOS4) gives toral support with zero monodromy for $\Pi_n$, and LHS1 identifies its inertia, including the common twist. The characterization in OBC1 gives $\operatorname{Hom}_{K_u}(\sigma_u,\Pi_{n,u})\ne0$ for the compact type $\sigma_u$. Equivalently $(\sigma_u^\vee\otimes\Pi_{n,u})^{K_u}\ne0$, with the descended local factor understood at the chosen split place. This works even if all the $t_i$ agree on inertia. After removing the common unit character the condition is spherical within that block. It also applies at a dyadic type place where the prime-to-$\ell$ characters may be wildly ramified. Taking a restricted tensor of these local vectors realizes the away-from-$\ell$ conditions simultaneously. [Trace comparison and local factors][occ] · [Original prescription for tame types][type]

<!--
% END LHS2
-->

## The ordered chamber eigenvalues in the two ranks

<!--
% BEGIN LHS3
-->

<span id="claim:LHS3"></span>Fix the selected completion $k=L_w$ above $v\mid\ell$, a uniformizer $\varpi$, and a local reciprocity lift $g$ of $\varpi$ in the geometric-Frobenius convention. Use the ordinary flag in LHS1. If its first untwisted character takes value $A$ at $g$, put $C=\kappa_n(g)$ and $E=\epsilon(g)$. The normalized chamber eigenvalues on a classical vector with this refinement are
$$
 \begin{aligned}
 n=2:\quad &(U_1,U_2)=(CA,\ C^2 E),\\
 n=3:\quad &(U_1,U_2,U_3)=(E^{-1}A,\ E^{-1}A,\ 1).
 \end{aligned}
$$
All are $\ell$-adic units. In particular the rank-three computation allows coincident chamber eigenvalues even before reduction. [Ordinary character weights and the unlinking test][weights] · [Original evaluation of the chamber operators][chamber] · [Weight normalization][unif]

Write $h_{\kappa,\tau}$ for the weight of $\kappa_n$ in the convention that $\epsilon$ has weight $-1$. The weight of $\psi_i$ is $h_{i,\tau}=h_{\kappa,\tau}-mw_i$ at each embedding $\tau$ of $k$, because the untwisted flag has inertia $\epsilon^{mw_i}$. In rank two the successive gap is $2m$, in rank three both gaps are $m$, with $m\ge2$. This proves strict increase and also $\psi_i\ne\epsilon\psi_j$ for all pairs, since the inertia character $\epsilon$ has infinite image and $m(w_i-w_j)\ne1$. For rank three the weights are explicitly $(1-m,1,1+m)$. [Algebraic character computation with the dual sign][weights]

Let $b_i$ be the smooth character given by $\iota^{-1}b_i(a)=\psi_i(g_a)\prod_\tau\tau(a)^{h_{i,\tau}}$, where $g_a$ is a reciprocity lift of $a\in k^\times$. The right side is locally constant by the weight formula. The ordinary flag, rank-one local comparison and local–global compatibility give the semisimple Weil characters $b_i$ for $\Pi_{n,w}|\det|^{(1-n)/2}$. To check that the indicated order gives a principal series, use $v_\ell(\ell)=1$ and let $e_k,f_k$ be the ramification index and residue degree. Each $\psi_i(g)$ is a unit. For $i\ne j$ the valuation of $\iota^{-1}(b_i/b_j)(\varpi)$ is $e_k^{-1}\sum_\tau(h_{i,\tau}-h_{j,\tau})$, of absolute value at least $2f_k$. A link of length one would have valuation $\pm f_k$. This excludes monodromy, and the principal series with normalized inducing characters $b_i|\cdot|^{(n-1)/2}$ in the desired order is irreducible. [Local comparisons and the principal-series criterion](ORDINARY_TWISTS_AT_THE_SEED.md#claim:OTS3)

At a depth through which the finite compact diagonal characters factor, evaluation at the identity of the induced model gives a simultaneous eigenfunctional. It is nonzero on the section supported on the Borel times the level subgroup, with value one at the identity and the prescribed compact diagonal transformation. For the double coset of $\operatorname{diag}(\varpi I_j,I_{n-j})$ one counts $q^{j(n-j)}$ upper unipotent cosets, where $q$ is the residue cardinality. The half-modulus and inducing twists then give $\prod_{i<j}b_i(\varpi)q^{-i}$. Dividing by the algebraic coefficient with exponents $h_{i,\tau}-i$ gives
$$
 U_j=\prod_{i<j}\psi_i(g)\left(\frac{N_{k/\mathbf Q_\ell}(\varpi)}q\right)^i
     =\prod_{i<j}\psi_i(g)\epsilon(g)^i .
$$
The second equality is cyclotomic reciprocity. In the finite-dimensional space of this level the commuting operators have a joint generalized eigenspace for the character seen by evaluation, and their commuting nilpotent parts on that space have a common kernel. This gives a common eigenvector, with the compact diagonal character seen by the same evaluation. In rank two the untwisted determinant is $1$ on $G_L$, so its two diagonal values are $(A,A^{-1})$. In rank three the untwisted values are $(A,1,A^{-1})$ and $C=E^{-1}$. Substitution gives the claimed two rows. Modulo the maximal ideal $A$ becomes $P(g)$ and $C$ becomes $\bar\kappa_n(g)$. This computes all chamber reductions in the residual localization. [Evaluation and common eigenvector][chamber] · [Cyclotomic reciprocity at a uniformizer][eps]

<!--
% END LHS3
-->

## Putting each seed on both base levels

<!--
% BEGIN LHS4
-->

<span id="claim:LHS4"></span>For each rank $n=2,3$, and for each of its two distinguished levels, let $M_{n,*}$ be the residual ordinary module and $J_{n,*}$ the kernel of the action of $B_{n,*}$ on it. Then $M_{n,*}\ne0$ and $J_{n,*}\subseteq\ker x_{n,*}$. Its determinant is the common twist of an irreducible normalized linked-frame representation, as required in the seed clause of the seven arithmetic conditions. [Base-level occurrence theorem in the original source][pt] · [The exact irreducible specialization required][ideal] · [Two choices in each rank][runs]

Combine the vectors of LHS2 with the ordinary eigenvectors of LHS3 and the infinity coefficient representation dual to the weight of $\Pi_n$. The resulting nonzero vector belongs to the classical weight fibre. Ordinary control at that arithmetic weight identifies the fibre of the ordinary family with the corresponding classical ordinary space. Spherical eigenvalues at good split primes reduce to the characteristic coefficients in LHS1. At the ordinary places the compact characters and the chamber reductions in LHS3 give exactly the ordered residual system. Thus the residual projector fixes the vector. It defines a characteristic-zero character on the Hecke image acting on $M_{n,*}$. [Ordinary control and its integral module](ORDINARY_AUXILIARY_HECKE_LEVELS.md#claim:OAL1) · [Determinant on ordinary functions](ORDINARY_AUXILIARY_HECKE_LEVELS.md#claim:OAL4)

Pull that character back to $B_{n,*}$. At good split Frobenii its polynomial is the polynomial of $\rho_n$ by spherical local–global compatibility. These conjugacy classes are dense in the level CM group, so their coefficients recover the entire continuous characteristic polynomial. In characteristic zero the associated determinant law is determined by its trace on group elements. Indeed the trace extends linearly to the group algebra, and Newton identities apply there after every scalar extension. At $v\mid\ell$, the diagonal eigencharacter on units, after the algebraic weight correction, recovers $\psi_i$ on the corresponding inertia quotient. The ratios $U_{i+1}/U_i$ for $U_0=1$, divided by $\epsilon(g)^i$, recover $\psi_i(g)$ even when consecutive chamber eigenvalues coincide. Units and a uniformizer generate $k^\times$ and their reciprocity images are dense in the local abelianization. Thus the pullback has the full determinant **and** the same ordered local characters as $x_{n,*}$. Universality identifies the two maps, which proves the asserted ideal containment. [Original arithmetic-point comparison][occ] · [Application to the linked seed][special]

For the matrix part, let $r'_n$ be the descent of $r_n$ to the sign kernel of the common frame. It is irreducible because its pullback along $G_L$ is irreducible. The untwisted trace and the untwisted ordinary characters descend along the frame projection of LHS1. The pairing is symmetric and nondegenerate, and each ordered matrix relation descends since its twisting factors are units. The normal-form construction for this frame therefore gives a representation conjugate to $r'_n$, with the marked generators in the prescribed coordinates. Conjugation preserves irreducibility and every characteristic coefficient. Twisting back by the level character recovers the specialization of the universal determinant. This gives the algebraically closed coefficient field, map killing $J_{n,*}$ and irreducible normalized representation in the original seed clause. [Normalized representative with the same twisted determinant][normal] · [Seed clause][ideal]

The rational prime $w$ of the Eisenstein congruence has already served to construct the two newforms. For each rank the two support arguments take their distinguished principal levels over distinct rational primes away from $2M|D_L|$ and the seed conductors. The formal two-run argument allows distinct choices for the two ranks as well. Each run uses its own base ring, module, and annihilator, with the same CM field, mark and rank-dependent twist. Since the proof used only the local conditions checked for either choice, it supplies the seed clause in both runs. Further split Taylor–Wiles levels enter the propagation argument. [The ranks and the order of the two choices in the source][runs]

<!--
% END LHS4
-->

[lab]: https://webusers.imj-prg.fr/~michael.harris/CBCM.pdf
[pair]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/PrSeedPtOf.lean#L72-L113
[levels]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/CRealEx.lean#L187-L213
[factor]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/PrSeedPtOf.lean#L152-L177
[tame]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/PrSeedPtOf.lean#L192-L216
[type]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TypesNZeroFinal.lean#L23-L46
[occ]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/JPTRow.lean#L32-L42
[weights]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/DiagonalCharactersRegularAlgebraicOfInertiaWeigh.lean#L68-L128
[chamber]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/OrdA.lean#L157-L245
[unif]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/UnifVal.lean#L68-L98
[eps]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PadicHodgeTheory/EpsArt.lean#L27-L42
[pt]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/JPTwA.lean#L20-L28
[ideal]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/SecondThirdPrimeConditionTransferAlt.lean#L59-L85
[runs]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TwoRuns.lean#L81-L109
[special]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/PrSeedPtOf.lean#L218-L238
[normal]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/UniversalMapsPointOfPolarizedFlaggedRep.lean#L162-L201
