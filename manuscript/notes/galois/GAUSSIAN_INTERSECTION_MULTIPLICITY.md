# The Gaussian intersection with variables of weight two

In the Gaussian chart the number of variables and equations of weight $-2$ can both be positive. Weight $2$ can have more than one variable. We give the intersection estimate with these variables present. The proof uses the Koszul recursion and the horizontal length calculation explained in RIM2–4. The extra variables enter the lower estimate through an explicit Hilbert series. Their equations also enter the support argument in the upper estimate.

Let $O$ be the coefficient DVR with uniformizer $\pi$. Write $B=A_0$ for the weight-zero part of the graded algebra of homogeneous series in the marked power series chart $A$, taking finite sums of weights. The base augmentation is $x:A\to O$. Use the rational chart at $x$ with variables and homogeneous equations of the following weights. Padding by zero equations is allowed.
$$
\begin{array}{c|ccccc}
 \text{weight}&-2&-1&0&1&2\\ \hline
 \text{variables}&s&r&m&r'+1&s'+1\\
 \text{equations}&G_1,\ldots,G_s&F_1,\ldots,F_{r+1}&Z_1,\ldots,Z_m&
                 E_1,\ldots,E_{r'}&E'_1,\ldots,E'_{s'}
\end{array}
$$
Assume $r\ge1$ and that the equations in each nonpositive weight span its rational cotangent space. Let $I$ be their ideal together with the positive equations. Assume the image of $B$ in $A/I$ is finite over $O$, the base point is the unique fixed geometric point, and the tangent space at every two-sided geometric point has dimension at most one. We use an invariant $a\in B\cap\ker x$ nonvanishing at these points, such as the difference of the two Frobenius traces. All geometric points below are taken over an algebraic closure of the fraction field of $O$.

## Leading terms with all four nonzero weights

<!--
% BEGIN GIM1
-->

<span id="claim:GIM1"></span>Write $\mathfrak a=\ker x$. In the torsion-free weight $-1$ part of $\mathfrak a/\mathfrak a^2$, choose Smith bases in which the classes of the $F_i$ are $\pi^{b_1}y_1,\ldots,\pi^{b_r}y_r,0$. Rational spanning and the linear term identification in the chart give rank $r$ and finite $b_i\ge0$. The quotient length is $\sum b_i$. Use the $Z_i$ as weight-zero coordinates in the rational formal chart and set them equal to zero, giving the map $\phi$ to a power series domain. If $\phi(a)=0$, add to $a$ the product of an $F_i$ with nonzero linear term and a weight-one element with nonzero linear term. This preserves its values modulo $I$ and makes $\phi(a)\ne0$. This is the construction of RIM1 with $s$ negative and $s'+1$ positive variables of absolute weight two. [Original chart][ift] · [Original leading monomial construction][leading]

Use the same three-graded algebra as in RIM1. Its coefficient modules in the three unit directions are $A_{-2}, A_2$ and $BF_{r+1}^2+A_{-2}^2A_2$. They are finite over $B$ by taking coordinatewise minimal monomials of a given weight. Let $M$ be the image after applying $\phi$ on coefficients. For chart monomials write $u,v$ for total absolute negative and positive weights. In degree $d=(d_0,d_1,d_2)$ the least possible pair of weights is
$$
 u=2d_0+4d_2,\qquad v=2d_1+2d_2 .
$$
Indeed $F_{r+1}$ has zero linear part; a term of weight $-1$ with total negative weight one would be linear after the $Z_i$ are removed. All pairs of weights in a fixed degree have the same difference $v-u$. Keeping the terms at the indicated pair is multiplicative. An invariant with zero constant term has equal positive $u,v$, so the leading-term image $P$ is a quotient of $M/aM$.

Each $P_d$ is a finite free $O$-module. Its coefficients lie in a polynomial space over the fraction field and $B$ acts through $O$. Over the fraction field every monomial of the indicated bidegree occurs in its span. For a variable of weight $\pm1$, take a lift with that linear term. For a variable of weight $\pm2$, its lift at absolute weight two can also have a quadratic in same-sign weight-one variables. Subtract products of the preceding lifts to isolate the variable. This gives every block of total absolute weight two on either side. Pair the weight-one variables in an even-weight monomial and keep each weight-two variable as a block. Reserve $d_0$ negative blocks and $d_1$ positive blocks for the first two directions. The remaining $2d_2$ negative and $d_2$ positive blocks come from $A_{-2}^2A_2$. Thus the rank is exactly the coefficient of $X^uY^v$ in
$$
 H(X,Y)=\frac{1}{(1-X)^r(1-X^2)^s(1-Y)^{r'+1}(1-Y^2)^{s'+1}} .
$$
[Original graded piece and lattice rank][rank] · [Origin lattice](RANK_FOUR_INTERSECTION_MULTIPLICITY.md#claim:RIM1)

<!--
% END GIM1
-->

## The lower intersection number

<!--
% BEGIN GIM2
-->

<span id="claim:GIM2"></span>In the three directions use the lists of sections
$$
 (F_1^2,\ldots,F_r^2,G_1,\ldots,G_s),\qquad
 (E_1^2,\ldots,E_{r'}^2,E'_1,\ldots,E'_{s'}),\qquad (F_{r+1}^2).
$$
Denote their concatenation by $\mathbf t$, with the formal variable of the relevant unit multidegree understood. For large $d$ the Koszul characteristic of these sections on $M/aM$ is at least $2^{r+r'}\sum_i b_i$. [Original origin multiplicity][lower] · [Koszul recursion][char]

For the length calculation use the admissibility established in GIM3 by a support argument independent of this lower bound. Removing a scalar $\pi^{2b_i}$ from the section $F_i^2$ on $P$ changes its characteristic by $2b_i$ times the characteristic of the other sections on $P/\pi P$. This follows by factoring the multiplication by $\pi^{2b_i}y_i^2$ into its two multiplications and applying the exact sequences of the Koszul complexes. Multiplication by $\pi$ on $P$ is injective and its successive quotients give the same complex over the residue field. Each replacement enlarges the section ideal and preserves admissibility. To compute the characteristic over the residue field, take the alternating sum of the dimensions of the complex terms. Removing one first-direction section leaves $r-1+s$, $r'+s'$, and one section in the three directions. GIM1 gives the coefficient of $X^uY^v$ in
$$
 H(X,Y)(1-X^2)^{r-1+s}(1-Y^2)^{r'+s'}(1-X^4Y^2).
$$
All dependence on $s,s'$ cancels. After factoring $(1+X)^{r-1}(1+Y)^{r'}$ the remaining expression is
$$
 \frac1{(1-X)(1-Y)}
 +\frac{Y^2(1+X+X^2+X^3)}{(1-Y)(1-Y^2)} .
$$
For large $u$ the second term including its prefactor contributes zero. For large $u,v$ the first gives $2^{r-1+r'}$. Thus the total from the removed scalars is $2^{r+r'}\sum b_i$. The characteristic after all removals, and the characteristic on the kernel of $M/aM\to P$, are eventually nonnegative by the graded prime filtration argument of RIM2. Additivity gives the claimed lower bound. [Original finite-difference evaluation][degree] · [Eventual nonnegativity](RANK_FOUR_INTERSECTION_MULTIPLICITY.md#claim:RIM2)

<!--
% END GIM2
-->

## Support with the even equations and the horizontal bound

<!--
% BEGIN GIM3
-->

<span id="claim:GIM3"></span>With $v_O(\pi)=1$, choose one point $\rho$ from each two-sided torus orbit. There are finitely many and
$$
 \operatorname{length}_O C_{-1}(F)=\sum_i b_i
                 \ \le\ 2\sum_{\rho}v_O(a(\rho)).
$$
Here $C_{-1}(F)$ is the saturated cotangent quotient of GIM1. We check the support and multiplicity calculations affected by the additional even-weight equations. [Original support test][admit] · [Original two-sided bound][upper]

Let $L=I\cap B$, $D=A_{-2}A_2\subset B$, and $W_d=(M/\mathbf tM)_d$. For a prime of the three-graded ring containing the chart kernel and the sections, and avoiding the product of the three positive direction ideals, choose $fT_0,gT_1,hT_2$ outside the prime, one generator in each direction. As in RIM3, multiply $F_{r+1}^2T_0$ by $hT_2$ and interchange their coefficient factors to put $F_{r+1}^2T_0$ in the prime. For a weight-zero multiple $cG_i$, multiply by $fT_0$ to get $(cf)(G_iT_0)$, which lies in the prime. The analogous multiplication by $gT_1$ treats $cE'_i$. For an odd equation use the square of its weight-zero multiple. The $Z_i$ vanish in the chart, hence the prime contains $L$.

If its contraction contains $D$ and omits $\pi$, RIM3 constructs, over the same characteristic-zero value of $B$, a fixed point and a point of each strict sign by sending all opposite-sign homogeneous elements to zero. The construction still works with even-weight variables. In a monomial of weight $-2n$ one can extract $n$ blocks of weight $-2$ from negative variables, since each has absolute weight one or two; the leftover monomial has weight zero. For a homogeneous series group its monomials by the extracted blocks. For a fixed $n$ there are finitely many such choices in the finite variable set, and each group of remainders is a convergent series in weight zero. Hence $A_{-2n}=A_{-2}^n$ for $n>0$, and the positive identity follows in the same way. In the construction on the even subring the surviving-sign even equations now vanish by $G_iT_0$ or $E'_iT_1$; the odd equations vanish because their squares do. Lying over extends to the whole algebra, where every homogeneous generator has a square in the even subring. The fixed point must be $x$ by uniqueness. At a negative point over this value of $B$, any product in $\mathfrak a^2$ of weight $-1$ vanishes, since a product with only strictly negative factors has weight at most $-2$. The rational linear terms of the $F_i$ force all weight $-1$ values to be zero. At weight $-2$ the only new possibility is the product of two weight $-1$ factors, also zero. The linear terms of the $G_i$ then force $f=0$, contradicting its choice. Thus a prime above $D$ contains $\pi$ and contracts to the maximal ideal of $B$, since $B/L$ is finite local over $O$. [Support and sign construction](RANK_FOUR_INTERSECTION_MULTIPLICITY.md#claim:RIM3) · [Original even-weight power identity][evenpow]

The radical argument of RIM3 now gives $L^k W_d=0$ and $\mathfrak m_B^k W_d\subset DW_d$ for some $k$ in large degrees. Consequently $W_d$ is finite over $O$ and every horizontal prime in its support has $fg$ invertible for some $f,g$ of opposite weights $-2,2$. Over each such prime the weight-zero projection splits the inclusion of $B/L$ into $A/I$, hence its geometric fibre is nonempty. Every point there is two-sided and $a$ has nonzero value. This gives the admissibility of $(\mathbf t,a)$ by the same prime test. Each geometric slice $f=1,g\ne0$ is of finite type with zero tangent space, since the orbit tangent changes $f$ by $-2f$. It is finite and reduced. Finitely many $f,g$ suffice to cover the two-sided points up to rescaling, using squares of any surviving weight-one coordinates.

After adjoining a square root of the invertible $f$, the corresponding open set is the product of the slice with the one-dimensional torus. The local weight-zero algebra at the horizontal prime is therefore a field, and each localized weight piece has dimension at most one over that field. Indeed for a nonzero homogeneous $u$ of weight $j$, choose a power of $f$ of weight $-2j$. Its product with $u^2$ is a nonzero scalar by reducedness. Applying the same scalar comparison to $u$ times any other element of weight $j$ proves the assertion. The three coefficient modules after localization have bases $f,g,f^2g$. Dividing each large-degree relation by its corresponding basis leaves the weight-zero relations of $I$ with all odd equations squared, the even equations present to their original first power, and the $Z_i$ already zero. Replacing an equation $w$ by $w^2$ at most doubles the maximum length of a weight piece by filtering its quotient by $(w)/(w^2)$. Hence the local length of $W_d$ is at most $2^{r+1+r'}$; there is no extra factor from the $s+s'$ even equations. [Original local weight length][one] · [Squaring the odd equations][allsq]

The vertical factors in a prime filtration of $W_d$ contribute zero to the characteristic of multiplication by $a$. Each horizontal factor contributes the valuation of a field norm, or the sum of the valuations of $a$ at its coefficient embeddings. All embeddings are covered by restrictions of the two-sided orbit representatives, and these valuations are nonnegative by integrality over $O$. The upper bound is thus $2^{r+1+r'}\sum_\rho v_O(a(\rho))$. Since $a$ acts injectively on the chart image, the Koszul recursion and eventual nonnegativity bound the characteristic in GIM2 by this upper bound just as in RIM4. Divide by $2^{r+r'}$ to obtain the displayed inequality. [Determinant and valuations][det] · [Horizontal multiplicities](RANK_FOUR_INTERSECTION_MULTIPLICITY.md#claim:RIM4)

<!--
% END GIM3
-->
[ift]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CommutativeAlgebra/GradedModulesLength/IftSubstLow.lean#L93-L114
[leading]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CommutativeAlgebra/GradedModulesLength/ChartLeadingWeightTwo.lean#L381-L391
[rank]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CommutativeAlgebra/GradedModulesLength/ReesGradedPieceSurjection.lean#L199-L225
[lower]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CommutativeAlgebra/GradedModulesLength/AdmissibleMonoIdeal.lean#L191-L216
[char]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CommutativeAlgebra/GradedModulesLength/LaDifPerm.lean#L77-L99
[degree]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CommutativeAlgebra/GradedModulesLength/FrobeniusInclusionXEqMulQ.lean#L206-L235
[admit]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CommutativeAlgebra/GradedModulesLength/AdmissibilityHolds.lean#L30-L77
[upper]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CommutativeAlgebra/GradedModulesLength/TwoSigned.lean#L17-L62
[evenpow]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CommutativeAlgebra/GradedModulesLength/OzTwoMulEqPow.lean#L117-L127
[one]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CommutativeAlgebra/GradedModulesLength/LocLenQuotientWeightPieceLeOne.lean#L70-L99
[allsq]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CommutativeAlgebra/GradedModulesLength/LocLenAPieceIdeal2LeTwoPow.lean#L69-L115
[det]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CommutativeAlgebra/GradedModulesLength/LengthQuotientSpanEqFinsumValuation.lean#L115-L140
