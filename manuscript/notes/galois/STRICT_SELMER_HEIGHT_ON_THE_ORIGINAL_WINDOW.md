# The full strict Selmer sum on one window for each Dirichlet character

<!--
% BEGIN SWH1
-->

<span id="claim:SWH1"></span>Fix a primitive Dirichlet character $\chi$ and the window parameters of ETS21–22. On the arithmetic inputs of the ordinary Hecke comparisons in ranks two, three and four and of the stated crystalline and automorphic theorems, the manuscript obtains the following estimate. For every fixed $\delta>0$, uniformly on a single original simultaneous interval for all sufficiently large window parameters,
$$
 \sum_{\ell\ {\rm prime}}\ \sum_{1\le e<\lfloor x^{401}\rfloor}
          \log|\mathcal S_\ell(E,e)|\ \le\ \exp(\delta x^\varepsilon).
$$
Here $E=E_1M_\chi$ is the original host, with both moving quadratic factors and the chosen dyadic layer. The same bound holds with any finite set of coefficient primes and any smaller cutoff. [Original strict sum and its interval][final] · [The division into prime and twist cases][cases]

Take $t=\lfloor x^{401}\rfloor$, $F=E_1$ and $G=\operatorname{Gal}(E/F)$. The groups are finite by ETS7–9 and ETS18–22. At $2$ use TW8 on $E$. At odd primes use the two idempotents for complex conjugation. ETS18 bounds the whole contribution from the sign $c=(-1)^{e+1}$ by $([E:\mathbf Q]+1)t^2\log(tN)$. For the other sign write $S^+=\mathcal S_\ell(E,e)^{c=(-1)^e}$ and use the exact order identity
$$
 \log |S^+|=\log |(S^+)^G|+\log |S^+/(S^+)^G|.
$$
The invariant term is bounded by the absolute strict group on $F$ and the integral restriction error of ETS38. That error, summed over all odd primes and twists, is at most
$$
 (t-1)\bigl(1+[F:\mathbf Q](1+\omega(f))\bigr)\log |G|,
$$
where $f$ is the conductor of $M_\chi$. It is polynomial in the parameters of the original window. CSS4 supplies the absolute sum on this very $F$, at the primes $q,d$ already selected for $\chi$. The conductor-one calculation includes the identity character and the full fixed-prime groups on the real dyadic subfield. In particular the use of ETS38 also covers the primes dividing $|G|$. [Conductor-one bound with the original primes](CONDUCTOR_ONE_STRICT_SUM.md#claim:CSS4) · [Integral comparison at primes dividing the extension degree](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS38)

For the quotient at $\ell\notin P_\chi$, use NRW1 when $\ell-1\nmid2e$ and RLC3 when $\ell-1\mid2e$. The former counts both the irreducible point and the two-dimensional outer corner. The latter uses the even-order Hilbert seed or the odd-order seed according to the character. For $\ell\in P_\chi$, GWW2 combines ETS40–41 for the part trivial on the moving inertia groups with the three nontrivial moving signs. Those signs are bounded by the rank-four calculation at $e\ge2$, and by the low-conductor comparison and the Gaussian integral bound at $e=1$. LAE2–3 supply the two Gaussian arithmetic point assertions used there at the same mark. [Nonresonant primes](NONRESONANT_WINDOW_SUM.md#claim:NRW1) · [Varying resonant primes](RESONANT_LOW_CONDUCTOR_CHARACTERS.md#claim:RLC3) · [Fixed primes and common Gaussian endpoints](GAUSSIAN_TWIST_ONE_WINDOW.md#claim:GWW2) · [Ordinary Hecke occurrence](LINKED_ARITHMETIC_ENDPOINTS.md#claim:LAE3)

Choose the finite exceptional sets, the fields used for the character counts, the fixed test primes in the nonresonant estimate and the reference towers in CSS3 before selecting the interval. The fitted fields for the individual characters are then chosen on the resulting host. Their degrees do not enter the uniform counting bounds. The layer used in CSS4 and at $2$ is the same layer used above. CSS4 and GWW2 allow arbitrarily small fixed exponential margins, while the logarithms of the remaining polynomial majorants are $o(x^\varepsilon)$. Apply the estimates with a smaller positive margin and absorb the finite sum by increasing the common threshold. Restriction to fewer primes or twists follows by nonnegativity. In the height argument the choice $\delta=1/2$ suffices. This supplies the numerical strict Selmer input to the period estimate. The construction of the fitted modular level and the estimates for the full Gram operators are separate inputs to that estimate.

<!--
% END SWH1
-->

[cases]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/Cases.lean#L8-L48
[final]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/JointWinOfCounts.lean#L16-L33
