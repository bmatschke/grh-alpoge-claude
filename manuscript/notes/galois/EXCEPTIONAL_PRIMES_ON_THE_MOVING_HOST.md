# The exceptional primes on the moving character host

Let $\chi$ have conductor $f$, order $o$ and character field $M$. Write $E=E_1M$ for the original host and its conductor-one subfield at the same auxiliary primes $q,d$ and dyadic layer. Set $\Delta=\operatorname{Gal}(E/\mathbf Q)$, $G=\operatorname{Gal}(E/E_1)$ and $n=|\Delta|$. Then $n\mid 2^{h+2}o$. At odd $\ell$ and positive twist $e$ let $S=\mathcal S_\ell(E,e)^{c=(-1)^e}$ and $Q=S/S^G$. Both the restriction lost at primes dividing $o$ and the residual cohomology in the Gaussian rank-three argument can be treated on the original fields.

## Restriction and transfer in the relative character quotient

<!--
% BEGIN XPM1
-->

<span id="claim:XPM1"></span>Let $O$ be the integers in a finite splitting extension of $\mathbf Q_\ell$ for $\Delta$, let $e_O=v_\pi(\ell)$, and let $\mathcal X$ consist of the characters $\psi$ of $\Delta$ with $\psi(c)=(-1)^e$ and $\psi|_G\ne1$. Write $W_\psi=(\operatorname{Frac}O/O)(\psi^{-1}\epsilon_\ell^{-e})$, and $D_\psi$ for the rational strict group at level $\ell N$ with this coefficient. There are $O$-linear maps in both directions between
$$
 A=Q\otimes O,\qquad D=\bigoplus_{\psi\in\mathcal X}D_\psi
$$
whose composites on both groups are multiplication by $n\ell^u$, with $u=0$ if $\ell\nmid n$ and $u=1$ otherwise. The same conclusion holds in each of the four prescribed signs of $\operatorname{Gal}(E/MR_h)$, by retaining just the corresponding $\psi$. Thus the difference between the least powers of $\ell$ annihilating the two groups, measured in exponent indices, is at most $v_\ell(o)+u$.

On $E$ the coefficient has trivial finite-character factor. At every $v\nmid\ell$, Frobenius minus one acts surjectively on the divisible coefficients since $|k_v|^{-e}-1\ne0$. An unramified restriction is therefore locally zero. The upstairs strict group consists of classes locally zero at every finite place. The same statement holds downstairs for the level-$\ell N$ group: decomposition conditions are already imposed at the primes of $\ell N$, and at all other primes the Frobenius scalar is a root of unity times $p^{-e}$, different from one. At real places the coefficient is odd-primary. Both restriction and corestriction preserve these kernels, the latter by the sum of the local corestrictions over the places above each rational prime. [Source coefficient and level kernels][sha] · [All-place comparison on the host][ets34]

Denote restriction with coefficient $W_\psi$ by $R_\psi$ and corestriction by $C_\psi$, identifying the restricted coefficient with the untwisted finite-character line over $E$. The transfer identities on cohomology give
$$
 C_\psi R_\psi=n,\qquad R_\psi C_\psi
      =\sum_{g\in\Delta}\psi(g)^{-1}g=:B_\psi.
$$
Here $g$ acts on the original upstairs module, including the cyclotomic twist. In particular $R_\psi$ lands in the $\psi$-eigenspace and $C_\psi(gz)=\psi(g)C_\psi(z)$, by naturality under conjugation. A nontrivial root of unity $\zeta$ in $O$ has $\ell\in(\zeta-1)$, and $\zeta-1$ is a unit if its order is prime to $\ell$. For the first assertion one may discard a nontrivial prime-to-$\ell$ part by reduction, and otherwise use $(1-X^{\ell^a})/(1-X^{\ell^{a-1}})$ at $X=1$ for a primitive root of order $\ell^a$. It follows that $\ell^u C_\psi$ kills the $G$-invariants for $\psi\in\mathcal X$. Likewise $\ell^u C_\psi R_\theta=0$ for distinct characters, by applying equivariance at an element where their values differ. [Finite-index transfer in the source][cor]

Take the sum of the restrictions modulo $S^G\otimes O$ in one direction and the list $(\ell^u C_\psi)_\psi$ in the other. Their composite on $D$ is $n\ell^u$ by the preceding identities. In the reverse order, $\sum_{\psi\in\widehat\Delta} B_\psi=n$ by character orthogonality before any division by $n$. Wrong-parity operators vanish on $S$ since $2$ is a unit. Operators for characters trivial on $G$ take values in the invariants. This proves the other composite. The order-four inertia group has integral sign projectors commuting with all these maps, which proves the sign refinement. [Inertia at the two moving primes][ets41] · [Roadmap's length comparison for the full sign][roadmaptransfer]

In log-order this comparison costs only a polynomial in $x$ on the residual pairs of RSE1, summed through $t=\lfloor x^{401}\rfloor$. Indeed let $r$ be the number of generators of the full upstairs strict $\ell$-group. The argument of RSE1, before passing to the subquotient, bounds $r\log\ell$ by a polynomial on these pairs. The kernel of $R_\psi$ lies in $H^1(\Delta,W_\psi^{G_E})$. The coefficient invariants are finite cyclic as an $O$-module since $e>0$ and the cyclotomic image over $E$ is open. Cocycles inject by evaluation into at most $n$ copies of that cyclic module. Hence the kernel has at most $n$ generators over $O$, and $D_\psi$ has at most $r+n$. It is finite by this description and finiteness upstairs. The kernel and cokernel of the map $D\to A$ are killed by $n\ell^u$. Their lengths divided by $e_O$ are bounded respectively by $(v_\ell(n)+u)n(r+n)$ and $(v_\ell(n)+u)r$. We used here that a subgroup or quotient of a finite module over a DVR has at most as many generators as the module. Multiplying the errors by $\log\ell$ and summing over the polynomially many pairs proves the assertion. In particular one may use the individual rational strict lengths also at the exceptional primes dividing the character order, with a polynomial total error on this same window. [Uniform generator estimate][rse1]

<!--
% END XPM1
-->

## Vanishing of the residual outer extension

<!--
% BEGIN XPM2
-->

<span id="claim:XPM2"></span>Fix an odd prime $\ell$ and the original $\chi$. There is an integer $s=s(f,\ell)\ge2$ such that for **every** positive twist and every host character $\psi$ of dyadic conductor $2^b$ with $b>s+1$, the weight $-2$ Selmer cohomology of the original Gaussian inertial frame is zero. The bound is independent of $q,d,h,e$ and of the coefficient extension. This proves the hypothesis called $\mathrm{Xpp}$ in the integral count. It treats characters of order divisible by $\ell$ and characters ramified at $\ell$. [The weight, local kernels, and quotient][frame] · [Where the count uses this vanishing][count]

Write $k$ for the residue field of $O$, $\omega$ for the mod-$\ell$ cyclotomic character and $\eta_4$ for the character of $\mathbf Q(i)$. On the weight $-2$ matrix entry the residual action is the character
$$
       \gamma=\eta_4\omega^{-2e}\bar\psi^{-2}.
$$
Indeed the entry is the map between the two outer diagonal lines of weights $-1$ and $1$. Their ratio supplies the inverse square of the compensated character. The negative reversing transpose in the action of the nontrivial polarizing coset acts on this corner by minus one, supplying $\eta_4$. In particular $\gamma(c)=-1$. At the two moving primes the only finite-character factors have order at most two, so their squares disappear. Put $m=(\ell f)_{\rm odd}$, the odd part of $\ell f$, and $K_v=\mathbf Q(\mu_{2^v m})$ for $v\ge2$. The character $\gamma$ factors through $K_{\max(2,b)}$. All the odd-prime components of $\psi$ other than the moving quadratic factors have conductor dividing $f$, and $K_v$ contains $\mu_\ell$. [Character factors of the actual host][host] · [Gaussian sign and doubled residual character in the formal proof][xpp]

Let $L=K_{\max(2,b)}$. An original weight $-2$ cocycle inflates to the absolute group and restricts to an additive character of $G_L$. At $w\mid\ell$ its restriction is zero, since the cocycle is locally a coboundary and the coefficient over $L$ is trivial. At every other place of the frame the cocycle vanishes on $N_v=I_v\cap\ker(\eta_4,\bar\Psi)$, where $\bar\Psi=\omega^e\bar\psi$. The index in $I_v$ divides $2|k^\times|$, prime to $\ell$. Hence its homomorphism on the upstairs inertia, already zero on an index prime to $\ell$, is zero. Outside the places of the frame the class is unramified. By reciprocity it gives a character of $\mathrm{Cl}(\mathcal O_L[1/\ell])$ with $\gamma$-equivariance. Restriction on global $H^1$ here is injective: the possible kernel inflates from $H^1(\operatorname{Gal}(L/\mathbf Q),k(\gamma))$. For a cocycle $z$ on this abelian group the identity $z(cg)=z(gc)$ gives $(\gamma(c)-1)z(g)=(\gamma(g)-1)z(c)$, exhibiting a coboundary since $\gamma(c)-1=-2$. Inflation from the original unramified-outside-$\ell N$ quotient is injective as well. Thus the original cohomology embeds in the indicated character space. This argument applies at every $b$, and uses only the minus part of the ideal class group.

Washington's theorem bounds the $\ell$-part of $|\mathrm{Cl}(K_v)|$ throughout the cyclotomic $\mathbf Z_2$-extension of $K_2$. Extension of ideals is injective on the $\ell$-primary groups since its composite with norm is multiplication by a power of two. The bounded nondecreasing orders stabilize, so choose $s$ after stabilization. For $b>s+1$ every element of $\operatorname{Gal}(K_b/K_s)$ fixes the whole $\ell$-primary class group of $K_b$, and hence also its quotient obtained by inverting $\ell$. On the other hand, this subgroup acts nontrivially by $\gamma$. At two the primitive character $\psi_2$ restricts faithfully to $(1+4\mathbf Z_2)/(1+2^b\mathbf Z_2)$. Its image on the subgroup fixing $2^s$-th roots has order $2^{b-s}\ge4$, so its square is nontrivial even after reduction at the odd prime. The odd-primary roots and $i$ are fixed by the subgroup. An equivariant additive character must therefore vanish. [Washington's theorem for abelian fields][wash] · [Earlier use on the fixed-base dyadic tower][ets40]

At $\ell=3$ there is a further explicit case at **every** dyadic level. If the odd component of $\bar\psi$ has square one, then $\omega^{-2e}=1$ and the character is just $\overline{\eta_4\psi_2^{-2}}$. Use $L=\mathbf Q(\mu_{2^{\max(2,b)}})$ in the preceding injection. Brox's dyadic Bernoulli-unit calculation gives $\mathrm{Cl}(L)[3^\infty]^-=0$. This proves $\mathrm{Xpp}$ here even when the original finite character has nontrivial $3$-power order at odd places, since the corner is a residual representation. The integral strict group whose length is required uses the inverse *first* power of $\Psi$ and does not follow from this vanishing. [Dyadic Bernoulli-unit theorem (DB2)][db] · [Its conductor-one application to the corner][dh]

<!--
% END XPM2
-->

## What the Gaussian count supplies for all twists

<!--
% BEGIN XPM3
-->

<span id="claim:XPM3"></span>Fix a finite set $P$ of odd coefficient primes and the original $\chi$. For each $\ell\in P$ choose an integer $B_\ell\ge s(f,\ell)+1$ so large that
$$
             2^{B_\ell}\ge 16o(\ell f)^2\ell^{2\varphi(4o)}.
$$
For every twist $e\ge1$ and host character of parity $(-1)^e$ with $b>B_\ell$, the original Gaussian frame has the host data needed by the one-type count and satisfies $\mathrm{Xpp}$. Under the **general Gaussian marked arithmetic and integral counting inputs** described below this gives
$$
 (\log\ell)\,\frac{\operatorname{length}_O D_\psi}{e_O}
                  \le [\ell Ne]^{C_\chi}
$$
at every such character, including ones ramified at $\ell$ or of order divisible by $\ell$. Thus these inputs eliminate the high-dyadic terms through $t=\lfloor x^{401}\rfloor$ at *all* fixed exceptional primes. The conclusion uses the Gaussian lifting and rigidity statements in their general host form. Brox's numerical (DC2) itself is stated for the conductor-one family. [Roadmap, general Gaussian host and lifting theorem][gaussian] · [Original host-data quantifiers][hdata] · [Scope of Brox's numerical theorem][dc]

For the source threshold $R_1=16o(\ell f)^2 4^{n_0}$, the order of the prime-to-$\ell$ finite odd-conductor component divides $2o$. The multiplicative order of $\ell$ modulo the least common multiple of four and that component order is at most $\varphi(4o)$: this modulus divides $4o$ and is prime to $\ell$. Thus $2^{n_0}$, the two-part of $\ell$ raised to that multiplicative order minus one, is less than $\ell^{\varphi(4o)}$. Our cutoff ensures $R_1\le2^b$. On original late windows the modulus satisfies $16\mid N$. All odd-prime component orders divide $2o$. The primes $p\ne\ell$ in the additional local set $S_b$ have nontrivial $\ell$-power inertia character. They divide $f$, are odd and satisfy $p\equiv1\bmod\ell$, by the structure of $(\mathbf Z/p^a)^\times$. In particular $q,d$ do not enter this set.

At each $p\in S_b\cup\{\ell\}$ choose a Frobenius lift $z_p$, adjusted at $\ell$ to act trivially on $\mu_\ell$. At $p\in S_b$ the residual cyclotomic character is already trivial on this lift. The residual odd-prime components have order dividing $2o$. The inequality $8op^2<2^b$ implies $v_2(p^{4o}-1)=v_2(p^2-1)+1+v_2(o)<b$. Hence $\bar\psi_2(p)^{4o}\ne1$. For $x_p=z_p^2$ we obtain $\eta_4(x_p)=\omega(x_p)=1$ and $\bar\Psi(x_p)^2\ne1$. This includes the extra ordinary places caused by wild character order. The parity and cutoff now give the original host data for every $e\ge1$. XPM2 supplies the vanishing of the weight $-2$ obstruction to excluding the irreducible outer two-dimensional block. [Threshold, local marks, and their uses in the Gaussian proof][vproof] · [Source classification and count threshold][cases]

For precision about the arithmetic imported here, use the marked Gaussian lifting statement that gives finite weight-zero coefficients and the cuspidal attachment at each irreducible Type I point for a common mark. Use the rational vanishing for nonpositive weights, the rigidity of such attached points, and the Gaussian Frobenius trace-sum estimate uniform in $N,e,\ell,O$ in the form used by the original count. These are the inputs to the original general Gaussian argument, together with its two graded-algebra lemmas and the local and global cohomological dimension and duality formulas. The host frame gives the Euler defects and local vanishings from the displayed separation at every special place. The fixed field $\mathbf Q(i)$ has class number one. In the marked-point classification, after the triangular alternatives are removed, an irreducible outer block would give a nonzero class in the weight $-2$ local Selmer quotient by reducing an outer entry of least valuation. XPM2 makes that alternative impossible. Thus only Type I points occur in the integral bound. For one common Frobenius $\phi$, the count produces pairwise nonisomorphic such points and a number $V$ satisfying
$$
 \operatorname{length}_O \operatorname{Sha}_O(a)\le V
 \le 2e_O\sum_i v_\ell(\operatorname{tr}r_i(\phi)-\operatorname{tr}r_0(\phi))
 \qquad (0\ne a\in O).
$$
The host finite-coefficient comparison bounds $\operatorname{length}_O D_\psi$ by $V$. Multiplication by $(\log\ell)/e_O$ and the trace-sum input then give the asserted polynomial bound, enlarging the exponent to absorb the factor two. In the original deduction of Class V the twist-one label only enters when selecting which triples to count. Lines 39–60 of the source pass $e$ through the lifting, rigidity, trace and finite-coefficient comparisons for every positive $e$ satisfying the same host-data threshold. This explains the extension and its dependence on the general marked arithmetic. [Type I and the integral inequality][count] · [The exact passage from this inequality to the individual length][countv] · [Point attachment in the linked frame][points]

For a fixed $\ell$, at most $n\le N$ characters occur per twist. Summing the polynomial estimates therefore costs at most $(Nt)^{C'_{\chi,P}}$ in log-order, also after selecting only the nontrivial relative characters or a specified moving inertia sign. XPM1 accounts for the integral comparison error. Since $\log(Nt)=o(x^\varepsilon)$, this fits every fixed allowance $\exp(\delta x^\varepsilon)$, $\delta>0$, eventually on the original windows.

<!--
% END XPM3
-->

## The bounded-conductor terms at a fixed exceptional prime

<!--
% BEGIN XPM4
-->

<span id="claim:XPM4"></span>For $\ell\in P$ and $b\le B_\ell$ as above, **all** $D_\psi$ obey the same-window allowance on the range $1\le e\le x^{\alpha\varepsilon}$ with any fixed $0\le\alpha<4/25$. At $e=1$ they satisfy a polynomial-in-$N$ bound, including the entire original class Vs. These low-conductor conclusions are independent of the marked arithmetic in XPM3. Together with XPM3 they give the full exceptional-prime estimate at twist one and on the stated growing twist range, conditionally only in its high-dyadic part. [Class Vs and the original small-twist comparison][small] · [Odd torsion and the host growth estimate][ets36]

For each such $\ell$ take
$$
             F=\mathbf Q(\mu_{2^{B_\ell}f})(\sqrt{-q},\sqrt{-d}).
$$
Every low-dyadic $\psi$ factors through $F$ by the local conductor bounds. Its degree $d_F$ is bounded independently of $q,d,h$, and its cyclotomic level divides $2^{B_\ell}fqd$, of logarithm at most $\log N+O_{\chi,P}(1)$. The field is totally imaginary and abelian. The image of $D_\psi$ by restriction lies in $\mathcal S_\ell(F,e)\otimes O$. As in XPM1 its kernel is killed by $d_F$ and has at most $d_F$ generators over $O$. Thus its normalized length times $\log\ell$ is bounded by
$$
 \log |K_{2e}(\mathcal O_F)_{\ell}|+
                    d_F v_\ell(d_F)\log\ell .
$$
The odd torsion estimate ETS36 bounds the first term by $\exp(C_{\chi,P}(e+1)^5\log(2N(e+1)))$. At $e=1$ this is polynomial in $N$. For every class Vs the defining inequality $2^b<R_1$ puts it in this field by our choice of $B_\ell$. On the original window $\log N=O_\chi(x^{\varepsilon/5}(1+\log^2 x))$, so the exponent is $o(x^\varepsilon)$ in the claimed range. There are at most $d_F$ low characters per prime, $|P|$ primes and $t$ twists. Summing their contributions preserves every positive fixed margin. [Source threshold and the bounded-order field][small] · [Deduction of the original small-conductor estimate][countvs]

For large twists the same argument retains only fields of bounded degree with the two original moving primes. In the fixed set, ETS41 has already bounded the part trivial at both moving quadratic inertia groups. Combining that fact with XPM1–3 leaves the three nontrivial inertia signs at low dyadic conductor for the large-twist estimate, on the stated Gaussian inputs. The field degree is now uniformly bounded there. The discriminants still vary with the prime pair.

<!--
% END XPM4
-->

## An effective threshold at every odd prime

<!--
% BEGIN XPM5
-->

<span id="claim:XPM5"></span>Let $D$ be the order of $\ell$ modulo $\operatorname{lcm}(4,(2o)_{\ell'})$, where $(2o)_{\ell'}$ is the largest divisor prime to $\ell$, and put $a=v_2(\ell^D-1)$. For every twist $e\ge1$ the Gaussian residual corner of XPM2 vanishes whenever
$$
                          2^{b-1}\ \ge\ \ell f\,4^a .
$$
This replaces the stabilization index in XPM2 by a computable bound, uniform in the prime pair and in $\ell$. The right side is $O_\chi(\ell^3)$. Indeed $D\le\varphi(4o)$ and $2^a\le D(\ell+1)$, by factoring $\ell^D-1$ through repeated differences of squares. The character-specific version below includes the whole large-conductor range $2^b\ge R_1(\ell,\psi)$ of the original Case V. [Formal Bernoulli threshold][effective] · [Source character and threshold parameters][berndegree]

Let $\lambda$ be the Teichmüller lift of $\gamma$ from XPM2, taken at its primitive conductor. For $b\ge4$ its dyadic factor has conductor $M=2^{b-1}$. Squaring a primitive conductor-$2^b$ character lowers the conductor on the cyclic group of units congruent to $1$ modulo $4$ by exactly one power of two. The factor $\eta_4$ is trivial there. At odd places the two moving quadratic factors disappear. Hence the odd part of $\lambda$ has conductor $g\mid\ell f$ and takes values in the $(\ell^D-1)$-st roots of unity. In fact the prime-to-$\ell$ odd-place part of $\psi$ has order dividing $(2o)_{\ell'}$ and the lifted cyclotomic factor has order dividing $\ell-1$. Write $\lambda^{-1}=\phi\xi$ in primitive odd-conductor and dyadic factors. Its parity is odd. We prove that $B_{1,\phi\xi}$ is an $\ell$-adic unit whenever $M\ge g4^a$. [Original Bernoulli proof][bernsum] · [Brox's uniform dyadic twist theorem (BU1)][bu] · [Roadmap's proof of B6.59a][roadber]

Write $M=2^j$, let $s=g2^a$ and $m=j-a$, so $1<s\le 2^m$. Extend characters by zero on nonunits. For $u$ modulo $M$ put
$$
 A(u)=\sum_{\substack{0\le i<gM\\i\equiv u\pmod M}}i\phi(i),
 \qquad H(u)=\frac{A(u)-A(0)}{gM},\qquad C=M^{-1}\sum_{i\bmod g}\phi(i).
$$
Translation by $gt$ preserves $\phi$ and crosses the endpoint of the interval exactly when the new representative lies below $gt$. Thus for $0\le t<M$,
$$
 H(u)-H(u-gt)=tC-\sum_{\substack{0\le i<gt\\i\equiv u\pmod M}}\phi(i).
$$
Taking $gt\equiv u\pmod M$ shows that $H(u)$ is integral and its residue belongs to $\mathbf F_{\ell^D}$, including when $\ell\mid g$. Group the defining Bernoulli sum by $u$. Since $\sum_u\xi(u)=0$, it equals $\sum_u\xi(u)H(u)$.

Suppose this sum reduces to zero and write all subsequent character sums in the residue field. For every unit $y$ one has $\sum_u\xi(u)H(uy)=0$ by reindexing. Since $a\ge2$, the powers of $\ell^D$ fill $1+2^a\mathbf Z/M\mathbf Z$, by successive squaring. Averaging the Frobenius conjugates therefore gives
$$
 \sum_{u\in U}\xi(u)H(uy)=0,\qquad U=\{u:\xi(u)^{2^a}=1\}.
$$
Reduction preserves primitivity. Faithfulness on $1+4\mathbf Z/M\mathbf Z$ shows that $U$ consists of the units with $u^{2^a}=1\bmod M$, equivalently $u\equiv\delta_u\pmod{2^m}$ for $\delta_u=1$ or $-1$. Subtract the two identities for $y=1$ and $y=1-s$. Since $us\equiv\delta_u s\pmod M$, the translation formula applies with $t=2^a$ at $u$ for sign $+1$ and at $u+s$ for sign $-1$. On the positive side only $u=1$ has representative below $s$. On the negative side only $u=-1$ has $u+s$ represented below $s$. Consequently
$$
 0=2^a C\sum_{u\in U}\delta_u\xi(u)-\phi(1)+\xi(-1)\phi(s-1).
$$
Multiplication by $1+M/2$ preserves each sign and negates $\xi$, so the first term vanishes. The last two terms sum to $-2$ by odd parity and $g\mid s$. This contradicts the odd characteristic and proves the unit assertion.

To pass to the actual frame, take $L=\mathbf Q(\mu_{gM})$ in the restriction argument of XPM2. It splits $\gamma$, and every class embeds as a $\gamma$-equivariant additive character of the ideal class group of $L$. Write $J=gM$ and $\Theta=J^{-1}\sum_{(i,J)=1,\ 0<i<J}i\sigma_i^{-1}$, with $\sigma_i(\zeta_J)=\zeta_J^i$. Stickelberger's integral annihilator $(v-\sigma_v)\Theta$, for positive $v$ coprime to $J$, evaluates on this character by reduction of $(v-\lambda(v))B_{1,\lambda^{-1}}$. If $\ell\nmid J$, choose $v=\ell$. Otherwise choose $v\equiv1\pmod g$ and $v\equiv1+M/2\pmod M$. Then $v\equiv1\pmod\ell$ and $\lambda(v)=-1$. In both cases the scalar is a unit. The additive character vanishes, as required. [Formal class-group annihilation][annihilator] · [Integral descent to the residual cocycle][buhom]

The proof also works with $D_\psi$ the order of $\ell$ modulo the least common multiple of $4$ and the order of the prime-to-$\ell$ odd-place part of $\psi$. In the source this is $f_0(\ell,\psi)$ and $v_2(\ell^{D_\psi}-1)=n_0(\ell,\psi)$. The factor at $\ell$ supplied by $\omega^{-2e}$ still takes values in $\mathbf F_\ell$. Since $R_1=16o(\ell f)^2 4^{n_0}$, every $2^b\ge R_1$ meets this character-specific criterion. In particular XPM3 may take precisely the source threshold here at every twist. The integral count in XPM3 retains its marked-point, rigidity and trace hypotheses. [Source high-conductor cutoff][cases] · [Outer-entry identification][xpp]

<!--
% END XPM5
-->

[sha]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CharacterLevelBounds/ShaFamMono.lean#L15-L39
[cor]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/GaloisLibrary/SelmerTransport/CorInv.lean#L6-L19
[host]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/DirichletPrimeToLPartMulLPowerPart.lean#L164-L192
[frame]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/AdjointDiagonalRepPreservesWeightPiece.lean#L172-L192
[xpp]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LevelCohomology/Xpp.lean#L27-L64
[count]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/AbstractCount.lean#L25-L36
[hdata]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/HostDataOf.lean#L9-L33
[cases]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/DirichletPrimeToLPartMulLPowerPart.lean#L204-L225
[countv]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/CountVOf.lean#L33-L60
[small]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/PowTotientConductor.lean#L26-L48
[countvs]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/CountVs.lean#L86-L129
[roadmaptransfer]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38807-L38821
[gaussian]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L14214-L14238
[vproof]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38612-L38640
[points]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L14321-L14331
[wash]: https://doi.org/10.1007/BF01399512
[db]: https://github.com/JoseBrox/GRH_distillation/blob/cb86f1ca250903bd5930a3d2116c74344691e883/paper/shared/rh-dyadic-bernoulli-unit.tex#L10-L27
[dh]: https://github.com/JoseBrox/GRH_distillation/blob/cb86f1ca250903bd5930a3d2116c74344691e883/paper/shared/rh-dyadic-host-frame.tex#L215-L232
[dc]: https://github.com/JoseBrox/GRH_distillation/blob/cb86f1ca250903bd5930a3d2116c74344691e883/paper/shared/rh-dyadic-host-count.tex#L9-L36
[ets34]: EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS34
[ets36]: EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS36
[ets40]: EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS40
[ets41]: EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS41
[rse1]: EXPONENT_OF_THE_RELATIVE_SELMER_GROUP.md#claim:RSE1
[effective]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LevelCohomology/LemmaX.lean#L78-L105
[bernsum]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LevelCohomology/LemmaX.lean#L103-L303
[annihilator]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/OddResidueBounds/HomKill.lean#L9-L49
[berndegree]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/DirichletPrimeToLPartMulLPowerPart.lean#L75-L102
[bu]: https://github.com/JoseBrox/GRH_distillation/blob/cb86f1ca250903bd5930a3d2116c74344691e883/paper/shared/selmer-dyadic-twist-vanishing.tex#L11-L121
[buhom]: https://github.com/JoseBrox/GRH_distillation/blob/cb86f1ca250903bd5930a3d2116c74344691e883/paper/shared/selmer-dyadic-twist-vanishing.tex#L123-L192
[roadber]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L41196-L41223
