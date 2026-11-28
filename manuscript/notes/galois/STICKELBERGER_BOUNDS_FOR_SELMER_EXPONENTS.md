# Bounding a strict Selmer exponent by finite sums

Fix an odd prime $\ell$. The strict condition means that a class is unramified away from $\ell$ and zero on each decomposition group above $\ell$. The first-layer reflection in ETS12 compares such characters with ideal classes. We need the order of an individual class at arbitrary depth, including when the first layer is nonzero. [The exponent required on the window](EXPONENT_OF_THE_RELATIVE_SELMER_GROUP.md#claim:RSE3) · [First-layer reflection](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS12)

## Reflection preserves the order at every finite depth

<!--
% BEGIN SBE1
-->

<span id="claim:SBE1"></span>Let $L$ be an abelian CM field containing $\mu_{\ell^j}$, $j\ge1$. Suppose that at one place $w\mid\ell$ the $\ell$-power roots of unity in $L_w$ are exactly those in $L$. Write $C_L=\operatorname{Cl}(\mathcal O_L[1/\ell])$. There is a Galois-equivariant injection
$$
 \operatorname{Hom}(C_L,\mathbf Z/\ell^j)^{c=1}
          \otimes_{\mathbf Z/\ell^j}\mu_{\ell^j}
       \ \hookrightarrow\ \operatorname{Cl}(\mathcal O_L)[\ell^j]^{c=-1}.
$$
Here $c$ denotes complex conjugation, and the untwisted cyclic value group on the left has trivial action. Both the finite layers in RSE2 and the full cyclotomic fields of conductor divisible by $\ell^j$ satisfy the stated local root condition. For the former, the local and global cyclotomic images above the chosen layer agree by the proof of RSE2. For the latter, the roots of order prime to $\ell$ give unramified local extensions, whereas the next $\ell$-power cyclotomic extension is totally ramified over the current $\ell$-power layer.

By Artin reciprocity the characters of $C_L$ are the everywhere unramified characters split at every prime above $\ell$. Tensoring with the roots of unity identifies them with a subgroup of $H^1(L,\mu_{\ell^j})=L^\times/L^{\times\ell^j}$ by Kummer theory. Represent its element by $z$. In $L(z^{1/\ell^j})$ all finite ramification indices are one, so every valuation of $z$ is divisible by $\ell^j$. There is a unique fractional ideal $I$ with $I^{\ell^j}=(z)$. Its class is independent of the representative, and gives the asserted map, with sign reversed by the tensor factor.

To check the kernel, a principal $I$ lets us choose $z$ to be a unit. The odd part of the units modulo $\ell^j$-th powers (the eigenspace on which $c=-1$) is represented by roots of unity. Indeed $u/c(u)$ for a unit $u$ has absolute value one at every conjugate, hence is a root of unity. In the minus eigenspace its class is the square of the class of $u$, and squaring is invertible at odd order. Components of orders prime to $\ell$ are already powers, so take $z$ to be an $\ell$-power root of unity. Local splitting at $w$ gives an $\ell^j$-th root of $z$ in $L_w$. It too is an $\ell$-power root of unity and hence lies in $L$ by hypothesis. Thus the kernel is zero, even when the reflected character is the cyclotomic character. Every operation commutes with field automorphisms. [Original unit calculation](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/GaloisLibrary/KummerTheory/UnitMinus.lean#L5-L37) · [Exact finite strict layer](EXPONENT_OF_THE_RELATIVE_SELMER_GROUP.md#claim:RSE2)

<!--
% END SBE1
-->

## An integral annihilator involving only the character conductor

<!--
% BEGIN SBE2
-->

<span id="claim:SBE2"></span>Let $\psi$ be a nontrivial Dirichlet character of conductor $f$ prime to $\ell$, of order prime to $\ell$, with $\psi(-1)=(-1)^e$, $e\ge1$. Let $O$ be the ring of integers in an unramified extension of $\mathbf Q_\ell$ containing its values. Write $S_\psi(e)$ for the rational strict group with coefficient $(\operatorname{Frac}(O)/O)(\epsilon_\ell^{-e}\psi^{-1})$ of ETS8. For any positive integer $u$ prime to $f\ell$ put $C_j=f\ell^j$ and
$$
 B_j(e;u)=\sum_{\substack{1\le a<C_j\\(a,C_j)=1}}
       \left\lfloor\frac{ua}{C_j}\right\rfloor
       a^{-(e+1)}\psi(a)^{-1}\quad\text{in }O/\ell^j O.
$$
These residues are compatible in $j$. Write $B(e;u)\in O$ for their limit, with $v_\ell(\ell)=1$ and $v_\ell(0)=\infty$. The largest cyclic exponent of $S_\psi(e)$ is at most $v_\ell(B(e;u))$, in units of $\ell$-adic length. In particular a nonzero residue modulo $\ell^j$ suffices for a finite bound strictly less than $j$.

Let $F$ be the cyclic field of $\psi$. Descent for $F/\mathbf Q$ of degree prime to $\ell$ identifies the rational group with the $\psi$-part of the strict group on $F$ after scalar extension. This identification includes both the decomposition and inertia conditions. The proof of RSE2 applies to $F$, with archimedean cohomology trivial in positive degree at odd $\ell$ if $F$ is real. Since $F$ is unramified at $\ell$, use $L=F(\mu_{\ell^{j+1}})$. A character in that comparison, viewed with *untwisted* cyclic values, transforms under the action on homomorphisms by $\epsilon_\ell^e\psi$. In particular it is even. Restrict it further to the full field $K=\mathbf Q(\mu_{f\ell^{j+1}})$. This restriction preserves its order. Indeed a character in the kernel factors through $\operatorname{Gal}(K/L)$, on which conjugation from the rational Galois group is trivial. Also $F\cap\mathbf Q(\mu_{\ell^\infty})=\mathbf Q$, by ramification at $\ell$. An automorphism fixing the $\ell$-power roots and acting through a nontrivial value of $\psi$ on $F$ multiplies the character by a scalar differing from one by a unit. The kernel on this eigenspace is therefore zero, regardless of the index $[K:L]$. The restriction remains everywhere unramified and split above $\ell$. Apply SBE1 on $K$ and extend scalars to $O$, which is free over $\mathbf Z_\ell$. We obtain a class of the same order in the ordinary class group tensored with $O$, with character $\epsilon_\ell^{e+1}\psi$ modulo $\ell^j$.

For a full cyclotomic field of conductor $C$ the original Stickelberger calculation annihilates every ideal class by the integral element
$$
 \sum_{a\in(\mathbf Z/C)^\times}\lfloor ua/C\rfloor\,\sigma_a^{-1},
 \qquad \sigma_a(\zeta_C)=\zeta_C^a,\quad 1\le a<C .
$$
In the formal proof the Jacobi-sum ideal relation first gives the carries in adding two residues. Summing these carries in successively adding $a$ to $0,a,\ldots,(u-1)a$ gives precisely $\lfloor ua/C\rfloor$. It is the inverse automorphism in this formula that gives the negative power in $B_j$. [Original class group relation](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/GaloisLibrary/StickelbergerTheorem/CarryAll.lean#L9-L30) · [Original carry-to-floor proof](https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/GaloisLibrary/StickelbergerTheorem/CombFloor.lean#L20-L31)

Here is the compatibility needed to lower the modulus from $f\ell^{j+1}$ to $C_j$. Write $\theta_C=\sum(a/C)\sigma_a^{-1}$. The integral floor element equals $(u-\sigma_u)\theta_C$. Under projection from $\ell C$ to $C$ for $\ell\mid C$, summing the lifts $a+iC$, $0\le i<\ell$, gives $\theta_C+((\ell-1)/2)\sum\sigma_a^{-1}$. The extra term, multiplied by $u-\sigma_u$, is integral and vanishes on the odd reflected character, by pairing $a$ with $-a$. The evaluated floor elements thus agree at precision $j$. They annihilate the reflected classes, so an element of exact order $\ell^j$ forces $B_j(e;u)=0$. This proves the bound. [Character descent and coefficient normalization](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS8) · [Original odd-character Stickelberger argument](../../../research/modules/construction/odd_minus_bounds/main.tex)

<!--
% END SBE2
-->

## A depth-two test through the full cutoff

<!--
% BEGIN SBE3
-->

<span id="claim:SBE3"></span>Fix $e_0$ of the required parity and set $F(k)=B(e_0+(\ell-1)k;u)$. The sums defining $F$ make sense for every integer $k$, including auxiliary exponents $e\le0$. If $F(0)\not\equiv0\pmod\ell$, then all the positive twists in this progression have zero strict group. If
$$
                  F(1)-F(0)\not\equiv0\pmod{\ell^2},
$$
then for any two distinct integers $k,k'$,
$$
               v_\ell(F(k')-F(k))=1+v_\ell(k'-k).
$$
Consequently, among any $H\ge1$ consecutive indices, at most one can have $v_\ell F(k)>1+\lfloor\log_\ell H\rfloor$. The strict group at each of the other positive twists has exponent length at most this bound.

Indeed $z_a=a^{-(\ell-1)}$ lies in $1+\ell\mathbf Z_\ell$. For $k'-k=\ell^s d$, $\ell\nmid d$, the binomial formula for odd $\ell$ gives
$$
 z_a^{k'}-z_a^k\equiv\ell^s d(z_a-1)\pmod{\ell^{s+2}},
$$
also for negative indices by inversion. Use the same modulus $f\ell^{s+2}$ in all four sums for $F(k'),F(k),F(1),F(0)$. The preceding congruence gives the claimed valuation, including for unramified $O$ of residue degree greater than one. The pigeonhole conclusion follows since the difference of two of the indicated $H$ indices has absolute value at most $H-1$.

There is a case where the exceptional index can be removed at every cutoff, even when the conductor moves. Suppose $\psi$ is odd, $\psi(\ell)=1$ and $e_0=-1$. Then $F(0)=0$ exactly. To see this, sum $(a/C)\psi(a)^{-1}$ over units modulo $C=f\ell^j$. First sum over all lifts of units modulo $f$, then subtract the multiples of $\ell$. The constant from summing the lifts vanishes since $\psi$ is nontrivial. The result is $(1-\psi(\ell)^{-1})\sum_{a\in(\mathbf Z/f)^\times}(a/f)\psi(a)^{-1}=0$. Multiplication by $u-\psi(u)$ gives the floor sum at $e=-1$. Thus the single test $B_2(\ell-2;u)\not\equiv0\pmod{\ell^2}$ gives, for every positive $e\equiv-1\pmod{\ell-1}$,
$$
     \text{exponent length of }S_\psi(e)\ \le\ 1+v_\ell(e+1).
$$
At $\ell=3$ this treats every odd twist of such a character, including a character involving one moving quadratic prime. Each concrete character must pass the stated test. On the prime-to-degree components of the original relative sum which satisfy these conditions, RSE1 now bounds the total logarithmic order by $x^C(1+\log_3(t+1))$ through $t=\lfloor x^{401}\rfloor$ (increasing $C$ if necessary). Count generator ranks after scalar extension by summing their $O$-dimensions as in ETS39. This is a pointwise bound on this part of the original window. For example, for the quadratic character of conductor $11$ at $3$ the test at $e=1$, $u=5$, gives $B_2=3\bmod9$ by the sum at modulus $99$. [Polynomial cost of the generators](EXPONENT_OF_THE_RELATIVE_SELMER_GROUP.md#claim:RSE1)

<!--
% END SBE3
-->

## Isolating the one remaining twist on a common window

<!--
% BEGIN SBE4
-->

<span id="claim:SBE4"></span>Fix a finite list of odd primes, a bound $b_0$ for the dyadic conductor exponent, and the target $\chi$. At each listed $\ell\nmid|\operatorname{Gal}(E/\mathbf Q)|$, retain the nontrivial relative character components unramified at $\ell$ of dyadic conductor at most $2^{b_0}$ whose twist progression passes either test in SBE3 (unit constant or nonzero first difference modulo $\ell^2$ for some $u$). On a single choice of the original windows their entire contribution for $1\le e<t$ is at most $\exp(\delta x^\varepsilon)$ for every fixed $\delta>0$, eventually. Both signs at each moving quadratic prime are allowed. The tests decide which components are included for the chosen $q,d$.

For sufficiently late windows these characters range in the fixed-degree compositum $M_\chi\mathbf Q(\mu_{2^{b_0}})(\sqrt{-q},\sqrt{-d})$, enlarging $b_0$ to cover the fixed dyadic conductor of $M_\chi$ if needed. This follows by separating the dyadic and odd parts of the defining Dirichlet characters: the odd finite part outside $q,d$ belongs to the odd-conductor part of a power of $\chi$, and the discrepancy from that power at two has the bounded conductor. Thus for each $q,d$ the collection of possible characters is independent of $x$ once the full host layer exceeds the fixed bound (one may include all characters of this compositum). Its cardinality and the number of twist progressions per character and listed prime are bounded in advance. Choose one passing $u$ per tested progression. Apply SBE3 through $e\le X^{401}$, adding at most one positive twist per progression to the exceptional set in TW5. Its cardinality has a fixed upper bound before the prime pair is chosen. Use this bound together with all the prior reference towers in (TW.37), then choose $q,d$ as in ETS41. TW5 gives one common $[Y,Y^2]$ on which each added exceptional $e<x^{401}$ satisfies $e\le x^\eta$, with $\eta>0$ as small as needed. Taking the largest participating $k$-valuation in the full range is one valid way to choose the possible exception. The ordinary indices cost only polynomial total logarithmic order by SBE3 and RSE1 (the same generator proof also applies to the full fixed list).

For an added exceptional twist, let $F$ be the cyclic field of its character. Its degree is bounded before $q,d$ are chosen. Enlarge it by $i$ if necessary to have a CM field, of still bounded degree. Restriction at odd $\ell$ preserves the relevant component, including the local conditions. Its strict length times $\log\ell$ is bounded by the logarithmic order of the odd part of $K_{2e}$ on this field by ETS15. ETS36 bounds that logarithmic order by $\exp(C(e+1)^5\log(4N(e+1)))$ for fixed degree, where $\log N=O_\chi(x^{\varepsilon/5}(1+\log^2x))$ on the common window. Choosing $5\eta+\varepsilon/5<\varepsilon$ makes the exponent $o(x^\varepsilon)$. Summing the bounded number of exceptional twists and the polynomial ordinary contribution proves the claim. [Simultaneous choice with the original prime conditions](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS41) · [All-prime bound for the even K-group](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS36) · [Common square-window lemma](../../../research/modules/galois/simultaneous_cohomological_windows/main.tex#L627-L667)

<!--
% END SBE4
-->

## Testing twists congruent to minus one on the original character field

<!--
% BEGIN SBE5
-->

<span id="claim:SBE5"></span>In the setting of SBE2 suppose $\psi$ is odd, let $F$ be its cyclic character field, and take $e\equiv-1\pmod{\varphi(\ell^j)}$. The entire $\ell^j$-torsion of $S_\psi(e)$ is computed on $F$ itself. In the $\psi$-eigenspace after extension of scalars to $O$, it consists of Kummer classes
$$
 z\in F^\times/F^{\times\ell^j},\qquad (z)=I^{\ell^j},
 \qquad z\in F_v^{\times\ell^j}\quad(v\mid\ell).
$$
It embeds by $z\mapsto[I]$ into $\operatorname{Cl}(F)[\ell^j]\otimes O$. In particular, if the resulting group has exponent strictly smaller than $\ell^j$, it is the whole strict group at every positive twist in this progression. This gives an alternative finite test when a floor sum at that precision vanishes.

Indeed the two finite coefficient actions $\epsilon_\ell^{-e}$ and $\epsilon_\ell$ agree modulo $\ell^j$. The divisible coefficient on $F$ has no invariants at any place above $\ell$: $F$ is unramified there, so inertia acts on its first torsion layer through the nontrivial character $\omega$. Its global invariants vanish as well. The multiplication sequence therefore gives a unique finite lift of each global class killed by $\ell^j$ and injects on finite local cohomology above $\ell$. Away from $\ell$ the divisible module on $F$ has trivial inertia action, so the degree-zero boundary vanishes there. Kummer theory gives the displayed test. At $v\nmid\ell$ divisibility of the valuation is sufficient for unramifiedness, since units acquire $\ell^j$-th roots in the maximal unramified extension by Hensel's lemma. Changing generators of the cyclic coefficient module preserves the identification of the test space. Restriction and averaging over $\operatorname{Gal}(F/\mathbf Q)$ give the required $\psi$-eigenspace as in SBE2. The only kernel of the ideal-class map comes from units. Its odd part comes from roots of unity as in SBE1, and $F$ contains no $\ell$-power roots other than one because it is unramified at $\ell$. Finally any larger exponent in the full finite group would already produce an element of order $\ell^j$ in this layer.

<!--
% END SBE5
-->

## A nonzero relative summand at the exceptional prime three

<!--
% BEGIN SBE6
-->

<span id="claim:SBE6"></span>Take the quadratic target $\psi(a)=(a/367)$, with $(\cdot/367)$ the Legendre symbol. At $\ell=3$ its strict component on the original host is **cyclic of order three at every positive odd twist**. Thus its total logarithmic order through $1\le e<t$ is exactly $\lfloor t/2\rfloor\log3$, on every late original window. This is a nontrivial relative component once the moving primes exceed $367$: the field $\mathbf Q(\sqrt{-367})$ ramifies at $367$, while the conductor-one host is unramified there. The host degree is a power of two and ETS8 identifies the component even at this exceptional coefficient prime.

First compute its generator rank at every odd twist. The residual coefficient character $\omega^{-e}\psi^{-1}$ is the quadratic character of $T=\mathbf Q(\sqrt{1101})$, since $1101=(-3)(-367)$. It is nontrivial on inertia at $3$, so the local and global degree-zero invariants with divisible coefficients vanish. Thus a class killed by three has a unique finite lift and it splits at $3$ already on finite coefficients. Over $T$ it gives an unramified $\mathbf F_3$-character split at $3$. Conversely such a character in the indicated eigenspace descends by degree-two averaging, also on the local groups. Away from $3$ the finite and divisible unramified conditions agree after passing to the field killing the finite character, by divisibility of the inertia invariants there and the prime-to-three degree of descent. There is a single prime above $3$ in $T$ and its square is principal. Conjugation in $T/\mathbf Q$ inverts ideal classes because their norms to $\mathbf Q$ are principal. This identifies the entire first layer with $\operatorname{Hom}(\operatorname{Cl}(T),\mathbf F_3)$. [The small character field and the local conditions](CLASS_GROUP_DESCENT_ON_THE_RESONANT_WINDOW.md#claim:CRW1)

In fact $\operatorname{Cl}(T)$ has order three. Its fundamental discriminant is $1101$, and the real quadratic Minkowski bound is $\sqrt{1101}/2<17$. The prime $2$ is inert and $3$ ramifies. The primes $5,7,11,13$ split. The elements $(33+\sqrt{1101})/2,(31+\sqrt{1101})/2,34+\sqrt{1101},(29+\sqrt{1101})/2$ have norms $-3,-35,55,-65$. Consequently every class is generated by the class of one prime $P$ above $5$. The element $(97+3\sqrt{1101})/2$ has norm $-125$ and is not divisible by $(5)$, so $P^3$ is principal. If $P$ were principal, some $(x+y\sqrt{1101})/2$ with integral $x,y$ of equal parity would have norm $\pm5$. Multiplying by a power of the norm-one unit $v=(365+11\sqrt{1101})/2>1$ brings the absolute value of its first embedding into $[\sqrt{5/v},\sqrt{5v}]$. Subtracting its conjugate gives $|y|\le2\sqrt{5v/1101}<3$. For $|y|=0,1,2$ neither $1101y^2+20$ nor $1101y^2-20$ is a square. Hence $P$ has order three.

At $u=2$ the sum in SBE2 can be checked using only the upper half of the reduced residues. With $C=3303=9\cdot367$, the results are
$$
\begin{array}{c|ccc}
 e\bmod6&1&3&5\\\hline
 \displaystyle\sum_{C/2<a<C,\ (a,C)=1}
   (a/367)\,a^{-e-1}\pmod9&3&6&0 .
\end{array}
$$
For an integer check, the sums of the Legendre symbols in the six residue classes $1,2,4,5,7,8$ modulo nine on this upper half are $7,-12,-4,-4,-12,7$, respectively. The first two entries of the display exclude order nine. The first layer just computed has rank one, hence the order is exactly three in these two progressions.

For $e\equiv5\pmod6$ use SBE5 at $j=2$ on the imaginary quadratic field $F=\mathbf Q(\sqrt{-367})$. Its class group is cyclic of order nine. Indeed the reduced positive primitive forms of discriminant $-367$ have leading and middle coefficients $(1,1),(2,\pm1),(4,\pm1),(7,\pm5),(8,\pm7)$. The list follows by $|b|\le a\le\sqrt{367/3}$, $c=(b^2+367)/(4a)\ge a$, with the positive boundary convention. The prime $2$ splits. One prime $P$ over it has $P^9=(\alpha)$ with $\alpha=(41+\sqrt{-367})/2$, of norm $512$ and not divisible by $(2)$. No element has norm $2$ or $8$ by the positive form $(x^2+367y^2)/4$. Thus $[P]$ has order nine.

If a Kummer class of order nine passed the test, its ideal class would be $[P]^a$ for $3\nmid a$. Its representative would be $\alpha^a$ times a ninth power, since the only units of $F$ are $\pm1$. The prime $3$ is inert, and its residue field has order nine. An integral unit that is a local ninth power must have eighth power congruent to one modulo $27$: its ninth root has eighth power in $1+3\mathcal O_{F_v}$. With $w=(1+\sqrt{-367})/2$ we have $w^2=w-92$, $\alpha=20+w$, and three squarings give
$$
                 \alpha^8\equiv 19+18w\pmod{27}.
$$
The term $18(1+w)$ has valuation two, so raising this residue to a power prime to three still does not give one. This excludes order nine in the last progression and completes the calculation.

<!--
% END SBE6
-->
