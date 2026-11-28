# The trivial character at the resonant primes of the conductor-one host

Let $\ell\ge5$ be prime, let $e\ge2$ be even with $\ell-1\mid2e$, and let $O$ be the integers of a finite extension $E/\mathbf Q_\ell$. Put $A=(E/O)(-e)$ and $\alpha=\epsilon_\ell^{-e}$. Write $\mathcal S$ for the subgroup of $H^1(\mathbf Q,A)$ whose restriction to inertia is zero at finite primes away from $\ell$ and whose restriction to $G_{\mathbf Q_\ell}$ is zero. This is the contribution of the trivial Dirichlet character to the matching parity at a varying resonant prime. The conductor-one host has degree a power of two, so at odd $\ell$ its trivial character projector identifies this summand with the rational strict group by restriction, both globally and in the local conditions. [Original two cases][prop] · [Strict local conditions](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS9)

## Lifting a class of order dividing the rational prime

<!--
% BEGIN CZT1
-->

<span id="claim:CZT1"></span>To prove $\mathcal S=0$ it suffices to kill $\mathcal S[\ell]$. Each class therein has a continuous cocycle representative $z$ with values in $A[\ell]$, zero on inertia away from $\ell$. At the coefficient prime its restriction equals a coboundary with a bounding element of $A$. When $\bar\epsilon_\ell^e$ is nontrivial on inertia, that bounding element already belongs to $A[\ell]$. [Original finite-torsion lifting][tors] · [Normalized local quadratic cocycle][quadr]

Indeed compactness of the absolute Galois group makes the image of a continuous map into the discrete group $A$ finite. Every individual class is killed by some power of $\ell$; a nonzero class of minimal nonzero order after repeated multiplication would give nonzero $\ell$-torsion. For a representative $z_0$ of a class killed by $\ell$, write $\ell z_0=d m$ and choose $b\in A$ with $\ell b=m$ by divisibility. With $d b(g)=(\alpha(g)-1)b$, the cocycle $z=z_0-d b$ has $\ell z=0$. Away from $\ell$, inertia acts trivially on $A$, so the zero cohomology restriction requires actual vanishing. At $\ell$ there is $u\in A$ with $z|_{G_{\mathbf Q_\ell}}=du$. For an inertia element $s$ with $\bar\alpha(s)\ne1$, evaluation gives $(\alpha(s)-1)\ell u=0$. Its multiplier is a unit of $O$, hence $\ell u=0$.

The coefficient group used here is $A[\ell]=\ell^{-1}O/O\simeq O/\ell O$ by $a\bmod\ell O\mapsto a/\ell\bmod O$. This includes ramified coefficient rings, and the integer-valued action on this additive $\mathbf F_\ell$-vector space is given by $\bar\epsilon_\ell^{-e}$. The exact sequence for multiplication by $\ell$ has kernel $A^{G_{\mathbf Q}}/\ell A^{G_{\mathbf Q}}$ for the map $H^1(\mathbf Q,A[\ell])\to H^1(\mathbf Q,A)[\ell]$. In the nontrivial residual case that invariant group is zero, globally and at the coefficient place, so the map is an isomorphism there. In the trivial residual case we keep the bounding element $u$ in $A$ and prove directly that the chosen finite-valued representative is a global coboundary in those coefficients. [Clearing a cocycle by division and testing the cyclotomic action][tors]

<!--
% END CZT1
-->

## The two cyclotomic characters on the finite coefficients

<!--
% BEGIN CZT2
-->

<span id="claim:CZT2"></span>If $\ell-1\mid e$, the strict group $\mathcal S$ vanishes. This assertion allows arbitrary $v_\ell(e)$. [Original case of trivial residual action][one]

The cocycle $z$ of CZT1 is an additive homomorphism because $\alpha$ acts trivially on $A[\ell]$. Its kernel cuts out a finite abelian extension of $\mathbf Q$ unramified at all primes different from $\ell$. By Kronecker–Weber and the conductor criterion this field lies in $\mathbf Q(\mu_{\ell^\infty})$: every prime divisor of the finite conductor of a primitive Dirichlet character of this quotient is a ramified prime. Thus $z$ factors through $\operatorname{Gal}(\mathbf Q(\mu_{\ell^\infty})/\mathbf Q)$. The full character $\alpha$ on the divisible coefficients factors through the same group. The decomposition group at $\ell$ maps onto it, since each finite layer is totally ramified at $\ell$. For $g\in G_{\mathbf Q}$ choose $h\in G_{\mathbf Q_\ell}$ with the same full cyclotomic image. Then $z(g)=z(h)=(\alpha(h)-1)u=(\alpha(g)-1)u$. The local bound is a global coboundary with the very same $u$. This proves $\mathcal S[\ell]=0$. No loss occurs from higher principal units or from a finite local invariant group. [Cyclotomic factorization and local surjectivity][one]

<!--
% END CZT2
-->

## An explicit real quadratic class-number bound

<!--
% BEGIN CZT3
-->

<span id="claim:CZT3"></span>If $\ell-1\mid 2e$ and $\ell-1\nmid e$, the strict group $\mathcal S$ again vanishes. Consequently the absolute trivial-character contribution at every varying resonant prime of the conductor-one host has logarithmic order zero. [Original quadratic case][quadr] · [Class Z in the Roadmap][road]

Write $e=(\ell-1)a/2$ with $a$ odd. As $e$ is even, $\ell\equiv1\pmod4$. The character $\bar\epsilon_\ell^{-e}$ is the quadratic character of conductor $\ell$. Its field is the real quadratic field $F=\mathbf Q(\sqrt\ell)$ of discriminant $\ell$. By CZT1 the finite-coefficient class has a witness $u\in A[\ell]$ at $\ell$. On $G_F$ the action on $A[\ell]$ is trivial, so the restriction of $z$ is an additive homomorphism. It is zero on inertia away from $\ell$ and on the local decomposition group of $F$ at $\ell$, since $du$ is zero there. The real inertia groups have order two and the target has odd order. Thus its abelian extension is everywhere unramified and split at real places. It factors through the ordinary ideal class group of $F$. [Original identifications of the quadratic subgroup and class-field quotient][quadr]

Minkowski's bound gives an integral ideal of norm at most $\sqrt\ell/2$ in each class. At a split rational prime $p$ there are $r+1$ ideals of norm $p^r$; at a ramified prime there is one; at an inert prime there is one for even $r$ and none for odd $r$. Unique ideal factorization therefore bounds the number of integral ideals of each norm $n$ by the divisor count $d(n)$. Put $T=\sqrt\ell>1$. Enlarging the Minkowski range gives the uniform strict inequality
$$
 h_F\le\sum_{n\le T}d(n)
 =\sum_{a\le T}\lfloor T/a\rfloor
 \le T(1+\log T)<T^2=\ell .
$$
The harmonic sum bound follows by comparison with the integral of $1/x$ on $[1,T]$, and $1+\log T<T$ for every $T>1$. Thus every homomorphism $\operatorname{Cl}(F)\to A[\ell]$ vanishes. Inflation–restriction now puts the residual class in $H^1(\operatorname{Gal}(F/\mathbf Q),A[\ell])$, which is zero by averaging over the two elements. Its image in $H^1(\mathbf Q,A)$ is zero. Together with CZT1 and CZT2 this proves the claim for every coefficient DVR, without a lower cutoff beyond $\ell\ge5$. [Formal real quadratic estimate and vanishing][quadr] · [Original trivial-character theorem][prop]

<!--
% END CZT3
-->

[prop]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LevelCohomology/PropZ.lean#L11-L16
[tors]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LevelCohomology/TorsClass.lean#L57-L96
[one]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LevelCohomology/TorsClass.lean#L97-L205
[quadr]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LevelCohomology/ZqField.lean#L111-L233
[road]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38790-L38805
