# The absolute strict sum on the conductor-one field

Keep the primes and the dyadic layer of the window for a fixed primitive Dirichlet character $\chi$. Write $R_h=\mathbf Q(\mu_{2^{h+2}})^+$, $F=R_h(\sqrt{-q},\sqrt{-d})$, $N_1=2^{h+2}qd$, and $t=\lfloor x^{401}\rfloor$. We estimate the absolute strict groups on $F$, as required before restriction from $F$ to $FM_\chi$ in ETS38. In this chapter the fixed exceptional set $P$ is the original set for the **trivial** primitive character. In particular $3\in P$. All the fixed fields, auxiliary primes and conductor cutoffs for this character can be chosen before the window for $\chi$.

## Absolute characters at an odd coefficient prime

<!--
% BEGIN CSS1
-->

<span id="claim:CSS1"></span>Let $\ell$ be any odd prime. For $\Delta=\operatorname{Gal}(F/\mathbf Q)$, $c$ complex conjugation, and $a_{\ell,e,\theta}$ the normalized length of the rational strict group with coefficient $(\epsilon_\ell^e\theta)^{-1}$ in $\operatorname{Frac}(O)/O$, we have
$$
   \log|\mathcal S_\ell(F,e)^{c=(-1)^e}|
     =(\log\ell)\!
       \sum_{\substack{\theta\in\widehat\Delta\\ \theta(c)=(-1)^e}}
          a_{\ell,e,\theta}.
$$
The sum includes the identity character for every even $e$ and every character of the real dyadic field for which the indicated parity holds. [Original host and parity set][host] · [Restriction and inverse character](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS8)

The two distinct odd primes ramify in their respective quadratic fields and are unramified in $R_h$. Their inertia groups give the two independent quadratic factors in $\Delta\simeq C_{2^h}\times C_2\times C_2$. The real factor has trivial complex conjugation and $c$ has nontrivial projection on each imaginary quadratic factor. Thus a character can be written uniquely as $\lambda\eta_q^u\eta_d^v$ with $\lambda$ a character of $R_h$, $u,v\in\{0,1\}$ and $\eta_q,\eta_d$ the quadratic characters of the two displayed fields. The parity condition is $u+v\equiv e\pmod2$.

Take the unramified coefficient ring $O=\mathbf Z_\ell[\mu_{\exp\Delta}]$. The orthogonal idempotents $|\Delta|^{-1}\sum_g\theta(g)^{-1}g$ decompose $\mathcal S_\ell(F,e)\otimes O$. The positive-degree cohomology of $\Delta$ and of each inertia or decomposition quotient vanishes with these $\ell$-primary coefficients by averaging. Consequently restriction after twisting by $\theta^{-1}$ identifies the rational strict group with exactly the $\theta$-summand, including at $\ell=q$ or $d$. At primes away from $\ell$, ETS7 shows that the extra level conditions in the original character length impose the same local kernel. Each cyclic $\mathbf Z_\ell$-summand of length $b$ acquires $O$-length $b$. If $O$ is enlarged with ramification index $r$ over $\mathbf Z_\ell$, its length becomes $rb$ and the character estimate divides by $r$. This gives the equality with its stated normalization. Finiteness of these groups and of the prime support for each finite twist range follows from ETS15. [Strict local conditions](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS7) · [Finiteness and duality](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS15)

<!--
% END CSS1
-->

## All coefficient primes outside the fixed set

<!--
% BEGIN CSS2
-->

<span id="claim:CSS2"></span>On the arithmetic inputs of NIC5 and RCW3 there is a fixed $A$ such that
$$
 \sum_{1\le e<t}\sum_{\ell\notin P,\ \ell\ {\rm odd}}
     \log |\mathcal S_\ell(F,e)^{c=(-1)^e}|
      \ \le\ (N_1 t)^A.
$$
The prime-pair predicate for the trivial character requires $q\equiv3\pmod8$, $d\equiv7\pmod{16}$ and coprimality of $qd$ with one. The chosen pair already satisfies these conditions. The further size hypotheses for this character require $q,d>2t+1$ and that both exceed finitely many fixed integers. All hold on sufficiently late original windows. Thus $F$ with these same primes is a permitted host in each individual count. [Original prime-pair predicate][pair] · [Host size and Case I data][good] · [Original partition][cases]

If $\ell-1\nmid 2e$, every character in CSS1 belongs to Case I. In particular each has order prime to $\ell$ and its local component at $\ell$ has square one, even at $q,d$. Take the original fixed imaginary quadratic field $K$ for the trivial character. Its discriminant is prime to $N_1$, the exceptional set removes the odd divisors of $D_Kh_K$, and inertia at its discriminant prime fixes both $\bar\epsilon_\ell$ and the corrected finite character. The same inertia acts nontrivially on $K$, giving the required separation of fields. The finite point, the type I rigidity and the type II block supply the hypotheses of NIC5. Choose $p,p'$ as in NTP4 before choosing $q,d$. For each $e$ its two trace products bound the whole nonresonant subtotal by
$$
     2N_1 B_K(N_1,e)\bigl[2e\log(pp')+2\bigr].
$$
Indeed take the cyclic kernels of characters factoring through $\Delta$ and having the required parity. Primitive powers of a character preserve its kernel and parity. All such orbit sums occur in NTP4 and their total multiplicity is at most $N_1$. This includes the one-element orbit of the identity whenever $e$ is even. Summing the polynomial over fewer than $t$ twists gives a fixed power of $N_1t$. [Finiteness at the mark](NONRESONANT_LINKED_ENDPOINTS.md#claim:NLE3) · [Type I](NONRESONANT_IRREDUCIBLE_RIGIDITY.md#claim:NIR2) · [Type II](NONRESONANT_MARKED_COMPONENT.md#claim:NMC5) · [One-character inequality](NONRESONANT_INTEGRAL_COMPARISON.md#claim:NIC5) · [Two-prime sum](NONRESONANT_TRACE_PRODUCT.md#claim:NTP4)

If $\ell-1\mid2e$, then $5\le\ell\le2e+1<q,d$, $e\ge2$ and $\ell\nmid N_1$. All characters have order a power of two. For $\theta\ne1$ the corrected character equals $\theta$ and has even order, so the original case is II. RCW3 bounds each absolute summand $a_{\ell,e,\theta}\log\ell$ by $C\ell^{132}N_1^{65}(e+1)^9$, and explicitly allows $u=v=0$. There are at most $N_1$ characters, $2t$ possible primes and $t$ twists. This subtotal is at most $C' N_1^{66}t^{143}$. The identity occurs only for even $e$. Its strict group vanishes in both the full and half cyclotomic congruences by [CZT3](CONDUCTOR_ONE_TRIVIAL_CHARACTER.md#claim:CZT3). There is no nonidentity odd-order character in $\widehat\Delta$, hence no Case III contribution. [Even-order character bound](RESONANT_CASE_TWO_SPECIALIZATION.md#claim:RCW3) · [Original Case Z][zero]

<!--
% END CSS2
-->

## The absolute groups at the fixed odd primes

<!--
% BEGIN CSS3
-->

<span id="claim:CSS3"></span>On the fixed-prime inputs of OQD4 and GIC5, there is a fixed $A'$ such that the sum of $\log |\mathcal S_\ell(F,e)^{c=(-1)^e}|$ for $\ell\in P$ and $1\le e<t$ is at most
$$
     (N_1t)^{A'}+\left(\sum_{\ell\in P}\log\ell\right)
                         \exp(x^{4\varepsilon/5}).
$$
The real dyadic characters can be treated together at these primes. Write $U=\operatorname{Gal}(F/R_h)$, of order four. The $U$-invariants in the full strict group equal $\mathcal S_\ell(R_h,e)$ by the same restriction and local argument as in CSS1. They contain every summand with $u=v=0$, including the identity. For each $\ell\in P$, ETS40 with base $\mathbf Q$ identifies this whole group with $\mathcal S_\ell(R_s,e)$ for one fixed $s=s(\ell)$, simultaneously for all $e$ and late $h$. Restriction into $R_s(\mu_\ell)$ is injective since its degree over $R_s$ divides $\ell-1$. Include its cyclotomic tower with reference layer zero in TW7. Add the bound on the size of each new finite set of exceptional twists to that for the towers of the original $\chi$ before invoking the interval lemma once. TW7 then bounds the sum of the lengths at each such reference field by $\exp(x^{4\varepsilon/5})$ on the same interval. Multiplication by $\log\ell$ and summation gives the second term. This is the middle, absolute quantity of ETS41. [Reference-field bound](../../../research/modules/galois/simultaneous_cohomological_windows/main.tex#L745-L772) · [Joint interval selection](../../../research/modules/galois/simultaneous_cohomological_windows/main.tex#L918-L938) [Uniform stabilization](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS40) · [The absolute reference-field sum and simultaneous interval](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS41)

For $e\ge2$ and $(u,v)\ne(0,0)$, the fixed prime $\ell$ is distinct from $q,d$ and is unramified in $F$. Removal of the $\ell$-primary and $\ell$-local parts of $\theta$ consequently preserves all of $\theta$, in particular a nontrivial moving sign. Thus the corrected character has even order, the exact criterion for original Case II at these primes. OQD4 bounds the normalized absolute character length polynomially in $N_1e$ using the rank-four count on a fixed field. Its last step bounds the strict module itself by the cotangent length and the trace valuations. CSS1 therefore sums these estimates over at most $N_1$ characters, $|P|$ primes and $t$ twists for a polynomial subtotal. [Fixed-prime Case II][cases] · [Integral length on the three nontrivial moving signs](ORDINARY_QUADRATIC_DESCENT.md#claim:OQD4)

For $e=1$ precisely one of the moving signs is nontrivial. Choose a single integer $B\ge4$ exceeding every fixed high-conductor cutoff in XPM3 and XPM5 for this conductor-one host and $\ell\in P$. The characters of dyadic conductor dividing $2^B$ factor through
$$
       F_B=\mathbf Q(\mu_{2^{\min(h+2,B)}})^+(\sqrt{-q},\sqrt{-d}).
$$
The kernel of $\Delta\to\operatorname{Gal}(F_B/\mathbf Q)$ has order a power of two. Therefore the sum of these low-conductor summands is bounded by the full $\log|\mathcal S_\ell(F_B,1)|$. Over all odd primes the latter sums to at most $\log|K_2(\mathcal O_{F_B})_{\rm odd}|$ by ETS15. The degree of $F_B$ is at most $4\cdot2^B$ and its conductor divides $N_1$, so ETS36 gives a fixed power of $N_1$ for this **logarithm**. For each remaining character the two Gaussian arithmetic endpoints are supplied by LAE2–3. XPM3 verifies the host-data conditions and XPM5 the residual-corner vanishing. GIC5 gives $a_{\ell,1,\theta}\log\ell\le C N_1^{19}$ for the rational character module before any passage to a quotient. All the high-conductor terms together cost at most $C|P|N_1^{20}$. This accounts also for $\ell=3$. [Bound on odd number-ring torsion](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS36) · [Gaussian admission](EXCEPTIONAL_PRIMES_ON_THE_MOVING_HOST.md#claim:XPM3) · [Residual vanishing](EXCEPTIONAL_PRIMES_ON_THE_MOVING_HOST.md#claim:XPM5) · [Gaussian arithmetic endpoints](LINKED_ARITHMETIC_ENDPOINTS.md#claim:LAE3) · [Individual integral estimate](GAUSSIAN_INTEGRAL_COUNT.md#claim:GIC5)

<!--
% END CSS3
-->

## The full sum on the same interval

<!--
% BEGIN CSS4
-->

<span id="claim:CSS4"></span>For each fixed $\chi$, with the arithmetic hypotheses just used, on one original interval at the full cutoff, for every fixed $\delta>0$ and all sufficiently large $X$ one has uniformly
$$
  W(F,t):=\sum_{\ell}\sum_{1\le e<t}\log|\mathcal S_\ell(F,e)|
                  \ \le\ \exp(\delta x^\varepsilon).
$$
This gives the absolute odd input of ETS38 for the original primes of $\chi$. At $\chi=1$ it gives the full conductor-one strict estimate of ETS34 and the estimates for its cyclic factors through ETS24. [Original Selmer target and cutoff][window] · [Integral factors and their local error](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS24)

CSS2–3 handle the matching sign for every odd prime. For the opposite sign apply ETS18 on $F$ itself, with degree $n=[F:\mathbf Q]$. Its whole contribution is at most $(n+1)t^2\log(tN_1)$. For the dyadic group write $E=FM_\chi$, so $\operatorname{Gal}(E/F)$ is cyclic of order $m\mid[M_\chi:\mathbf Q]$. Restriction carries strict classes to strict classes by functoriality of local restriction. Its kernel embeds in $H^1(\operatorname{Gal}(E/F),C)$ by inflation–restriction, where $C=((\mathbf Q_2/\mathbf Z_2)(-e))^{G_E}$. The cyclic group formula makes this a subquotient of $C$ killed by $m$. Every subgroup and quotient of a quasicyclic $2$-group is cyclic or quasicyclic, so this kernel has order at most $2^{v_2(m)}$. TW8 and ETS21 on $E$ now give the absolute dyadic sum on $F$ with an extra cost of at most $(t-1)\log m$. This argument also applies with $m=1$. [Absolute opposite sign](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS18) · [Dyadic estimate on the original host](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS21) · [Cyclic restriction](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS38)

Here $n=4\cdot2^h\ll x^{2+8\varepsilon}$, $t\le x^{401}$, and $\log(N_1 t)=O_\chi(x^{\varepsilon/5}(1+\log^2x)+\log x)=o(x^\varepsilon)$. The logarithm of every polynomial subtotal is $o(x^\varepsilon)$, as is the exponent $x^{4\varepsilon/5}$ of the reference-field term. Adding the finitely many terms preserves the asserted allowance. Termwise nonnegativity gives the same interval and constants for every smaller twist cutoff and for all finitely supported prime weights in $[0,1]$. The interval parameter and the threshold for $X$ may depend on the original fixed $\chi$ and its enlarged finite family of reference fields.

Brox's conductor-one product chooses the full matching sign outside its fixed set, removes the invariant character at higher twists inside that set, and removes a lower dyadic layer at twist one. Its projected polynomial bound supplies an alternative proof of the window estimate in ETS34. The argument here gives the full window estimate from the original individual counts, Case Z, and the simultaneous reference-field estimates. In particular it uses the real dyadic group itself at fixed odd primes. [Brox's conductor-one projectors and integral comparison][brox] · [The earlier conductor-one comparison](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS34)

<!--
% END CSS4
-->

[host]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/DirichletPrimeToLPartMulLPowerPart.lean#L148-L192
[pair]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PrimeSetBoundDataOfPrimitiveChar.lean#L24-L29
[good]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/GdOfHost.lean#L37-L93
[cases]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/Cases.lean#L8-L48
[zero]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LevelCohomology/PropZ.lean
[window]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/CharacterBoxes/ExistsPageN.lean#L19-L49
[brox]: https://github.com/JoseBrox/GRH_distillation/blob/cb86f1ca250903bd5930a3d2116c74344691e883/paper/shared/rh-selmer-product.tex#L23-L73
