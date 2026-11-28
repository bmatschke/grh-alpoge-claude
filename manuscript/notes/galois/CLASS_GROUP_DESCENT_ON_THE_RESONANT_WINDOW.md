# The strict group on resonant twists of a fixed character

Let $\psi$ be a nontrivial finite Dirichlet character of conductor $f_\psi$ and order $m$, with cyclic character field $F$. At an odd prime $\ell\nmid mf_\psi$ take $O$ to be the integers in a finite unramified extension of $\mathbf Q_\ell$ containing the values of $\psi$. Write $K=\operatorname{Frac}(O)$, $V=(K/O)(\psi^{-1}\epsilon_\ell^{-e})$ and $\mathcal S=\mathcal S(O,e,\psi)$. Here $e\ge1$, $\psi(-1)=(-1)^e$, and the strict classes are unramified outside $\ell$ and zero on the whole decomposition group at $\ell$. ETS7 identifies the extra level conditions in the original count. At the good coefficient primes, ETS8 and ETS39 identify the contributing character summands on the host. Our estimates are for one such summand and use $O$-length, so further unramified extension of the coefficient ring preserves them. [Original sign and character cases][cases] · [The local conditions and descent][ets7]

## The class group at the depth of the cyclotomic congruence

<!--
% BEGIN CRW1
-->

<span id="claim:CRW1"></span>Suppose $\ell-1\mid 2e$ and $\ell-1\nmid e$. Put $s=v_\ell(e)$, let $\eta_\ell$ be the quadratic character of conductor $\ell$, and write $T$ for the cyclic field cut out by $\xi=\eta_\ell\psi$. It is totally real by the parity hypothesis. Put $D=[T:\mathbf Q]=\operatorname{lcm}(2,m)$, $d_\ell=\operatorname{ord}_{D}(\ell)$, and $C_T=\operatorname{Cl}(\mathcal O_T[1/\ell])$. For $1\le j\le 1+s$ there is an isomorphism
$$
 \mathcal S[\ell^j]\simeq
 \operatorname{Hom}_{\operatorname{Gal}(T/\mathbf Q)}
                 (C_T,(O/\ell^j)(\xi^{-1})).
$$
If $\ell^{(1+s)d_\ell}>h_T$, where $h_T$ is the ordinary class number, the group in this display at $j=1+s$ already equals the **whole** strict group under the identification. Its $O$-length times $\log\ell$ is at most $\log h_T$.

Indeed $\epsilon_\ell$ is a product of its Teichmüller character and a character into $1+\ell\mathbf Z_\ell$. The $e$th power of the second character lies in $1+\ell^{1+s}\mathbf Z_\ell$. The $e$th power of the first is $\eta_\ell$ by the assumed congruence. The characters $\eta_\ell$ and $\psi$ are supported on coprime conductors, so their product has exact order $D$. Its inertia at $\ell$ has order two. This gives $V[\ell^j]=(O/\ell^j)(\xi^{-1})$ after choosing the standard cyclic coefficient generator.

At $\ell$, nontrivial quadratic residual inertia implies $V^{G_{\mathbf Q_\ell}}=0$ and also $V^{G_\mathbf Q}=0$. The multiplication-by-$\ell^j$ sequence therefore identifies strict $\ell^j$-torsion with finite-coefficient classes having zero restriction at $\ell$. At every other finite prime, $V^{I_v}$ is either zero or all of $V$ since the finite inertia order is prime to $\ell$. It is divisible in either case. Hence finite-coefficient classes have exactly the unramifiedness condition there. Restriction to $T$ identifies global cohomology with equivariant homomorphisms and is injective on each local restriction by averaging over groups of order dividing $D$. Over $T$ the resulting characters are unramified everywhere and split above $\ell$. Conversely any equivariant character with those conditions descends by the same argument. Artin reciprocity now gives the formula. [The original coefficient and finite-level conditions][coeff] · [Restriction on the strict group][res] · [Global reciprocity][milne]

A homomorphism in the display of exact additive order $\ell^j$ has a unit among its values in $O/\ell^j$. The image is an additive subgroup stable under a primitive $D$th root of unity. It therefore contains a unit multiple of $\mathbf Z_\ell[\mu_D]/\ell^j$, of order $\ell^{j d_\ell}$, since Frobenius at $\ell$ acts on these roots by raising to $\ell$. Thus a homomorphism of this order forces $h_T\ge\ell^{j d_\ell}$. If the stated inequality holds at $j=1+s$, a class of greater order would have a multiple of order exactly $\ell^j$, also impossible. Finally, each order-$\ell^a$ cyclic summand of $C_T$ contributes at most $a$ to the $O$-length of all homomorphisms into $O/\ell^j$. This proves the bound for the equivariant subgroup.

For fixed $\psi$, a useful sufficient condition, valid for all sufficiently large such $\ell$, is
$$
                        (1+s)d_\ell>D/4 .
$$
Exactly $D/2$ characters of $T$ are nontrivial on the inertia group at $\ell$, and each has $\ell$-conductor exponent one. The other prime factors of each conductor divide $f_\psi$. The conductor-discriminant formula gives $|\operatorname{disc}T|\le f_\psi^D\ell^{D/2}$. Minkowski's bound and the ideal-counting argument in (KB.17) give
$$
 h_T\ll_\psi \ell^{D/4}(1+\log\ell)^{D-1}.
$$
The strict inequality of the exponents has a gap of at least $1/4$, uniformly in $s$. Summing the resulting $O(\log\ell)$ bound for the log-length over the admitted pairs costs $O_\psi(t^2\log(2t))$ for $e<t$. If $d_\ell>D/4$, the same comparison at $j=1$ gives vanishing for *every* twist in this progression. In particular this vanishing holds for every fixed quadratic character at every sufficiently large eligible prime. For the finite list of smaller eligible primes one can include the fixed fields $F(\mu_\ell)$ in the common-window choice as in ETS41. Prime-to-degree descent to $F$ and the fixed-field estimate then bound their contribution through the original cutoff. This extends the quadratic class-number comparison used in Roadmap B6.36 for the trivial finite character. [Class-number estimate][kb] · [Simultaneous fixed-prime bound][window] · [Roadmap B6.36][road36]

<!--
% END CRW1
-->

## The local boundary when the coefficient prime splits

<!--
% BEGIN CRW2
-->

<span id="claim:CRW2"></span>Suppose $\ell-1\mid e$, $\psi(\ell)=1$, and $\ell\nmid h_F$. The prime $\ell$ splits completely in $F$, since $\psi$ is faithful on $\Delta=\operatorname{Gal}(F/\mathbf Q)$. Write $S$ for the primes of $F$ over $\ell$, fix $w_0\in S$, and identify $F_w$ with $\mathbf Q_\ell$ at each $w$. For a nonzero local element $y$ put
$$
 L_w(y)=\ell^{-1}\log_\ell\big((y\ell^{-v_w(y)})^{\ell-1}\big)
              \in\mathbf Z_\ell .
$$
Here $v_w(\ell)=1$ and the logarithm is its power series on $1+\ell\mathbf Z_\ell$. Define $r\in\mathbf N\cup\{\infty\}$ by the ideal of $O$ generated by
$$
 \sum_{\tau\in\Delta}\psi(\tau)^{-1} L_{\tau w_0}(u),
                   \qquad u\in\mathcal O_F[1/\ell]^\times .
$$
The ideal is $\ell^r O$, with $r=\infty$ for the zero ideal. A change of $w_0$ rescales the generators by a unit. A finite generating set of $S$-units suffices. For $1\le j\le 1+v_\ell(e)$,
$$
                \mathcal S[\ell^j]\simeq O/\ell^{\min(j,r)}O .
$$
If $r\le v_\ell(e)$, the whole strict group is cyclic of length $r$. In particular $r=0$ eliminates every twist in the progression, even when Frobenius at $\ell$ is trivial on $F$. The log-length of every pair covered by $r\le v_\ell(e)$ is at most $\log e$.

To prove the formula write $W_j=V[\ell^j]$. In this range the entire cyclotomic twist is trivial on $W_j$. The residual finite character is nontrivial globally, so $V^{G_\mathbf Q}=0$. Every class in $\mathcal S[\ell^j]$ lifts uniquely to $H^1(\mathbf Q,W_j)$. Away from $\ell$ its finite lift is unramified by the inertia argument of CRW1. At $\ell$ the finite character is trivial. The image of the cyclotomic character is $\mathbf Z_\ell^\times$, and $v_\ell((1+\ell)^e-1)=1+v_\ell(e)$. Thus $V^{G_{\mathbf Q_\ell}}$ has $O$-length $1+v_\ell(e)$. The local boundary from $V^{G_{\mathbf Q_\ell}}/\ell^j$ injects into $H^1(\mathbf Q_\ell,W_j)$ and has length $j$. Its classes factor through the cyclotomic character, since every boundary is $g\mapsto(g-1)z$ for a division point $z$ in $V$. By local reciprocity they vanish on the uniformizer $\ell$ and factor on units through $1+\ell\mathbf Z_\ell$. Equivalently $\ell$ is a norm at every cyclotomic level, as witnessed by $1-\zeta_{\ell^a}$. The space of such homomorphisms into $O/\ell^j$ is a free rank-one $O/\ell^j$-module generated by $L_w$ modulo $\ell^j$. The length equality shows that **all** its multiples occur. Thus the local finite lift may have a nonzero boundary, even though the divisible-coefficient class is locally zero.

By prime-to-degree descent to $F$, rational finite lifts correspond to continuous characters $h$ of the idèle class group of $F$ with $h(\tau z)=\psi(\tau)^{-1}h(z)$. At each $w\mid\ell$ the allowed restriction is $a_w L_w$, with $a_w\in O/\ell^j$. Equivariance determines $a_{\tau w_0}=\psi(\tau)^{-1}a_{w_0}$. We check which local data extend. In the idèle class group quotient by the local units away from $S$ and the archimedean factors, the image of $\prod_{w\in S}F_w^\times$ has cokernel $\operatorname{Cl}(\mathcal O_F[1/\ell])$. The kernel on this product is the diagonal image of the $S$-units by the ideal map away from $S$. The archimedean factors contribute no odd-primary characters here. In particular the local sum of characters factors through this image precisely when it kills every $S$-unit. Its extension to the quotient group is unique because the cokernel has order $h'$ prime to $\ell$. Explicitly, evaluate the prescribed character on the $h'$th power of an idèle class and divide its value by $h'$ in $O/\ell^j$. This extension is continuous: on an open subgroup coming from the local factors its restrictions are continuous, and the cokernel is finite. Uniqueness gives the required equivariance. This proves the idèle characterization in both directions. [The prime-to-order strict comparison][res] · [Local and global Artin maps][milne]

The $S$-unit test now says $a_{w_0}\ell^r=0$ in $O/\ell^j$. This solution module has length $\min(r,j)$ and is cyclic. At $j=1+v_\ell(e)>r$ it has exponent strictly smaller than $\ell^j$; any class of greater order would give one of order exactly $\ell^j$. This proves the assertion about the whole group. When $r\ge1+v_\ell(e)$ the displayed formula gives the torsion through this depth and a deeper class may survive. For fixed $F$ the finitely many excluded good primes dividing $h_F$ can again be put in the common fixed-field window. RSC4 treats the complementary case $\psi(\ell)\ne1$. [Frobenius-nontrivial case][rsc4]

<!--
% END CRW2
-->

## Both resonant congruence classes at 29

<!--
% BEGIN CRW3
-->

<span id="claim:CRW3"></span>Take $\chi=\psi$ to be the quadratic character of conductor five and take the coefficient prime $29$. On every sufficiently late original host the $\psi$-character contributes zero to the relative strict quotient for every positive $e$ with $28\mid2e$. Indeed $F=\mathbf Q(\sqrt5)$ has class number one by the real quadratic Minkowski bound $\sqrt5/2<2$. The conductor-one host is unramified at five once $q,d>29$, so $F$ gives a nontrivial relative character. The full host degree is a power of two, and hence projection onto this character is integral at $29$.

For $e\equiv14\bmod28$ the field of $\eta_{29}\psi$ is $\mathbf Q(\sqrt{145})$, of discriminant $145$. Its Minkowski bound is $\sqrt{145}/2<7$. The number of ideals of norm $n$ in a quadratic field is at most the divisor count $d(n)$, so $h_T\le\sum_{n=1}^6d(n)=14<29$. CRW1 gives vanishing at every such $e$.

For $28\mid e$ use the global unit $u=(1+\sqrt5)/2$. The two square roots of five modulo $29^2=841$ are $388,453$, reducing the two images of $u$ to $615,227$. Their $28$th powers modulo $841$ are respectively $784=1+27\cdot29$ and $59=1+2\cdot29$. Since $\log_{29}(1+29a)/29\equiv a\pmod{29}$, the two $L_w(u)$ are $27$ and $2$ modulo $29$. Their difference is a unit, so the ideal in CRW2 is all of $\mathbf Z_{29}$ and $r=0$. This gives vanishing on the second progression too. The calculation concerns this specific relative character at every twist; the original host also has characters involving its dyadic and moving quadratic fields. [Source host and character conditions][cases]

<!--
% END CRW3
-->

[cases]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/DirichletPrimeToLPartMulLPowerPart.lean#L179-L217
[coeff]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CharacterLevelBounds/ShaFamMono.lean#L15-L36
[ets7]: EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS7
[res]: EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS8
[window]: EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS41
[kb]: ../../../research/modules/construction/k_theory_bridge/main.tex#L506-L535
[rsc4]: RESONANT_STRICT_SELMER_CLASSES.md#claim:RSC4
[road36]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38790-L38805
[milne]: https://www.jmilne.org/math/CourseNotes/CFT.pdf
