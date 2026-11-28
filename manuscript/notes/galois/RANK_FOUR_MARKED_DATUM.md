# The auxiliary character in the rank-four argument

A quadratic sign at either moving prime survives reduction at an odd exceptional prime. It provides a nontrivial residual character even when the given Dirichlet character has order divisible by the coefficient prime. In Case II one introduces a second character at two. Its purpose is to separate the two planes in a symplectic representation and to make six residual extension groups vanish. The strict Selmer group whose length is to be estimated keeps its original coefficient throughout this construction.

The proof has two parts. First, varying the two matrix entries of character $\Psi^{-1}$ embeds the strict group in the dual of a cotangent quotient at the diagonal representation. Counting intersections bounds the length of that quotient. Second, the arithmetic application requires enough cuspidal points to control the resulting trace sum. The mixed-weight Hilbert form and the rational lattice construction give the first residual points over the auxiliary tower. [Integral Selmer classes](RANK_FOUR_STRICT_LENGTH.md#claim:RSL3) · [Intersection inequality](RANK_FOUR_INTERSECTION_MULTIPLICITY.md#claim:RIM4) · [Hilbert modular seed](RANK_FOUR_HILBERT_SEED.md#claim:RHS5) · [First tower point](RANK_FOUR_FIRST_TOWER_POINT.md#claim:RLT2) · [Trace bound and its hypotheses](RANK_FOUR_AUTOMORPHIC_SUPPORT.md#claim:RAS7)

## Choice of the second character

<!--
% BEGIN RMD1
-->

<span id="claim:RMD1"></span>Use the original host of conductor modulus $N=\operatorname{lcm}(2^{h+2},f)qd$, where $f$ and $o$ are the conductor and order of the fixed primitive character. Let $O$ be a coefficient DVR at an odd prime $\ell$, and let $\theta$ be a host character with $\theta(-1)=(-1)^e$. Write $\theta=\theta_0\kappa$, with $\theta_0$ of order prime to $\ell$ and $\kappa$ of $\ell$-power order. A subscript denoting a prime indicates the local Dirichlet factor. Set $\theta_1=\theta_0/(\theta_0)_2$, $\theta_P=\theta_0/(\theta_0)_\ell$, $b=v_2(\operatorname{cond}\theta_2)$, and
$$
 D=\operatorname{ord}_{\operatorname{lcm}(4,\operatorname{ord}\theta_1)}(\ell),
 \qquad a=v_2(\ell^D-1).
$$
In Case II the order of $\theta_P$ is even and $e\ge2$. In Case III, $\theta$ is nontrivial of odd order, $\ell$ lies outside the fixed exceptional set and $\ell-1\mid2e$. There $e\ge2$, $\ell\nmid N$, $\theta=\theta_1=\theta_P$, and its conductor divides $f$. Indeed the host degree divides $2^{h+2}o$, the two moving factors are quadratic and the units at two have power-of-two order. The large-host inequalities put $q,d$ above $2e+1\ge\ell$ in III, while the exceptional set includes the odd prime divisors of $fo$. [Original case partition][cases] · [Moving signs in Case II][ets41]

Let $p_1$ be the fixed odd auxiliary prime of the original host, coprime to $f$, with $p_1\equiv1$ modulo the odd part of $o$. Use precisely the following auxiliary dyadic modulus $M=2^n$, in each row the least power of two at least the displayed maximum.
$$
\begin{array}{c|c|c|c}
 & \text{lower bound for }M & p' & \operatorname{ord}\xi_0\\ \hline
 \mathrm{II}&\max\{\ell N4^a,\ 2^{b+6}o\ell^3 f^2\}&1&1\\
 \mathrm{III}&\max\{\ell fp_1 4^a,\ 8\ell^2\}&p_1&\operatorname{ord}\theta .
\end{array}
$$
Take $\xi_0$ of the specified order modulo $p'$. In row III this exists by cyclicity and has odd order, so it is even. After finite coefficient extension, choose an odd primitive $\xi_2$ modulo $M$. On $-1$ assign $-1$, and on the generator $5$ of the principal units modulo $2^n$ assign a primitive $2^{n-2}$-th root. Write
$$
 \xi=\xi_0\xi_2,\qquad \Psi=\varepsilon_\ell^e\theta,\qquad
 \alpha=\varepsilon_\ell\omega^{-1}\xi,\qquad \nu=\alpha\Psi ,
$$
where $\omega$ is the Teichmüller lift of $\bar\varepsilon_\ell$. The lift $r_0=\operatorname{diag}(\nu,\Psi,\alpha,1)$ has multiplier $\nu$ for the alternating form with antidiagonal $(1,1,-1,-1)$. Its two planes in the marked coordinates are indexed by $\{0,2\}$ and $\{1,3\}$. The ratio of characters in the $20$ and $31$ entries is $\Psi^{-1}$, the character of the original strict group. A finite coefficient extension is harmless here. Choosing an $O$-basis of $O'$ shows that continuous cocycles and the kernels of all local restriction maps commute with $-\otimes_O O'$. A factor $O/\pi^j$ acquires length $j\,e(O'/O)$, so dividing by the absolute ramification index gives the same length before and after extension. The level and $\xi$ can be used at every twist of this character in the same case. [Source datum and levels][datum] · [Choice of both characters][dataex] · [Roadmap B6.31b,d][road]

<!--
% END RMD1
-->

## Simultaneous separation at the marked primes

<!--
% BEGIN RMD2
-->

<span id="claim:RMD2"></span>Let $T$ consist of $\ell$ and all $v\ne\ell$ at which $\ell$ divides $|\theta(I_v)|$. Every such additional $v$ divides $f$, and $v\equiv1\pmod\ell$. Indeed the dyadic and moving factors have power-of-two order, and the $\ell$-part of the unit group at $v\ne\ell$ comes from the cyclic group of order $v-1$. In III, $T=\{\ell\}$ and $\ell\ne p_1$ since $p_1$ belongs to the exceptional set. Thus $\xi$ is unramified on $T$ in both cases. Choose arithmetic Frobenius lifts $\sigma_v$, adjusting at $\ell$ by inertia so that $\varepsilon_\ell(\sigma_\ell)=1$. This is possible because the local cyclotomic extension at $\ell$ is totally ramified. Then
$$
     \bar\xi(\sigma_v)\bar\Psi(\sigma_v)^j\ne1
               \qquad (v\in T,\ j\in\mathbf Z).
$$
To see this, take $s=b+1+v_2(o)$ in II and $s=0$ in III. The 2-primary orders of $\theta$ and $\xi_0$ divide $2^s$: the order away from $2$ divides $2o$, and the dyadic factor is killed by $2^b$. Choose an odd multiple $u$ of the odd parts of both orders. At every chosen Frobenius $\bar\varepsilon_\ell=1$. Raising a putative equality to $2^s u$ gives $\xi_2(v)^{2^su}=1$, since reduction at $\ell$ preserves the order of every dyadic root of unity. On squaring the argument, it lies in the principal units modulo four, where $\xi_2$ is faithful modulo $2^n$. Hence $2^n\mid v^{2^{s+1}u}-1$. Repeated differences of squares give
$$
 v_2(v^{2^{s+1}u}-1)=s+v_2(v^2-1)< n.
$$
The strict inequality follows from $2^s v^2\le M$: in II use $v\mid\ell f$ and the second term of the maximum, and in III use $v=\ell$. This proves separation for every $j$ at once. [Original Frobenius calculation][sep]

The powers $\sigma_\ell^{\ell^{m!}}$ have a limit $\phi$ in the profinite group. In every finite cyclic quotient their exponents are eventually zero on the $\ell$-part and one on the prime-to-$\ell$ part. Thus $\phi$ has the same residual diagonal as $\sigma_\ell$. There also exists $g_0$ at which both $\bar\Psi$ and $\bar\alpha$ differ from one. Indeed $\theta_P\ne1$ has conductor prime to $\ell$, and over $\mathbf Q(\mu_\ell)$ it takes a nontrivial value: the cyclotomic fields of these coprime moduli are disjoint. The prime-to-$\ell$ local factor at $\ell$ factors through $(\mathbf Z/\ell)^\times$ and $\kappa$ reduces to one. Hence $\bar\Psi$ takes that same nontrivial value there. Multiplication by complex conjugation preserves $\bar\Psi$ and negates $\bar\alpha=\bar\xi$, so one of the two choices works. Finally take an inertia preimage of $1+\ell$ under $\varepsilon_\ell$, raised to $\operatorname{ord}(\theta)(\ell-1)$. At the resulting $s_0$ the characters $\theta,\omega,\xi$ are trivial and the cyclotomic character still has infinite order. The exponents of the four diagonal values at $s_0$ are $e+1,e,1,0$, which are distinct. [Source markings][marks] · [Residual nontriviality][psine]

<!--
% END RMD2
-->

## Vanishing for all six cross-block roots

<!--
% BEGIN RMD3
-->

<span id="claim:RMD3"></span>For each of $\alpha,\Psi/\alpha,\alpha\Psi$ and their inverses let $\gamma$ be its residual character. Suppose that a continuous cocycle with values in $k(\gamma)$, where $k$ is the residue field, is a coboundary on $D_v$ for $v\in T$ and vanishes on $I_v\cap\ker\bar r_0$ at the remaining finite places. It is a global coboundary. This proves the six residual vanishings required by the rank-four deformation problem, including for moving quadratic signs at fixed exceptional primes. The assertion also holds after finite residue-field extension by taking components in a basis. [The six local conditions in the source][xvan]

The primitive Teichmüller character lifting $\gamma$ has odd parity. For the three listed characters its prime-to-two and dyadic factors are induced by the respective pairs
$$
 (\xi_0,\xi_2),\qquad
 (\omega^e\theta_1\xi_0^{-1},\theta_2\xi_2^{-1}),\qquad
 (\omega^e\theta_1\xi_0,\theta_2\xi_2).
$$
Take their inverses for the other three. The dyadic factor in every row has conductor exactly $M$: at $1+M/2$ the primitive $\xi_2$ takes the value $-1$, while $2^b<M$. The primitive odd conductor $g$ divides $p'\ell\operatorname{cond}\theta_1$ and its character values belong, after reduction, to $\mathbf F_{\ell^D}$. Indeed the orders of $\omega$, $\theta_1$ and $\xi_0$ divide $\ell^D-1$. In II the conductor of $\theta_1$ divides $N$; in III it divides $f$. Thus the chosen modulus satisfies $g4^a\le M$. The finite Bernoulli-sum argument in XPM5 applies to each of these primitive odd products. It gives a unit for the inverse character as well. [Original factorization and applications to the three roots][prod] · [Proof of the dyadic unit estimate][unit]

For completeness, pass from the unit to the actual local conditions. Over $L=\mathbf Q(\mu_{gM})$ the cocycle restricts to an additive homomorphism. It is unramified at each prime above $T$ by local triviality. At other finite primes its restriction to inertia is zero on a subgroup of index prime to $\ell$, because the residual diagonal group is contained in $(k^\times)^4$. Thus it factors through $\mathrm{Cl}(L)$, equivariantly for $\gamma$. The kernel of global restriction is zero: an inflated cocycle on the abelian group $\mathrm{Gal}(L/\mathbf Q)$ is a coboundary by commuting with complex conjugation, which acts on its coefficient by $-1$. Write $\lambda$ for the primitive lift. The integral Stickelberger annihilator at a positive $v$ coprime to $gM$ acts on the homomorphism by the reduction of $(v-\lambda(v))B_{1,\lambda^{-1}}$. If $\ell\nmid gM$ take $v=\ell$. Otherwise take $v\equiv1\pmod g$ and $v\equiv1+M/2\pmod M$. The first factor is a unit in either case, and the second is a unit by the preceding calculation. Thus the homomorphism vanishes. This kills the cross-block groups while leaving open the size of the within-block group with coefficient $\Psi^{-1}$. [Class-group annihilation and the local kernels][xvan] · [Original construction in Cases II and III][dataex]

<!--
% END RMD3
-->

[ets41]: EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS41
[unit]: EXCEPTIONAL_PRIMES_ON_THE_MOVING_HOST.md#claim:XPM5
[cases]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/Cases.lean#L8-L48
[datum]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/AutomorphicCases/SymplecticGSp4.lean#L12-L27
[dataex]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/DataEx.lean#L366-L449
[sep]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/DataEx.lean#L248-L270
[marks]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ReFrob.lean#L65-L91
[psine]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/DataEx.lean#L105-L129
[prod]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/DataEx.lean#L321-L346
[xvan]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LevelCohomology/HcXvan.lean#L19-L40
[road]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38368-L38405
