# The irreducible points in the nonresonant trace count

Fix a good first-count datum of NTP4, including $\ell\nmid D_K$, $\ell-1\nmid 2e$, and $\vartheta_\ell^2=1$. Put $H=G_K$, $\Psi=\epsilon_\ell^e\vartheta$ and $P=\bar\Psi$. Let $r$ be a characteristic-zero two-sided Type I point on the distinguished component of the marked ring, with coefficients in a finite extension of $\mathbf Q_\ell$. Thus $r|_H$ is absolutely irreducible, and the ordered diagonal on ordinary inertia is $(\Psi,1,\Psi^{-1})$. Here and below irreducibility is considered over an algebraic closure. The descent and polynomial assertions for the underlying link are those in [the first-count tower](NONRESONANT_LINKED_ENDPOINTS.md).

## Irreducibility on the exact group needed for adjoint vanishing

<!--
% BEGIN NIR1
-->

<span id="claim:NIR1"></span>The representation $r|_H$ stays irreducible on every open subgroup of $H$ and on $H_\infty=G_{K(\mu_{\ell^\infty})}$. The same holds after the Tate twist used for the cuspidal attachment. [Original open-subgroup argument][irr] · [Prime-rank normal subgroup argument][norm] · [Comparison with the Roadmap][roadirr]

The inertia at the chosen rational place above $\ell$ lies in $H$ since $K/\mathbf Q$ is unramified there. Its cyclotomic image is $\mathbf Z_\ell^\times$. Choose $s$ lifting a generator of $\mathbf F_\ell^\times$. Since $\vartheta_\ell^2=1$ and $\ell-1\nmid 2e$, $P(s)^2\ne1$. This is a residual separator. For a given open subgroup take its normal core $V$ in $H$, of finite index $h$. Choose $u$ in inertia of cyclotomic value $1+\ell$ and raise it to $h\operatorname{ord}(\vartheta)$. The resulting element lies in $V$ and its three eigenvalues are distinct, even after taking any further positive power.

The translates of a simple $V$-module span the irreducible $H$-module. Consequently the restriction is semisimple, with $H$ transitive on its isotypic summands. In dimension three a reducible restriction gives either scalars or three lines permuted transitively. The separating power of $u$ excludes scalars and in the second case its eigenlines are precisely the three lines. The complete ordinary flag is formed of sums of those lines. Since $s$ preserves every step of the flag, its permutation on them is the identity. A transitive permutation group on three letters has a three-cycle; choose $g$ inducing one. The trace of $r(gs^j)$ is then zero for every $j$. The residual trace law on $H$ gives, for $j=0,1,2$,
$$
 (AB^j)^2+AB^j+1=0,\qquad A=P(g),\quad B=P(s).
$$
These are three distinct roots of a quadratic since $B^2\ne1$. This proves the assertion on every open subgroup.

Apply the same isotypic argument to the closed normal subgroup $H_\infty$. A transitively permuted set of three lines would have open stabilizers in $H$: its action on the finite orbit of distinct points of projective space is continuous. This contradicts the open-subgroup assertion. If $H_\infty$ acted by scalars, the projective image of $H$ would factor through the abelian cyclotomic image. It would preserve the finite set of eigenlines of the separating inertia element, since projective commutation carries each eigenspace to an eigenspace. An open subgroup would again fix a line. This proves cyclotomic irreducibility. Common scalar twists preserve all these conclusions.

<!--
% END NIR1
-->

## The finite local condition, the flag at twist one, and the counting level

<!--
% BEGIN NIR2
-->

<span id="claim:NIR2"></span>With the weak cuspidal attachment on the linked CM field and its solvable descent, a Type I point of this first count is admitted to the rank-three family of NTP1 at level $N$. Its polarized adjoint has zero Bloch–Kato Selmer group. Every permitted tangent at this point is an infinitesimal marked diagonal conjugation. In particular the assertion includes $e=1$. [Original Type I admission and crystalline alternative][admission] · [The marked conjugation calculation][orbit] · [Original use of the tangent bound][ready]

NIR1 ensures irreducibility after restriction to the linked CM field. The ordinary Hecke comparison gives a regular algebraic conjugate self-dual cuspidal representation there for $r\epsilon_\ell^{-1}$, identified with its Galois representation by good Frobenius polynomials. Its weak descent to $K$ has the same property. At a place above $\ell$ on the distinguished component the restriction of $r$ is crystalline after a finite extension by NMC2. This property persists after restriction to the linked field, and after transferring to the conjugate place by the reversed dual flag. The Tate twist preserves potential crystallinity.

Here we can check the required absence of a cyclotomic ratio using a published comparison already available for a cuspidal representation of rank three. Work at a place of the **linked field** above the given ordinary place. Barnet-Lamb, Gee, Geraghty and Taylor, Theorem A, give compatibility at places dividing $\ell$ up to Frobenius semisimplification for Shin-regular weight. The rank is odd, which is one of their defining conditions for Shin regularity. Thus the monodromy operator is included in the comparison. The Galois representation is potentially crystalline, so this operator is zero. The Weil characters in its semisimplification are precisely those of the ordinary graded lines, by exactness of the potentially semistable comparison on this category. The common local Langlands normalization and the Tate twist multiply all characters by the same character. [Theorem A and the definition of Shin regularity][blggt]

Every local factor of a cuspidal representation of $\mathrm{GL}_3$ is generic, by the global Whittaker expansion. The Langlands parameter here is the direct sum of three characters with zero monodromy, so all its segments have length one. Zelevinsky's classification of generic representations requires these segments to be pairwise unlinked. Two singleton characters with quotient $|\cdot|^{\pm1}$ are linked. If a pair of the original ordinary Galois characters had quotient $\epsilon_\ell$, restriction to the linked field would retain this equality and the associated Weil characters would have just such a quotient. This contradiction proves separation of the flag down on $K$, without assuming the desired local witness at a linked place. For $e>1$ the inertia exponents already exclude a cyclotomic quotient. At $e=1$ it is the monodromy-preserving part of the comparison and genericity that rule it out. The original admission also uses the crystalline alternative; the Roadmap gives a deformation-theoretic proof of the no-link assertion via fixed-inertia derivations. [Generic multisegments, Theorem 9.7][zel] · [Roadmap's fixed-inertia proof][roadgap]

For the level away from $\ell$, the representation kills sign-kernel inertia where $\vartheta=1$, hence factors there through the indicated finite cyclic subgroup of $\operatorname{im}\vartheta$. Its order is prime to $\ell$. On this group reduction distinguishes the characters and the residual polynomial fixes their multiplicities, so the three inertia characters are the original powers of $\vartheta$. At primes dividing $D_K$ the representation on $G_K$ is unramified because $(D_K,N)=1$. At $w\mid\ell$ the twisted inertia exponents are $(e-1,-1,-e-1)$ and their finite parts have conductor dividing the original $N$. This checks all the data of NTP1 on $K$.

Apply Thorne's Theorem 6.1 to the descended regular algebraic polarized cuspidal representation over $K$ with $K^+=\mathbf Q$. NIR1 verifies the cyclotomic irreducibility hypothesis. On $H$ scalar twists disappear from the adjoint. At complex conjugation the action is $X\mapsto -J^{-1}X^tJ$, with $J$ the polarizing form. An alternative polarizing intertwiner for the same representation differs by a scalar. Thus the theorem gives $H^1_f(\mathbf Q,\operatorname{ad}r)=0$ for precisely the marked polarized adjoint, including its sign on the scalar line. [Thorne, Theorem 6.1][thorne]

A tangent gives an adjoint cocycle by multiplying the first-order matrix difference by $r(g)^{-1}$. Away from $\ell$, finite inertia of order invertible in the coefficient field makes the class unramified by averaging. At $\ell$ its local lift on NMC2 is crystalline over a fixed finite extension, including as a first-order lift. On that extension the underlying self-extension splits after tensoring with $B_{\rm cris}$, by exactness of crystalline periods and the comparison isomorphism. Restriction on $H^1$ with the period-ring coefficients is injective at finite index by restriction and corestriction in characteristic zero. The cocycle therefore satisfies the finite local condition on the original group. The global vanishing makes it an inner tangent. The diagonal marking difference has three distinct eigenvalues. Preserving its diagonal forces the off-diagonal entries of the conjugating derivative to vanish. The polarization pairs the two outer lines and fixes the middle line, leaving, modulo scalar conjugation, just the infinitesimal torus with weights $(1,0,-1)$. This is the tangent bound used in the count.

<!--
% END NIR2
-->

[irr]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/IrrOpen.lean#L340-L382
[norm]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/IrrNormal.lean#L62-L179
[admission]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/ExistsFlagCharactersOfUpperTriangular.lean#L163-L214
[orbit]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/ContinuousCompOfFilteredContinuity.lean#L262-L399
[ready]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/EHostRigidU.lean#L292-L388
[roadirr]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38077-L38107
[blggt]: https://virtualmath1.stanford.edu/~rltaylor/lg2.pdf
[zel]: https://www.numdam.org/item/10.24033/asens.1379.pdf
[roadgap]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38297-L38326
[thorne]: https://www.dpmms.cam.ac.uk/~jat58/adequate_new.pdf
