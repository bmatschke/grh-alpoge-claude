# Choosing a lattice and its first residual point over the tower

A generic representation can reduce to a diagonal matrix in the lattice from which one starts. The lattice used for the first point of the tower must instead retain specified extension entries. Start in the marked integral basis of RRL1, either for an absolutely irreducible representation or for the nonsplit companion of RBC2. The argument below applies over a complete discrete valuation ring $O_1$ of odd residual characteristic $\ell$, in either characteristic of the fraction field. We follow the rational lattice selection and tower restriction in the original proof and the account in Roadmap B6.49d–e. [Rational lattice][road1] · [Restriction to the tower][road2]

## Maximizing the two diagonal exponents

<!--
% BEGIN RLT1
-->

<span id="claim:RLT1"></span>Let $r$ be the representation in the basis of RRL1, $n$ its lower unitriangular symplectic ordinary flag at $\ell$, and $t$ the marking with four distinct residual eigenvalues. There is a symplectic similitude change of lattice after a finite coefficient extension such that, writing $R,N$ for the reductions, the off-diagonal representation weights and flag weights satisfy
$$
 \operatorname{supp}R\subseteq\{\beta,-\alpha,-\theta,-\psi\},
 \qquad \operatorname{supp}N\subseteq\{-\alpha,-\psi,-\theta\}.
$$
Some representation entry of weight $\beta$ is nonzero. Write $E(w)$ for this occurrence condition at weight $w$. Either $E(-\psi)$ holds or $N_{20}\ne0$, the residual diagonal characters satisfy $d_0=d_2$ on $D_\ell$, and **no** residue scalar $m$ satisfies
$$
                 R_{12}(s)=m(d_2(s)-d_1(s))\qquad(s\in D_\ell).
$$
These conclusions use the selected label order. The symbols $\alpha,\beta,\psi,\theta$ here denote weights of the diagonal change of basis. Evaluation on the four characters $d_i$ gives the associated Galois characters.

Normalize $v(\varpi)=1$ for a uniformizer $\varpi$ of $O_1$. Conjugate by a diagonal with exponents $(a+b,b,a,0)$. Its multiplier has exponent $a+b$. The entries contributing to each pair of opposite weights are as follows. The weight of entry $ij$ is the exponent in row $i$ minus the exponent in column $j$.

| Weight | Value on $(a,b)$ | Representation entries | Entries of the opposite weight | Independent flag entry of the opposite weight |
|---|---|---|---|---|
| $\alpha$ | $a$ | $01,23$ | $10,32$ | $n_{10}$ |
| $\beta$ | $b-a$ | $12$ | $21$ | $n_{21}$ |
| $\psi$ | $b$ | $02,13$ | $20,31$ | $n_{20}$ |
| $\theta$ | $a+b$ | $03$ | $30$ | $n_{30}$ |

Conjugation acts on $n$ by the same formula. Right multiplication by the inverse diagonal merely chooses generators of the same transformed flag. For each of the eight weights $w$, let $c_w$ be the least valuation of a nonzero representation entry of that weight over all group elements, including its listed flag entry if nonzero. Omit an empty collection. These minima exist by discreteness and integrality. The inequalities
$$
                         c_w+w(a,b)\ge0
$$
give integrality for the full representation and the four independent flag coordinates. The remaining two lower entries satisfy $n_{32}=-n_{10}$ and $n_{31}=n_{20}-n_{10}n_{21}$ also after conjugation. The origin is feasible. By RRL1 some entry of weight $-\psi$ is generically nonzero, bounding $b$ above. At fixed $b$, a generically nonzero entry of weight $\beta,-\alpha$ or $-\theta$ bounds $a$ above. Maximize first $b$, then $a$. A bounded linear objective on a nonempty polyhedron attains its maximum, so this gives a vertex. Two independent rows of the active inequalities determine it, and their determinant is $\pm1$ or $\pm2$. Thus adjoining $\sqrt{\varpi}$ realizes the diagonal exponents in a finite extension. The diagonal marking, the ordinary characters, the inertia identities and the similitude law persist. [Linear inequalities in the original proof][lp] · [Integral change of lattice][vertex]

Let $S$ be the set of weights for which the inequality is an equality. Equality means that a representation entry or a listed independent flag entry survives reduction. Initially all off-diagonal entries are in the maximal ideal, with the possible exception of the flag coordinate $n_{20}$ among the four listed coordinates. Thus $w(a,b)<0$ for each $w\in S$ other than $-\psi$. If $-\psi\in S$, then $b=c_{-\psi}\ge0$.

We first impose the arithmetic restriction on the active inequalities. Suppose the weight of $ij$ is one of $\pm\alpha,\pm\beta,\pm\theta$ and there are no nonzero products $R_{ix}(g)R_{xj}(h)$ for $x\ne i,j$. The original diagonal entries still reduce to $d_i$. Matrix multiplication gives the cocycle relation for $f=R_{ij}/d_j$ with character $\gamma=d_i/d_j$. If $R_{ij}=m(d_j-d_i)$ on $D_\ell$, then $f$ is a local coboundary there. At a marked $p\ne\ell$, RMD2 gives $p\equiv1\pmod\ell$ and $\gamma(\sigma_p)\ne1$. Thus both $\gamma$ and its Tate dual have zero local invariants. Local Tate duality and the Euler characteristic formula give $H^1(\mathbf Q_p,k(\gamma))=0$, where $k$ is the residue field. At all remaining finite places $f$ vanishes on $I_p\cap\ker\bar r_0$ by the rational inertia condition. In either label order these six ratios are precisely the characters of RMD3. Therefore $f$ is globally a coboundary. At $t$ it vanishes and $\gamma(t)\ne1$, so its cobounding scalar is zero. Evaluating on the separating $\sigma_\ell$ gives $m=0$ as well. This reasoning persists after residue extension by applying RMD3 in each coordinate. [Odd-weight vanishing][odd] · [Application to a single matrix entry][entry] · [Milne, Chapter I, §2][milne]

On $D_\ell$ the first column of $R(s)N$ is $d_0(s)$ times the first column of $N$. If $-\alpha\notin S$, then $R_{10},R_{32},N_{10}$ vanish. The two intermediate products for entry $30$ vanish, and row $3$ of the flag equation gives $R_{30}=N_{30}(d_0-d_3)$. The cocycle argument gives $R_{30}=N_{30}=0$. If $\beta,\psi\notin S$, then $R_{12},R_{13}$ vanish. Row $1$ gives $R_{10}=N_{10}(d_0-d_1)$ and the two intermediate products vanish, forcing $R_{10}=N_{10}=0$. The inverse similitude formula at $g^{-1}$ reads $R(g^{-1})=\nu(g)^{-1}J^{-1}R(g)^tJ$, which also kills the reflected entry $32$. Hence
$$
 -\theta\in S\ \Longrightarrow\ -\alpha\in S,
 \qquad
 -\alpha\in S\ \Longrightarrow\ \beta\in S\ \text{or}\ \psi\in S.
$$
[Source proof of both implications][forbid]

At the chosen vertex each of the directions $(1,0)$, $(0,1)$ and $(-1,1)$ must have negative pairing with some active row. Otherwise a sufficiently small step would improve the lexicographic objective while respecting all inequalities. From the table, $S$ must therefore meet each of
$$
 \{-\alpha,\beta,-\theta\},\qquad
 \{-\psi,-\beta,-\theta\},\qquad
 \{-\psi,\alpha,-\beta\}.
$$
If $\beta\notin S$, the first intersection and the two arithmetic implications give $-\alpha,\psi\in S$. Their strict signs require $a>0>b$, excluding every member of the third intersection. Thus $\beta\in S$ and $b<a$, which excludes $-\beta$. If $-\psi\notin S$, the third intersection now gives $\alpha\in S$, hence $b<a<0$. The second intersection then forces $-\theta\in S$, which would require $a+b>0$. Consequently $-\psi\in S$ and $a>b\ge0$. The sign rule eliminates $\alpha,\psi,\theta,-\beta$. In particular $N_{21}=0$, and $\beta$ is tight only through $R_{12}$.

If neither $R_{20}$ nor $R_{31}$ survives, tightness of $-\psi$ must come from $N_{20}\ne0$. Row $2$ of the first-column equation now gives $d_2N_{20}=d_0N_{20}$ on $D_\ell$. In entry $12$ the two intermediate products vanish because $R_{02}=R_{13}=0$. The scalar relation in the statement would kill $R_{12}$ by the cocycle argument, contradicting tightness. Since $d_2(\sigma_\ell)\ne d_1(\sigma_\ell)$, the value there uniquely determines a putative scalar, even in an extension of $k$. This proves the asserted alternatives. [Original residue shape][shape] · [Roadmap proof of the rational lattice][road1]

<!--
% END RLT1
-->

## Transport to the places of the totally real field

<!--
% BEGIN RLT2
-->

<span id="claim:RLT2"></span>Use the initial totally real field $F$ chosen for the RRL1 labeling, or a fitted enlargement with that labeling. In particular $F/\mathbf Q$ is normal and its tower marking $t_F\in G_F$ separates all four residual characters. Restrict the lattice and representation of RLT1 to $G_F$. With its ordinary flags at the specified prolongations above $\ell$, its reduction defines a tower point realizing at least one of
$$
                   E(-\psi)\ \land\ E(\beta),
          \qquad   V\ \land\ E(-\alpha).
$$
Here $V$ requires the restricted representation support to lie in $\{\beta,-\alpha,-\theta\}$ and each flag to have support in $\{-\alpha,-\psi,-\theta\}$ with nonzero $20$ entry.

Fix a prolongation above $\ell$ and choose $g\in G_{\mathbf Q}$ carrying the original prolongation to it. The integral transported flag is the column flag of $r'(g)n'$, with $r',n'$ the conjugated integral matrices of RLT1. It has a lower unitriangular representative. Indeed its reduction $R(g)N$ has first leading minor $d_0(g)$ and second leading minor $d_0(g)d_1(g)$ by RLT1 and $N_{21}=0$. For a symplectic similitude $X$ in rank four, its upper left three-by-three minor is $\det(X)(X^{-1})_{33}=\nu(X)X_{00}$ in this antidiagonal convention. It too is a unit. Gaussian elimination therefore gives a lower unitriangular factor and an upper invertible factor over the coefficient ring. Uniqueness and the symplectic inverse-transpose involution show the lower factor is symplectic. These eliminations commute with reduction, which gives the lower representative $N_v$. [Original integral transport to each prolongation][restrict]

Comparing the first two columns before and after elimination gives, in the residue field,
$$
 (N_v)_{21}=0,\qquad
 (N_v)_{20}d_0(g)=R_{20}(g)+d_2(g)N_{20}.
$$
Indeed row $0$ of the first two columns is $(d_0(g),0)$ and row $2$ is $(R_{20}(g)+d_2(g)N_{20},0)$. Conjugating the decomposition and inertia groups transports the ordinary characters. Their reductions are the selected $d_i$ and their integral restrictions on inertia are the rational pair's prescribed characters in its original ordinary order. At the local subgroup whose image in the abelianization has $\ell$-power torsion these characters are trivial: the cyclotomic image in $\mathbf Z_\ell^\times$ has no $\ell$-power torsion, the prime-to-$\ell$ finite factors have none, and the tower kills the finite $\ell$-primary factor. Such a local element belongs to inertia because the unramified quotient has no torsion. The enlarged marking is a power of the initial marking, so it remains diagonal. Away from $\ell$, the kernel $I_v\cap\ker\bar r_0$ is killed directly at the primes outside the original marked set. At an originally marked $p\ne\ell$, the tower kills the remaining $\ell$-primary finite character. Since the residual diagonal is one and the cyclotomic character is unramified at $p$, the finite character $\theta$ of RMD1 is then one on the inertia element. Conjugating to the original prolongation puts the element in the rational pair's prescribed kernel $I_p\cap\ker\theta$. These are the ordinary and inertia conditions for the tower point with empty auxiliary set. Adding auxiliary primes only weakens its away-from-$\ell$ kernel condition. [Source flag identities and tower conditions][facts] · [Inertia at the original marked primes][kill] · [The local torsion condition][mu]

It remains to check the occurrence conditions after restriction. Let $f=R_{ij}/d_j$ obey the cocycle law for $\gamma=d_i/d_j$. If it vanishes on $G_F$, then $f(t_F)=0$ and normality gives
$$
             0=f(gt_Fg^{-1})=(1-\gamma(t_F))f(g).
$$
As $\gamma(t_F)\ne1$, vanishing on $G_F$ forces vanishing on $G_{\mathbf Q}$. In the support of RLT1 the two intermediate products are zero for $20,31,12$. Thus any nonzero entry of weight $-\psi$ and the nonzero entry $12$ of weight $\beta$ both survive restriction in the first alternative.

In the other alternative $R_{20}=R_{31}=0$. The transport formula gives $(N_v)_{20}=d_2(g)N_{20}/d_0(g)\ne0$ at every chosen place, proving $V$. If no entry of weight $-\alpha$ survived, $R_{10}$ would vanish on $G_F$. Since $R_{20}=R_{13}=0$, the entry $10$ also satisfies the two-term product law and must vanish globally. Row $1$ of the first-column ordinary identity at the original $D_\ell$ now reads
$$
             R_{12}(s)N_{20}=N_{10}(d_0(s)-d_1(s)).
$$
But $d_0=d_2$ there and $N_{20}\ne0$. Thus $m=N_{10}/N_{20}$ would give exactly the scalar ruled out in RLT1. The restricted representation must have $E(-\alpha)$. This constructs the first residual point to which the component comparison applies. [Original proof of survival under restriction][survive] · [Roadmap B6.49e][road2]

<!--
% END RLT2
-->

[lp]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/RootSystemLinearProgramCases.lean#L99-L180
[vertex]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/AdicLattices/Vertex.lean#L45-L111
[odd]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/AdicLattices/OddVan.lean#L55-L87
[entry]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/AdicLattices/EntVan.lean#L31-L64
[forbid]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/AdicLattices/NotTight.lean#L45-L101
[shape]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/AdicLattices/LowCase.lean#L39-L104
[restrict]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/RestrQ.lean#L67-L118
[facts]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/FlagFacts.lean#L37-L102
[survive]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/FlagFacts.lean#L102-L141
[kill]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/RootsOfUnityShapes/KillQ.lean#L6-L33
[mu]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/RootsOfUnityShapes/MuPow.lean#L28-L88
[road1]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40084-L40128
[road2]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40130-L40146
[milne]: https://www.jmilne.org/math/Books/adt.html
