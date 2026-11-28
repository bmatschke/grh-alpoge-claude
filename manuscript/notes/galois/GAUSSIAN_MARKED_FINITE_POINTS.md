# Finite points of the marked Gaussian deformation ring

Let $K=\mathbf Q(i)$, $\eta=\eta_4$, $\Psi=\epsilon_\ell^e\vartheta$, with $\ell$ odd and $e\ge1$. At the fixed exceptional primes of RLC5 one takes $e=1$ and the high-dyadic host of XPM3. Write $O$ for the coefficient DVR, $k$ for its residue field, and $w=(1,0,-1)$. The Gaussian frame has a sign, an ordinary flag at $\ell$ and diagonal local conditions at the other places where the finite character has nontrivial $\ell$-primary inertia. It kills the specified inertia kernels at the other ramified places. The local separating elements required below were constructed on this actual host in XPM3. [Host tests][xpm] · [Subgroup of the exceptional-prime sum][rlc]

We use precisely the following endpoint input. One mark $g_1\in G_K$ has $\bar\Psi(g_1)^2\ne1$. On one finite-index subgroup, all the normalized ordinary points over equal-characteristic complete DVRs have the base characteristic polynomials on its intersection with $G_K$. Over a DVR finite over $O$, an ordinary point absolutely irreducible on every open subgroup of $G_K$ receives the conjugate self-dual cuspidal attachment with witness for $r|_{G_K}\epsilon_\ell^{-1}$. The mark must work for both statements. The normalization fixes the matrix part at complex conjugation $c$ to be the identity and kills the $01$ and $10$ entries of the marked difference below. This is the endpoint of B6.52(4), an input to the deduction of B6.51. [Original composition of the two endpoints][compose] · [Roadmap statement][end]

## The characteristic polynomial determines a triangular direction

<!--
% BEGIN GMP1
-->

<span id="claim:GMP1"></span>Every equal-characteristic DVR point of this endpoint is globally upper triangular or globally lower triangular on $G_K$ in its original marked basis. Its ordered diagonal entries are $(\bar\Psi,1,\bar\Psi^{-1})$. The subgroup in the polynomial identity may have index divisible by $\ell$. [Original argument from characteristic polynomials][const] · [Comparison with Brox's integral argument][brox]

Write $A$ for the target DVR and $\rho$ for the matrix representation on $G_K$. For each $g\in G_K$ some $g^n$ with $n>0$ belongs to the subgroup of the identity. Every eigenvalue of $\rho(g)$ thus has an $n$th power algebraic over $k$. Its characteristic coefficients in $A$ are algebraic over $k$ and reduce to the prescribed coefficients in $k$. An element $a\in A$ algebraic over $k$ that reduces to $a_0\in k$ equals $a_0$: any nonzero element of the field $k[a-a_0]$ is a unit in $A$. We obtain
$$
 \det(X-\rho(g))=(X-\bar\Psi(g))(X-1)(X-\bar\Psi(g)^{-1})
 \qquad(g\in G_K).
$$
No root lifting or division by $n$ is involved. [Source coefficient calculation][power]

Let $J$ be the anti-diagonal identity and $g^*=cg^{-1}c$. Polarization gives $\rho(g^*)=J\rho(g)^tJ$. Reflection across the anti-diagonal fixes the $02,11,20$ positions and pairs $01$ with $12$, $10$ with $21$, and $00$ with $22$. The two normalization equations therefore make
$$
 Z=\rho(g_1)-\rho(g_1^*)=\operatorname{diag}(z,0,-z).
$$
Its first entry reduces to $\bar\Psi(g_1)-\bar\Psi(g_1)^{-1}\ne0$. Over $F=\operatorname{Frac}(A)$, the three eigenvalues of $Z$ are distinct since $\ell$ is odd. Polynomial interpolation in $Z$ puts every coordinate projector in the matrix algebra spanned by $\rho(G_K)$.

If the action were irreducible, this algebra would be $M_3(F)$. Indeed a nonzero $ij$ entry yields the matrix unit $E_{ij}$ by the projectors. The directed graph with edges $j\to i$ must be strongly connected, since a proper terminal set of vertices gives an invariant coordinate span. Products along paths now give all matrix units. Consider the subalgebra spanned by
$$
 (\rho(g),\bar\Psi(g),1,\bar\Psi(g)^{-1})\ \in M_3(F)\times F^3 .
$$
The kernel of its projection to $F^3$ maps onto a two-sided ideal of $M_3(F)$. If the ideal were zero, $M_3(F)$ would be a quotient of the commutative image in $F^3$. Hence the ideal is all of $M_3(F)$. On this kernel the trace of the matrix component vanishes by the global polynomial identity and linearity. The matrix $E_{00}$ has trace one, a contradiction valid also at $\ell=3$. [Original irreducibility test][notirr]

A proper invariant subspace is a coordinate span by the projectors. A line $0$ or plane $01$ gives the upper direction: the zeros forced by invariance, together with their anti-diagonal reflections from $g\mapsto g^*$, kill all three lower entries. A line $2$ or plane $12$ gives the lower direction. A line $1$ or plane $02$ kills all four entries joining the middle and the outer coordinates. In this last case the middle entry is an eigenvalue reducing to one, hence equals one. The outer block then has characteristic polynomial $(X-\bar\Psi(g))(X-\bar\Psi(g)^{-1})$. The two projectors for the restriction of $Z$ and the preceding ideal-and-trace argument in $M_2(F)\times F^2$ give an invariant outer coordinate line. This again gives one of the two triangular directions. The zeros descend to $A$; all three diagonal entries are roots of the prescribed polynomial and their residues select the original entries, also at $g$ where roots coincide. [Original rank-three shape and outer-block reduction][shape]

<!--
% END GMP1
-->

## The Gaussian class group and the weight-zero algebra

<!--
% BEGIN GMP2
-->

<span id="claim:GMP2"></span>On any triangular DVR point of this Gaussian frame the diagonal characters on $G_K$ equal the prescribed $\Psi^{w_i}$ (via the coefficient map). The weight-zero algebra $R_0$ of the universal marked ring $R$ is finite over $O$ under the equal-characteristic endpoint of GMP1. [Source class-one property][classone] · [Adapted presentation and finite-module deduction][diagonal]

For the first assertion write $\delta_i$ for the ordered diagonal characters of a triangular point. At a framed place, consider the global triangular flag and the prescribed local flag restricted to the local sign kernel. Over the fraction field their one-dimensional composition factors agree as multisets. The change to the prescribed flag is the identity modulo the maximal ideal, and the local mark separates the three residual character values. Consequently each $\delta_i$ pairs with the local character in position $i$ and has the prescribed inertia there. This applies at $\ell$ and at the extra diagonal places when $\ell$ divides the finite character order. Conjugate places obey the same statement by the polarized reflection, which sends position $i$ to $2-i$ and inverts its character. At other places in the frame, the kernel of residual finite inertia on the sign group is killed, and its quotient has order prime to $\ell$. Here $\Psi$ has the same inertia kernel on the sign group: the finite-character places with $\ell$-primary inertia were included among the framed places. A residue-one principal unit of finite order prime to $\ell$ is one, as follows by factoring $X^d-1$ at $1$ for $d$ prime to $\ell$. Outside the modulus both characters are unramified. Thus $\delta_i/\Psi^{w_i}$ is everywhere unramified. Reduction modulo each power of the target uniformizer gives a finite abelian unramified character of $G_K$. It factors through $\operatorname{Cl}(\mathbf Z[i])=1$ by class field theory. The norm on the Gaussian integers is Euclidean. Separatedness of the target proves the equality before reduction. [Local comparison for the two triangular flags][localdiag] · [Global class field argument][classone]

Choose the source's homogeneous presentation by finitely many matrix entries minus their base entries. A weight-zero coordinate is diagonal. The positive and negative weights are the two strict triangular directions on the sign group. Hence every characteristic-$\ell$ DVR map kills all diagonal coordinates and every coordinate of at least one strict sign, by GMP1. The following argument keeps any nilpotents of $R$. The weight-zero monoid has finitely many nonzero minimal exponent vectors by Dickson's lemma. Subtract a minimal vector and induct on the total degree to generate the monoid. Grouping convergent series by these generators shows that $R_0$ is a quotient of $O[[b_1,\ldots,b_m]]$, where the $b_j$ are their nonconstant monomials. Each $b_j$ must belong to $\sqrt{\varpi R}$. Otherwise take a prime maximal among those containing $\varpi$ and avoiding $b_j$. Its complete local domain quotient has dimension one: in higher dimension, choose an element of the maximal ideal outside the finitely many height-one primes over $b_j$; a height-one prime over that element would still avoid $b_j$. The quotient is not a field since $b_j$ survives as a nonunit. Normalization, finite by excellence, gives a complete characteristic-$\ell$ DVR with finite residue field detecting $b_j$. Every balanced nonconstant monomial contains a zero-weight factor or both weight signs, contradicting the preceding vanishing.

Projection to weight zero preserves the homogeneous relation ideal and gives $(\varpi R)\cap R_0=\varpi R_0$. The $b_j$ thus generate a nilpotent ideal modulo $\varpi R_0$, so $R_0/\varpi R_0$ is finite-dimensional over $k$. The maximal-ideal and uniformizer filtrations on $R_0$ are cofinal. Lifting a residue basis and approximating successively in $\varpi$ proves finite generation over $O$. [Formal DVR detection and integral contraction][fincrit]

<!--
% END GMP2
-->

## A finite DVR realizing a characteristic-zero point

<!--
% BEGIN GMP3
-->

<span id="claim:GMP3"></span>Each $\overline{\mathbf Q}_\ell$-point of the algebra generated by the weight parts of $R$ is the diagonal-torus conjugate of a continuous point of the full ring over a single DVR finite over $O$. This applies to the original graded algebra of the integral frame. [Construction of the finite coefficient ring and scaling][scale] · [Formal evaluation on all weights][model]

Write $z_i$ for the coordinate images before applying the point $\xi$, $d_i$ for their weights and $a_i=\xi(z_i)$. Since $R_0$ is local finite over $O$, the images of its maximal ideal have positive valuation: a power of each lies in $\varpi R_0$, whose image consists of elements of positive valuation by integrality. Thus $v_\ell(a_i)>0$ for a nonzero weight-zero coordinate value. If $d_i>0>d_j$ and both values are nonzero, the balanced monomial $z_i^{|d_j|}z_j^{d_i}$ also lies in that ideal, so
$$
 -v_\ell(a_i)/d_i < v_\ell(a_j)/|d_j| .
$$
Choose a rational $s$ strictly above all the lower bounds and below all the upper bounds, keeping only the existing bounds if a sign is absent. For algebraic $t$ of valuation $s$, every nonzero $t^{d_i}a_i$ has positive valuation. The finitely many algebraic values and $t$ belong to one finite extension of $\operatorname{Frac}(O)$ with ring of integers $O'$. Thus the power series presentation can be evaluated continuously at these scaled coordinates.

To check that this recovers the given map, every weight-$j$ series is a finite sum of monomials of weight $j$ times weight-zero series. Use the finitely many coordinatewise minimal exponent vectors of weight $j$ and group by a minimal vector below each term. A weight-zero series can be evaluated in the balanced monomials. Their adic topology together with $\varpi$ is the topology of $R_0$, on which $\xi$ is continuous by finiteness. Evaluation hence agrees with $\xi$ on weight zero, and with $t^j\xi$ on every weight $j$. Each homogeneous part of a relation belongs to the relation ideal; evaluation of that part is consequently zero. Summation by weight is legitimate since all scaled coordinate values are strictly small. This gives a continuous map $R\to O'$ whose matrix point is the original point conjugated by $\operatorname{diag}(t,1,t^{-1})$. The conjugated integral point retains the flags, their inertia characters and the original normalization as a specialization of the full universal point. [Original passage to the characteristic-zero model][ispt] · [Brox's check on the full weight algebra][broxmodel]

<!--
% END GMP3
-->

## Irreducibility on open subgroups and attachment

<!--
% BEGIN GMP4
-->

<span id="claim:GMP4"></span>Let $r$ be the matrix part on $G_K$ of a characteristic-zero marked point, absolutely irreducible there. Its restriction to every open subgroup of $G_K$ is absolutely irreducible. Consequently the characteristic-zero endpoint on the mark of GMP1 gives a conjugate self-dual cuspidal attachment with witness for $r\epsilon_\ell^{-1}$ over $K$, including at twist one on the general high-dyadic exceptional host. [Original open-subgroup theorem][openirr] · [Application to the same mark and point][compose]

Use GMP3 for the integral model. Fix an open subgroup and let $U$ be its normal core in $G_{\mathbf Q}$. The full cyclotomic character maps inertia at $\ell$ onto $\mathbf Z_\ell^\times$. Choose $\sigma$ with $\epsilon_\ell(\sigma)=1+\ell$, and put $m=[G_{\mathbf Q}:U]\varphi(N)$. Then $s=\sigma^m$ belongs to $U\cap I_\ell$ and $\vartheta(s)=1$. The ordered inertia eigenvalues are $(1+\ell)^{me},1,(1+\ell)^{-me}$, pairwise distinct. Hence every $U$-invariant subspace is spanned by a subset of the three eigenlines of $r(s)$. Minimal nonzero such subspaces meet pairwise in zero and have disjoint eigenline subsets. Their sum is $G_K$-stable by normality and exhausts the representation by irreducibility. The action on the collection is transitive since an orbit-sum is also invariant. If restriction to $U$ were reducible, dimension three would force three lines permuted transitively.

The local separating element $x\in D_\ell\cap G_K$ satisfies $\bar\Psi(x)^2\ne1$. Its permutation of the three lines preserves the ordered ordinary flag. This flag is the first eigenline and the first two eigenlines of $s$ in the ordinary order. Hence $x$ fixes each line. The transitive permutation image contains a three-cycle, represented by some $g\in G_K$. Thus $r(gx^j)$ has trace zero for every $j\ge0$. Reducing these traces at $j=0,1,2$ gives
$$
  \bar\Psi(g)\bar\Psi(x)^j+1+\bar\Psi(g)^{-1}\bar\Psi(x)^{-j}=0.
$$
The Vandermonde matrix on $\bar\Psi(x),1,\bar\Psi(x)^{-1}$ is invertible, contradicting the nonzero middle coefficient. All subspaces here may be taken over the algebraic closure. This proves irreducibility first on $U$ and then on the chosen subgroup. The same-mark characteristic-zero endpoint now applies to the finite-DVR model, and conjugation transports the attachment to $r$. The arithmetic needed for using this deduction on the entire exceptional family is the common finite-index polynomial and automorphic endpoint of B6.52(4); the one-type length count also uses the rigidity and integral trace statements in XPM3. [Original permutation and trace test][cycle] · [Gaussian endpoint and its hypotheses][end] · [Other inputs to the length estimate][xpm]

<!--
% END GMP4
-->

[compose]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/SymmetricCubeTheoremOfEndomorphisms.lean#L114-L169
[const]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/ConstOfChar.lean#L185-L241
[power]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/ConstOfChar.lean#L9-L64
[shape]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/ConstOfChar.lean#L242-L294
[notirr]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/NotIrrOfChar.lean#L1-L98
[classone]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/FrameClassOne.lean#L166-L268
[diagonal]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/UniversalDiagonalOfTriangularPoints.lean#L22-L72
[localdiag]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/DiagEq.lean#L119-L166
[fincrit]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/FinCrit.lean#L100-L186
[scale]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/IsCharZeroPtOfIsPtHom.lean#L36-L69
[model]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/IsCharZeroPtOfIsPtHom.lean#L301-L358
[ispt]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/IsCharZeroPtOfIsPtHom.lean#L360-L397
[openirr]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/IrrOpen.lean#L340-L382
[cycle]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/UnitaryThreeDeformations/IrrOpen.lean#L115-L186
[brox]: https://github.com/JoseBrox/GRH_distillation/blob/cb86f1ca250903bd5930a3d2116c74344691e883/paper/shared/selmer-support-continuation-integral-finiteness.tex#L125-L202
[broxmodel]: https://github.com/JoseBrox/GRH_distillation/blob/cb86f1ca250903bd5930a3d2116c74344691e883/paper/shared/rh-dyadic-host-universal.tex#L154-L211
[end]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L14321-L14331
[xpm]: EXCEPTIONAL_PRIMES_ON_THE_MOVING_HOST.md#claim:XPM3
[rlc]: RESONANT_LOW_CONDUCTOR_CHARACTERS.md#claim:RLC5
