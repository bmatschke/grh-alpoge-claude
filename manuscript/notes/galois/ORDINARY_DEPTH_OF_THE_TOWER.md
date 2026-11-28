# Choosing a layer with room for the ordinary component argument

The component argument compares a dimension near $2[F:\mathbf Q]$ with the dimension lost on reducible or locally coincident representations. Its cohomological error must stay bounded as the field degree grows. We construct a layer satisfying the numerical hypotheses of [OCC3–5](ORDINARY_COMPONENT_CHAINS.md#claim:OCC5) for each original Case II datum. The field and the bound used to choose it may depend on the datum. The final spectral count in [RAS6](RANK_FOUR_AUTOMORPHIC_SUPPORT.md#claim:RAS6) takes place over a different, fixed imaginary quadratic field. [Roadmap, enlargement and depth in B6.49][road]

The two points we need to compare come from different lattices: one belongs to the representation whose trace enters the Selmer bound, the other to a Hilbert modular form whose automorphic origin is known. Their reductions generally have different off-diagonal entries. Three polynomial families connect those reductions while keeping the ordered local flags. A sufficiently deep layer makes a component argument possible at each junction. A reader following the main implication can pass from the layer constructed here to [the three families](ORDINARY_TOWER_PROPAGATION.md#claim:OTP3), then to [the propagation through their endpoints](ORDINARY_TOWER_PROPAGATION.md#claim:OTP6) and [the length estimate](ORDINARY_QUADRATIC_DESCENT.md#claim:OQD4). The intervening sections prove the dimension and Hecke comparisons used at those steps.

## Removing ramification introduced by the auxiliary primes

<!--
% BEGIN ODT1
-->

<span id="claim:ODT1"></span>Let $F$ be the initial real abelian field of [RTF1](RANK_FOUR_CASE_TWO_FIELDS.md#claim:RTF1) with its selected order of the labels. Suppose a finite set $W$ of new rational primes has been used to construct auxiliary residual extensions. The primes split in the original field, the residual diagonal field and $\mathbf Q(\mu_\ell)$, and are prime to the original levels. At the new places where a representation is allowed to ramify, the auxiliary Case II matrices on inertia have the form
$$
 U(x,y,t)=
 \begin{pmatrix}
 1&0&0&0\\ x&1&0&0\\ y&0&1&0\\ t&y&-x&1
 \end{pmatrix}
$$
over the residue field. The initial rational point and any initial seed unramified there can be restricted at the same time.

For each $w\in W$, adjoin the cyclic degree-$\ell$ subfield of $\mathbf Q(\mu_w)$ and denote the compositum with $F$ by $F_1$. These fields exist because $w\equiv1\pmod\ell$. They are totally real, abelian, totally ramified at their own prime and unramified at every other finite prime. In particular $F_1/F$ is abelian of $\ell$-power degree and introduces no new ramification above $\ell$. At $w$ the inertia representation factors through tame pro-$\ell$ inertia. Indeed all the images are unipotent over a finite field of characteristic $\ell$, and wild inertia is pro-$w$. Tame pro-$\ell$ inertia is procyclic. For each displayed matrix $(U-1)^2=0$ since the only potentially nonzero entry of the square is $yx-xy$. Thus all these images have exponent dividing $\ell$, including at $\ell=3$. The rational tame extension just adjoined cuts the procyclic inertia by its subgroup of index $\ell$, killing the images. This recovers the original away-from-$\ell$ inertia conditions with empty auxiliary set. [Original abelian extension killing the tame characters][dies] · [Restriction of the residual representations][restrict]

The same construction is compatible with taking further real abelian layers of $\ell$-power degree. In the resulting normal subgroup $G'$ of $G_F$, some $\ell$-power $t$ of the original marking has the same four *distinct* residual labels up to that power, and still fixes $\mu_{\ell^\infty}$. Exponentiation by $\ell$ is an automorphism of the finite group of residual character values. In particular a nonzero cocycle $z$ for $\gamma=d_i/d_j$, $i\ne j$, occurring as a divided entry remains nonzero on $G'$. If it vanished there, then $t,gtg^{-1}\in G'$ and the two cocycle expansions of $gt=(gtg^{-1})g$ would give $(1-\gamma(t))z(g)=0$ for every $g$. The same argument applies to the nonzero divided $10$ entry produced at the auxiliary primes, even though its inertia at those primes is now zero. The initial two quadratic extensions over $F$ stay quadratic by coprimality of the degrees, and unramifiedness and splitting persist under base change. At the coefficient places one also retains the fourth-power test for the auxiliary character by taking an $\ell$-power of the original distinguished local element.

Transport each flag to the prolongation over the chosen place, followed by lower–upper factorization. For the pairs matched in their $20$ matrix and flag entries, the new $20$ flag entry after conjugation by $g$ is $(r_{20}(g)+d_2(g)n_{20})/d_0(g)$. For pairs matched at $10$ in the lower triangular shape it is the corresponding $10$ entry $(r_{10}(g)+d_1(g)n_{10})/d_0(g)$. Both identities come from the first flag column, whose first coordinate is normalized to one. For the $20$ formula row two has only $20,22$, and for the $10$ formula row one has only $10,11$. The unit leading minors for the full factorization follow as in RLT2, by the supports, the unit diagonal and the symplectic cofactor identity. The chosen ordinary characters transport by conjugation, so the matched data agree after restriction. [Original transport of the flag entries][flags] · [Marking and restriction](RANK_FOUR_FIRST_TOWER_POINT.md#claim:RLT2)

<!--
% END ODT1
-->

## The two uniform bounds along the cyclotomic direction

<!--
% BEGIN ODT2
-->

<span id="claim:ODT2"></span>Write $\mathbf Q_m$ for the degree-$\ell^m$ subfield of $\mathbf Q(\mu_{\ell^{m+1}})$ and put $L_m=F_1\mathbf Q_m$ for $m\ge0$. Let $M_0$ be the compositum of $F_1$, $\mathbf Q(\mu_\ell)$, and the field of the four rational residual diagonal characters. Set $M_m=M_0\mathbf Q_m$. Then $M_m/L_m$ is abelian of order prime to $\ell$. The degrees of $M_m$ over $\mathbf Q$ grow with $m$. The two quantities below remain bounded. There are integers $r,g$ such that
$$
 \dim_{\mathbf F_\ell}\bigl(\mathrm{Cl}(M_m)/\ell\,\mathrm{Cl}(M_m)\bigr)\le r,
 \qquad
 \#\{\mathfrak p\subset\mathcal O_{M_m}:\mathfrak p\mid \ell N'\}\le g
$$
for every $m$, where $N'$ includes the fixed set of old ramification primes, including those for the auxiliary character. We may enlarge $N'$ by $W$ as well.

For the first bound, $M_0$ is abelian over $\mathbf Q$ and contains $\mu_\ell$, so $M_m=M_0(\mu_{\ell^{m+1}})$ and $M_\infty=\bigcup M_m$ is its cyclotomic $\mathbf Z_\ell$-extension. Let $X$ be the Galois group of the maximal abelian everywhere unramified pro-$\ell$ extension of $M_\infty$. The structure theorem for the unramified cyclotomic Iwasawa module makes $X$ a finitely generated torsion module over $\mathbf Z_\ell[[T]]$. Ferrero–Washington gives $\mu(X)=0$ for this base. Thus $X$ is finitely generated over $\mathbf Z_\ell$. Indeed in the elementary module from the structure theorem the remaining summands are quotients by powers of distinguished polynomials, each finite free over $\mathbf Z_\ell$, and the discrepancies are finite. Above $\ell$ inertia is open in $\operatorname{Gal}(M_\infty/M_0)$, since the cyclotomic extension over $\mathbf Q_\ell$ is totally ramified and the fixed local base is finite. From a finite layer on, the whole remaining tower is totally ramified at a chosen place over $\ell$. Its intersection with the $\ell$-Hilbert class field of that layer is trivial over the layer. Base change of that class field to $M_\infty$ stays unramified and abelian. Class field theory thus realizes the $\ell$-part of the class group at each sufficiently high layer as a quotient of $X$. Take $r$ at least the generator number of $X$ and enlarge it for the finitely many earlier layers. This reasoning bounds generator numbers even when class group orders grow. [Washington, *Introduction to Cyclotomic Fields*, Chapter 13][wash] · [Ferrero–Washington][fw] · [Finite-layer formulation in the original archive][fwl] · [Translation to unramified characters][xr]

For the second bound, over a rational $p\ne\ell$ choose a place of the fixed field $M_0$. Its Frobenius acts on the full cyclotomic direction through the norm $p^f>1$. Its projection to $1+\ell\mathbf Z_\ell$ has infinite order, since a positive rational integer greater than one cannot have a positive power equal to one in $\mathbf Q_\ell$. A closed nonzero subgroup of $\mathbf Z_\ell$ is open. This place therefore has boundedly many prolongations, the bound being its decomposition index in the infinite tower. Above $\ell$ use the open inertia just proved. Sum over finitely many places of $M_0$. The same $g$ bounds the numbers of places above these primes in every $L_m$. [Original uniform bound on places][places]

<!--
% END ODT2
-->

## Counting the residual root cocycles

<!--
% BEGIN ODT3
-->

<span id="claim:ODT3"></span>Fix a finite residue coefficient extension $k$ containing the residual values. Put $d_m=[L_m:\mathbf Q]$ and $C=r+2+2g$ with $r,g$ as in ODT2. Then the tower over $L_m$ satisfies all the root dimension bounds in OCC3 with this single $C$. We spell out the parity term in the count. The eight roots have characters $\chi=d_i/d_j$ from their matrix positions. Complex conjugation acts trivially in degrees $0,\pm\psi$ and by $-1$ on $\pm\alpha,\pm\beta,\pm\theta$, by the signs in RMD1.

Restriction of a strict root cocycle to $G_{M_m}$ is a homomorphism to the additive group of $k$. At $\ell$ the cocycle is a coboundary, which vanishes on the character kernel. Away from $\ell$ it vanishes on the required inertia kernel containing inertia of $M_m$, by the empty auxiliary set in ODT1. Hence its restriction factors through the unramified elementary abelian $\ell$-quotient. The restriction in $H^1$ is injective because the order of $\Delta=\operatorname{Gal}(M_m/L_m)$ is prime to $\ell$. The space of coboundaries of a character line has dimension at most one. The strict cocycle dimension is therefore at most $r+1$.

For general marked global cocycles we may allow all ramification over the primes dividing $\ell N'$. Write $S$ for the primes of $M_m$ over them and $\bar\varepsilon$ for the residual cyclotomic character. Since $\mu_\ell\subset M_m$, Kummer theory identifies the $H^1$ of the character $k(\chi)$ over $L_m$, unramified outside these primes, with the $\bar\varepsilon\chi^{-1}$ eigenspace of the $S$-Kummer group of $M_m$ tensored with $k$. Indeed $k(\chi)=\mu_\ell\otimes_{\mathbf F_\ell} k(\chi\bar\varepsilon^{-1})$, and averaging over $\Delta$ makes invariants exact. In this Kummer group the $S$-units modulo $\ell$-th powers form the kernel of the natural surjection onto $\mathrm{Cl}(\mathcal O_{M_m,S})[\ell]$. This follows by writing the divisor outside $S$ of a Kummer representative as $\ell$ times an ideal divisor. Its ideal class gives the surjection and when this class is trivial the representative can be changed to an $S$-unit. The class group term has dimension at most $r$ because the $S$-class group is a quotient of $\mathrm{Cl}(M_m)$ and the torsion and the quotient modulo $\ell$ of a finite group have equal dimensions.

The $S$-unit torsion contributes at most one dimension, from roots of unity. The added finite prime divisors contribute at most $g$ dimensions. To count the remaining units with their characters, use Dirichlet's logarithmic embedding. The rational representation on units modulo torsion is the permutation representation on archimedean places minus one trivial representation. Each real embedding of $L_m$ contributes a copy of the permutation representation on $\Delta/\langle c\rangle$, since $M_m$ is CM and $L_m$ is totally real. This character computation holds on the free unit lattice modulo $\ell$. Indeed, after extending the unramified coefficient DVR to contain lifts of all character values, the integral character idempotents have denominator $|\Delta|$ a unit. The ranks of their summands are preserved by reduction. The same reasoning on $S$-units adds the permutation representation on the finite set $S$, as the image of the valuation lattice has finite index. If $\chi$ is even then $\bar\varepsilon\chi^{-1}$ is odd, so the archimedean permutation modules contribute zero. Otherwise they contribute at most $d_m$ to this single character. Adding at most one dimension for coboundaries gives
$$
  \dim Z_{\mathrm{global}}^1(\chi)
      \le r+g+2+
           \begin{cases}0&\chi(c)=1,\\ d_m&\chi(c)=-1.\end{cases}
$$
The source obtains these same bounds via the global Euler and duality formulas. [Original global bounds for the marked spaces][global]

For the product of the local cocycle spaces above $\ell$, the local Euler formula and Tate duality give
$$
 \dim Z^1(L_{m,v},k(\chi))=[L_{m,v}:\mathbf Q_\ell]+1+
      \dim H^0(L_{m,v},k(\bar\varepsilon\chi^{-1}))
      \le [L_{m,v}:\mathbf Q_\ell]+2 .
$$
Summing gives at most $d_m+2g$. Together with the strict bound and the even and odd global bounds this proves the assertion. In particular the large term is $d_m$ only for the allowed odd global or local spaces. The constant is uniform in the layer and in the finite residue coefficient extension. [Original local cocycle count][local] · [Assembly on the same layers][depthbounds]

<!--
% END ODT3
-->

## Choosing depth after the bounds are fixed

<!--
% BEGIN ODT4
-->

<span id="claim:ODT4"></span>There is an $m$ for which $d_m\ge30(C+1)^2$, the order of the finite target character $\theta|_{G_{L_m}}$ is prime to $\ell$, and the numerical conclusions of OCC5 hold. On the initial Case II field $F$ the prime-to-$\ell$-conductor part $\kappa_b$ of the $\ell$-power character is already trivial. Its remaining factor $\kappa_\ell$ has conductor dividing $\ell^a$ for some fixed $a$. This factor is trivial on the Teichmüller group and factors through $1+\ell\mathbf Z_\ell$ modulo $1+\ell^a\mathbf Z_\ell$. The field $\mathbf Q_m$ is cut out by $\varepsilon_\ell^{\ell-1}\equiv1\pmod{\ell^{m+1}}$. Raising to the power $\ell-1$ acts invertibly on principal units. Thus $m+1\ge a$ makes $\kappa_\ell$ trivial on $G_{L_m}$. In the original notation this is the deep-tower condition on the restriction of the finite character. Also $d_m\ge [\mathbf Q_m:\mathbf Q]=\ell^m$. After computing $C$ from the fixed $F_1$ and $M_0$ one may take any $m$ satisfying both inequalities. The Ferrero–Washington generator bound used to choose $C$ need not have been numerically evaluated. [Initial field killing the away-from-$\ell$ part](RANK_FOUR_CASE_TWO_FIELDS.md#claim:RTF1) · [Original simultaneous depth choice][layer]

Let $s_m$ be the number of primes of $L_m$ above $\ell$. Then $1\le s_m\le g\le C$, and the common local degree is $d_m/s_m$ because $L_m/\mathbf Q$ is Galois. Consequently $d_m>20C+2s_m$ and $d_m/s_m>2+6s_m$. These are exactly the two strict inequalities used to select a full-matrix curve avoiding coincidences. All points previously constructed over $F_1$ can be restricted to this one $L_m$, with the same marking power and the chosen prolongations. The choice makes the depth and cocycle hypotheses in the ordinary component calculation available for the original moving Case II problem, also when $\ell=3$. [Connectedness and curve selection](ORDINARY_COMPONENT_CHAINS.md#claim:OCC5)

<!--
% END ODT4
-->

[dies]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/DiesEx.lean#L112-L183
[restrict]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/RestrT.lean#L156-L271
[flags]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/OverFacts.lean#L328-L453
[fwl]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PublishedTheorems/FerreroWashington.lean#L7-L12
[xr]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/RealPlaceConjugation/ExistsIwasawaRankBoundOfFerreroWashington.lean#L23-L104
[places]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/RealPlaceConjugation/PlacesBd.lean#L46-L78
[global]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/RealPlaceConjugation/BdGlob.lean#L45-L91
[local]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/RealPlaceConjugation/RankLocalCocycleSpacesLe.lean#L22-L82
[depthbounds]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/X2.lean#L14-L37
[layer]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/LayerEx.lean#L112-L304
[fw]: https://doi.org/10.2307/1971116
[wash]: https://doi.org/10.1007/978-1-4612-1934-7
[road]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40334-L40343
