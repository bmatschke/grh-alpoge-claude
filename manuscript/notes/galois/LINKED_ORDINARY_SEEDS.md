# Ordinary cuspidal seeds on the Gaussian linked field

Keep the abelian CM field $L=F\mathbf Q(i)$ of GLE1, its chosen place $B$ above the odd prime $\ell$, and the element $s=g_1\in D_B\cap G_L$. Write $P=\bar\Psi$, $\omega=\bar\epsilon_\ell$, and $\eta=\eta_4$. Thus $\omega(s)=1$ and $P(s)^2\ne1$. The character $\chi'=[P\omega^{-j}]$ of GLE3 is unramified at $\ell$, has order prime to $\ell$, and satisfies $\chi'\ne\eta$. The auxiliary character $\theta_w$ of conductor $w$ has order $\ell$ and is trivial on $G_L$. Both ranks use these same data. All residual polynomials below are polynomials of the full group elements. We use the determinant convention in which the cyclotomic character has ordinary inertia weight one. [Field and mark](GAUSSIAN_LINKED_ENDPOINTS.md#claim:GLE1) · [Choice of characters](GAUSSIAN_LINKED_ENDPOINTS.md#claim:GLE3)

## Two ordinary eigenforms from the same auxiliary prime

<!--
% BEGIN LOS1
-->

<span id="claim:LOS1"></span>For every sufficiently large $m\equiv j\pmod{\ell-1}$ the following two cuspidal newforms exist over $\mathbf Q$. In each row $D$ is the primitive conductor of the displayed $\phi$, the level is $Dw$, and the nebentype is $\phi\theta_w$.

| Seed to be constructed | $\phi$ | Weight $h$ |
| --- | --- | --- |
| Rank two | $\chi'^2\eta$ | $2m+1$ |
| Rank three | $\chi'\eta$ | $m+1$ |

Put $\Phi_h=\epsilon_\ell^{h-1}\phi$. In the indicated convention the attached $\rho_h$ has determinant $\Phi_h\theta_w$, residual polynomial $(X-1)(X-\bar\Phi_h)$, and an ordinary filtration with subline and quotient of inertia weights $h-1,0$ and residual characters $\bar\Phi_h,1$ on the full decomposition group at $\ell$. [Original newform construction][birth] · [Full ordinary assertion][ordinary]

Here $D>1$ in both rows. The first character is odd, and the second would be trivial only if $\chi'=\eta$. Their parities agree with their weights because $\chi'(c)=(-1)^j$, and $\theta_w(c)=1$ as $\ell$ is odd. The choice of $w$ gives $w\equiv1\pmod\ell$ and $\phi(w)=1$ for both rows. In particular $H=Dw$ is prime to $\ell$, and $\chi=\phi\theta_w$ is primitive of conductor $H$.

Here are the cusp and lifting arguments, including the two parities and $\ell=3$. Use the integral Eisenstein family $E_{a,d}$ of RCT2, here indexed by a unit $a$ modulo $H$ and weight $d\ge3$. Its constant at infinity is $L_d(\zeta^a)$, where $\zeta$ has order $H$ and $L_d(X)=(X\,d/dX)^{d-1}X/(1-X)$. Its constant at $\gamma\infty$ vanishes if $H\nmid c_\gamma$, where $c_\gamma$ is the lower left entry of $\gamma$. For $\gamma\in\Gamma_0(H)$ the slash action multiplies the index by the lower right entry. The $\chi^{-1}$-average of the weight-$h$ family, divided by twice the Gauss sum $\tau(\chi^{-1})$, has positive coefficients $S(n)=\sum_{d\mid n}\chi(d)d^{h-1}$. The Gauss sum is a unit at $\ell$ by primitivity and $\ell\nmid H$. If $c_0$ is the constant of this average, summing over the $w$ lifts of a unit modulo $D$ and removing the lift divisible by $w$ gives
$$
  2\tau(\chi^{-1})c_0\equiv
  (w^h-1)\sum_{b\in(\mathbf Z/D)^\times}\phi^{-1}(b)L_h(\zeta^{wb})=0
  \quad\text{in the residue field}.
$$
Indeed $\bar\theta_w=1$ on units, the sum over all lifts uses $\sum_{t=0}^{w-1}L_h(x\zeta^{Dt})=w^hL_h(x^w)$, and $\phi(w)=1$ identifies the subtracted character weight. [Fourier expansions and the Gauss sum][eis] · [Divisibility of the constant][small]

To kill the constants in characteristic zero put $u(x)=x/(1-x)^2$. If $a\ne\pm1$, then $u(\zeta)-u(\zeta^a)$ is a unit, as its numerator is $(\zeta-\zeta^a)(1-\zeta^{1+a})$ and $H$ is prime to $\ell$. At $\ell=3$ the weight-four value $L_4=u(1+6u)$ therefore distinguishes these two indices modulo $\ell$. At $\ell\ge5$, $L_3=u(1+x)/(1-x)$ is a unit at both roots. If $L_3^2$ does not distinguish them, $L_3 L_5=L_3^2(1+12u)$ does. Choose the corresponding family $E_{b,4}$, $E_{b,3}^2$, or $E_{b,3}E_{b,5}$ and subtract its constant at $b=a$ times the normalized level-one form $E_4$, $E_6$, or $E_4^2$ of the same weight. Multiply the resulting families over all $a\ne\pm1$. At $b=1$ the product has unit constant, and at $b\ne\pm1$ it has constant exactly zero. Its weight is even. Multiply by $E_{b,3}$ or $E_{b,3}^2$ to obtain the required parity and zero constant at all cusps with $H\nmid c_\gamma$. Every sufficiently large remaining even weight is $4A+6B$ with $A,B\ge0$, so $E_4^A E_6^B$ completes the weight. The $\chi^{-1}$-average of this family has contributions at infinity only from $b=1,-1$, which add by parity. Dividing by twice the unit constant at $1$ gives a form $G$ with constant one. At every cusp with $H\mid c_\gamma$ its constant and that of the earlier average transform by the same character value. Subtracting $c_0G$ from the earlier average thus gives an integral cusp form with positive coefficients congruent to $S(n)$. [Original separation of the constants][separator] · [Construction of the cusp correction][correct] · [Comparison with the general-weight reconstruction][roadcusp]

The divisor-sum recursion gives this reduction eigenvalue $1+\chi(p)p^{h-1}$ for $T_p$ off the level and eigenvalue one for $U_p$ at $p\mid H$. Its first coefficient is one in the residue field. The finite commuting Hecke algebra on the integral cusp lattice is torsion-free over the coefficient DVR. A minimal prime below the residual Hecke maximal ideal therefore has characteristic zero. Deligne–Serre lifting supplies a simultaneous eigenvector for a lifted eigensystem after enlarging coefficients. Normalize its first coefficient to one, using the Hecke recursions at every prime. The primitive nebentype forces its new level to be $H$. At $\ell$ its unit Hecke root reduces to one. The ordinary newform attachment gives the unramified quotient with this residual character, and the determinant gives the subline character. Chebotarev and the good-prime congruences give the stated residual polynomial on $G_{\mathbf Q}$. Both applications allow the same sufficiently large $m\ge2$. [Lifting the eigensystem][lift] · [Ordinary attachment and irreducibility][birth]

<!--
% END LOS1
-->

## The rank-two seed and its polarizing twist

<!--
% BEGIN LOS2
-->

<span id="claim:LOS2"></span>Let $\rho$ be the first representation of LOS1 and set $\Xi=\epsilon_\ell^m\chi'$, $\widetilde r_2=\rho\Xi^{-1}$ and $r_2=\widetilde r_2|_{G_L}$. Then $r_2$ is absolutely irreducible. It has ordered residual labels $(P,P^{-1})$, ordinary inertia weights $(m,-m)$, and tame inertia characters $(\chi',\chi'^{-1})$ away from $\ell$, restricted to the indicated inertia group. It admits a symmetric conjugate pairing of multiplier one. There is a single algebraic character $\kappa_2$ used at every distinguished level, for which $r_2\kappa_2$ has multiplier $\epsilon_\ell^{-1}$. [Original twist and irreducibility][ranktwo] · [Polarizing character][kap]

For the restriction argument, both $\rho_h$ in LOS1 are absolutely irreducible on $G_{\mathbf Q}$. One proof uses their ordinary weights and cuspidality. In a reducible semisimplification the ratio of the two global characters on inertia at $\ell$ would be $\epsilon_\ell^{h-1}$ after ordering. Dividing by this power gives finite inertia everywhere, hence a finite character by class field theory over $\mathbf Q$. At a good prime the ratio of Frobenius moduli would be $p^{h-1}$ or its inverse, outside the strict spherical unitary bound $(p^{-1},p)$ since $h\ge3$. Now let $U$ be open normal in $G_{\mathbf Q}$. It contains an inertia element at $\ell$ whose cyclotomic value has infinite order. The two ordinary eigenvalues on it are distinct. If $\rho_h|_U$ fixes a line, the translates of that line are therefore confined to two eigenlines. Global irreducibility forces a transitive permutation of the two. An element interchanging them has trace zero, hence $\bar\Phi_h=-1$ there. Multiplying it by any element stabilizing the two lines shows $\bar\Phi_h=1$ on their stabilizer, in particular on $U$. Thus $\bar\Phi_h|_U\ne1$ implies irreducibility on $U$. In the same argument $\bar\Phi_h$ takes only the values $\pm1$ globally. Consequently a value with $\bar\Phi_h^2\ne1$ rules out reducibility on *any* open subgroup, by passage to its normal core. [Original normal-subgroup argument][restriction]

In the first row $\Phi_h=\Xi^2\eta$. At $s\in G_L$, $\bar\Phi_h(s)=P(s)^2\ne1$, and $G_L$ is normal. This proves the asserted irreducibility. Dividing the two ordinary characters by $\Xi$ gives the displayed weights and residual labels on the decomposition group, since $\bar\Xi=P$ and $\eta|_{G_L}=1$. At a ramified prime away from $\ell$ primitive conductor gives inertia characters $1,\phi\theta_w$ with zero monodromy. Restriction to $G_L$ kills $\theta_w$ and $\eta$, which gives exactly the displayed pair after the twist. By GLE1 the restriction of the physical character $\Psi$ to inertia away from $\ell$ has order prime to $\ell$. There $\omega=1$ and Teichmüller lifting gives $\chi'=\Psi$. The displayed tame inertia action thus kills the prescribed kernel of $P$. The determinant of $\widetilde r_2$ is $\eta\theta_w$, trivial on $G_L$ and equal to $-1$ at $c$. With $J=\left(\begin{smallmatrix}0&1\\-1&0\end{smallmatrix}\right)$ and $S=\widetilde r_2(c)$, one has $S^2=1$ and $S^tJS=-J$, so $JS$ is symmetric. The identity $R^tJR=(\det R)J$ now gives $r_2(g)^t JS\,r_2(cgc)=JS$ for $g\in G_L$.

For the character, use the actual quadratic field $K=\mathbf Q(i)$. Inside $(\mathbf Z[i]/4)^\times$ the images of the Gaussian units and of rational units modulo four meet in $\{\pm1\}$, as $i$ and $-i$ have odd imaginary coefficient. The prescription $u\mapsto u$ on Gaussian units, in the chosen complex embedding, agrees there with $\eta$ on rational units. It extends to a character $e_4$ of the full finite abelian group by taking roots in $\mathbf C^\times$. The group has order eight, so every value has order prime to $\ell$, including $\ell=3$. On $K_\infty^\times\widehat{\mathcal O}_K^\times$ take $z^{-1}e_4(u\bmod4)$. Its value on a diagonal global unit is one. As $K$ has class number one, this specifies an idelic Hecke character trivial on $K^\times$ of infinity type $(-1,0)$, unramified at the odd finite primes. On rational ideles its restriction is $\eta|\cdot|^{-1}$: both sides agree on finite units and at infinity, and $\mathbf Q$ has class number one. For the $\ell$-adic realization $\kappa_0$ this gives transfer $\eta\epsilon_\ell^{-1}$, hence $\kappa_0(g)\kappa_0(cgc)=\epsilon_\ell^{-1}(g)$ on $G_K$. Take $\kappa_2=\kappa_0|_{G_L}$. The symmetric pairing just obtained has the required multiplier after this twist. [Original idelic construction][kap] · [Parity and rational transfer][twist]

<!--
% END LOS2
-->

## Why the adjoint remains irreducible

<!--
% BEGIN LOS3
-->

<span id="claim:LOS3"></span>Let $\rho'$ come from the second row of LOS1. Then
$$
 r_3=\left.(\operatorname{Sym}^2\rho'\otimes\det(\rho')^{-1})\right|_{G_L}
     =\operatorname{Ad}^0(\rho'|_{G_L})
$$
is absolutely irreducible on every open subgroup of $G_L$. Its ordinary flag has residual characters $(P,1,P^{-1})$ and inertia weights $(m,0,-m)$, and its tame inertia characters away from $\ell$ are $(\chi',1,\chi'^{-1})$. It has a symmetric conjugate pairing, which after $\kappa_3=\epsilon_\ell^{-1}$ has multiplier $\epsilon_\ell^{-2}$. [Original adjoint irreducibility][ad] · [Adjoint seed][three]

Indeed $\bar\Phi_{m+1}|_{G_L}=P$ and $P(s)^2\ne1$. The second restriction criterion of LOS2 applies to $\rho'$. To see how this passes to the adjoint, work first over an algebraic closure of the coefficient field of characteristic zero. The trace pairing on trace-zero endomorphisms is invariant and nondegenerate. Its isotropic conic in the projective plane consists of rank-one nilpotents, with each such endomorphism determining its common image and kernel line in the original two-dimensional space. If an open subgroup preserves a plane in the adjoint, its projective line cuts this nonsingular conic in a divisor of degree two. Passing to an open subgroup fixes a point of its finite support and hence a line of $\rho'$, a contradiction. An invariant line in the adjoint would give an invariant plane by taking its perpendicular, including when the line is isotropic. This eliminates the possible dihedral splitting of the adjoint on the linked field and on its finite extensions.

For the local computation, let $a,b$ be the subline and quotient characters in an ordinary basis of $\rho'$. On trace-zero endomorphisms use the increasing filtration by the strictly upper triangular matrices, the upper triangular trace-zero matrices, and the whole space. The successive characters are $a/b,1,b/a$. On inertia away from $\ell$ the two original characters restrict, over $L$, to $\chi',1$ in either order; the adjoint multiset is independent of this choice. If $S'=\rho'(c)$, the form
$$
 (X,Y)\longmapsto\operatorname{tr}(X S'Y S'^{-1})
$$
is symmetric since $\operatorname{Ad}(S')$ is an isometric involution. It pairs the actions at $g$ and $cgc$. In the integral basis $E_{12},\operatorname{diag}(1,-1),E_{21}$ the untwisted trace form has determinant $-2$. Thus the trace-zero lattice and its adjoint pairing work at every odd $\ell$ without division by three. The determinant of the adjoint is one, as the three eigenvalues are the two reciprocal ratios and one. Its tame action also kills the prescribed kernel of $P$ by LOS2. Twisting both arguments by $\kappa_3$ gives the stated multiplier. [Binary quadratics and the trace-zero action][ad] · [Formal seed and its twist][three]

In both ranks a stable lattice exists after a finite coefficient extension. Intersecting the local flag with it gives saturated sublattices: if a uniformizer multiple of a lattice vector lies in the characteristic-zero subspace then so does the vector. The successive quotients over the DVR are free of rank one. For rank three the residual characteristic polynomial on any $g$ follows directly by taking the ratios of the two roots of the rank-two polynomial, also when the roots coalesce. At $s$ the polynomial has pairwise distinct roots in each rank, including at $\ell=3$ where $P(s)$ can lie in a residue-field extension. The Lagrange projectors at $s$ have unit denominators. Their eigenvalues label the successive quotients of the $D_B\cap G_L$-stable flag, including when those quotients form a nonsplit extension. Conjugating gives the corresponding data at the other ordinary places. Scalar twisting multiplies every residual label by the same $\bar\kappa_n$ on its group. The residual polynomial and the ordered flag characters are intrinsic to the integral determinant point even if the global residual lattice has nonsplit extensions. [Integral seed point with its ordered characters][point]

<!--
% END LOS3
-->

## Cuspidal attachments and their local characters

<!--
% BEGIN LOS4
-->

<span id="claim:LOS4"></span>The representations $r_2\kappa_2$ and $r_3\kappa_3$ on $G_L$ have regular algebraic cuspidal attachments in the local normalization of the ordinary comparison. At every finite place their smooth local support consists of unlinked characters with absolute-value exponents in a common interval of length one for each attachment. At every place over $\ell$ no positive power of an ordinary character ratio equals the same power of $\epsilon_\ell$. [Original rank-two attachment][ranktwo] · [Original adjoint transfer][transfer] · [Two local comparisons][roadattach]

For rank two take quadratic base change of the first newform to $K$, make the scalar twists of LOS2 and base-change along the abelian extension $L/K$. At each cyclic step noncuspidal base change of a rank-two cuspidal representation would split into characters. The associated Galois representation would then split after semisimplification, by comparison of good-prime polynomials and density. This contradicts irreducibility on $G_L$ and hence on every intermediate group. The archimedean weights differ by $2m$; algebraic scalar twists preserve this difference. The ordinary comparison uses the fixed $\kappa_2$ of LOS2.

For rank three first make the base change of the second newform to $L$, cuspidal by the same argument. A nontrivial self-twist of this form would give a quadratic character by taking determinants. On its kernel the corresponding Galois intertwiner would be scalar by the open-subgroup irreducibility of $\rho'$, hence it could only intertwine the trivial twist. Gelbart–Jacquet's adjoint transfer is therefore cuspidal. With unitary rank-two Satake characters $\alpha,\beta$ its adjoint has Satake characters $\alpha/\beta,1,\beta/\alpha$. At geometric Frobenius the arithmetic normalization in rank three multiplies all three by $q_v$, exactly $\epsilon_\ell^{-1}(\operatorname{Frob}^{\rm geom}_v)$. Good-prime comparison identifies the Galois attachment with $r_3\kappa_3$, of successive weight gaps $m$. [Base change and adjoint normalization][roadattach] · [Gelbart–Jacquet's cuspidality criterion][gj]

For the local assertion start on $\mathbf Q$ in unitary normalization. At primes outside the conductor, including $\ell$, the two smooth Satake characters are unitary by Ramanujan–Petersson for holomorphic newforms. At a conductor prime the exponent of the conductor of the central character equals that of the representation. The primitive-nebentype newform theorem gives principal series with one unramified character and one character of this exact conductor, with zero monodromy. A non-tempered unitary principal series of $\mathrm{GL}_2$ has the form $\lambda|\cdot|^a,\lambda|\cdot|^{-a}$, $0<a<1/2$, with identical restrictions to units. This excludes such a pair here. Both characters are therefore unitary at these primes as well. Pullback along local norms preserves unitarity, even when the two inertia characters become equal. In the adjoint, both the ratio and its square still have modulus one; neither can equal $|\cdot|^{\pm1}$. This checks the comparison between the first and last adjoint character as well as the adjacent comparisons. For rank two a scalar twist preserves the ratio. An algebraic Hecke character has a global unitary normalization by a norm power, so undoing normalization shifts all the exponents by one common constant. These are the required unlinked principal series, spherical wherever the resulting characters are unramified. [Ramanujan–Petersson, Theorem 8.2][deligne] · [Local newform, norm and adjoint comparisons][roadattach]

Finally, on an open subgroup of inertia above $\ell$, a quotient of two ordinary flag characters is $\epsilon_\ell^d$, where $d$ is a difference of weights in LOS2 or LOS3. These differences lie in $\{0,\pm m,\pm2m\}$ and $m\ge2$. For every $k\ge1$ the character $\epsilon_\ell^{k(d-1)}$ has infinite image there. This proves potential unlinking of the ordered Galois characters, also after the fixed scalar twists and at every conjugate place. The same two cuspidal attachments thus carry the flags, tame types, and local comparisons needed at either of the two distinguished levels in GLE3. [Local potential unlinking for the seeds][three] · [Use at the distinguished levels](GAUSSIAN_LINKED_ENDPOINTS.md#claim:GLE3)

<!--
% END LOS4
-->

[eis]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/IdeleGenerators/HolomorphicIrreducibility/EisChi.lean#L82-L148
[small]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/IdeleGenerators/HolomorphicIrreducibility/ConstSmall.lean#L168-L224
[separator]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/IdeleGenerators/HolomorphicIrreducibility/EulerianNumeratorThree.lean#L103-L180
[correct]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/IdeleGenerators/HolomorphicIrreducibility/UnitForm.lean#L69-L154
[lift]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/IdeleGenerators/HolomorphicIrreducibility/EigLift.lean#L158-L280
[birth]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/BirthEG.lean#L231-L297
[ordinary]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/WEGCore.lean#L235-L303
[restriction]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/IdeleGenerators/HolomorphicIrreducibility/NormOneOfFin.lean#L23-L56
[ranktwo]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/FinOrderOfKills.lean#L296-L453
[kap]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/MPKapEx.lean#L20-L117
[twist]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TTwist.lean#L111-L178
[ad]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/IdeleGenerators/HolomorphicIrreducibility/Ad0IrrMulVec.lean#L213-L302
[three]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TSeedInW.lean#L117-L270
[transfer]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/AdjointLiftFromEisensteinSeedOfHyps.lean#L184-L281
[point]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/PrSeedPtOf.lean#L72-L257
[roadcusp]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39951-L39990
[roadattach]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40583-L40604
[gj]: https://www.numdam.org/item/ASENS_1978_4_11_4_471_0/
[deligne]: https://www.numdam.org/item/PMIHES_1974__43__273_0/
