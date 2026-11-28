# How the ordinary Hecke ideal passes from one curve to the next

The two points on the ordinary tower arise from the Hilbert cusp form and from a rational Galois representation. To compare them one needs to propagate support for the *same* Hecke action. Write $B_0$ for the universal ordinary determinant ring on the CM subgroup $H$ of the level group, $M_0$ for the ordinary Hecke module localized at the specified residual system, and $J_0=\operatorname{Ann}_{B_0}M_0$. Thus a coefficient prime $P$ contains $J_0$ exactly when the Hecke module has a nonzero fibre at $P$. Containment of $J_0$ at a point ordinarily says nothing about the smaller primes through it. The dimension and incidence calculations below explain why it does in the marked family. [Original support argument][chain] · [Roadmap B6.48aa][aa]

The curves have coefficient DVR $k[[t]]$, for $k$ finite of characteristic $\ell>2$. Their polarized representations realize the ordinary characters and kill the designated inertia kernels. The characters at each ordinary place are pairwise different over $k((t))$, and no earlier character is the cyclotomic twist of a later one. The full cyclotomic kernel is $H'=H\cap\ker\varepsilon_\ell$. Elements with separable characteristic polynomial are dense in $H'$, and the twisted intertwiner space on the distinguished decomposition group is zero. We consider curves which are absolutely irreducible on $H'$, or split on $H$ into two polarized blocks of multiplier $\varepsilon_\ell^{1-n}$, absolutely irreducible and inequivalent on $H'$. These are the curve hypotheses of the definite ordinary construction. The following proof specifies the finite-level Hecke and Galois presentation inputs separately. [Original Hilbert modular seed](RANK_FOUR_HILBERT_SEED.md#claim:RHS5) · [First rational point](RANK_FOUR_FIRST_TOWER_POINT.md#claim:RLT2) · [Exact curve hypotheses][curves]

## Passing the finite-level comparison to a common module

<!--
% BEGIN OHG1
-->

<span id="claim:OHG1"></span>Let $d=n[L^+:\mathbf Q]$, let $q$ be the number of common auxiliary places and put $h=nq$. Adjoin a scalar $s$ evaluated at $t$ on every curve and take $\Lambda=O[[s,w_1,\ldots,w_d]]$, with maximal ideal $\mathfrak l$. In the common Noetherian coefficient ring $R$ write $Y=(y_1,\ldots,y_h)$ for the diamond parameters. At augmentation $R$ maps onto $B^{\rm sp}$, the chosen finite flat factor of the algebra over $B_0[[s]]$ obtained by adjoining the ordered Frobenius roots. Let $f$ be the product of squared root differences at the auxiliary places, nonzero generically on every curve, and put
$$
 X=B^{\rm sp}\otimes_{B_0[[s]]}M_0[[s]],\qquad
 \mathcal B=\widehat{R[1/f]}^{\,Y}.
$$
For the fitted family, [OAS1–4](ORDINARY_COMMON_AUXILIARY_SYSTEM.md#claim:OAS4) construct one arithmetic auxiliary system and verify the required comparisons. The ordinary projector, diamond norm and spherical comparison calculated in [OAL1–OAL5](ORDINARY_AUXILIARY_HECKE_LEVELS.md#claim:OAL1) give, under the local and finite-quotient hypotheses there, finite Hecke modules $M_N$, free over $\Lambda[\Delta_N]$ for $\Delta_N=\prod_{j,i}\mathbf Z/\ell^{a_{Nj}}$ with $a_{Nj}\ge N$. Its generators act by $1+y_{ji}$. At each fixed weight precision $j$, on sufficiently many levels for the chosen nonprincipal ultrafilter, there are $R$-linear maps in both directions between $M_N/(Y+\mathfrak l^j)M_N$ and $X/\mathfrak l^j X$. Both composites are multiplication by $f$. We use that $X$ is finite over $\Lambda$ and the actions of all parameters commute. [Original finite-level maps][finite] · [Roadmap, the auxiliary levels and hypotheses][finitehyp]

The binomial coefficients in degrees $1\le i<b$ of $(1+y)^{\ell^{a_{Nj}}}-1$ lie in $\mathfrak l^j$ for all large $N$ with $b,j$ fixed. Indeed their $\ell$-valuations are at least $a_{Nj}-v_\ell(i)$. Hence modulo $Y^b+\mathfrak l^j$ the coefficient ring is the polynomial algebra over $\Lambda/\mathfrak l^j$ truncated in total degree $b$. Freeness at that level identifies the degree-$a$ layer, for $a<b$, with copies of the augmentation indexed by the monomials of degree $a$. The isomorphism is multiplication by those monomials.

To pass to all precisions, let $L_b$ be the product of the $M_N$ modulo the sequences which belong to $(Y^b+\mathfrak l^j)M_N$ on an ultrafilter set for every $j$. Lifting representatives gives surjections $L_{a+1}\to L_a$. For $a\ge1$ their kernel is
$$
                 \bigoplus_{|\alpha|=a}L_1y^\alpha .
$$
Indeed multiplication is injective by the finite-level isomorphism at every precision. For a sequence in the kernel, choose decreasing ultrafilter sets on which both the kernel condition and the monomial isomorphisms hold through precision $j$. At level $N$ take the largest such $j\le N$, using zero precision off the first set. These choices tend to infinity along the ultrafilter. Write the sequence in degree $a$ at those levels and lift its finitely many coefficients arbitrarily. This proves surjectivity. Use the same choices of increasing precision for the two augmentation maps. The analogous sequence quotient for the constant module $X$ equals $X$ since $X/\mathfrak l^jX$ is finite and $X$ is complete. The resulting maps between $L_1$ and $X$ still compose to $f$ in both orders. Thus $L_1[1/f]\simeq X[1/f]$. [Original comparison at all precisions][ultra]

Set $\mathcal M=\varprojlim_b L_b[1/f]$. Lift a finite set of generators of $X[1/f]$ as an $R[1/f]$-module through these surjections. Given an element in the inverse limit, subtract a combination of the lifts at degree zero, then subtract monomials in $Y$ times such combinations in each successive kernel. The coefficient sums converge in $\mathcal B$. This proves finite generation and shows that the kernel at stage $b$ is exactly $Y^b\mathcal M$, by starting the subtraction in degree $b$. In particular
$$
 \mathcal M/Y\mathcal M\simeq X[1/f],\qquad
 \operatorname{gr}_{Y}\mathcal M\simeq \bigl(X[1/f]\bigr)[T_1,\ldots,T_h].
$$
Let $\mathfrak a\subset R$ denote the polarized determinant, ordinary, inertia and auxiliary trace relations on the limit group. Use the following finite-level approximation for each generator $a$. Some fixed power $(fa)^E$ is congruent modulo any prescribed $\mathfrak m_R^c$ to a finite-level annihilator on an ultrafilter set. At fixed weight precision $j$, choose $d$ so that $\mathfrak m_R^d$ kills the finite module $X/\mathfrak l^jX$. The augmentation composites give $f\mathfrak m_R^d M_N\subseteq(Y+\mathfrak l^j)M_N$ on the relevant levels. Applying this inclusion $b$ times gives $f^b\mathfrak m_R^{bd}M_N\subseteq(Y^b+\mathfrak l^j)M_N$. Taking the approximation at $c=bd$ shows $f^b(fa)^E$ kills $L_b$ for each $b$. The additional $f^b$ is invertible on $L_b[1/f]$, so $a^E$ kills the inverse limit. Hence $\mathfrak a\mathcal B\subseteq\sqrt{\operatorname{Ann}\mathcal M}$. The local Jacquet nilpotence and the required common-cover comparison are specified in [OAL6](ORDINARY_AUXILIARY_HECKE_LEVELS.md#claim:OAL6). [Construction of the common module][patch] · [Finite-level annihilation in the Roadmap][annroad]

<!--
% END OHG1
-->

## The dimension of each support component and the Hecke fibre

<!--
% BEGIN OHG2
-->

<span id="claim:OHG2"></span>Write $p$ for the preimage of a curve prime in $R$, with $Y\subset p$, $f\notin p$. Its extension to $\mathcal B$ is prime since the two rings after inverting $f$ have the same quotient modulo $Y$. For each $j$, $Y^j\subset p^j$ and exactness of Noetherian completion identifies the quotients modulo $p^j$. Localizing them and passing to the limit gives
$$
        B'=\widehat{R_p}=\widehat{\mathcal B_{p\mathcal B}},\qquad C=B'/\mathfrak aB'.
$$
Thus $\mathcal B\to B'$ is flat. Put $M'=B'\otimes_{\mathcal B}\mathcal M$. Its layers and augmentation are obtained by tensoring those of OHG1. Let $S_C=(\operatorname{Ann}_{B'}M'+\mathfrak aB')/\mathfrak aB'$. Each minimal prime over $S_C$ has quotient dimension $1+d+h$. If $P$ is a prime of $B^{\rm sp}$ below the curve prime, and a prime $Q\subset C$ lifts it via the augmentation map, then
$$
                      S_C\subseteq Q\quad\Longleftrightarrow\quad J_0\subseteq P\cap B_0 .
$$

Indeed the weight prime $p_\Lambda=p\cap\Lambda$ has quotient $k[[t]]$ after matching the residue coefficients. Each weight coordinate maps to a series in $t$ and $s$ maps to $t$. After subtracting lifts of these series in $O[[s]]$, the weight prime is generated by the uniformizer and $d$ coordinates. Its completed local ring $L=\widehat{\Lambda_{p_\Lambda}}$ is regular of dimension $1+d$. The ordinary freeness input makes $M_0$ finite free over its weight algebra. Root adjunction by successive monic equations is finite free, and selecting the local factor is an idempotent projection. Consequently $X$ is finite projective, hence free, over the local ring $\Lambda$. To complete it over the curve, let $D$ be the image of $R$ on $X$ in $\operatorname{End}_\Lambda X$. This algebra is finite over $\Lambda$. Over the complete local ring $L$ it splits into its local factors above the weight prime. Completion at $p$ selects the corresponding summand of $L\otimes_\Lambda X$, or zero when $p$ is outside the support. The augmentation $M'/YM'$ is therefore finite free over $L$. [Original comparison of completions][cpl] · [Original dimension over the completed weight ring][dim]

If $M'\ne0$, choose lifts of an $L$-basis of its augmentation. The map from a free $L[[T_1,\ldots,T_h]]$-module on these lifts, sending $T_i$ to $y_i$, is an isomorphism. Injectivity follows from the first nonzero homogeneous part of a relation and the graded isomorphism. Subtracting degree by degree gives a preimage of every element. The resulting series act because the parameters lie in the maximal ideal of the complete ring, and $\bigcap_bY^bM'=0$. The faithful image of $B'$ in $\operatorname{End}_{L[[T]]}M'$ is finite over $L[[T]]$. For a minimal support prime $Z$, choose a nonzero element of $M'$ whose annihilator is $Z$. Such a prime is associated to the finite module. Freeness over $L[[T]]$ gives $Z\cap L[[T]]=0$. Hence $B'/Z$ is integral over a copy of $L[[T]]$ and has its dimension $1+d+h$. The radical annihilation in OHG1 leaves its prime quotient unchanged in $C$. For the fibre statement, a prime of $B'$ above $Q$ contains $Y$. Its residue field sees exactly the fibre of the augmentation, which by OHG1 is obtained from the $M_0$-fibre by field extension. A finite module has nonzero fibre at precisely the primes containing its annihilator. [Ordinary fibre at augmentation][fib] · [Roadmap, support dimension and fibre][dfroad]

<!--
% END OHG2
-->

## The component where the extension vector can be nonzero

<!--
% BEGIN OHG3
-->

<span id="claim:OHG3"></span>Let $(P,\mathfrak m)$ be a regular local ring and $g\ge1$. Suppose the entries of a square matrix $Z=(z_{ij})_{i,j\le g}$ and a column $u=(u_j)_{j\le g}$ are independent in $\mathfrak m/\mathfrak m^2$. The ideal $(Zu,\det Z)$ has a unique minimal prime $K$. Also $\dim P/(Zu)\le\dim P-g$. Hence a prime $P_0$ over $(Zu)$ with some $u_j\notin P_0$ and $\dim P/P_0\ge\dim P-g$ equals $K$ and lies below every prime of $V(Zu,\det Z)$. [Original kernel-line argument][inc] · [Original dimension bound][rowdim]

To prove uniqueness, adjoin a line $[v]\in\mathbf P^{g-1}$ with $Zv=0$ and $u_iv_j=u_jv_i$. The resulting closed scheme is projective over $P$. Its closed fibre is the entire projective space over the residue field. On the chart $v_c=1$ there are $g$ row equations and $g-1$ equations for the column,
$$
        z_{ic}+\sum_{j\ne c}z_{ij}v_j=0,qquad u_b-u_cv_b=0 \quad(b\ne c).
$$
At any point over the closed fibre the ambient local ring is regular. A regular system of parameters from $P$ extends by parameters of the localized polynomial fibre to one for this local ring. The equations have independent linear parts, by their distinguished entries $z_{ic}$ and $u_b$ with $b\ne c$. The quotient local ring is regular there and thus a domain. Every irreducible component meets that fibre because its proper image is closed in the spectrum of a local ring. The irreducible closed fibre lies in one component, and no second component can meet it since each local ring along it is a domain. The incidence scheme is irreducible. Its image is precisely $V(Zu,\det Z)$. Over each residue field in this locus, use the line of $u$ if $u\ne0$, or any kernel line otherwise. This proves that the radical is prime. [Roadmap, incidence and its image][incroad]

Impose the additional $g^2$ equations $z_{ij}=\delta_{ij}u_i$. In the quotient by the rows $Zu$ these imply $u_i^2=0$. The radical of the combined ideal is generated by all $g^2+g$ original independent parameters, so the dimension after the cut is $\dim P-g^2-g$. The dimension can drop by at most $g^2$ on adding the equations, giving the claimed upper bound. Finally the adjugate identity forces $\det Z\in P_0$ if any $u_j$ survives. Now $K\subseteq P_0$, and strict containment would force $\dim P/K>\dim P-g$.

<!--
% END OHG3
-->

## Where the matrix of relations comes from

<!--
% BEGIN OHG4
-->

<span id="claim:OHG4"></span>Put $D=d+h$ and $O_*=\widehat{O[[s]]_{(\varpi)}}$, with residue field $F=k((t))$. Over a curve with two blocks the completed Cayley–Hamilton algebra has two distinguished rank-one idempotents, one in each block. The off-diagonal corner is a finite $C$-module $N$. The polarization identifies the reverse corner with its adjoint. In these coordinates $\beta(v,w)=\operatorname{tr}(vw^*)$ is symmetric, has values in $\mathfrak m_C$ and satisfies $\beta(v,w)z=\beta(w,z)v$. The last identity follows by associativity through the two scalar diagonal corners. Therefore
$$
 A'=C\oplus N,\qquad
 (a,v)(b,w)=(ab+\beta(v,w),aw+bv)
$$
is a finite commutative local $C$-algebra. Its maximal ideal is $\mathfrak m_C\oplus N$. This describes the algebra once the polarized matrix units are given on the curve completion. Put $I_N=(\beta(N,N))$ and $I_2=(\varpi)+\mathfrak m_C^2+I_N$. [Original polarized corners][corner]

Here are exact sufficient cohomological inputs for the row presentation. Let $T=(\mathfrak m_C/I_2)^\vee$ over $F$. Suppose $m_1,\ldots,m_g$ generate $N$, $U\subseteq T^g$ has codimension at most $g$, and $W=\bigcap_j\iota_j^{-1}U$ satisfies $\dim W+g^2\le D$, where $\iota_j$ includes the $j$-th slot. Require the following test for every $F$-linear functional $\lambda:N/I_2N\to F$. Define
$$
 a_j(b)=\lambda(bm_j)-\bar b\lambda(m_j)\qquad(b\in C).
$$
On $\mathfrak m_C$ these are elements of $T$. Assume $(a_j)_j\in U$. In the original $g$ is the dimension of ordinary odd adjoint cohomology over the Laurent field, and $U$ consists of tuples of even classes which lift to the paired ordinary cocycle module. Thus the last hypothesis involves the entire tuple and all local flags. [Original odd generators and paired functional test][dual] · [Original row criterion from ordinary cohomology][pres]

Choose a basis of $U^\perp$ and pad by zeros to a list of $g$ forms $L_i$. The $g^2$ restrictions $L_i\iota_j$ span the annihilator of $W$. Make them the first $g^2$ entries in a list of $D$ forms on $T$, retaining repetitions and zeros. There is room to complete the list to a spanning family $X_b$ for $T^\vee$ because the missing dimension is $\dim W$. Lift $X_b$ to $x_b\in\mathfrak m_C$, writing $x_{ij}$ for the lift in slot $(i,j)$. For every $\lambda$ as above,
$$
     \lambda\left(\sum_j x_{ij}m_j\right)=\sum_j (L_i\iota_j)(a_j)=0 .
$$
The dual separates vectors, so $\sum_jx_{ij}m_j\in I_2N$. Write this sum as $\sum_jw_{ij}m_j$ with $w_{ij}\in I_2$.

The complete regular ring $P=O_*[[X_1,\ldots,X_D,u_1,\ldots,u_g]]$ maps onto $A'$ by $X_b\mapsto x_b$, $u_j\mapsto m_j$. Indeed the $x_b$ span the required even cotangent quotient, the $m_j$ span the odd one, and $I_N\subseteq\mathfrak m_{A'}^2$. Successive approximation proves surjectivity. Each $w_{ij}$ has a lift $v_{ij}\in (\varpi)+\mathfrak m_P^2$ because generators of $I_N$ are products in $A'$. Define $z_{ij}=X_{ij}-v_{ij}$. Then $Zu$ maps to zero, the image $\zeta$ of $Z$ has all its entries in $C$, and the entries of $Z,u$ are independent in $\mathfrak m_P/\mathfrak m_P^2$. Their projections modulo $\varpi$ are the $g^2+g$ distinguished variables. For a one-block curve the corresponding input is simply $\dim_F(\mathfrak m_C/((\varpi)+\mathfrak m_C^2))\le D$, which gives the surjection $O_*[[X_1,\ldots,X_D]]\twoheadrightarrow C$. [Original construction of the row presentation][pres] · [Roadmap, paired tangent and multiplication tests][rowroad]

<!--
% END OHG4
-->

## Propagation through one completed curve ring

<!--
% BEGIN OHG5
-->

<span id="claim:OHG5"></span>Call a prime *stable* if the specialized determinant is that of an absolutely irreducible representation over the algebraic closure of its residue field. A stable prime has a trace minor
$$
            \det(\operatorname{tr}_D(g_i h_j))_{1\le i,j\le n^2}\ne0 .
$$
Indeed irreducibility makes the matrix span the full matrix algebra, whose trace pairing is perfect in any characteristic. Conversely the nonzero minor gives full span in the semisimple realization of the determinant. Hence stability persists on passing to smaller primes.

At a nonstable prime of $B_0$, thickness means that the specialized ordinary Cayley–Hamilton algebra over the algebraic closure is nonsemisimple. In forming this algebra impose Cayley–Hamilton for polynomial combinations of group elements, the ordered ordinary products, the inertia kernels and the polarized adjoints. Take their closure against powers of the coefficient maximal ideal and all open normal subgroups *before* specializing coefficients. At an augmentation prime of the completed ring the auxiliary tame elements go to $1$ and the auxiliary Frobenius elements to their base values. The trace and ordinary relations respect the map to the base group. Cayley–Hamilton kills the polynomial in the auxiliary Frobenius there, and the other auxiliary relations contain a tame difference. Open normal subgroups pull back to open normal subgroups. Thus projection sends the closed ideal into the closed base ideal. The map of specialized algebras onto the base one is surjective, after a common algebraically closed residue extension. In this finite-dimensional setting a nonzero radical remains nonzero after an algebraically closed field extension. A quotient of a semisimple algebra over the algebraic closure is semisimple, so a thick base prime has a nonsemisimple algebra at every such lift. [Original closed-ideal comparison at augmentation][nonss] · [Specialization of the corner algebra][thick]

Apply OHG4. At a stable prime $Z_0$ in the two-block case, $I_N\not\subseteq Z_0$. Indeed, if all the products vanish in the residue field, the odd ideal of the fibre of $A'$ squares to zero. Every map of this fibre to a field kills the odd entries. The universal determinant then specializes to the product of the determinants of its two diagonal blocks. At a prime with a nonsemisimple specialized algebra one has $\operatorname{Ann}_C N\subseteq Q$. Otherwise the odd corners localize to zero and the two diagonal matrix blocks give a semisimple algebra over the algebraic closure. The matrix units in both diagonal blocks and the rank-one scalar corners are essential for this inference. From $\zeta(m_1,\ldots,m_g)^t=0$ the adjugate gives $(\det\zeta)N=0$, hence $(\det\zeta)I_N=0$. At either kind of target $Q$ we obtain $\det\zeta\in Q$. [Stable and nonsemisimple targets in the original comparison][presout]

Let $Z_0$ now be a minimal prime of the patched support beneath a stable supported prime in $C$. Then $Z_0$ is stable and by OHG2 has quotient dimension $1+D$. Lift $Z_0$ and the target $Q$ to primes of $A'$ by integrality. Pull these back to $P$ and denote the pullbacks by $Z',Q'$. They contain $(Zu)$. Some $u_j$ survives at $Z'$ since otherwise all products $\beta(m_i,m_j)$ lie in $Z_0$. In particular $g\ge1$ in this situation. The target $Q'$ contains $\det Z$. The integral extension gives
$$
           \dim P/Z'=\dim C/Z_0=1+D=\dim P-g .
$$
OHG3 now gives $Z'\subseteq Q'$. Contraction gives $Z_0\subseteq Q$. Thus one stable supported prime forces every stable or thick target of this curve to belong to the support. On a one-block curve it suffices that the curve itself belongs to the support. For a minimal support prime $Z_0$, the surjection $O_*[[X_1,\ldots,X_D]]\to C/Z_0$ has zero kernel, since both rings have dimension $1+D$ and the source is a regular local domain. Consequently $Z_0=0$ in $C$ and every prime there belongs to the support. [One-block comparison][one] · [Original two-block conclusion][presout]

<!--
% END OHG5
-->

## Crossing a shared thick prime

<!--
% BEGIN OHG6
-->

<span id="claim:OHG6"></span>Use a finite sequence of two-block curves for which the inputs of OHG1–5 hold with the *same* $R$, splitting factor, auxiliary tests and module $\mathcal M$. Suppose consecutive curves share thick primes below their kernels. If a stable prime below the first curve contains $J_0$, every stable or thick prime below the last curve contains $J_0$.

Here is how to lift a whole chain with its shared primes. Work after the common coefficient extension and after splitting the finitely many auxiliary polynomials on the generic fields of the curves. Through a finite flat local coefficient extension choose the first curve prime by lying over, a shared prime below it by flat going down, and the next curve prime above that same shared lift by integral going up. Repeat, and choose the start and end primes by going down from the respective curve primes. When adjoining $s$, extend a shared or endpoint prime $E$ coefficientwise to $E[[s]]$. The quotient is a power series ring over a domain, and the extended prime is contained in every lifted curve kernel through $E$ when $s$ is evaluated at its curve parameter. The same going-down and going-up construction now applies to the selected finite flat splitting factor over $B_0[[s]]$. Each lift of an augmented curve prime is realized by assigning roots on that curve: after passing to the generic field the splitting algebra for separable polynomials is a product of copies of the field indexed by the permitted orderings, and each assigned root is integral in the curve DVR. Thus the adjacent completions use the same lifted shared prime. [Original prime lifting][primes] · [Realization by ordered roots][lift]

Lift the starting prime to the completion at the first curve by faithful flatness of local completion, using the augmentation $R\to B^{\rm sp}$. Its fibre is nonzero by OHG2, and a trace minor witnesses stability of its contraction to the common ring. Take a minimal supported prime $Z_0$ below it. At a shared thick prime $E$, lift $E$ to a prime $Q$ in this same completion. OHG5 gives $Z_0\subseteq Q$. To continue, take preimages before quotienting by $\mathfrak a$ and contract $Z_0$ to $z\in\operatorname{Spec}\mathcal B$. Its fibre on $\mathcal M$ is nonzero since it becomes nonzero after residue-field extension. The preimage of $Q$ contains $Y$ and contracts to the prime of $\mathcal B/Y=(R/Y)[1/f]$ corresponding to $E$. This prime lies below the next curve prime as well. Hence $z$ lies below that prime in $\mathcal B$. Faithful flatness lifts $z$ to a prime in the next completion. Its fibre is nonzero by field extension from the same fibre at $z$, and radical annihilation ensures it gives a supported prime after quotienting by $\mathfrak a$. The contracted determinant still has the same nonzero trace minor. This carries a *stable* supported prime into the next completion even though the shared prime itself is reducible. Repeating this construction and applying OHG5 in the last completion proves the assertion by the fibre test of OHG2. For a sequence of one curve only, that last comparison applies immediately. On a one-block curve the same fibre test and OHG5 prove that $J_0$ lies in every prime below a supported curve kernel. [Original transport of the same supported fibre][move] · [Induction along the chain][chain] · [Roadmap, last passage across a thick prime][endroad]

To use this implication at the two points under study, one must supply the connected sequence of suitable curves and the common finite-level Hecke comparison, and verify the paired ordinary cohomology tests of OHG4 at their completions. The implication then puts a characteristic-zero point on the support of the ordinary Hecke module. Converting its eigensystem to a cuspidal attachment at the required field uses classical control, base change and the irreducibility of its Galois representation. [Hecke specialization and the cuspidal factor][attach]

<!--
% END OHG6
-->

[finite]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/AnnihilatorBaseChange/EventuallyExistsPatchedModuleQuotientMaps.lean#L193-L239
[ultra]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/AnnihilatorBaseChange/ExistsUltraLimitPairOfEventualQuotientMaps.lean#L48-L105
[patch]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/AnnihilatorBaseChange/PmodEx.lean#L32-L95
[cpl]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/AnnihilatorBaseChange/YPrime.lean#L23-L123
[dim]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/AnnihilatorBaseChange/PmDimQuot.lean#L83-L149
[fib]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/AnnihilatorBaseChange/PmFib.lean#L7-L31
[inc]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/AlgebraTools/CaDetKerPrime.lean#L8-L65
[rowdim]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/AlgebraTools/CaDetDim.lean#L18-L89
[dual]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/SelmerScaling/DualEx.lean#L94-L134
[pres]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/SelmerScaling/AlCSmul.lean#L12-L147
[corner]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/ClosureConjugation/ComplOddPart.lean#L48-L121
[nonss]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/AnnihilatorBaseChange/NonssT.lean#L69-L99
[thick]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/ClosureConjugation/GrThick.lean#L77-L85
[one]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/SelmerScaling/PresOut0.lean#L9-L68
[presout]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/SelmerScaling/CotangentIndependentOfResidues.lean#L74-L211
[chain]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/AnnihilatorBaseChange/ChainAbs.lean#L7-L70
[primes]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/PatchingBaseChange/ChainLift.lean#L6-L75
[lift]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/AutomorphicDetection/LiftPt.lean#L49-L75
[move]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PatchingModules/AnnihilatorBaseChange/PmMove.lean#L8-L23
[attach]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/OrdBornJ.lean#L32-L50
[aa]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L13974-L13992
[curves]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L13939-L13943
[finitehyp]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L13904-L13935
[annroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39489-L39503
[dfroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39765-L39787
[incroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39397-L39409
[rowroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39737-L39763
[endroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39788-L39809
