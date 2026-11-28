# The local and integral charts of the rank-four Selmer argument

Let $O$ be the integers in a finite extension $K$ of $\mathbf Q_\ell$ for an odd prime $\ell$. In the symplectic case of the original proof, the exponent is $e\ge2$, the target character is $\theta$, and the diagonal representation and its multiplier are
$$
 \rho_0=\operatorname{diag}(\alpha\Psi,\Psi,\alpha,1),\qquad \nu=\alpha\Psi,
 \qquad \Psi=\epsilon_\ell^e\theta,\quad
 \alpha=\epsilon_\ell\omega^{-1}\xi .
$$
Here $\epsilon_\ell$ is cyclotomic, $\omega$ is the Teichmüller lift of its reduction, $\xi$ is the auxiliary odd character, and $\Psi$ is even. Use the alternating form with antidiagonal $(1,1,-1,-1)$ and number rows and columns from zero. Put $T=\{\ell\}\cup\{p\ne\ell:\ell\mid\#\theta(I_p)\}$. We work with a good marked datum: in particular $\xi$ is unramified on $T$, the four residual diagonal entries on a chosen Frobenius $\sigma_p$ are separated between the blocks $\{0,2\}$ and $\{1,3\}$ at every $p\in T$, and $\epsilon_\ell(\sigma_\ell)=1$. The marking $\phi$ has the same residual diagonal as $\sigma_\ell$. The auxiliary vanishing assumption on the six characters between these blocks is stated below where used. [The original case on the moving fields][cases] · [The marked datum and its allowed lifts][good]

## Local coordinates at the diagonal representation

<!--
% BEGIN RDC1
-->

<span id="claim:RDC1"></span>At $p\in T$ away from $\ell$, the completed characteristic-zero local lifting ring at $\rho_0$ is smooth of dimension ten. At $\ell$ it is smooth of dimension fourteen. Give each entry $ij$ the difference of the row and column weights from the ordered list
$$
 (1,1),\ (0,1),\ (1,0),\ (0,0).
$$
There are two diagonal symplectic directions of weight $(0,0)$. The four positive roots, in upper triangular positions, have characters $\Psi,\alpha,\Psi/\alpha,\alpha\Psi$ and weights $(0,1),(1,0),(-1,1),(1,1)$ respectively. Their negatives are the lower roots. These eight lines and the two diagonal directions exhaust the Lie algebra of fixed multiplier, since the linearized form equation pairs entry $ij$ with $3-j,3-i$. Each root has multiplicity one at $p\ne\ell$. At $\ell$ each positive root has multiplicity two and each negative root multiplicity one. [Original local equations and weights][local] · [Roadmap, B6.31e][locroad]

For $p\ne\ell$ the imposed kernel on inertia is $I_p\cap\ker\theta$. The quotient of the decomposition group by this kernel is abelian: every commutator belongs both to inertia and to the kernel of the character. A generator $\tau$ of its finite inertia subgroup acts at $\rho_0$ with eigenvalues $\zeta,\zeta,1,1$, where $\zeta=\theta(\tau)\ne1$. In a local Artin $K$-algebra lifting this point, the polynomial $X^{\operatorname{ord}(\zeta)}-1$ is separable and annihilates $\rho(\tau)$. Its factors other than $X-\zeta$ and $X-1$ act invertibly by reduction. The two resulting eigenspaces are free of rank two and complementary. Both are isotropic: for vectors of common eigenvalue $\lambda$, their pairing is killed by $\lambda^2-\zeta$, a unit for $\lambda\in\{1,\zeta\}$. They are therefore complementary Lagrangians. Any lift of the first Lagrangian is a graph with three symmetric parameters after identifying the opposite plane with its dual. The second gives three more. Frobenius commutes with $\tau$ and has four free matrix entries on the first plane; the action on the other is the inverse transpose multiplied by the prescribed similitude. Conversely these choices recover the lift. The graph parameters have weights $(0,\pm1)$ and $(\pm1,\pm1)$ with all four sign pairs, and the first-plane matrix contributes $(0,0)$ twice and $(\pm1,0)$. This proves the count, allowing $\zeta-1$ to be a nonunit of $O$ throughout. [Original tame lift and tangent spaces][tlift] · [Tame chart][tchart]

At $\ell$ the marking $s_0\in I_\ell$ kills $\theta$ and $\omega$ and has $\epsilon_\ell(s_0)$ of infinite order. For $d_i=\rho_{0,ii}(s_0)$ the four exponents $e+1,e,1,0$ are distinct. On a lift at the characteristic-zero point, the imposed characteristic polynomial at $s_0$ makes
$$
 \frac{\prod_{j\ne i}(\rho(s_0)-d_j)}{\prod_{j\ne i}(d_i-d_j)}
$$
the projection to a rank-one summand. The other ordinary equations say that successive sums of these lines form a stable flag and that inertia acts on its graded lines by the prescribed characters. Similitude makes the flag self-dual. Conversely an upper triangular symplectic lift with these inertia characters, in a basis adapted to a lifted isotropic flag, satisfies the equations: the distinct eigenvalues of $s_0$ recover that same flag. The open opposite cell of the flag variety supplies four lower-root parameters, each once.

On a fixed flag the diagonal lifts have two free unramified characters, the other two being determined by the multiplier. For any upper root $\gamma$, $H^0(D_\ell,K(\gamma))=0$ by its positive cyclotomic weight on $s_0$. Local Tate duality identifies the dual obstruction with $H^0(D_\ell,K(\epsilon_\ell/\gamma))$. The cyclotomic weight rules this out unless $\gamma=\alpha$ or $e=2$ and $\gamma=\Psi/\alpha$. In either exceptional case $\bar\gamma(\sigma_\ell)\ne1$ by separation, whereas $\epsilon_\ell(\sigma_\ell)=1$. Thus the root $H^2$ vanishes in every case. Along a small Artin extension choose lifts of the diagonal unramified parameters, then lift the upper unipotent entries in increasing root height. The multiplicativity defect in each successive central root quotient is a two-cocycle with coefficients $K(\gamma)$ tensored with the square-zero kernel. Its vanishing class supplies the required correction. The local Euler characteristic gives $\dim_K H^1(D_\ell,K(\gamma))=1$; with its coboundaries the space of cocycles has dimension two. This yields two diagonal, eight upper and four lower parameters. The weights listed above are those of the actual framed tangent space, including changes of flag. [Original ordinary lifting][olift] · [Ordinary tangent spaces][otan] · [Ordinary chart][ochart]

For the integral local ring used below, take the image of the local universal ring with its imposed equations in this completed characteristic-zero local ring. Its kernel is prime because the target is a power series domain. Localizing at the origin after inverting $\ell$ and then completing gives back the same germ: a Noetherian local ring embeds in its completion, and the kernel just contracted to the integral ring already vanishes in the localized germ. The image is a complete local quotient of the original ring. The equations and origin are invariant under diagonal conjugation, so the map respects bidegrees. This construction uses the characteristic-zero flag projectors only inside the germ. [Original selection of the local domains][locbase]

<!--
% END RDC1
-->

## The framed equations and their integral quotient

<!--
% BEGIN RDC2
-->

<span id="claim:RDC2"></span>Use the [framed local-to-global presentation](RANK_FOUR_FRAMED_PRESENTATION.md#claim:RFP1), with the frame at $\ell$ fixed and the local domains of RDC1 as base factors. Assume the six residual characters $\bar\alpha^{\pm1},(\bar\Psi/\bar\alpha)^{\pm1},(\bar\alpha\bar\Psi)^{\pm1}$ have the following property: a cocycle locally a coboundary at $T$ and zero on $I_p\cap\ker\bar\rho_0$ elsewhere is a global coboundary. We use the framed presentation theorem, which permits one relative variable per relative tangent direction and a list of relative equations indexed by a basis of the obstruction space (zero equations can fill unused slots). Then there is an integral domain $R$ with a rational chart at its origin and a surjection to a ring $S$ carrying the marked representation. Write $b=|T|-1$, and $a_-,a_+,a_0$ for the relative tangent dimensions at $(0,-1),(0,1),(0,0)$. Put
$$
 r=1+b+a_-,\qquad r'=2+b+a_+,\qquad m=2+2b+a_0 .
$$
The chart of $R$ has $r,r',m$ coordinates in these three bidegrees and three further coordinates of bidegrees $(1,0),(-1,1),(1,1)$. The kernel of $R\to S$ has a homogeneous generating list with $r+1,r',m$ entries in the three first-degree-zero bidegrees and no others. [Original framed presentation][frame] · [Original equation counts][excount]

To count the variables and equations, let $V_j$ be the fixed-similitude adjoint space of bidegree $j=(j_1,j_2)$ over the residue field. Its character is $\bar\alpha^{j_1}\bar\Psi^{j_2}$. For the framed relative problem the difference of obstruction dimension and tangent dimension is
$$
 \dim V_j^{c=1}+\dim H^0(\mathbf Q,V_j^\vee(1)).
$$
This is the framed Euler characteristic, obtained by taking dimensions in the local-to-global Poitou–Tate sequence and using the local Euler characteristics at the specified finite places and the global Euler characteristic over $\mathbf Q$. In an even piece the dual invariant term vanishes at complex conjugation. In a cross-block piece it vanishes at $\sigma_\ell$, where the residual root is nontrivial and the cyclotomic character is one. Thus the excess is two in bidegree zero, one at each of $(0,\pm1)$ and zero elsewhere. Moreover a relative tangent in a cross-block root is a global coboundary by the residual hypothesis. Its local witness is zero at the fixed frame at $\ell$. Evaluation at $\sigma_\ell$ forces the global cobounding scalar to be zero. Separation at every other $\sigma_p$ then kills each of the other frame witnesses. Thus the relative tangent and obstruction both vanish on all six cross-block roots. [Framed Euler characteristic][euler] · [Framed tangent vanishing][h1c] · [Evaluation on the six roots][nums]

Let $P$ be the completed local base with the relative variables adjoined, and $P\to U$ the framed presentation with the global relative equations $f_\beta$. For each $p\in T$ take the six entries $01,03,21,10,30,12$ of the global matrix $\rho(\phi)$ if $p=\ell$, and of its local frame matrix if $p\ne\ell$. Lift these entries to homogeneous elements $t$ of $P$. Each selected entry detects one of the six cross-block root vectors $X$; normalize its indicated coefficient to one. At $\ell$ simultaneously conjugate the global and local lifts by $1+\eta X$, with $\eta^2=0$, leaving the frame matrices the identity. The derivative in the selected entry is $\rho_{0,jj}(\phi)-\rho_{0,ii}(\phi)$, a unit by separation. Away from $\ell$, change just the local basis and its frame compatibly by this root vector; the indicated frame entry then has derivative one, up to the orientation of the basis change. Both deformations are allowed since the local conditions are conjugation-invariant. All other selected entries have zero derivative on this vector. Thus the $6|T|$ linear forms are independent in the rational chart of $P$. Completing at the origin over $K$ and using the formal inverse function theorem removes one coordinate of the indicated weight for each. At $p\ne\ell$ this uses all six cross-block coordinates, and at $\ell$ it leaves the three positive cross-block roots. RDC1 gives the remaining counts. [Original Jacobian test][jac]

The integral quotient needs one more operation. First put $P_1=P/(t)$ and let $\varphi:P_1\to K[[\mathbf y]]$ be the chart just obtained. Set $R=P_1/\ker\varphi$. Its kernel construction preserves the homogeneous presentation and makes $R$ a domain. Every $O$-valued derivation at the origin of $P$ killing the $t$ descends to $R$. Indeed it first descends to $P_1$. If $h\in\ker\varphi$, its value and all its rational linear coefficients vanish. By the chart's rational cotangent isomorphism there is $0\ne d\in O$ with $dh$ in the square of the origin ideal of $P_1$. Applying the derivation gives $dD(h)=0$, hence $D(h)=0$. This argument explains why an integral lift of a torsion-valued tangent can pass to the smaller ring. [Original quotient by the chart kernel][cut]

For each additional frame impose the $02,20,00,11$ entries of its difference from the identity. Impose also the $02,20$ entries of $\rho(g_0)+\nu(g_0)\rho(g_0)^{-1}$ at the second marking $g_0$. Lift these homogeneously to $P$ and form $S$ by quotienting $R$ by their images and the $f_\beta$. The framed universal representation descends because the composite $P\to S$ kills all $f_\beta$. Each additional frame contributes one equation of each sign and two of degree zero; the second marking contributes one of each sign. The framed relative equations contribute $a_-+1,a_++1,a_0+2$. The asserted counts follow. In particular $S$ is a quotient of the universally marked ring. The original construction first takes the image in the characteristic-zero chart; identifying the naïve quotient $P/(t)$ with that image would require injectivity of $\varphi$. [Original factorization through the framed ring][factor] · [Roadmap, B6.31][presentationroad]

<!--
% END RDC2
-->

## Restriction to first degree zero

<!--
% BEGIN RDC3
-->

<span id="claim:RDC3"></span>In the integral ring $R$ of RDC2, let $R_{(i,j)}$ consist of images of power series supported on monomials of bidegree $(i,j)$. Define
$$
 A=\bigoplus_{j\in\mathbf Z} R_{(0,j)}\ \subset R .
$$
An element of $A$ has finitely many second degrees, although a single homogeneous power series may contain infinitely many monomials. The ring $A_0=R_{(0,0)}$ is complete Noetherian local. As an algebra over $A_0$, the ring $A$ is generated by a finite list in second degrees $-2,-1,1,2$. Moreover $\ker(A\to S)$ is generated over $A$ by the same list of $r+1,r',m$ relations as in RDC2. [Definition of the two gradings][entries] · [Original degree bound][generators]

To prove finiteness, choose the finite homogeneous variable set of the presentation of $R$. On exponent vectors use the coordinatewise order. Every subset of $\mathbf N^n$ has finitely many minimal elements by Dickson's lemma. For the nonzero vectors of bidegree $(0,0)$, subtracting a minimal vector and inducting shows they generate the whole weight-zero monoid. Substituting their monomials gives a surjection from a finite-variable formal power series ring over $O$ onto $A_0$. Indeed one may choose a factorization for every weight-zero monomial and group the coefficients by these factorizations. Only finitely many exponent vectors have a factorization of any bounded length, since the generating vectors are finite. This proves the complete local assertion. For each fixed $(0,j)$, subtracting one of the finitely many minimal vectors in its fiber leaves a vector of bidegree $(0,0)$. Thus every homogeneous series of this weight is a finite sum of the corresponding minimal monomials times series of bidegree $(0,0)$. Finally, every variable has both degree coordinates in $\{-1,0,1\}$. A monomial of first degree zero factors into individual first-degree-zero variables and pairs of variables of opposite first degrees, whose second degrees belong to $[-2,2]$. Taking the union of these singles and pairs gives a single finite algebra generating set, independent of $j$.

For contraction, write an element of $\ker(A\to S)$ as $\sum_i q_i h_i$ in $R$, where $q_i$ are the displayed relations with bidegrees $(0,d_i)$. The sum is finite. If the element is homogeneous of degree $(0,j)$, projection to that degree replaces each $h_i$ by its $(0,j-d_i)$ component. These projections are well-defined on the quotient because its presentation kernel is homogeneous. A general element of $A$ is a finite sum of such components; projection of its expression and summation over those degrees gives coefficients in $A$. This proves the claimed ideal identity over $O$. [Homogeneous components of the quotient][internal] · [Roadmap, integral graded algebra][algebraroad]

<!--
% END RDC3
-->

## The two new cotangent directions

<!--
% BEGIN RDC4
-->

<span id="claim:RDC4"></span>Let $I$ and $J$ be the kernels of the origins $R\to O$ and $A\to O$ respectively. At this origin the dimensions of $(J/J^2)\otimes_O K$, in weights $-2,-1,0,1,2$, are
$$
                    (0,\ r,\ m,\ r'+1,\ 1).
$$
The shift in positive weights comes from products of tangent coordinates, even though products in $J^2$ are killed in the cotangent space of $A$. The factors of the two relevant products have nonzero first degree and thus lie outside $A$. [Original restriction of the chart][restrict] · [Original weight count][count]

Write $u,v,w$ for the three coordinates in the chart of $R$ having bidegrees $(1,0),(-1,1),(1,1)$. A monomial $u^a v^b w^c$ has first degree zero exactly when $b=a+c$. Removing the $v$ exponent identifies its exponent monoid with that on $U=uv$ and $W=wv$. The other coordinates, denoted $y_i$, already have first degree zero. It follows by restriction of coefficients that $A$ maps to $K[[\mathbf y,U,W]]$, respecting second degrees; $U,W$ have degrees one and two. We check that the linear terms in this new chart compute the cotangent space of the integral algebra $A$ after scalar extension.

The elementary inclusion needed is
$$
                         A\cap I^3\ \subseteq\ J^2.
$$
Indeed an element of $I^3$ has a lift in the cube of the variable ideal in the presentation of $R$: lift each origin-zero factor with zero constant term. For an element of $A$, keep only its finitely many bidegrees in that lift. Each retained monomial has first degree zero and ordinary degree at least three. It contains a first-degree-zero variable or a pair of variables of opposite first degrees. In either case the remaining monomial is nonconstant and of first degree zero. Group terms by a choice of that first factor from the finite list of singles and pairs. For a fixed bidegree the remaining coefficient series belongs to $J$; the first factor itself belongs to $J$. The same argument at ordinary degree two shows that $A\cap I^2$ modulo $J^2$ is generated as an $O$-module by the pairs of opposite first degrees: a scalar multiple of such a pair is all that can survive the ordinary-degree-two truncation. [Original monomial splitting and filtration argument][filtration]

Choose homogeneous elements of $I\otimes_O K$ whose images under the old chart have linear terms $y_i,u,v,w$ individually. They exist by the old rational cotangent isomorphism, by taking homogeneous components and clearing denominators. Denote these elements by $g_i,g_u,g_v,g_w$. For a positive-first-degree presentation variable, subtract the linear combination of $g_u,g_w$ with the same old linear coefficients. The remainder is in $I^2\otimes_O K$. For a negative-first-degree variable do the same with $g_v$. Multiplying the two expansions shows that every pair from the preceding paragraph equals a combination of $g_u g_v,g_w g_v$ modulo $I^3\otimes_O K$. The error belongs to first degree zero and has finite second-degree support, so clearing denominators and using the inclusion puts it in $J^2\otimes_O K$. For an arbitrary homogeneous element of $J$, subtract its old first-order part, a combination of the $g_i$. Its remainder belongs to $(A\cap I^2)\otimes_O K$ and is handled by these pairs. Hence the $g_i$ and the two products span the new rational cotangent space.

In the restricted chart the $g_i$ still have identity linear coefficient matrix in the $y$ coordinates, although they may also have linear coefficients in $U,W$. The images of $g_u g_v,g_w g_v$ have zero linear $y$ terms and identity linear coefficient matrix in $U,W$: the two factors have old linear terms $u,v$ or $w,v$ and zero constant term. Consequently the displayed classes are independent. Counting their second degrees proves the formula. This computes the characteristic-zero chart while retaining the integral algebra and its equations for the finite-length comparison. [Source cotangent spanning and independence][basis] · [Roadmap, monomial calculation][chartroad]

<!--
% END RDC4
-->

[cases]: EVEN_TWISTS_AND_RANK_THREE_AUTOMORPHY.md#claim:ETS41
[local]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/LocDefs.lean#L10-L30
[locbase]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/LocBase.lean#L465-L499
[frame]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/NonemptyLocalFramesOfGoodData.lean#L117-L150
[excount]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ExModel.lean#L425-L470
[jac]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ExModel.lean#L295-L342
[nums]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/NumsZero.lean#L78-L122
[cut]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ExistsSmoothQuotientByWeightedEquations.lean#L137-L204
[factor]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ExModel.lean#L69-L109
[entries]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/EntryMem.lean#L104-L135
[generators]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/WeightAlgebraGeneratedDegreeTwo.lean#L106-L169
[internal]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/SInternal.lean#L69-L96
[restrict]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ASmooth.lean#L778-L825
[count]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ASmooth.lean#L1126-L1139
[filtration]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ASmooth.lean#L255-L307
[basis]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ASmooth.lean#L942-L1041
[tlift]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PadicHodgeTheory/SpLiftP.lean#L488-L523
[tchart]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PadicHodgeTheory/SpChartP.lean#L40-L62
[olift]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PadicHodgeTheory/SpLiftL.lean#L142-L173
[otan]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PadicHodgeTheory/SpTanL.lean#L359-L379
[ochart]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PadicHodgeTheory/SpChartL.lean#L128-L152
[h1c]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LevelCohomology/H1cZero.lean#L35-L59
[euler]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/LevelCohomology/HcGalCount.lean#L12-L33
[good]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L13207-L13261
[locroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38407-L38426
[presentationroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38447-L38483
[algebraroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38485-L38511
[chartroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38514-L38527
