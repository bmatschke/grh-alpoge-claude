# The outer block and the diagonal orbits of Gaussian points

Consider the Gaussian frame of XPM3 at an odd exceptional prime $\ell$. Let $K=\mathbf Q(i)$, let $c$ be the chosen complex conjugation and write $\eta=\eta_4$. The diagonal of the distinguished point on $G_K$ is $(\Psi,1,\Psi^{-1})$, with $\Psi(c)=1$. The torus $D(t)=\operatorname{diag}(t,1,t^{-1})$ gives the weights on matrix entries. A point at which some positive and some negative weight coordinates are nonzero will be called two-sided. The proof below identifies the points that can occur in the integral intersection estimate. It uses the residual vanishing of XPM5 at exactly one weight.

## Which invariant subspaces can occur?

<!--
% BEGIN GBO1
-->

<span id="claim:GBO1"></span>For a two-sided characteristic-zero point with the Gaussian normalization, the matrix representation on $G_K$ is either absolutely irreducible or the direct sum of the middle character and an irreducible block on the two outer coordinates. In the latter case both outer off-diagonal entries are nonzero somewhere on $G_K$. [Original coordinate classification][shape] · [Finite integral realization](GAUSSIAN_MARKED_FINITE_POINTS.md#claim:GMP3)

To see this, use the torus conjugation of GMP3 to put the point over a finite coefficient DVR $A$. This scales the entries by nonzero factors and preserves the two weight signs. Write $J$ for the reverse identity matrix. For $g\in G_K$ put $g^*=cg^{-1}c$. Normalization at $c$ and polarization give $r(g^*)=Jr(g)^tJ$. At the common marking $g_1$, the two marked off-diagonal equations and this reflection give
$$
 r(g_1)-r(g_1^*)=\operatorname{diag}(z,0,-z),\qquad
 \bar z=\bar\Psi(g_1)-\bar\Psi(g_1)^{-1}\ne0 .
$$
The three eigenvalues are distinct. Any subspace invariant under the sign kernel is thus spanned by a subset of the coordinate axes, even after extending the fraction field. Vanishing of the $ij$ entry on the whole sign kernel also gives vanishing of the $(2-j,2-i)$ entry. The line $0$ or the plane $01$ forces a globally upper triangular action, and the line $2$ or the plane $12$ forces the lower triangular action. The matrix at $c$ is the identity, so these zero entries persist on the other coset. All coordinate generators of the opposite strict weight sign then vanish. If the invariant space is the middle line or the outer plane, reflection kills all four entries between the middle and the two outer axes. On the outer block, failure of either off-diagonal direction would again make the whole point triangular. The marking separates the two outer lines and neither is invariant when both directions occur. This proves the classification. [The integral model and its weight action][classify]

<!--
% END GBO1
-->

## A primitive outer entry gives a forbidden residual class

<!--
% BEGIN GBO2
-->

<span id="claim:GBO2"></span>Above the high-dyadic cutoff of XPM5, the outer block in GBO1 cannot occur. Thus each two-sided characteristic-zero point on this Gaussian frame is Type I. This also applies when there are primes $v\ne\ell$ at which $\vartheta$ has nontrivial $\ell$-primary inertia. [Original normalized cocycle][coc] · [Local column identity][loc] · [Formal exclusion][classify]

Suppose the block occurs and choose a nonzero $20$ entry $u$ of smallest valuation among all matrix values. The valuation is discrete. Put $b(g)=r(g)_{20}/u\in A$ on the entire framed group, where $r(g)$ denotes the matrix part. One value of $b$ is a unit. Division on the ideal $uA$ is continuous, so $\bar b$ is a continuous function to the residue field. For
$B=\left(\begin{smallmatrix}a&v\\u b&d\end{smallmatrix}\right)$ on the outer plane, the involution $B\mapsto J_2 B^{-t}J_2$ sends it to
$\left(\begin{smallmatrix}a&-v\\-u b&d\end{smallmatrix}\right)/\det B$. The residual outer determinant is one on both cosets. The product law therefore gives
$$
 \bar b(gh)=\bar b(g)\bar\Psi(h)
              +\eta(g)\bar\Psi(g)^{-1}\bar b(h).
$$
Hence $y(g)=\bar b(g)/\bar\Psi(g)$ is a cocycle for $\eta\bar\Psi^{-2}$, the residual weight $-2$ line. It vanishes at $c$ and on the specified inertia kernels outside $T_b$ because the entire matrix part there is the identity. [Primitivity and continuity in the original argument][primitive]

It remains to check the **full local coboundary** at a marked place. For $v\in T_b$, let $H\equiv1$ modulo the maximal ideal carry the local upper flag into the chosen basis. At an extra prime in $S_b$ the local matrix in that flag is diagonal. For $g$ in the local sign kernel, its first flag vector is an eigenvector. The $0$ and $2$ components of this assertion, with $r(g)_{21}=0$, give
$$
 u b(g) H_{00}^2=H_{20} V(g),\qquad
 V(g)=\sum_{j=0}^2r(g)_{0j}H_{j0}-H_{00}r(g)_{22}.
$$
Here $\bar V(g)=\bar\Psi(g)-\bar\Psi(g)^{-1}$. For the local marking $s=x_v$ of XPM3 this is nonzero. Multiply the identity for $g$ by $V(s)$ and the identity for $s$ by $V(g)$, and subtract. The factors $uH_{00}^2$ cancel in the DVR *before* reduction. Consequently
$$
 y(g)=\frac{\bar b(s)}{\bar V(s)}\,(1-\bar\Psi(g)^{-2}) .
$$
This is a coboundary on $D_v\cap G_K$. Its cohomology class on $D_v$ restricts to zero across an extension of index at most two. Restriction is injective in degree one here by restriction and corestriction since $\ell$ is odd. Thus $y$ has the required local coboundary at every marked place. [The mark at every extra place](EXCEPTIONAL_PRIMES_ON_THE_MOVING_HOST.md#claim:XPM3)

XPM5, also after a finite extension of the residue field, now gives $y(g)=(1-\eta(g)\bar\Psi(g)^{-2})a$ globally. Evaluation at $c$ yields $0=2a$, so $y$ is identically zero. This contradicts the unit value of $b$. The only coefficient bound used in excluding the block is the one that gives this residual Selmer vanishing. [Effective residual vanishing](EXCEPTIONAL_PRIMES_ON_THE_MOVING_HOST.md#claim:XPM5)

<!--
% END GBO2
-->

## Counting up to the marked torus

<!--
% BEGIN GBO3
-->

<span id="claim:GBO3"></span>Two normalized Type I points with isomorphic matrix representations over $G_K$ belong to one $D(t)$-orbit. If every allowed tangent is inner on $G_K$, the tangent space at such a normalized point has dimension at most one. Consequently its infinitesimal ambiguity and the possible repetition of a Hecke label are accounted for by precisely the same torus. [Original classification of conjugate points][iso] · [Original tangent orbit calculation][tang]

Use the finite integral realization of GMP3 for each point. An intertwiner $S$ on $G_K$ intertwines their marking differences $Z$ and $Z'$. Their spectra are $(z,0,-z)$ and $(z',0,-z')$ with $z,z'$ both reducing to $\bar\Psi(g_1)-\bar\Psi(g_1)^{-1}$. This residue is different from its negative. Equality of the two spectra therefore forces $z'=z$, and the eigenlines give $S=\operatorname{diag}(a,b,d)$. Since both representations have multiplier $\eta$ and matrix part one at $c$, applying the polarized involution to $S$ gives another intertwiner on $G_K$. By absolute irreducibility these are proportional. Equivalently $S^tJS$ is proportional to $J$, which says $ad=b^2$. Dividing $S$ by $b$ gives $D(a/b)$. This torus element preserves the matrix part at $c$, so it intertwines the points on the full group. Since the homogeneous coordinates come from matrix entries, it also intertwines their two points of the graded algebra.

For a tangent, write its restriction to $G_K$ as $[X,r(g)]$ by the assumed innerness. The first-order change of the marking difference is $[X,Z]$, and that change is diagonal by the two marking equations. A commutator with a diagonal matrix has diagonal zero. Distinct marking eigenvalues imply $X$ itself is diagonal. The derivative of the polarization says that $X+JX^tJ$ centralizes the matrix representation on $G_K$. Again Schur's lemma makes this a scalar, so $X_{00}+X_{22}=2X_{11}$. Removing the scalar $X_{11}I$ leaves a multiple of $\operatorname{diag}(1,0,-1)$. Hence every allowed tangent acts on a coordinate of weight $j$ as a scalar times $j$ times its value. Conversely the torus conjugations preserve the frame, mark and integral grading, so their derivative gives this tangent at any two-sided point. [Normalized action on the matrix coordinates][tang]

<!--
% END GBO3
-->
[shape]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeGroups/ExistsCoordOfNotMatIrr.lean#L45-L123
[classify]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/TypeIOfTwoSigned.lean#L476-L579
[coc]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/TypeIOfTwoSigned.lean#L186-L252
[loc]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/TypeIOfTwoSigned.lean#L263-L319
[primitive]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/TypeIOfTwoSigned.lean#L320-L358
[iso]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/NormTwoEqOne.lean#L32-L55
[tang]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/ContinuousCompOfFilteredContinuity.lean#L262-L399
