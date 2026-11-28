# One trace product for all nonresonant coefficient primes

Fix an imaginary quadratic field $K$, an integer $e\ge1$ and a modulus $N$. Original Case I has two types of characteristic-zero points in its three-dimensional deformation problem. Type I gives an irreducible $\rho$ over $K$. Type II gives $\rho=W|_{G_K}\oplus1$ from a rational irreducible representation $W$ of dimension two. The two names describe points in the same original case. Their common test value at **inverse arithmetic Frobenius** is $p^{-e}\theta(p)^{-1}+1+p^e\theta(p)$. We construct the integer that simultaneously tests an entire orbit of $\theta$ at all coefficient primes other than $p$.

## Counting before choosing the coefficient prime

<!--
% BEGIN NTP1
-->

<span id="claim:NTP1"></span>Take four distinct fixed imaginary quadratic fields $L_1,\ldots,L_4$. Choose a prime $p\ge7$ prime to $N|D_K|$, split in $K$ and all four fields, and a place $w\mid p$ in $K$. For the following admitted families there is a finite set $S$ of Hecke labels, stable under coefficient conjugation and independent of $\ell$. At each $\ell\ne p$ and embedding $\iota:\overline{\mathbf Q}_\ell\simeq\mathbf C$, any finite set of pairwise nonisomorphic points admits distinct labels giving its inverse-Frobenius traces at $w$. With the four fields fixed, one can take
$$
   |S|\le C_K\big[N^{18}e^6+(N|D_K|)^8(2e)^2\big]=:B_K(N,e).
$$
The constant also absorbs the four fixed cell counts. [Original CM count][countcm] · [Original rational count][countrat] · [Comparison with the general test-prime construction][roadcount]

Here are the admission hypotheses. In Type I, $r=\rho\epsilon_\ell^{-1}$ has parallel ordinary inertia exponents $(e-1,-1,-e-1)$, Galois level $N$, separated ordinary flag at every place above $\ell$, and a weak regular algebraic conjugate self-dual cuspidal attachment on $K$. In Type II, $W$ has Galois level $M=N|D_K|$, parallel ordinary exponents $(e,-e)$, determinant of cyclotomic weight zero, and a weak regular algebraic polarized cuspidal attachment on each $L_j$ where the restriction is irreducible. The original Type II newform attachment, with quadratic base change on the irreducible restrictions, supplies precisely these attachments. Galois level means that the prescribed finite inertia characters factor through the action on the corresponding roots of unity, with diagonal inertia away from $\ell$. The flag in Type I is separated in the sense that no ratio of its decomposition-group characters equals $\epsilon_\ell$. [The two admitted families and normalization][roadfam] · [Original passage to the admitted trace spectrum][spec]

We recall the passage to automorphic level because an uncontrolled power of $\ell$ in that level would prevent a single product from working for every $\ell$. At the coefficient prime the flag characters have the form $\epsilon_\ell^{a_i}\tau_i u_i$ with $\tau_i$ a finite cyclotomic character and $u_i$ unramified and unit-valued. Local semisimplified compatibility and exactness of potentially semistable periods give the corresponding Weil characters. The valuation of the cyclotomic Weil character on a uniformizer has absolute value the residue degree, whereas $\tau_i u_i$ has valuation zero. Thus a Weil norm link would require $a_i-a_j=\pm1$, with the appropriate sign. Cancelling that cyclotomic power leaves an equality of the finite-times-unramified characters on the Weil group and hence on the decomposition group. In Type I this contradicts flag separation. In Type II the nonzero weight difference is $2e\ge2$, also after quadratic restriction. Consequently both automorphic parameters have zero monodromy there. Away from $\ell$ the finite cyclotomic inertia is Frobenius invariant and gives a sum of Weil characters after Frobenius semisimplification, with zero monodromy. Local compatibility and the genericity of a cuspidal component then give irreducible principal series. Each inducing character is trivial on the principal units of the indicated level by local norm compatibility, and unramified at places prime to the level. A function supported on the Borel times the principal congruence subgroup gives a nonzero fixed vector. At infinity the weights are given by the flag subquotients at each embedding. This argument uses the local comparison as in UTC3 and works for ramified coefficient primes. [Local level argument](RESONANT_UNIFORM_TRACE_COUNT.md#claim:UTC3) · [Comparison for the original families][roadlev]

For each field and rank, use the Hecke systems of all these attachments, with all their scalar conjugates. Strong multiplicity one and Chebotarev with Brauer–Nesbitt determine the semisimple restriction from a full system of good polynomials. Clozel's conjugation theorem permutes the embeddings in the parallel infinitesimal character and preserves congruence level. Its cuspidal cohomology injection therefore bounds the number of systems by the sum of the Betti numbers with the single matching coefficient module. The Borel–Serre compactification at the torsion-free principal level $3$ has a finite cell structure. Passage to level $3M$ multiplies its cell count by at most $(3M)^{2n^2}$ for $\mathrm{GL}_n$ over a fixed quadratic field, by reduction of matrices modulo $3M$. The total cochain dimension is at most this number of cells times the coefficient dimension. In the Weyl formula the numerator differences are the differences of the strictly decreasing infinitesimal weights. At one embedding in rank three their product divided by $1\cdot2\cdot1$ is $e^3$. In rank two it is $2e$. Multiplying over the two embeddings gives the coefficient factors in the display. [Coefficient, conjugation and cohomology comparison][coho] · [Level-cell count in the original argument][countcm]

To count rational blocks, at most three of the $L_j$ can make $W$ reducible. Indeed for $H=G_{L_j}$, Frobenius reciprocity gives
$$
 \dim\operatorname{End}_H(W)=1+\dim\operatorname{Hom}_{G_{\mathbf Q}}(W,W\otimes\eta_j).
$$
Restriction to this normal index-two subgroup is semisimple, by Clifford theory. Reducibility thus gives an $\eta_j$-line in $\operatorname{End}(W)$ under conjugation. Distinct $\eta_j$ and the trivial character have independent lines in this four-dimensional space. Assign the first field with irreducible restriction. By Schur's lemma at most two rational classes extend a fixed irreducible restriction, differing by the quadratic character. Use two copies of each restricted Hecke label. Since $p$ splits in every $L_j$, the restricted inverse Frobenius at a chosen place above $p$ already has the two rational eigenvalues. The assignment of the two copies may be made for each finite selection of points, since both copies have the same trace. Each distinct $W|_{G_K}\oplus1$ has one chosen rational lift and distinct such points require distinct rational lifts. This gives distinct labels within the Type II family. Take the disjoint union with Type I. [Quadratic restriction and rational multiplicities][countrat]

<!--
% END NTP1
-->

## Clearing denominators and taking the product

<!--
% BEGIN NTP2
-->

<span id="claim:NTP2"></span>For each label $s$, write $t_s$ for the inverse-Frobenius trace after undoing the rank-three twist or adding the trivial line to the rational block. Then $p^et_s$ is an algebraic integer. The assignment commutes with every scalar conjugation and $|t_s|\le\sqrt p+2$ for every label. [Original rank-three trace normalization][tr3] · [Original block normalization][tr2]

In Type I let $\beta$ be any spherical inverse-Frobenius root of $r$. It equals $p$ times a Satake root of the conjugate self-dual cusp form. Undoing the twist therefore gives $p^{-1}\beta$. At every finite coefficient place away from $p$, $\beta$ is a unit since a continuous Galois representation preserves a lattice and Frobenius is invertible on it. At every embedding of the algebraic coefficients into $\overline{\mathbf Q}_p$, spherical comparison gives a crystalline representation, with filtration jumps $1-e,1,1+e$. Weak admissibility bounds the least Newton slope below by $1-e$. Indeed a least-slope line after extending coefficients has induced filtration jump at least the least jump of the full space. Since $p$ was chosen split, the slope here is $v_p(\beta)$ with $v_p(p)=1$. Thus $p^{e-1}\beta$ is integral at every finite place. In Type II a block root $\gamma$ at a split $p$ similarly has $v_p(\gamma)\ge-e$ by the jumps $-e,e$, and is a unit at other coefficient primes. Hence $p^e(1+\gamma_1+\gamma_2)$ is integral. Compatibility at all coefficient primes is applied to the polarized cuspidal representative of each conjugate system. The algebraically normalized spherical characteristic polynomial is given by rational Hecke operators, so applying a scalar conjugation conjugates these traces, including the explicit factor $p^{-1}$ in Type I. [Spherical comparison at arbitrary coefficient embeddings](SPHERICAL_GALOIS_ATTACHMENT.md#claim:GSPH4) · [Integral normalization in the comparison proof][roadcount]

At a spherical place, purity of a regular algebraic polarized cuspidal representation gives equal root moduli at every embedding. The unitary center of the conjugate self-dual Type I attachment gives modulus one after undoing the twist. In Type II the determinant of $W$ has finite order: its finite inertia and weight zero give a finite conductor Dirichlet character by abelian class field theory over $\mathbf Q$. Its two roots therefore have product of modulus one. Purity on the chosen quadratic restriction and the splitting of $p$ give individual modulus one there as well. The same determinant modulus holds under coefficient conjugation. Thus the stronger bound $|t_s|\le3$ suffices here, including the trivial line of Type II. The original argument uses the weaker $\sqrt p+2$. [Purity of polarized Galois attachments, Theorem 2.1.1(2)][purity] · [Original trace bound][tr3]

<!--
% END NTP2
-->

<!--
% BEGIN NTP3
-->

<span id="claim:NTP3"></span>Let $G=(\mathbf Z/N)^\times$ and $H\le G$ with cyclic quotient of order $h$. Let $\mathcal O_H$ consist of the complex characters of $G$ with kernel $H$. With $R=p^e$, $z_\theta=\theta(p)^{-1}$, put
$$
 D_{p,H}=\prod_{\theta\in\mathcal O_H}\prod_{s\in S}
       (Rt_s-z_\theta-R-R^2z_\theta^{-1}).
$$
This is a nonzero rational integer, chosen before $\ell$, and
$$
 \log|D_{p,H}|\le\varphi(h)B_K(N,e)(2e\log p+1).
$$
At $\ell\ne p$ and a fixed coefficient embedding, the sum of the normalized valuations $v_\ell(t_s-R^{-1}z_\theta-1-Rz_\theta^{-1})$ over any selection of distinct labels for each $\theta$ is at most $v_\ell(D_{p,H})$. All algebraic values in this valuation are transported through the same embedding. [Original integral factor][factor] · [Original product and valuations][prod]

Indeed $R\ge p\ge7$ and $R(\sqrt p+3)+1<R^2$, since $p-\sqrt p-3-1/p$ is increasing and positive for $p\ge7$. The term $R^2z_\theta^{-1}$ dominates the others, and each factor has modulus strictly between zero and $2R^2$. Its integrality follows from NTP2. Characters of kernel $H$ are precisely the $\varphi(h)$ faithful characters of $G/H$. Their evaluations at $p$ can repeat; every index is retained. Coefficient conjugation permutes them and permutes all Hecke labels, including the duplicate block labels, so the integral product lies in $\mathbf Q$. All unused factors are integral at the selected coefficient place, and $R$ is an $\ell$-adic unit. Additivity of $v_\ell$ proves the valuation inequality. Empty products equal one.

<!--
% END NTP3
-->

## Summing prime and character orbits

<!--
% BEGIN NTP4
-->

<span id="claim:NTP4"></span>Assume the one-character deformation inequality of the original Case I: once all admitted inverse-Frobenius traces differ from the diagonal value, $a_{\ell,e,\theta}$ is finite and is at most twice the sum of the trace-difference valuations on finitely many pairwise nonisomorphic admitted points for $\theta$. Here $v_\ell(\ell)=1$ and $a$ is the correspondingly normalized length. For two distinct test primes $p,p'$ as in NTP1, let $P_H$ be any set of odd coefficient primes admitting the original Case I datum for at least one character of kernel $H$, with a coefficient ring at each prime containing its values. Then
$$
 \sum_{\ell\in P_H}\log\ell\sum_{\ker\theta=H}a_{\ell,e,\theta}
       \le 2\log|D_{p,H}|+2\log|D_{p',H}|.
$$
For noncyclic $G/H$ the character orbit is empty. For cyclic $G/H$, one character in the coefficient ring with kernel $H$ realizes a primitive $h$th root, so the ring realizes every member of the orbit. Its members are precisely the powers $\theta^a$ for $(a,h)=1$. They have the same global kernel and order, the same kernels of their local components, and the same kernel after removing the $\ell$-local and $\ell$-primary parts. The square-trivial local component condition and the parity condition are preserved: an odd-order character has trivial value at $-1$, while primitive powers of an even-order character have odd exponent. Thus each character satisfies the same datum restrictions, including the noncontainment test involving $K$. At inverse Frobenius the eigenvalue of $\epsilon_\ell^e\theta$ is $p^{-e}\theta(p)^{-1}$ at the chosen $w$. NTP3 gives the required trace separation in every case. Apply the one-character bound and sum over the orbit via distinct labels for each character. Use $p'$ when $\ell=p$ and $p$ otherwise. Integer prime factorization bounds every finite subsum by the displayed logarithms, proving the claim also for unrestricted $P_H$. [Original one-character and orbit comparison][char] · [Original sum of prime valuations][sum]

Finally $\sum_{H:\ G/H\ \mathrm{cyclic}}\varphi([G:H])=|G|\le N$ by partitioning the entire character group by kernel. Consequently summing the preceding bound over $H$ costs at most
$$
  2N B_K(N,e)\,[2e\log(pp')+2].
$$
On the original host take $K=\mathbf Q(\sqrt{-p_K})$ with $p_K$ the original fixed auxiliary discriminant prime. In Case I, $\ell$ is outside the exceptional set, hence $\ell\nmid p_K h_K$ and the character order is prime to $\ell$; its local component at $\ell$ has square one. Since $p_K\nmid N\ell$, inertia at $p_K$ fixes $\bar\epsilon_\ell$ and the corrected character $\theta_P$, but acts nontrivially on $K$. This supplies the noncontainment required by the one-character datum. The host construction gives $2\mid N$, $(N,D_K)=1$ and the prescribed parity; the nonresonant condition is $\ell-1\nmid2e$. [Original good datum on the host][good]

Choose $p,p'$ once by Dirichlet's theorem in the progression one modulo the product of the fixed discriminants and the fixed part of the host conductor, taking them outside that product. Eventually the moving host primes exceed $p,p'$. Thus their logarithms and the coefficient in the polynomial are fixed before taking the window. The arithmetic still used here is the one-character inequality and the admission of its points to the two stated families; the trace product itself uses neither a Selmer-length estimate nor the size of a varying coefficient prime. [Original Case I sum][casei] · [Statement of the deformation input][roadhyp]

<!--
% END NTP4
-->

[countcm]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/FrobeniusTraceCountBoundOfCmEigensystemCount.lean#L63-L125
[countrat]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/FrobeniusTraceCountBoundOfCmEigensystemCount.lean#L255-L337
[spec]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/FrobeniusTraceCountBoundOfCmEigensystemCount.lean#L409-L461
[tr3]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/AdmissibleResidues/FrobeniusTraceCountBoundOfRatEigensystemCount.lean#L78-L150
[tr2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/AdmissibleResidues/FrobeniusTraceCountBoundOfRatEigensystemCount.lean#L169-L235
[factor]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/AdmissibleResidues/FrobeniusTraceCountBoundOfRatEigensystemCount.lean#L237-L320
[prod]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/Foundations/GaloisRepresentations/AdmissibleResidues/FrobeniusTraceCountBoundOfRatEigensystemCount.lean#L329-L400
[char]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/FPropGKU.lean#L74-L172
[sum]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeGroups/CorGSumLog.lean#L37-L73
[casei]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeGroups/CountI.lean#L22-L136
[good]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/GdOfHost.lean#L37-L93
[roadcount]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39006-L39018
[roadfam]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L13446-L13459
[roadlev]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38985-L39004
[coho]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L37144-L37150
[roadhyp]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L13533-L13551
[purity]: https://annals.math.princeton.edu/wp-content/uploads/annals-v179-n2-p03-p.pdf#page=38
