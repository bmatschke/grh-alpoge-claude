# A nonsplit extension with the same characteristic polynomials

In the rank-four count a block diagonal point with an irreducible two-dimensional block must be excluded. Torus scaling alone leaves such a point block diagonal. The original argument first constructs a second representation with the same characteristic polynomials in which the two blocks form a nonsplit extension. This construction uses finite Galois cohomology and applies to both mixed- and equal-characteristic coefficient DVRs of residual characteristic $\ell$.

## Counting cocycles in a single flag direction

<!--
% BEGIN RBC1
-->

<span id="claim:RBC1"></span>Let $O_1$ be a complete DVR with finite residue field of odd characteristic $\ell$, and let $r$ be an integral block diagonal symplectic similitude representation in the marked datum. Denote its two complementary Lagrangians by $U=\langle e_0,e_2\rangle$ and $V=\langle e_1,e_3\rangle$. Assume the prescribed integral ordinary flag at $\ell$, with ordered residual character labels, a finite ramification set, and the original signs at complex conjugation $c$ and separated spectra at $s=\sigma_\ell$ with $\varepsilon_\ell(s)=1$. Put
$$
 M=\{X: X(V)=0,\ X(U)\subseteq V,\ X^tJ+JX=0\},
 \qquad P=\{X\in M:X\mathcal F_i\subseteq\mathcal F_{i-1}\}.
$$
Here $\mathcal F_i$ is the rank-$i$ local flag and $G_{\mathbf Q}$ acts on $M$ by conjugation. Products in $M$ are zero; through the perfect pairing of $U$ with $V$ this lattice identifies with symmetric maps $U\to U^*$. The submodule $P$ is saturated and stable under $D_\ell$. In fact $P$ has rank one. To see this, work in the fraction field. The coprime block polynomials of $r(s)$ give projectors preserving the flag. The first flag line lies in $U$ by its residual label, and the second flag space contains this line and a line $K_1w$ in $V$, where $K_1=\operatorname{Frac}O_1$. This second space is Lagrangian, so $w$ annihilates the first line under the pairing. A symmetric map vanishing on that line is a symmetric form on a one-dimensional quotient of $U$, a space of dimension one. The nonzero map $v\mapsto\langle w,v\rangle w$ belongs to $P\otimes K_1$: it kills $\mathcal F_2$ and takes every vector into $\mathcal F_2$. Saturation follows by intersecting linear flag conditions over $K_1$ with $M$. [Original flag vector][flag] · [Roadmap B6.49f][road]

Write $M_n=M/\pi^nM$ and $P_n=P/\pi^n P\subset M_n$. Let $S_n$ be the Selmer group with unramified classes at $p\ne\ell$ and the image of $H^1(\mathbf Q_\ell,P_n)$ at $\ell$. Then
$$
                          |S_n|\ge |P_n|=|O_1/(\pi^n)|.
$$
The residual block spectra at $s$ are disjoint, so $s-1$ acts invertibly on $M$, hence on $M_n$, its stable subgroup $P_n$, and their quotient. In particular $H^1(\mathbf Q_\ell,P_n)\to H^1(\mathbf Q_\ell,M_n)$ is injective. The finite local Euler characteristic at $\ell$ gives $|H^1(\mathbf Q_\ell,P_n)|\ge |P_n|$. For the finite-module Poitou–Tate order formula, the local factor away from $\ell$ is one: invariants and Frobenius coinvariants of the finite inertia-invariant module have equal order. The global invariants vanish by $s-1$, as do the dual invariants since $\varepsilon_\ell(s)=1$. At infinity $r(c)$ acts on $U,V$ as $-1,+1$ respectively, since these are the residual scalars and the integral projectors $(1\pm r(c))/2$ split each block. Thus $H^0(\mathbf R,M_n)=0$. The order ratio $|S_n|/|S_n^\perp|$ to the Selmer group of the Tate dual is at least $|P_n|$. This proves the inequality. [Finite-module Selmer ratio used in the source][count] · [Global duality and the local Euler characteristic][milne]

<!--
% END RBC1
-->

## Passing to a primitive integral cocycle

<!--
% BEGIN RBC2
-->

<span id="claim:RBC2"></span>Suppose in addition that the generic span of the action on $U$ is the full matrix algebra. Then there is an integral symplectic representation $r'$ preserving $V$, with the same residual matrices, characteristic polynomials and ordinary inertia characters as $r$, and with no invariant complement to $V$ even over an algebraic closure of the fraction field.

For the passage to characteristic zero or to a power series DVR, use a slightly weaker condition away from $\ell$ at finite depth. Let $Z_n$ consist of continuous $M_n$-valued cocycles normalized to be zero at $c$, vanishing on $I_v\cap\ker r$ for all $v\ne\ell$, and satisfying $z|_{D_\ell}-dy\in P_n$ for some $y\in M_n$, with $dy(g)=r(g)yr(g)^{-1}-y$. Normalization at $c$ is unique since $c-1=-2$ on $M_n$. In particular $|Z_n|\ge |S_n|$: an unramified class is a coboundary on inertia and every such coboundary vanishes on its intersection with $\ker r$. Each $Z_n$ is finite by finite-module cohomological finiteness outside the fixed finite ramification set and finiteness of the coboundaries. This weaker inertia condition admits division without choosing local primitives at each bad prime. [Finite-level cocycles and compatible local conditions][div]

If a member of $Z_{n+1}$ reduces to zero modulo $\pi$, divide its values by $\pi$ to obtain a cocycle in $M_n$. The condition at $\ell$ persists. Indeed the equation at $s$ shows that $y\bmod\pi$ belongs to $P_1$ since $s-1$ is invertible on $M_1/P_1$. Subtract from $y$ a lift of this residue in $P_{n+1}$. Its derivative has values in $P_{n+1}$, and now both the cocycle and its witness can be divided, using saturation of $P$. Thus division injects the divisible cocycles of $Z_{n+1}$ into $Z_n$. If at some depth every cocycle had zero reduction modulo $\pi$, the same would hold at every greater depth by reduction to that depth. Their cardinalities would then be bounded, contrary to RBC1. At every depth there is a cocycle nonzero modulo $\pi$. Form the finitely branching tree of these cocycles together with one local witness at their depth. Taking an infinite branch gives a continuous integral cocycle $z$, nonzero modulo $\pi$, and a compatible $y\in M$. Indeed the cocycle law and all local conditions hold after reduction at every depth; continuity follows from the inverse limit topology. [Primitive elements and compactness][prim] · [Integral cocycle][coc]

Put
$$
                  r'(g)=(1+\pi z(g))r(g).
$$
Since $M^2=0$ and $M$ consists of infinitesimal symplectic maps with isotropic image, this is a representation with the original similitude. Conjugation of the local action into the new flag $(1-\pi y)\mathcal F$ replaces $z$ by $z-dy$, which strictly lowers the old flag. The ordinary quotient characters are unchanged. At the other places the prescribed inertia kernels are killed. The representation is block triangular with its old diagonal blocks, so its characteristic polynomials agree everywhere with those of $r$. On $V$ the action is the similitude twist of the dual of its action on $U$, hence also has full matrix span. An invariant complement to $V$ would be the graph of $Y:U\to V$. Evaluating its invariance at $c$ gives $2Y=0$, because $z(c)=0$ and the signs on the two blocks are opposite. Thus $Y=0$, which would force $z=0$. This proves nonsplitting and constructs the companion used in the tower comparison. Excluding the original block point still requires the arithmetic argument which propagates between residual points on that tower. [Exact twisting and the change of flag][twist] · [Exclusion of a complement][no]

<!--
% END RBC2
-->
[flag]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/BlockMatrixPlaces/FlagVec.lean#L87-L176
[count]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/BlockMatrixPlaces/GwCount.lean#L12-L76
[div]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/BlockMatrixPlaces/DivStep.lean#L71-L150
[prim]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/BlockMatrixPlaces/PrimEx.lean#L10-L44
[coc]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/BlockMatrixPlaces/CocT.lean#L11-L56
[twist]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/BlockMatrixPlaces/TwistMul.lean#L28-L62
[no]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/BlockMatrixPlaces/NoCompl.lean#L36-L57
[road]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40148-L40164
[milne]: https://www.jmilne.org/math/Books/ADTnot.pdf
