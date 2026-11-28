# A uniform rank-four trace count at the varying resonant primes

Fix the primitive character of conductor $f$ and order $o$. Write $N$ for the original host modulus, $q,d$ for its moving primes, and $p_1$ for the fixed auxiliary prime of RMD1. Suppose $\ell$ is outside the fixed exceptional set, $\ell-1\mid 2e$ and $2\le e<t$. On a sufficiently late host $\ell\nmid Np_1$, since $\ell\le2e+1<q,d$. Use an original Case II or III datum. The finite target character $\theta$ has nontrivial order prime to $\ell$. The earlier counting argument chose one quadratic field in which every coefficient prime under consideration splits. For varying primes we allow the coefficient place to be inert. The dyadic character already chosen in the proof supplies the extra separation this requires.

## Squaring the marked Frobenius and bounding the level

<!--
% BEGIN UTC1
-->

<span id="claim:UTC1"></span>Write $A=2^n$ for the auxiliary dyadic modulus of RMD1, $b=c_2(\theta)$, $p'=1$ in II and $p'=p_1$ in III. At the marked Frobenius $\sigma=\sigma_\ell$, whose cyclotomic value is one, we have
$$
        (\bar\xi\bar\Psi^j)(\sigma^2)\ne1
                 \qquad\text{for every }j\in\mathbf Z .
$$
In either case $M=\ell A N p'$ is at most $C_\chi\ell^4N^2$. The diagonal Frobenius factors of finite order all have order dividing $h=(\ell-1)A(2o)\le C_\chi\ell^4N$. [Original choice of the dyadic modulus][dataex] · [Original local separation calculation][sep]

Indeed put $s=b+1+v_2(o)$ in II and $s=0$ in III. The $2$-parts of the orders of $\theta$ and $\xi_0$ divide $2^s$: the odd-place factors of $\theta$ have exponent dividing $2o$, its dyadic factor has exponent dividing $2^b$, and both characters in III have odd order away from $\xi_2$. Choose an odd common multiple $u$ of the odd parts. If the displayed separation failed, raising to $2^su$ would give $\xi_2(\ell^{2^{s+1}u})=1$. We used that reduction preserves all the prime-to-$\ell$ character values here. The argument in parentheses belongs to $1+4\mathbf Z_2$, on which $\xi_2$ has kernel $1+2^n\mathbf Z_2$. Difference of squares gives
$$
    v_2(\ell^{2^{s+1}u}-1)=v_2(\ell^2-1)+s<n.
$$
At the first step an odd power preserves the valuation of $\ell^2-1$, and each subsequent squaring adds one. The strict inequality follows from $2^s(\ell^2-1)<2^n$: in II use $2^n\ge2^{b+6}o\ell^3 f^2$, in III use $2^n\ge8\ell^2$. This proves the claim without changing either integral level.

For the upper bounds put $D=\operatorname{ord}_{\operatorname{lcm}(4,\operatorname{ord}\theta_1)}(\ell)$ as in RMD1. It is bounded in terms of $o$ alone. If $D$ is odd, $v_2(\ell^D-1)=v_2(\ell-1)$. If it is even, $2^{v_2(\ell^D-1)}=2^{v_2(D)}2^{v_2(\ell^2-1)-1}\le D(\ell+1)$ because one of $\ell-1,\ell+1$ has valuation exactly one. In both rows of RMD1, rounding up to the next power of two now gives $A\le C_\chi\ell^3N$ using $2^b\mid N$. The finite parts of the diagonal entries are products of powers of $\omega,\theta,\xi_0,\xi_2$. Their orders divide $h$ since $2^b\mid A$ and the odd-place factor of the target has order dividing $2o$. Enlarging the fixed constant yields both estimates. [The two exact levels](RANK_FOUR_MARKED_DATUM.md#claim:RMD1) · [Original bound for the host orders][roadorder]

<!--
% END UTC1
-->

## One quadratic field throughout the window

<!--
% BEGIN UTC2
-->

<span id="claim:UTC2"></span>Choose a fixed prime $r_0\equiv3\pmod4$ outside $2fp_1$ and put $K=\mathbf Q(\sqrt{-r_0})$. Choose two distinct fixed primes $p_a,p_b\ge7$ congruent to one modulo $4r_0$, outside $2fp_1r_0$. Such primes exist by Dirichlet's theorem. Take the host sufficiently late that $q,d$ exceed all three primes, and choose one $p\in\{p_a,p_b\}$ different from $\ell$. Then every allowed irreducible rational point stays absolutely irreducible on $G_{K(\mu_{\ell^\infty})}$. The prime $p$ is prime to $M$, splits in $K$ by quadratic reciprocity, and is bounded independently of the host. [Original cyclotomic marking][mark] · [Comparison with the general quadratic-field count][roadlabels]

Here is a direct construction of the separating element required by RAS1. On $G_{\mathbf Q(\mu_{\ell^\infty})}$ choose $g$ with $\bar\theta(g)\ne1$. The target has conductor dividing $N$ coprime to $\ell$, so the prime-to-$\ell$ cyclotomic field of definition is disjoint from the full $\ell$-power cyclotomic field. On this group $\bar\Psi=\bar\theta$ and $\bar\alpha=\bar\xi$. Multiply $g$ by elements acting on the dyadic cyclotomic field as powers of $5^{2^b}$ and trivially on the odd-place roots of unity. They fix $\theta$ and $\mu_{\ell^\infty}$; their $\xi$-values form a group of order $2^{n-2-b}$, since $5$ generates the principal dyadic units modulo $2^n$. This order exceeds three by the two lower bounds in UTC1 (in III, $b=0$). Thus we can arrange $\bar\xi(g)\notin\{1,\bar\theta(g),\bar\theta(g)^{-1}\}$. The four values of $(\bar\xi\bar\theta,\bar\theta,\bar\xi,1)$ at $g$ are then distinct. The entire cyclotomic compositum used here may be taken inside $\mathbf Q(\mu_{A N p'},\mu_{\ell^\infty})$. If $\ell\ne r_0$, this compositum is unramified at $r_0$. Its intersection with $K$ is $\mathbf Q$, since $K$ is quadratic and ramified at $r_0$. We may then realize the same values by an element fixing both $K$ and $\mu_{\ell^\infty}$. If $\ell=r_0$, quadratic reciprocity identifies $K$ with the unique quadratic subfield of $\mathbf Q(\mu_\ell)$, so the original choice of $g$ already fixes $K$. Applying the normal-subgroup and Vandermonde argument of RAS1 proves the assertion. No disjointness between $K$ and the fitted deformation tower is required. [The normal-subgroup criterion](RANK_FOUR_AUTOMORPHIC_SUPPORT.md#claim:RAS1) · [Original separation of the four residual values][values]

Suppose the rational representation has the weak regular algebraic cuspidal attachment on its fitted CM tower with irreducible restriction as in OQD3. First descend to the quadratic field of that tower. OQD1–3 then transfer the attachment to the chosen $K$, even if $\ell$ is inert in $K$, using the same coefficient embedding. The auxiliary bridge field in that descent can vary with the point. No cohomology groups on the bridge field enter the count. [Descent with a fixed target](ORDINARY_QUADRATIC_DESCENT.md#claim:OQD3) · [Original descent to quadratic fields][down]

<!--
% END UTC2
-->

## Local level at a nonsplit coefficient prime

<!--
% BEGIN UTC3
-->

<span id="claim:UTC3"></span>Let $r$ be an irreducible rational point with the weak attachment on $K$ in UTC2. This attachment has principal congruence level $K(M)$ and the archimedean weights determined by $(e+1,e,1,0)$ at the two embeddings. Its conjugates have the same congruence level and the same pair of weight multisets. [Original Galois level of the marked point][lev] · [Local comparison at the coefficient prime][lg]

Write $\lambda_i$ for the ordinary characters of $r$ on a chosen rational decomposition group. For any $w\mid\ell$ of $K$, the subgroup $D_w$ contains $\sigma_\ell^2$ since its index in $D_\ell$ divides two; choose the compatible prolongation and conjugate for the others. A positive power of the distinguished inertia element $s_0$ belongs to $I_w$. Its cyclotomic value has infinite order and the four characters there are the pure powers of weights $e+1,e,1,0$. If $\lambda_i/\lambda_j=\epsilon$ on $D_w$, these weights differ by one. In the same marked plane their nonzero difference has absolute value $e\ge2$. Across the planes the residual ratio at $\sigma_\ell^2$, up to inversion, is $(\bar\xi\bar\Psi^a)(\sigma_\ell^2)$ for $a=0,1,-1$. UTC1 shows it differs from one while $\epsilon(\sigma_\ell^2)=1$. This proves unlinking on $D_w$, including the middle pair when $e=2$. [The ordinary flag labels](RANK_FOUR_AUTOMORPHIC_SUPPORT.md#claim:RAS2) · [Quadratic coefficient-place comparison in the general argument][roadlocal]

The rational similitude gives the polarization of the cuspidal attachment by comparison at good conjugate places and strong multiplicity one as in RAS3. Thus the Galois representation furnished by the published polarized attachment theorem is $r|_{G_K}$, by weak attachment, Chebotarev and irreducibility. At $w\mid\ell$ this representation is de Rham and potentially semistable, as are its ordinary flag subquotients. The semisimplified local correspondence gives the four Weil characters of the latter, by exactness of potentially semistable periods. Write $\lambda_i=\epsilon^{w_i}\tau_i u_i$ with $\tau_i$ finite and $u_i$ unramified and unit-valued. At a uniformizer of $K_w$ the valuation of the Weil character of $\epsilon$ has absolute value $f_w=[k(w):\mathbf F_\ell]$; the factor $\tau_i u_i$ has valuation zero. A ratio of two Weil characters equal to the Weil norm or its inverse must therefore have $w_i-w_j=\pm1$ with the corresponding sign. After dividing out this cyclotomic power the remaining finite-times-unramified characters have equal Weil restrictions and hence are equal on $G_{K_w}$ by density. This contradicts the unlinking just proved. In particular monodromy of the automorphic parameter vanishes, since nonzero monodromy connects characters differing by a norm. This argument uses the semisimplified comparison at the coefficient prime and covers $f_w=2$ at inert primes and $f_w=1$ at the possible ramified prime. [Barnet-Lamb–Gee–Geraghty–Taylor, Theorem A][lg] · [Polarization and Galois attachment](RANK_FOUR_AUTOMORPHIC_SUPPORT.md#claim:RAS3)

At $w\nmid\ell$ the inertia image of the rational representation factors through the finite cyclotomic quotient prescribed by the datum. It is diagonalizable with zero monodromy, also after restriction. Each inertia character extends to the Weil group because it is a restriction of a character of the abelian cyclotomic inertia quotient and Frobenius fixes it. After Frobenius semisimplification the Weil representation splits into characters. Full local compatibility away from $\ell$ gives this parameter for the local component. At either kind of place these statements and genericity of the cuspidal component identify it with the irreducible principal series of its characters: the local Langlands classification has only singleton segments, and reducibility of the standard module would make its Langlands quotient nongeneric. On units the inducing characters come from the finite parts of the prescribed cyclotomic characters. They are trivial on $1+M O_{K_w}$ when $w\mid M$, by the inclusion of its norm in $1+M\mathbf Z_v$ for $v$ below $w$; when $w\nmid M$ they are unramified. The function supported on $B(K_w)K_w(M)$ with value one at the identity supplies the congruence vector. The jumps at each embedding are the four rational flag weights, by exactness of de Rham periods. Clozel's conjugation theorem preserves congruence level and permutes the two equal weight multisets. [Principal congruence vectors and conjugation](RANK_FOUR_AUTOMORPHIC_SUPPORT.md#claim:RAS6) · [Local compatibility away from the coefficient prime][blggt]

<!--
% END UTC3
-->

## The trace product with a uniform constant

<!--
% BEGIN UTC4
-->

<span id="claim:UTC4"></span>On the original marked chart assume integral finiteness of the bidegree-zero ring, exclusion of the full block, and the weak cuspidal attachment for each irreducible point as in UTC2. In either Case II or III the normalized strict length $a_{\ell,e,\theta}$ satisfies
$$
     a_{\ell,e,\theta}\log\ell
         \le C_\chi\,\ell^{132}N^{65}(e+1)^9 .
$$
The estimate is uniform on late hosts. Its input concerning the tower is qualitative; the constant does not involve the tower field, the size of its class group, or the depth chosen to connect the two residual points. [Original rank-four trace inequality][orbit] · [Product over Frobenius traces][integer]

Use the restricted good Hecke systems on the fixed $K$ of UTC2. Count all their coefficient conjugates. By UTC3, RAS6 applies its cohomology calculation at principal level $3M$. The covering index is at most $(3M)^{32}$, and the two factors of the Weyl dimension are each $e^2(e^2-1)/12$. The number $s$ of systems is at most $C_0(3M)^{32}[e^2(e^2-1)/12]^2$, where $C_0$ is the number of cells in a fixed level-three model over $K$. Equal systems identify the irreducible restrictions by Chebotarev. By Schur's lemma these have at most two rational extensions, differing by the quadratic character. At the chosen split $p$ the Hecke system thus determines the rational forward Frobenius trace $t_\pi$ in both extensions. [CM cohomology count in the source][cardk] · [Original rational label count][cmcount]

Each $t_\pi$ is an algebraic integer, with conjugates bounded as in RAS7. Recall the two integrality checks: the minuscule inverse spherical operator on integral arithmetic cohomology gives $p^3t_\pi$ integral; at $p$ apply crystalline compatibility to the same polarized cusp system using a coefficient embedding at $p$. The filtration jumps $-(e+1),-e,-1,0$ and weak admissibility bound the slopes of geometric Frobenius above by zero. Its reciprocal roots are $p$-integral. Spherical purity for a coefficient prime different from $p$ gives all forward roots the common absolute value $p^{(e+1)/2}$, using the determinant of the marked point and its conjugates. This proof uses a split prime in the counting field; its relation to the coefficient prime is only $p\ne\ell$. [Integrality and complex bounds](RANK_FOUR_AUTOMORPHIC_SUPPORT.md#claim:RAS7) · [Original spherical count][count]

For the distinguished diagonal value use $T_a=p^{e+1}z_1^a+p^ez_2^a+p z_3^a+1$ with $a\in(\mathbf Z/h)^\times$ and the $z_i$ of order dividing $h$. Each factor $t_\pi-T_a$ is nonzero: for $p\ge7$ and $e\ge2$ the leading term has larger modulus than the sum of the other terms and $4p^{(e+1)/2}$. For example, divide by $p^e$ and use $1+(p+1)/p^2+4/\sqrt p<p$. Also $|t_\pi-T_a|\le p^{2(e+1)}$. Form the product of all these differences, squared to cover the two rational lifts. Conjugation permutes all its factors, so this is a nonzero rational integer with logarithmic absolute value at most $4s\varphi(h)(e+1)\log p$. Its $\ell$-valuation majorizes the sum of valuations of all the actual trace differences, counted once per rational orbit.

UTC2 supplies irreducibility on the cyclotomic kernel in the rigidity argument RAS3–4. The strict cotangent bound and the factor two in the intersection calculation therefore bound the normalized strict length times $\log\ell$ by twice this logarithmic estimate. Substitute $s\ll_\chi M^{32}(e+1)^8$, $h\ll_\chi\ell^4N$, $M\ll_\chi\ell^4N^2$ and the fixed upper bound on $p$. This proves the display. The same bound sums on the original window over any family of characters satisfying the hypotheses: there are at most $N$ per pair, $t$ twists and $2t+1$ possible primes, and $\log(Nt)=o(x^\varepsilon)$. The sum of the normalized character lengths times $\log\ell$ is bounded by $\exp(\delta x^\varepsilon)$ for every fixed $\delta>0$ sufficiently late. Any character-coefficient multiplicities in the descent back to the host are counted by the full list of characters as in RSC3. [Strict length](RANK_FOUR_STRICT_LENGTH.md#claim:RSL3) · [Intersection multiplicity](RANK_FOUR_INTERSECTION_MULTIPLICITY.md#claim:RIM4) · [Original Case II and III estimates][roadtotal]

<!--
% END UTC4
-->

[dataex]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/DataEx.lean#L366-L449
[sep]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/DataEx.lean#L248-L270
[mark]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FrobeniusFields/Elts2.lean#L19-L52
[values]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FrobeniusFields/OddPowNe.lean#L159-L177
[cardk]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TCardK.lean#L10-L37
[cmcount]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/FrobeniusTraceCountBoundOfCmEigensystemCount.lean#L63-L125
[roadlabels]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39006-L39018
[blggt]: https://annals.math.princeton.edu/wp-content/uploads/annals-v179-n2-p03-p.pdf#page=38
[orbit]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/GaloisRepIneqOfAllIrreducibleNonvanishing.lean#L141-L186
[integer]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/VWinNumN.lean#L94-L155
[down]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/AutomorphyDescentSolvableCMToImaginaryQuadraticA.lean#L14-L42
[lev]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/LevBasis.lean#L116-L188
[lg]: https://virtualmath1.stanford.edu/~rltaylor/lg2.pdf#page=2
[count]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/CountNormInt.lean#L67-L123
[roadlocal]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39003-L39014
[roadorder]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L13058-L13072
[roadtotal]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L13286-L13299
