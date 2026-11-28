# The fixed-weight points and the ordinary refinement of the seed

Let $L/F$ be the CM extension on the fitted layer. It is unramified at finite places. The coefficient places, tame type places and the distinguished place $v_0$ all split. For each of the two choices of $v_0$ use the definite unitary group, tame type lattice and principal level at $v_0$ of [OAL1](ORDINARY_AUXILIARY_HECKE_LEVELS.md#claim:OAL1). Write $M$ for its residual ordinary module at the base level, $W$ for its weight ring, and $B\twoheadrightarrow T\subset\operatorname{End}_W(M)$ for the universal ordinary determinant action, with kernel $J$. We first determine $J$ from finite-character specializations. We then construct the point of this same algebra associated to the ordinary cuspidal seed.

## Detecting the ideal at consecutive weights

<!--
% BEGIN OTS1
-->

<span id="claim:OTS1"></span>Fix the labeled weights $h_{i,\tau}=i$ for $0\le i<n$ at all chosen embeddings. Let $\mathcal X$ consist of the classical ordinary systems on $M$ at these weights whose finite diagonal characters at each coefficient place are pairwise distinct on units. Then
$$
                       J=\bigcap_{x\in\mathcal X}\ker(x:B\to\overline{\mathbf Q}_\ell).
$$
For $M=0$ both sides are $B$. For $M\ne0$ the equality detects the ideal itself, including its integral structure. [Original determinant criterion][dense] · [Separation on the actual ordinary module](ORDINARY_AUXILIARY_HECKE_LEVELS.md#claim:OAL4)

Indeed the algebraic exponents of the compact torus character are $h_{i,\tau}-i=0$. After fixing the characters on local torsion, $W$ is the completed group algebra of the product of the free pro-$\ell$ local unit groups, with one copy per label and per chosen place. All finite characters together detect $W$. On any finite quotient Fourier inversion over $\overline{\mathbf Q}_\ell$ detects every group-algebra coefficient, then passage to the inverse limit recovers an element of $W$. At every place choose one generator of the free part of the unit group. Multiply a candidate vanishing element by the product of the pairwise differences of the universal compact characters on these generators. Each difference is nonzero since the two free coordinates vary independently, and $W$ is a power series domain. Every test with a collision kills the product, and all other tests under consideration kill the candidate. Cancelling the product shows that the selected weights detect $W$. [Original finite-character weights][weights]

There is a second condition needed to pass from weights to classical eigencharacters. In each selected fibre the operators generating $T$ must act semisimply. OAL4 proves this on the base module. At a split coefficient place the ordinary part injects into the upper-unipotent Jacquet module. Distinct characters on the units exclude unramified norm ratios. The resulting principal series is irreducible and its Jacquet filtration contains each ordering once. The chosen ordering on the units selects one of these lines. Thus every chamber operator is scalar on that line, and on all copies of it in a given automorphic constituent. The good spherical operators are scalar as well. The classical ordinary fibre is the direct sum of these simultaneous eigenspaces by the control isomorphism. In particular an element of $T$ annihilated by all the selected eigencharacters has zero matrix on every selected fibre. Write its matrix in a $W$-basis of the free module $M$. Each entry vanishes by the preceding paragraph, proving the equality. [Original matrix-entry argument][sep] · [Classical control](ORDINARY_ARITHMETIC_POINTS.md#claim:OAP1)

<!--
% END OTS1
-->

## Twisting without changing the integral support

<!--
% BEGIN OTS2
-->

<span id="claim:OTS2"></span>Let $\beta:G_L\to1+\mathfrak m_O$ be the torsion-free-image character constructed in [OTP4](ORDINARY_TOWER_PROPAGATION.md#claim:OTP4), with coefficients enlarged as there. It satisfies $\beta^c=\beta^{-1}$ and is unramified away from $\ell$. The automorphism $\tau_\beta$ of $B$ that multiplies the eigencharacters of the determinant and the ordered local characters by $\beta$ satisfies $\tau_\beta(J)=J$. The same statement holds at each of the two original distinguished levels. We prove the finite-order assertion with the precise compatibility required by the level. [Original local twist conditions][twcon] · [Twisting a classical point at the specified level][twist] · [Original parity correction at the seed][twroad]

Let $\zeta$ be a finite $\ell$-power-order character of the level group, conjugate-inverse, trivial on tame and distinguished inertia and on the prescribed $\ell$-primary torsion of the local ordinary units. Such characters preserve the residual labels. Their unique square roots in the group of $\ell$-power roots of unity are also conjugate-inverse. By reciprocity the square root gives a finite Hecke character $\alpha$ of $L$. Restrict it to norm-one ideles and compose it with the unitary determinant. On a split pair the determinant $a$ on the chosen factor occurs as $(a,a^{-1})$. The two local factors of $\alpha$ are inverse under conjugation, so their product here is $\alpha_w(a)^2=\zeta_w(a)$. At nonsplit finite places outside the level the determinant of the compact subgroup is a unit and this character is unramified. At tame places the compact type is preserved, and at $v_0$ the prescribed principal-level vector persists. Finite characters are trivial on the connected archimedean factors.

Tensoring a classical constituent for $x\in\mathcal X$ with this determinant character changes each ordered ordinary character $\psi_{vi}$ to $\zeta_v\psi_{vi}$. Compact weight characters change by the inverse finite factor, in the convention of OAL4. Their finite parts are still pairwise distinct since the common factor cancels in every ratio. If $g_\varpi$ corresponds to a local uniformizer, the chamber operator with $j$ initial uniformizers acquires the factor $\zeta(g_\varpi)^j$, a unit reducing to one. At a sufficiently deep level at $\ell$ the twisted vector therefore belongs to the same completed ordinary module and residual summand. Its good characteristic polynomials are the scalar twists of the old ones. The original determinant action and continuity identify the determinant at every group element, and units and a uniformizer identify the ordered local characters. Thus the twisted point also kills $J$.

For any precision $N$ the reduction of $\beta$ modulo $\mathfrak m_B^N$ factors through a finite abelian $\ell$-quotient $Q$ of the level group. Its factoring character on local units kills torsion since $\beta$ has torsion-free image before reduction. Consequently every character of $Q$ satisfies the preceding compatibility. Twist the universal pair by the tautological group element of $O[Q]$, giving a map $B\to B[Q]$. The target is finite local over $B$, with residual augmentation since $Q$ is an $\ell$-group. For $b\in J$, evaluate at any $x\in\mathcal X$. Every character of $Q$ then kills the image of $b$ by the finite-order assertion. Fourier inversion over the characteristic-zero field puts each group-algebra coefficient in $\ker x$. OTS1 puts every coefficient in $J$. Sending the tautological group elements to the values of $\beta$ at precision $N$ now gives $\tau_\beta(b)\in J+\mathfrak m_B^N$. Intersect over $N$ and apply the same proof to $\beta^{-1}$. This proves equality on $B$ before passing to any generic fibre. [Original group-algebra twist][univtw]

<!--
% END OTS2
-->

## From an ordinary cuspidal attachment to an actual Hecke point

<!--
% BEGIN OTS3
-->

<span id="claim:OTS3"></span>Take the corrected rank-four seed with integral labeled ordinary weights on the chosen factors. Let $x$ be its point of $B$ and $\rho$ its representation of $G_L$. Use the regular algebraic conjugate self-dual cuspidal attachment of [RHS4](RANK_FOUR_HILBERT_SEED.md#claim:RHS4) after its algebraic twist. Assume the ordered flag has weights $h_{0,\tau}<\cdots<h_{n-1,\tau}$ with gaps at least two, as in the corrected seed. Use its actual away-from-$\ell$ conditions, namely unramifiedness outside the specified type places and at $v_0$, and triviality on $I_u\cap\bigcap_i\ker\bar d_i$ at each type place. Then $M\ne0$ and $x(J)=0$. This uses the definite unitary descent and the published local comparisons below. The arithmetic-point statement in the archive allows gaps of one under the additional noncritical ratio test. Only the stronger gaps at this seed are needed here. [Original arithmetic-point hypotheses][pt] · [Original twisted seed application][birth] · [Brox's comparison of the arithmetic-point construction][brox]

Write $\Pi$ for the attachment. At the type places the surviving inertia quotient embeds into the product of the residual character images. It is abelian of order prime to $\ell$. The inertia characters of $\rho$ there are consequently the Teichmüller lifts with their original multiplicities, and the monodromy operator is zero. Local compatibility away from $\ell$ gives these same parameters for $\Pi$. The definite descent of Labesse applies over $L/F$, unramified at all finite places, with $[F:\mathbf Q]\ge2$, compact group at infinity and quasi-split groups at finite places. At inert finite places $\Pi$ is unramified. Taking spherical idempotents there in the trace identity for the descent gives a representation spherical at those places. The cuspidal base change has strong local comparison at split places and the prescribed infinitesimal character at infinity. At $v_0$ a spherical vector has principal level. At a split type place group the unit characters by equality. In each block the parameter with its common character removed is unramified with zero monodromy, so the corresponding representation is spherical. Different blocks have disjoint inertial character classes. Their twisted parabolic product is irreducible by the segment classification. Restriction to the maximal compact group contains the compact induction from the compact parabolic of the product of the block determinant characters, by using one spherical vector in each block and Iwasawa decomposition. This contains the prescribed irreducible compact type by its construction, including when a character occurs more than once. These choices give the required tame type and levels. [Labesse, §§5.2–5.3][lab] · [Original construction of the compact type][typeroad] · [Zelevinsky, §4][zelev]

At a chosen place $w\mid\ell$ put $k=L_w$, let $q$ be its residue size and choose a uniformizer $\varpi$. Use local reciprocity sending $\varpi$ to geometric Frobenius and write $g_a$ for a Weil lift of $a\in k^\times$. For the fixed embedding $\iota$ the locally algebraic characters give smooth characters $b_i$ of $k^\times$ by
$$
 \iota^{-1}b_i(a)=\psi_i(g_a)\prod_{\tau:k\hookrightarrow\overline{\mathbf Q}_\ell}\tau(a)^{h_{i,\tau}} .
$$
The attached representation is de Rham, hence potentially semistable. The semisimplified Weil parameter of $\Pi_w|\det|^{(1-n)/2}$ consists of the $b_i$ by exactness on the ordinary flag, the rank-one comparison and local–global compatibility. On $\varpi$ each $\psi_i(g_\varpi)$ is a unit. With $v_\ell(\ell)=1$ and $e_k,f_k$ the absolute ramification and residue degrees, the valuation of $b_i(\varpi)/b_j(\varpi)$ via $\iota^{-1}$ is $e_k^{-1}\sum_\tau(h_{i,\tau}-h_{j,\tau})$. Its absolute value is at least $2f_k$ for $i\ne j$. Thus no ratio is trivial or $|\cdot|_k^{\pm1}$, whose uniformizer valuations are $0,\mp f_k$. Monodromy on the Langlands side must vanish since it would link characters differing by a norm power of exponent one. The split local component is the irreducible normalized principal series on the tuple $b_i|\cdot|_k^{(n-1)/2}$ in the flag order. This argument permits coincident smooth characters **on units**. [Barnet-Lamb–Gee–Geraghty–Taylor, local comparison at $\ell$][lg] · [Bernstein–Zelevinsky, Theorem 4.2][bz]

The eigenvalues of the refinement retain the uniformizer factor from reciprocity. In the induced model the evaluation functional at one gives the upper-Borel character on vectors of sufficiently deep opposite-unipotent level with the prescribed compact diagonal type. It is nonzero, as can be seen from the function supported on the product of the Borel and the level subgroup, with value one at the identity. For the chamber element $a_j=\operatorname{diag}(\varpi I_j,I_{n-j})$, evaluation of the positive double-coset sum counts $q^{j(n-j)}$ terms. Multiplying by the Borel half-modulus and the inducing characters gives $\prod_{i<j} b_i(\varpi)q^{-i}$. Dividing by the lowest coefficient weight, whose exponents are $h_{i,\tau}-i$, gives the eigenvalue
$$
        u_j=\prod_{i<j}\psi_i(g_\varpi)
                \left(\frac{N_{k/\mathbf Q_\ell}(\varpi)}q\right)^i
           =\prod_{i<j}\psi_i(g_\varpi)\varepsilon_\ell(g_\varpi)^i.
$$
The last equality is the local cyclotomic reciprocity identity. All factors are units. In the finite-dimensional level space a common eigenfunctional of commuting operators gives a common eigenvector with the same eigencharacter. Indeed its generalized eigenspace is nonzero and its commuting nilpotent parts have a common kernel. The compact character is the one prescribed by the same $b_i$ on units. [Original uniformizer computation][unif] · [Cyclotomic reciprocity identity][eps]

Tensor these vectors with the type and spherical vectors away from $\ell$ and with the infinity coefficient pairing. The resulting classical vector is ordinary by the unit calculation. Control carries it into the specialization of the actual module. At the good split primes its polynomials reduce to the prescribed residual polynomials. At the ordinary places its eigenvalues $u_j$ reduce to the prescribed residual chamber eigenvalues. Thus the chosen residual projector fixes it. Its line gives a character of $T$ with the point's Frobenius polynomials and its ordered local characters on units and a uniformizer. Frobenius density and the determinant identity in characteristic zero recover the determinant on the entire level group. Local reciprocity recovers the ordered characters there on the corresponding decomposition groups. By the universal property these data give precisely $x$, proving the assertion. In particular this supplies the seed point used in the localization argument of OTP5 for each distinguished level. [Ordinary specialization](ORDINARY_ARITHMETIC_POINTS.md#claim:OAP1) · [Seed inertia and flags](RANK_FOUR_HILBERT_SEED.md#claim:RHS5)

For the simultaneous choice at nonsplit places, the matching of the two hyperspecial units is Labesse’s Theorem 4.2. The refined trace identity is the displayed identity in the proof of his Theorem 5.4 (author p. 45). Strong comparison at the split places is Theorem 5.9. [CM base change and descent][lab]

<!--
% END OTS3
-->

[dense]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeckeAlgebras/OrdinaryHeckeCharacters/JDense.lean#L16-L29
[sep]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TCoreSep.lean#L37-L66
[weights]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeckeAlgebras/OrdinaryHeckeCharacters/DenseU.lean#L413-L495
[twist]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/WJTwist.lean#L217-L281
[twcon]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeilGroupCharacters/ArithmeticPointClassicality.lean#L103-L110
[pt]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeilGroupCharacters/ArithmeticPointClassicality.lean#L80-L88
[birth]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/BirthPm.lean#L28-L65
[unif]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/UnifVal.lean#L68-L98
[eps]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PadicHodgeTheory/EpsArt.lean#L27-L42
[twroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40381-L40385
[univtw]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40383-L40385
[typeroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39232-L39242
[brox]: https://github.com/JoseBrox/GRH_distillation/blob/cb86f1ca250903bd5930a3d2116c74344691e883/notes/selmer-integral-frontier-arithmetic-point.md
[lab]: https://webusers.imj-prg.fr/~michael.harris/CBCM.pdf
[bz]: https://www.numdam.org/articles/10.24033/asens.1333/
[zelev]: https://www.numdam.org/item/10.24033/asens.1379/
[lg]: https://www.numdam.org/articles/10.24033/asens.2212/
