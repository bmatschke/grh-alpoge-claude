# The nonresonant sum on the original window

<!--
% BEGIN NRW1
-->

<span id="claim:NRW1"></span>Fix the primitive character $\chi$ and the original window with host $E$, bounded exceptional set $P_\chi$ and level $N$ of ETS39. For every $1\le e<t$ the odd nonexceptional primes with $\ell-1\nmid2e$ contribute to the logarithm of the relative strict group at most
$$
 2N B_K(N,e)\,[2e\log(pp')+2],
 \qquad B_K(N,e)=C_K\bigl(N^{18}e^6+(N|D_K|)^8(2e)^2\bigr).
$$
Here $K,p,p'$ can be fixed before taking the window as in NTP4. The proof uses the distinguished crystalline component and the ordinary Hecke comparisons at their stated automorphic inputs. [Formal selection of the first count][casei] · [The original summation of logarithmic valuations][sum]

For a good first-count character, use the mark of NLE1 in the integral chart of NMC1–3. The polynomial needed for equal-characteristic curves holds on the single subgroup of NLE3. On characteristic-zero two-sided points the irreducible case satisfies NIR1–2 and the outer-plane case satisfies NIC3–4 and NMC4–5. This supplies both families in NTP1 and all the point hypotheses of NIC5. The trace separation in NTP3 can be applied at $p$ for every $\ell\ne p$, and at $p'$ for $\ell=p$. Thus NIC5 gives a bound by twice the sum of valuations at distinct labels **for the same character**; across different characters the integer product in NTP4 has the required additional character multiplicities.

Indeed, for an orbit with fixed kernel $H_0$ of index $h$ the product has one factor for each eligible label and each primitive $h$th root. The size estimate of NTP3 and integer factorization, including the alternate test at $p'$, bound the logarithmic sum for this orbit by $2\varphi(h) B_K(N,e)[2e\log(pp')+2]$. Sum over cyclic quotients. Their primitive character sets partition the character group, so $\sum_{H_0}\varphi(h)\le N$. This does not introduce the number of coefficient primes as a factor.

For transfer to the strict quotient use the integral character idempotents of ETS39: $\ell\notin P_\chi$ makes the host group order an $\ell$-adic unit. Over the unramified splitting ring, selecting the prescribed sign and the characters nontrivial on $\operatorname{Gal}(E/E_1)$ gives precisely the quotient by its invariant part. Flat scalar extension preserves its normalized length; restriction and averaging identify each summand with its rational strict group. This proves the displayed estimate and hence the bound $(t-1)(Nt)^{C_\chi}$ of ETS39 for this range. On the original windows $t\le x^{401}$ and $\log N=O_\chi(x^{\varepsilon/5}(1+\log^2 x))$. The logarithm of this polynomial majorant is $o(x^\varepsilon)$, so it fits every fixed positive exponential allowance. The relative groups at the remaining primes are treated by RLC3 and GWW1–2. The restriction estimate for the invariant groups is separate in ETS38. [One-character inequality](NONRESONANT_INTEGRAL_COMPARISON.md#claim:NIC5) · [The fixed integer products](NONRESONANT_TRACE_PRODUCT.md#claim:NTP4) · [Integral transfer](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS39)

<!--
% END NRW1
-->

[sum]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeGroups/CorGSumLog.lean#L37-L73
[casei]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeGroups/CountI.lean#L22-L136
