# The signed finite cost of the fitted cusp frame

Fix a good marked member $Y$, its coefficient field $F'$, one component $Z$, and the fitted weight $u_1$. Write $u'$ for the comparison weight in the carrying argument. Use the original integral lattice of [FCL2](FITTED_COMPONENT_CUSP_LATTICE.md#claim:FCL2) and its generators from [FSG5](SHORT_GENERATORS_AT_THE_FITTED_WEIGHT.md#claim:FSG5). Put $a=[F':\mathbf Q]$, and normalize $v_\lambda(\varpi_\lambda)=1$ at a finite coefficient place. Write $A(q)\ge0$ for an allowance in rational-prime units for the reference depth at $q$. The signed numbers $e_\lambda$ are in coefficient-place units for one fixed carrying section. [Reference-depth normalization][ref] · [Finite and archimedean inequalities][def]

## The reference subtraction on one trait

<!--
% BEGIN FVC1
-->

<span id="claim:FVC1"></span>Assume $d_q^{1/2500}(u_1)\le A(q)$ on $Y$, with $A$ supported on finitely many rational primes. Choose one generically nonzero carrying section $\Theta$ of weight $8(u_1-u')$ on $Z$, with the lower order of the carrying construction. For every original test valuation above $\lambda\mid q$ where a cusp section on $Z$ of any weight has nonzero evaluation, an integral $u_1$ cusp section has nonzero evaluation. For the ideal $I$ of evaluations of the full fitted lattice in its marked frame, the same fixed $\Theta$ satisfies
$$
 8v(I)\le v(\Theta)+8e'_\lambda,\qquad
 e'_\lambda=e_\lambda+v_\lambda(q)A(q),
$$
where $v$ is in coefficient-uniformizer units. A witness for the reference depth can depend on the test. [Reference estimate for the quotient weight](PERIOD_REFERENCE_DEPTH_BUDGET.md) · [Original subtraction on the component][subtract]

Indeed extend the integral framed trait as needed to realize its semistable uniformization and degeneration parameter $\phi\ge0$. Write $v_y$ for order in the upstairs uniformizer and $e_0=v_y(\varpi_\lambda)$. Thus $v_y(q)=e_0v_\lambda(q)$ and the recorded orders are $v_y/e_0$. A further finite extension multiplies both upstairs orders and $e_0$ by its relative ramification index. A nonzero cusp evaluation supported on $Z$ places the lifted generic point on $Z$. At this particular frame the reference bound gives
$$
 \inf_s\frac{v_y(s)}{v_y(q)}\le A(q)+\frac{\phi}{2500v_y(q)}.
$$
Here $s$ ranges over globally integral cusp rules of weight $u_1$, and restriction to $Z$ preserves the value there. The bound is finite, so some such section has finite value. The least value over the component lattice equals $\min_i v_y(s_i)$ for the additive generators $s_i$ of FSG5. Every integral linear combination has order at least that minimum and every $s_i$ belongs to the lattice. Consequently
$$
 v(I)\le\frac{\phi}{2500e_0}+v_\lambda(q)A(q).
$$
[Global depth to component depth, including ramification][depth]

On the same trait the fixed section has $v(\Theta)/8\ge\phi/(2500e_0)-e_\lambda$. In the original carrying construction choose the $R=5$ theta product $f_0$ with generating labels and nonzero generic evaluation once on $Z$. Then $\Theta=f_0^{24}K_{\rm key}^{3r}S_Z$, with $r$ the Hermitian rank. Each of the 24 factors has order at least $\phi/(5^4e_0)$ and the twists have lower order at least $-8e_\lambda$. Since $24/625\ge8/2500$, the estimate follows for this choice at every test. Subtracting the preceding depth inequality gives the claim. The reference estimate uses the finite jet estimates, tame interpolation, the inert and ramified block bounds, and the determinant-twist transfer on this member. The carrier uses the split Raynaud readings and the specified key and flat twists. [Theta orders on the marked traits](PERIOD_CARRYING_THETA_ORDERS.md) · [One carrier per component][carrier]

<!--
% END FVC1
-->

## The normalization of the family estimate

<!--
% BEGIN FVC2
-->

<span id="claim:FVC2"></span>Let $t_\sigma=t_{\bar\sigma}$ be the exponents for the fixed $\Theta$ in the squared inequality $\|\Theta(y)\|^2\le\exp(16t_\sigma)G_{u_1}(y)^8$, where $G_{u_1}$ is the component Bergman function. Count every complex embedding. Define
$$
 \mathcal C(e,t)=\frac1a\left(\sum_\lambda e_\lambda\log N\lambda+\sum_\sigma t_\sigma\right).
$$
The signed cost after the reference correction is exactly
$$
 \mathcal C(e',t)=\mathcal C(e,t)+\sum_q A(q)\log q .
$$
For $f_\lambda=[k(\lambda):\mathbf F_q]$, factorization of $q\mathcal O_{F'}$ gives $\sum_{\lambda\mid q}v_\lambda(q)f_\lambda=a$ and $\log N\lambda=f_\lambda\log q$. This proves the equality. Under a coefficient extension $K/F'$, pull back the allowances of this same section by $e'_\nu=e(\nu/\lambda)e'_\lambda$ for $\nu\mid\lambda$. The analogous local degree identity and the $[K:F']$ prolongations of each embedding multiply both sums and the degree denominator by $[K:F']$. Replacing $\Theta$ by $\alpha\Theta$ for $\alpha\in F'^\times$ changes $e'_\lambda$ by $-v_\lambda(\alpha)/8$ and $t_\sigma$ by $\log|\sigma\alpha|/8$. The product formula preserves the total. [Normalized cost][cost] · [Spreading a rational prime allowance][spread]

If $B$ is the archimedean error in $\|f_0^2\|^3\le e^B G_{u_1}$, take $t_\sigma=B/2+\log\|K_{\rm key}^{3r}S_Z\|_\sigma/8$. With $e_\lambda$ given by minus one eighth of the lower order of the flat section $S_Z$, and using the nonnegative lower orders of the key section, the raw cost is bounded by
$$
 B/2+\frac{6fr^2}{8}\log(2\pi)-\frac{\widehat{\deg}_{\rm norm}(S_Z)}8 .
$$
The normalized degree here uses the finite lower orders minus the log archimedean norms, divided by $a$. The original thick and thin estimates for $f_0$, flat-degree estimate and size bounds give $\mathcal C(e,t)\le c_{\rm raw}$ with $Tc_{\rm raw}\le C_\Theta E_p$. The reference-depth estimate gives $T\sum_q A(q)\log q\le C_{\rm ref}E_p$, where $E_p=fmbL_x\log\log x$ in the notation of the nonterminal window. On the common late threshold, therefore, $T\mathcal C(e',t)\le(C_\Theta+C_{\rm ref})E_p$. The fixed section and its support can vary with $Z$. The constants and threshold are uniform over the admissible members of the two estimates. [Original comparison and common threshold][total] · [Key and flat terms in the raw cost][road]

Assume now the normal finite-type framed charts and lifting of original traits, the transverse tests realizing their divisors, and the horizontal order comparison of [the normalized blowup formula](PERIOD_CARRYING_THETA_ORDERS.md#finitely-many-tests-for-the-remaining-relative-finite-place-cost). In a marked trivialization $I=(s_i)$ for the list of FSG5. For a nonempty vertical fibre on the normalized blowup let
$$
 b_\lambda=\max_{\Delta\mid\lambda}
 \frac{8\operatorname{ord}_\Delta(I)-\operatorname{ord}_\Delta(\Theta)}
      {8\operatorname{ord}_\Delta(\varpi_\lambda)}.
$$
A transverse trait for each prime divisor $\Delta$ in that fibre gives $b_\lambda\le e'_\lambda$ by FVC1. The horizontal comparison makes $c_\lambda=\max(0,b_\lambda)$ the least nonnegative loss valid on all those charts. In particular $c_\lambda=0$ whenever $e_\lambda+v_\lambda(q)A(q)\le0$. This includes every $\lambda$ outside the support of the raw allowance and the places above the reference primes. At these places $\Theta I^{-8}$ has nonnegative order on every relevant trait. The excluded support is finite for the individual member. Bounding $\sum c_\lambda\log N\lambda/a$ separately would require control of the positive parts. The signed total above is the cost used in the multiplication estimate.

<!--
% END FVC2
-->

[ref]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Foundations/NonnegOfMemCStarSet.lean#L268-L280
[def]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Divisors/SemiposAtOfPositive.lean#L39-L70
[depth]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/CarryingSectionIntegralFrame.lean#L101-L143
[subtract]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/CarryingSectionIntegralFrame.lean#L145-L194
[carrier]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/ThetaCorrespondence/ThetaPairLifts/HodgeBundleWeights/ExistsSectionBoundedByBergmanKernel.lean#L70-L111
[cost]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Definitions/Divisors/SemiposAtOfPositive.lean#L26-L30
[spread]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/CarryingSectionIntegralFrame.lean#L53-L93
[total]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AbelianVarietyTheory/Proofs/DivisorProofs/CarryingSectionIntegralFrame.lean#L172-L206
[road]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L54424-L54461
