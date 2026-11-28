# Propagating an ideal through the components of the ordinary deformation space

Let $F$ be a totally real abelian field in the fitted tower, $d=[F:\mathbf Q]$, and let $s$ be the number of places above the odd prime $\ell$. Their common local degree is $d_v=d/s$. Let $\Lambda$ be the ring of integers of a finite extension of $\mathbf Q_\ell$, with residue field $k$ and uniformizer $\pi$. The points in this argument consist of a marked symplectic similitude representation together with an *ordered flag at each of the $s$ places*. The rational lattice and the Hilbert form have given two such residual points. The local question is whether knowing that an ideal vanishes on one component through a point suffices to put it on every component through that point. The proof finds a characteristic-$\ell$ curve in the intersection of two components on which the representation still spans all matrices and the local flag characters are distinct. [First residual point](RANK_FOUR_FIRST_TOWER_POINT.md#claim:RLT2) · [Hilbert modular seed](RANK_FOUR_HILBERT_SEED.md#claim:RHS5) · [Roadmap B6.48b, bc and bd][road]

## The ring completed at a residual point

<!--
% BEGIN OCC1
-->

<span id="claim:OCC1"></span>Use the alternating form with antidiagonal $(1,1,-1,-1)$ and put $i^*=3-i$. Let $j:B\to A$ be the tower's coefficient and matrix rings. The first records the characteristic polynomials of group elements and the ordered flag characters. The second records matrix entries in a basis in which the marking is diagonal, and lower unitriangular symplectic representatives of the flags. The algebra $A$ is of finite type over the complete Noetherian local ring $B$. If $x:A\to k$ has either of the two residual shapes below, $R=\widehat{A_{\ker x}}$ represents lifts of the full marked and flagged point.

Here are details of the passage to this completion. Start with the complete framed ring for lifts of the diagonal residual matrix representation and the local characters before adjoining flags. Finite Artin quotients detect the conditions, as in the construction of [RFP1](RANK_FOUR_FRAMED_PRESENTATION.md#claim:RFP1). The degrees of the four axes are $(1,1),(0,1),(1,0),(0,0)$ and an entry $ij$ has degree the difference. The characters have degree zero. Take finite sums of homogeneous elements, leaving each individual homogeneous summand complete. Each summand is a finite module over the degree-zero ring. In a presentation by finitely many homogeneous variables, the exponent vectors of a fixed weight have finitely many coordinatewise minimal elements. Dividing by a minimal monomial leaves weight zero. The same argument with nonconstant zero-weight monomials gives finitely many generators of their semigroup and a power series presentation of the zero-weight ring.

The marking has four distinct residual eigenvalues. Their ordered lifts are recovered from its characteristic polynomial by Hensel's lemma, and the coordinate projectors follow by interpolation. Inserting them into traces of products recovers every cyclic product of entries. These traces are known by expanding each projector as a polynomial in the marking. To see why this suffices for degree zero, assign an arrow $j\to i$ to an $ij$ factor in a monomial. The vector of incoming minus outgoing counts is $(h,-h,-h,h)$ by the two weight equations and the zero sum of the counts. Reflection of an arrow sends it to $i^*\to j^*$, replacing an entry by the corresponding entry of the inverse matrix times a known signed multiplier. When $h>0$, the excess of incoming arrows to $\{0,3\}$ over outgoing ones is $2h$. Reflect $h$ such incoming arrows from $\{1,2\}$. Each reflection subtracts $(1,-1,-1,1)$ from the count vector. When $h<0$ apply the reversed choice. The balanced arrows decompose into directed cycles by successively removing closed paths. Diagonal entries and the ordered characters are already known. Thus the degree-zero coefficients, including convergent series in the finite set of zero-weight generators, are determined in every local Artin quotient. Adjoin the finitely many lower flag coordinates, impose the upper triangular and prescribed diagonal equations in each flag basis, and take the image of the zero-weight coefficient ring as $B$. This constructs the indicated finite-type algebra. [Original coefficient and matrix algebra][space]

Write $\alpha=(1,0)$, $\psi=(0,1)$, $\beta=(-1,1)$, $\theta=(1,1)$ for entry weights. The two allowed representation supports off the diagonal are contained in
$$
 \{\beta,-\alpha,-\theta,-\psi\}\quad\hbox{or}\quad
 \{-\alpha,-\beta,-\psi,-\theta\}.
$$
To lift a point of either shape to a local Artin ring $D$, take respectively $\lambda=(-2,-1)$ or $(-1,-2)$, positive on the indicated support. Multiply each matrix entry of weight $w$ by $T^{\lambda\cdot w}$. Any off-diagonal entry with nonpositive exponent was in $\mathfrak m_D$. If $c$ bounds the absolute values of the negative exponents, the scaled matrices belong to
$D[[T]]\bigl[\mathfrak m_D T^{-1},\ldots,\mathfrak m_D T^{-c}\bigr]$ inside $D((T))$. This is a complete local ring, finite over $D[[T]]$ since the adjoined generators form a nilpotent ideal. Modulo its maximal ideal the scaled matrices are diagonal. Evaluate the diagonal universal ring there. A homogeneous element of degree $w$ has image $a_wT^{\lambda\cdot w}$, as is seen on homogeneous coordinate monomials and then by completion. Sending this image to $a_w$ defines a homomorphism on finite sums of homogeneous elements. It recovers the original matrices in $D$. Send the adjoined flag coordinates directly to the lifted flags. This gives the required map from $A$. Conversely its value on $B$ is determined by the characteristic polynomials and flag characters as just shown, and all remaining generators are matrix or flag entries. The map is unique and, with fixed reduction $x$, factors through $R$. Passage to inverse limits gives the assertion for complete local test rings. [Original scaling over Artin rings][art] · [Completion at the flagged point][complete]

<!--
% END OCC1
-->

## How large the intersections of components must be

<!--
% BEGIN OCC2
-->

<span id="claim:OCC2"></span>Assume the fitted deep local conditions of Cases II or III. The residual flag characters are $d_i$ on each decomposition group, the fixed similitude pairs opposite positions, the marking acts diagonally with four distinct eigenvalues and cyclotomic value one, and complex conjugation has multiplier $-1$ and two eigenvalues of each sign. Then $R$ has a power series presentation over $\Lambda$ with $t$ variables and $r$ equations satisfying
$$
                         t-r\ge 2d+2-2s .
$$

For the cohomology count, let $K$ be the kernel of the **diagonal** residual characters and $\Gamma$ the quotient of $G_F$ killing $I_q\cap K$ at $q\nmid\ell$. Let $V=\mathfrak{sp}_4(k)$ with conjugation by the given residual point. At $v\mid\ell$, let $\mathfrak b_v$ preserve the local flag and put $Q_v=V/\mathfrak b_v$. These spaces have dimensions $10,6,4$, respectively. Let $H_b^i$ be the cohomology of the shifted cone of restriction from global cochains of $V$ on $\Gamma$ to the sum of local cochains of $Q_v$. The residual matrices are triangular after ordering by $\lambda$, by OCC1. Filtering $V$ by these weights shows its constituents are two trivial lines and the eight root lines. The marking excludes the residual cyclotomic character as a root constituent and complex conjugation excludes it as a trivial constituent. Thus the Tate dual of $V$ has no global invariants.

For clarity, at the primes where the diagonal datum ramifies away from $\ell$, there is a correction in the global Euler calculation. Take $G=G_{F,S'}$, allowing the places over $\ell$ and these extra primes. The kernel $L$ of $G\to\Gamma$ is normally generated by the corresponding $J_q=I_q\cap K$. The finite inertia in $G_{F_q}/J_q$ has order prime to $\ell$. Averaging followed by cohomology of the procyclic unramified quotient gives $h^2(G_{F_q}/J_q,V)=0$ and $h^1(G_{F_q}/J_q,V)=h_q^0(V)$, where $h^i$ denotes dimension. By inflation–restriction and local Euler characteristic,
$\dim\operatorname{Hom}(J_q,V)^{G_{F_q}}=h_q^1(V)-h_q^0(V)=h_q^2(V)$.
Restriction injects $\operatorname{Hom}(L,V)^G$ into their sum by normal generation. If $u$ is the dimension of the degree-two inflation kernel, global inflation–restriction gives $u+h_G^1-h_\Gamma^1\le\sum_q h_q^2(V)$. An inflated class vanishes locally at these extra primes. Poitou–Tate and the vanishing of the dual invariants give surjectivity of $H^2(G,V)\to\bigoplus_{v\in S'}H^2(F_v,V)$. Local duality gives surjectivity also under $V\to Q_v$. It follows that the kernel dimension $k_b$ of $H^2(\Gamma,V)\to\bigoplus_{v\mid\ell}H^2(F_v,Q_v)$ satisfies
$$
 k_b+\sum_{v\mid\ell} h_v^2(Q_v)
     \le h_\Gamma^1-h_G^1+h_G^2.
$$
Indeed a class restricting to zero in the $Q_v$ has, after inflation, only the local kernels of $V\to Q_v$ left in addition to the global localization kernel. Substituting the global and local Euler formulas into the cone exact sequence now gives
$$
 \dim H_b^1-\dim H_b^2-\dim H_b^0
 \ \ge\ \sum_{v\mid\ell} d_v\dim\mathfrak b_v
          -\sum_{w\mid\infty}\dim V^{c_w}=2d .
$$
Here $V^{c_w}$ has dimension four since the two sign spaces are Lagrangians paired with each other, and an infinitesimal centralizer is determined by an endomorphism of one of the two planes. [Finite-module duality and Euler characteristics][milne] · [Original cone estimate][euler]

Temporarily allow the local characters to vary on the $\ell$-primary torsion of local units. In a small extension, the failure of lifted matrices to multiply gives a two-cocycle in $V$ and the failure of their local flag equations gives trivializations after projection to each $Q_v$. The cone class in $H_b^2$ vanishes precisely when changes of the lifts give a representation and the indicated flags. Applying this calculation to each linear functional on the kernel of a minimal presentation modulo its maximal-ideal multiple gives at most $\dim H_b^2$ equations. Indeed a zero obstruction gives a splitting in the corresponding one-dimensional extension, and the difference of two lifts from the power series presentation is a derivation vanishing on its minimal relation ideal, as in RFP1. The infinitesimal lifts modulo infinitesimal conjugation give $H_b^1$. Distinct eigenvalues permit an infinitesimal conjugation making the marking diagonal. The remaining changes are the diagonal symplectic Lie algebra of dimension two, with stabilizer $H_b^0$. Thus the relative tangent dimension is $\dim H_b^1+2-\dim H_b^0$. Finally the $\ell$-primary torsion of the abelianized inertia at $v$ is cyclic by local reciprocity. Fixing the first two character values on a generator determines their paired characters by the multiplier. This costs at most $2s$ equations and proves the bound. [Square-zero presentation in the source][obstr] · [Original rank-four count with the torsion conditions][count]

<!--
% END OCC2
-->

## Removing the loci with reducible generic representation

<!--
% BEGIN OCC3
-->

<span id="claim:OCC3"></span>Suppose $s\le C$. Assume that the spaces of global cocycles for weights $0,\pm\psi$ have dimension at most $C$, those for the six odd roots $\pm\alpha,\pm\beta,\pm\theta$ have dimension at most $d+C$, and the odd-root cocycles that become coboundaries at all places over $\ell$ have dimension at most $C$. Here the global cocycles are on the marked inertia quotient $\Gamma$, with their prescribed away-from-$\ell$ conditions. Write $E(w)$ if some residual representation entry of weight $w$ is nonzero. For the first support in OCC1 require flag support in $\{-\alpha,-\psi,-\theta\}$. The following three groups of alternatives cover the five residual types used in the source.

* The representation has $E(-\psi)$ and at least one of $E(\beta),E(-\alpha)$, or it has both $E(-\alpha),E(-\beta)$.
* The representation is supported in $\{\beta,-\alpha,-\theta\}$, the flags in $\{-\alpha,-\psi,-\theta\}$, and every $20$ flag entry is nonzero. Require $E(-\alpha)$ or require both $E(\beta),E(-\theta)$ and $d_0/d_1\ne1$ on each decomposition group.
* The representation is supported in $\{-\beta,-\psi,-\theta\}$ and every $10$ flag entry is nonzero. Require $E(-\psi)$ or both $E(-\beta),E(-\theta)$.

At every prime of $R$ the marking is diagonal with unit pairwise eigenvalue differences. A reducible geometric representation has an invariant coordinate subspace by its spectral projectors. The perpendicular subspace is invariant as well. Each proper support is thus contained in a maximal support obtained by preserving a coordinate line, an isotropic coordinate plane, or the orthogonal pair of nondegenerate planes $03,12$. Here $03$ denotes $\langle e_0,e_3\rangle$. Conversely, the algebra spanned by the group matrices contains an entry matrix unit whenever that entry occurs, by projecting on both sides. Full geometric matrix span is equivalent to escaping the nine closed loci just listed. For each such locus its dimension is at most $1+d+20C$, apart from the nondegenerate pair in the last group of alternatives. That exceptional locus forces coincidence of two local characters.

To prove the dimension bound, filter tangent vectors at $x$ by the least weight of their matrix and flag coordinates under conjugation by $\operatorname{diag}(T^{m_0},\ldots,T^{m_3})$. In the first group take $m=(0,2,1,3)$ on the first support of OCC1 and $(0,1,2,3)$ on the second. In the second and third groups take $(0,1,0,1)$ and $(0,0,1,1)$ respectively. In every case $m_i+m_{i^*}$ is constant. All nonzero residual entries have nonnegative exponent. In the equations on a lift over dual numbers, the coefficient at the least tangent exponent consequently obeys the linearized equations with the positive-exponent residual entries set to zero. This follows by expanding the group law, the form and the upper triangular flag equations under the conjugation. Inverses of the unitriangular flags are polynomial. The kernel of taking this coefficient is the next filtered space. Summing over the finitely many weights injects the associated graded tangent space into the tangent equations at the limit. This argument works with finite residue fields. [Original tangent filtration][flow] · [Derivations on the support quotient][tangent]

The limit representation is diagonal. The limit flag is respectively the identity, $1+b(E_{20}+E_{31})$, or $1+b(E_{10}-E_{32})$, with $b$ the corresponding nonzero local flag entry in the last two cases. Apply the diagonal representation to the first flag column. In the second group this gives $d_0=d_2$ locally, and in the third it gives $d_0=d_1$. A tangent vector to the representation is a cocycle matrix $Z$ for the diagonal adjoint action. The tangent vector $Y_v$ of the flag, translated to the identity, is strictly lower triangular. On the local group, conjugation of $D(g)=Z(g)+\operatorname{Ad}(r_0(g))Y_v-Y_v$ by the limit flag into its ordinary basis gives an upper triangular matrix. Thus each $D_{ij}$ represents the same local cohomology class as $Z_{ij}$.

In the following table, the entry is the one odd global coordinate retained in addition to $Z_{00},Z_{11}$. A blank means that the required residual entries exclude that subspace. To check the table, keep an entry $ij$ precisely when $j$ in the indicated subspace implies $i$ is in it, and apply the same test to its perpendicular. Delete a row in a given case if its resulting support fails the required $E$ conditions. The last column uses the full allowed union of residual alternatives in that group.

| Invariant coordinate subspace | First group | Second group | Third group |
|---|---:|---:|---:|
| $0$ | | | |
| $1$ | | $12$ | |
| $2$ | | | $03$ |
| $3$ | $12$ | $12$ | $12$ |
| $01$ | | $01$ | |
| $02$ | | | $03$ |
| $03$ and $12$ | | $03$ | character coincidence |
| $13$ | $12$ | $12$ | $12$ |
| $23$ | $01$ | $01$ | $01$ |

In the kernel of projecting to the indicated three global coordinates, every odd entry is locally a coboundary. For the identity flag the lower entries vanish in local cohomology and the table removes the only permitted independent upper odd entry. For the second flag, direct triangular multiplication and the symplectic identities give
$$
 D_{10}=-bD_{12},\qquad D_{30}=-b^2D_{12},\qquad
 D_{21}=2bD_{01}+b^2D_{03}.
$$
Locally the entries in each equality have the same coefficient character. In each row allowed by the second column of coordinates, at least one of $10,12,30$ and at least two of $21,01,03$ are outside the support or in the projection. Their classes are zero. Since $2b$ is a unit the displayed equations kill all six classes. With the third flag, the lower equations successively give $D_{21}=D_{30}=0$ and $D_{10}=b^2D_{01}+b(D_{00}-D_{11})$. In the kernel the diagonal entries vanish, since $Y_v$ is strictly lower and the representation is diagonal. For each ordinary row of the last column the $03,12$ entries and at least one of $01,10$ have zero class. This gives the same conclusion. The projection costs at most $d+3C$. Its kernel costs at most $10C$ for the ten independent symplectic entries and $6s$ for the flag tangents. The relative cotangent dimension is therefore at most $d+20C$. Adjoining a uniformizer to lifts of its basis generates the maximal ideal, proving the dimension estimate. [Original nine supports][supports] · [Odd-root tangent count][roots] · [The third flag calculation][third] · [Tangent bound on Krull dimension][reddim]

For the remaining nondegenerate pair in the third group, the first flag column has nonzero projections to both planes, by its $0$ and $1$ coordinates. Each plane has determinant the multiplier $\nu$. On a local element $g$ both planes therefore have eigenvalues $\psi_{v,0}(g)$ and $\nu(g)/\psi_{v,0}(g)=\psi_{v,3}(g)$. The character $\psi_{v,1}$ agrees with one of these at each $g$. The two equality subgroups cover the local group, so one is the whole group. Indeed the product of elements exclusive to opposite proper subgroups belongs to neither. This proves the coincidence assertion. [Original block calculation][coin]

<!--
% END OCC3
-->

## The cost of a coincidence on inertia

<!--
% BEGIN OCC4
-->

<span id="claim:OCC4"></span>Let $J\subset B$ and assume the weight-finiteness condition
$$
 \mathfrak m_B^e\subset J+(\pi)+
 (\psi_{v,i}(g)-1:v\mid\ell,\ g\in I_v,\ 0\le i\le3)
 \qquad(e\ge1).
$$
On this fitted tower the residual inertial characters at $\ell$ are trivial, the multiplier on inertia reduces to one in the special fibre, and the diagonal residual representation kills $I_v\cap\ker\varepsilon_\ell$. Set $U_v=I_v\cap\ker\varepsilon_\ell\cap\ker\bar r_D$ with $\bar r_D$ diagonal. At a prime $q$ of $B$ containing $(J,\pi)$ suppose two distinct flag labels give equal characters on $U_v$. Then
$$
                  \dim B/q\le 2d+1-d_v .
$$
Outside the small reducible loci of OCC3 the dimension of a prime quotient of $R$ contracting to $q$ is at most $\dim B/q+2+4s$.

For the first bound choose $d_v$ elements of inertia at each place lifting generators of the torsion-free pro-$\ell$ part of its local abelian image. Local reciprocity gives rank $d_v$. Into a complete local characteristic-$\ell$ domain with finite residue field, a continuous inertial character taking values in principal units is detected by these elements. The image is pro-$\ell$ by successive reduction, and an $\ell$-power root of unity has $(z-1)^{\ell^a}=0$, hence equals one. Choose one further element $g_0\in I_v$ generating its cyclotomic image topologically. Such a generator exists since $\ell$ is odd and $\mathbf Z_\ell^\times$ is procyclic. Equality on $U_v$ plus equality at $g_0$ gives equality on all of $I_v$.

Let $i,j$ be the coinciding labels. Choose the other paired indices $a,a^*$ complementary to $i,i^*$, taking $a=j$ if $j\ne i^*$. Set $\psi_{u,a}=1$ on the chosen generators at each $u$, set $\psi_{u,i}=1$ there for $u\ne v$, and impose equality at $g_0$ for $i,j$. In every prime quotient of $B/q$ satisfying these equations, the $a,a^*$ characters are trivial on inertia everywhere by the multiplier. The same is true of $i,i^*$ away from $v$. At $v$, if $j=i^*$, equality with its inverse forces a principal unit to have square one and thus to be one. If $j=a$, it has already been set equal to one. The weight-finiteness condition forces this prime to be maximal. We imposed $sd_v+(s-1)d_v+1$ parameters, giving the claimed bound by the height theorem. [Original local parameter argument][params] · [Generators of inertia][pins]

For the second bound contract the given prime first to $A$ and work over an algebraic closure of the fraction field of $B/q$. The ordered marking eigenvalues are fixed up to finite choice. In the full matrix locus two points with the same coefficient values are conjugate. Indeed traces of all products agree and the nondegenerate trace pairing on $M_4$ identifies the relations on the two sets of group matrices, giving an algebra isomorphism, hence an inner one. Any conjugator preserving the marked diagonal is diagonal. The two alternating forms differ by a scalar after conjugation by irreducibility, so the four diagonal conjugator entries satisfy $c_0c_3=c_1c_2$. Common scalars act trivially. Thus this part of the fibre has at most two matrix parameters. The exceptional support of OCC3, outside the other eight loci, must contain both directions of each of $03,12$. Otherwise it preserves one of the coordinate lines within that block. Projectors in the marked matrix give the diagonal entries and every two-entry cycle by taking traces. Prescribe a single nonzero $03$ entry. Multiplying by it recovers all the $30$ entries from these cycles, after which one nonzero $30$ entry recovers every $03$ entry. The same argument uses one parameter for the other plane. At each place four lower coordinates $10,20,30,21$ determine the symplectic flag matrix, as $n_{32}=-n_{10}$ and $n_{31}=n_{20}-n_{21}n_{10}$. Altogether this gives at most $2+4s$ independent parameters over the coefficient field. For the contracted prime $p$ in $A$ the dimension formula at the closed residual point bounds $\dim(A/p)_{\ker x}$ by $\dim B/q+\operatorname{trdeg}_{\kappa(q)}\kappa(p)$; the complete local base is universally catenary. The quotient of $R$ under consideration is a quotient of the completion of this local ring and satisfies the same bound. [Original fibre estimate][fibre] · [Torus calculation for the exceptional support][torus]

<!--
% END OCC4
-->

## Passing from one component to every component through the point

<!--
% BEGIN OCC5
-->

<span id="claim:OCC5"></span>Assume the hypotheses above and $d\ge30(C+1)^2$. The arithmetic property required of $J$ is the following. For a local coefficient specialization of the matrix ring $y:A\to k'[[T]]$ with $k'$ finite, suppose the constant term kills $\mathfrak m_B$, $yj(J)=0$, the generic matrix span is full, and at each place the four flag characters are pairwise distinct as characters on $U_v$. Then every prime of $B$ contained in $\ker(yj)$ must contain $J$. Under this hypothesis, **if one minimal prime through $x$ contains $JA$, every minimal prime through $x$ contains $JA$**.

Set $b=2d+1-2s$. In the completion $R$, Grothendieck's connectedness theorem applied to the regular complete local power series ring over $\Lambda$ and the $r$ equations of OCC2 connects the minimal primes by a chain of minimal primes in which consecutive $P,Q$ have $\dim R/(P+Q)\ge t-r\ge b+1$. Indeed the ambient dimension is $t+1$ and the intersection dimension guaranteed after $r$ cuts is at least $t-r$. Equivalently deleting a closed subset of dimension less than $t-r$ leaves the spectrum connected. A partition of the minimal primes into two groups with all mutual intersections smaller would contradict this deletion property. [Grothendieck, SGA 2, Exposé XIII, Théorème 2.1][sga]

Start at $P$ containing $JR$ and take an adjacent $Q$. Each small reducible locus has dimension $\le d+20C+1<b$ since $d>20C+2s$. For each triple $(v,i,j)$ of a place and two different indices, consider the closed locus defined by $(J,\pi)$ and equality of the two characters on $U_v$. Outside the small reducible loci the dimension of every prime quotient on it is $\le 2d+3+4s-d_v<b$, since $d/s>2+6s$. Both strict inequalities follow from $s\le C$ and the stated depth. The exceptional reducible type lies in one of the coincidences by OCC3.

There is a local map $R\to k'[[T]]$ killing $(P+Q,\pi)$ and escaping all these exclusions at its generic point. Here is the cut which produces it. Enlarge the list of small loci by the components of each coincidence locus whose generic points lie outside the first list. All members now have dimension $<b$, and their union covers the original exclusions. A component of $R/(P+Q,\pi)$ has dimension at least $b$ by the principal ideal theorem and catenarity of each complete local domain component. Choose one, and in its domain take the product $f$ of an element of each exclusion ideal nonzero there. While the dimension exceeds one choose a nonzero element of the maximal ideal outside all height-one primes dividing $f$, using finite prime avoidance. Any minimal prime over this element has height one and keeps $f$ nonzero. Iteration gives a one-dimensional complete local domain in characteristic $\ell$ avoiding all exclusions. Its normalization is finite by excellence and local by Henselianity and the absence of idempotents in a domain. It is a complete DVR with finite residue field $k'$, isomorphic to $k'[[T]]$ by the equal-characteristic structure theorem. [Original avoiding prime][cut] · [Roadmap B6.48bb][cutroad]

Compose the resulting curve with $A\to R$. It kills $J$ since it kills $P$. Its generic point satisfies the full-span and separation hypotheses and its closed point is $x$. The contraction to $B$ of $Q$ lies inside its coefficient kernel since the curve also kills $Q$. The stipulated arithmetic property of $J$ now puts $JR$ inside $Q$. Induct along the chain. Faithful flatness of $A_{\ker x}\to R$ and going down lift every minimal prime through $x$ to a minimal prime of $R$, so contraction proves the assertion in $A$. In particular this argument applies at the rational first point of RLT2 and at the mixed-weight seed of RHS5 on a fitted deep Case II tower with these cohomological bounds and the indicated ideal. For the seed's second alternative the fourth-power separation at each ordinary place in RTF2 implies the required nontriviality of $d_0/d_1$ there. [Original component propagation][chain] · [The five residual cases][chainend] · [Application to the Case II endpoints][roadcase]

If two such points are the evaluations at $0$ and $1$ of a homomorphism $A\to k[X]$, a minimal prime below its prime kernel belongs to both points. Knowing that all components through the first point contain $JA$ therefore supplies the initial component at the second. This last observation is what lets the component result be iterated along the polynomial families of flags and representations. The arithmetic assertion about $J$ on the separated irreducible curves and the construction of the connecting families are separate inputs to this application.

<!--
% END OCC5
-->

[space]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/SpaceEx.lean#L21-L85
[art]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/AdicExtensionMatrices/NearArt.lean#L9-L61
[complete]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FibreTraces/ComplOfNil.lean#L133-L217
[euler]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/GaloisCochains/ResH1SurjectiveOfIsomorphism.lean#L84-L179
[obstr]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/AdjointCoefficients/AbsPres.lean#L27-L97
[count]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/IncLoc.lean#L65-L117
[flow]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/RedTanFlow.lean#L93-L126
[tangent]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/CuspidalTwists/PRedA.lean#L57-L150
[supports]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/RedList.lean#L103-L139
[roots]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/RedTan.lean#L175-L254
[third]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/CuspidalTwists/PRedTanA.lean#L160-L254
[reddim]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/RedDim.lean#L88-L123
[coin]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/CuspidalTwists/PYCoin.lean#L117-L152
[params]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/OffDiagonalNilpotentRankFour.lean#L10-L101
[pins]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/BuildingsResidueChars/ExistsPinningElementsOfLocAb.lean#L26-L147
[fibre]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FibreTraces/FibTTrace.lean#L120-L177
[torus]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/CuspidalTwists/PTorusY.lean#L87-L128
[cut]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/NicePrimeEx.lean#L87-L125
[chain]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/ReductionTypeChainOfRedAYCoinFibY.lean#L78-L211
[chainend]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/ReductionTypeChainOfRedAYCoinFibY.lean#L213-L268
[milne]: https://www.jmilne.org/math/Books/ADTnot.pdf
[road]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L14013-L14058
[cutroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39812-L39820
[roadcase]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40342-L40358
[sga]: https://arxiv.org/abs/math/0511279
