# Returning the Gaussian estimate to the original height window

The Gaussian count is a statement about one rational character module. The height estimate needs the logarithmic order of a group on $E$ at the same $q,d,h$ as the other estimates. At a fixed odd coefficient prime dividing the character order, these are different integral modules. We make the return to $E$ without using projectors for that odd part of its Galois group.

## The integral transfer at the fixed primes

<!--
% BEGIN GWW1
-->

<span id="claim:GWW1"></span>Assume the common Gaussian marked endpoints specified in GMP1–4 for the high-dyadic twist-one characters of XPM3 at the finite exceptional set $P_\chi$. Then on every sufficiently late original window and for every fixed $\delta>0$,
$$
           \sum_{\ell\in P_\chi}\log |Q_{\ell,1}|
                         \le \exp(\delta x^\varepsilon).
$$
Here $Q_{\ell,1}=S^+_{\ell,1}/(S^+_{\ell,1})^G$ as in ETS38. The arithmetic assumption concerns the same mark for the finite-index characteristic-polynomial identity and the characteristic-zero attachment with its specified ordinary local data. The bound uses the point rigidity of GTL1–2 and the uniform character bound of GIC5 derived from these endpoints. [Original individual bound][countv] · [Gaussian strict length](GAUSSIAN_INTEGRAL_COUNT.md#claim:GIC5)

Fix $0<\beta<1/5$, for instance $\beta=1/10$. Let $B$ be the largest integer with $2^B\le x^{\beta\varepsilon}$ and form the cutoff field and $H$ of RLC4. They can be chosen before dealing with the separate exceptional primes. At an odd prime the projector $e_H=|H|^{-1}\sum_{h\in H}h$ is integral, since $H$ is a $2$-group. RLC4 bounds the sum of the orders in logarithms on $e_H Q_{\ell,1}$. In the complementary summand each contributing character has dyadic conductor exponent greater than $B$. Indeed being trivial on $H$ is equivalent to factoring through the cyclotomic modulus with dyadic conductor truncated at $B$. Eventually every character in the complementary summand exceeds the XPM3 and XPM5 thresholds for all the finitely many $\ell$. The common-mark hypothesis therefore gives the estimate of GIC5 for every one of these characters, including ramified and $\ell$-primary finite characters. [Cutoff by a group of order a power of two](RESONANT_LOW_CONDUCTOR_CHARACTERS.md#claim:RLC4) · [Effective vanishing](EXCEPTIONAL_PRIMES_ON_THE_MOVING_HOST.md#claim:XPM5)

To compare sizes, work over a coefficient DVR $O$ containing the host character values; normalize lengths by $e_O=v_O(\ell)$. The two maps of XPM1 between $Q_{\ell,1}\otimes O$ and the direct sum of rational character modules commute with $e_H$ (on a character it acts by zero or one). Restrict them by $1-e_H$. Their composites still equal $n\ell^u$ where $n=[E:\mathbf Q]$, $u=1$ if $\ell\mid n$ and $u=0$ otherwise. In particular the cokernel of the map from the direct sum to the host summand is killed by $n\ell^u$. It has at most the number of generators of the host group. RSE1 and $v_\ell(n)\le v_\ell(o)$ thus give a polynomial-in-$x$ bound for the error in the normalized log order exactly as in XPM1. This comparison works at every odd divisor of $o$.

There are at most $n\le N$ characters. GTL3 and GIC5 bound the normalized logarithmic order of each by $C_\chi N^{19}$. Thus the entire high-conductor subtotal is at most $C_{\chi,P}N^{20}$ plus a polynomial in $x$. Its logarithm is $o(x^\varepsilon)$ on the original window. Combine it with RLC4, using a smaller fixed allowance for the two summands, to obtain the assertion. [Original comparison on the window][roadmaptransfer] · [Integral error bound](EXCEPTIONAL_PRIMES_ON_THE_MOVING_HOST.md#claim:XPM1)

<!--
% END GWW1
-->

## The character, twist and prime ranges in the height

<!--
% BEGIN GWW2
-->

<span id="claim:GWW2"></span>With the conductor-one and nonresonant estimates used in ETS38–39 and the common Gaussian endpoints of GWW1, the required Selmer height bound holds for each fixed primitive Dirichlet character on a single original window through $e<\lfloor x^{401}\rfloor$. The rank-four part uses the same transfer, local compatibility and automorphic attachment theorems as RCW2 and RCT5. [Original division into arithmetic cases][cases] · [Original final character bound][window]

The dyadic contribution is already bounded on that host by TW8 and ETS21–22. For odd primes ETS18 supplies the bound for the sign $c=(-1)^{e+1}$. On the other sign use the exact sequence with subgroup $(S^+_{\ell,e})^G$ and quotient $Q_{\ell,e}$. The conductor-one theorem transfers to the invariant subgroup by ETS38 at the original auxiliary primes and dyadic layer. Of the quotient at primes outside $P_\chi$, the nonresonant pairs are covered by ETS39 and the resonant pairs, including low dyadic conductor, by RLC3. At $\ell\in P_\chi$, $e\ge2$, the four moving quadratic inertia projectors are integral. ETS41 covers the trivial sign pair, and OQD4 covers the other three. At $e=1$ use GWW1. These contributions exhaust the odd groups and retain the margins of the original height estimate: every additional polynomial-in-$Nt$ subtotal has logarithm $o(x^\varepsilon)$, and every subtotal allowing arbitrary fixed positive $\delta$ may use a smaller fixed allowance before addition. This conclusion is a reduction to the specified inputs, including the linked Gaussian comparison. It concerns the Selmer part of the height calculation. [Invariant and nonresonant parts](EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS39) · [Varying resonant part](RESONANT_LOW_CONDUCTOR_CHARACTERS.md#claim:RLC3) · [Fixed primes in higher twists](ORDINARY_QUADRATIC_DESCENT.md#claim:OQD4)

<!--
% END GWW2
-->

## Using the linked-frame theorem in the Roadmap

<!--
% BEGIN GWW3
-->

<span id="claim:GWW3"></span>There is a precise external input that discharges the Gaussian hypothesis of GWW2. Use Roadmap B6.51a with its stated hypotheses $\mathscr H$ for ranks two and three on the linked CM frame of GLE1. The source collects $h_N$, the cited published inputs of B6.05ca, weak unitary descent at the specified ranks and levels, and B6.06a,b,d,e in $\mathscr H$. These last results concern finite multiplicity, the count and conjugation of constituents, the totally real and cyclic inputs, and the totally real rank-two attachment. This use of B6.51a imports its linked ordinary component and classicality proof into the present argument. [Standing hypotheses of the external theorem][H] · [The two outputs of B6.51a][linked] · [The rank-specific comparison](GAUSSIAN_LINKED_ENDPOINTS.md#claim:GLE4)

Fix the coefficient embedding and a place over $\ell$ before applying GLE1. It gives one link and one mark with the global degree $d>3C_0+7$ and all local degrees $d_v>5$. GLE2 transports the actual ordinary points, including their inertia characters, along this link. The equal-characteristic clause of B6.51a applies in rank three because those inertia characters kill the kernel of $\bar\Psi$. Its polynomial on the sign kernel of the link pulls back to the required polynomial on $G_L$, a single finite-index subgroup for all the points. For a characteristic-zero point irreducible on every open subgroup of $G_K$, its restriction to $G_L$ is irreducible. The other clause of B6.51a supplies a cuspidal attachment with witness for its twist by $\varepsilon_\ell^{-1}$. GLE5 verifies local flag separation on this very extension and the comparison for descent to $K$. The two distinguished levels used for the local witness concern this same arithmetic point. This gives the characteristic-zero clause at the original mark. The original composition in B6.52(4) makes the same specialization. [Original composition of the marked endpoints][original] · [Roadmap Gaussian descent][down] · [Comparison of local witnesses](GAUSSIAN_LINKED_ENDPOINTS.md#claim:GLE5)

No bound for the index $[G_K:G_L]$ enters GWW1: the integer controlling trace valuations uses the fixed Gaussian field and level $N$. With this external theorem and the two estimates named in GWW2, the arithmetic height contribution for a fixed general character is therefore accounted for on the original interval. For an independent reconstruction of B6.51a, GLE4 records the Hecke support assertions on the rank-two and rank-three rings which the external proof supplies, including the step across two-block components.

<!--
% END GWW3
-->

[countv]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/CountVOf.lean#L33-L60
[roadmaptransfer]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38807-L38821
[cases]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/Cases.lean#L8-L48
[window]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/HeightAndVanishing/JointWinOfCounts.lean#L16-L33
[H]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L12326-L12449
[linked]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L14300-L14307
[original]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/DnHost.lean#L17-L67
[down]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40835-L40843
