# How the ordinary Hecke components meet in the residual fibre

Work on the linked field of GLE1, for one choice of distinguished level at a time. Write $k$ for the coefficient residue field, $P=\bar\Psi$, $c$ for the chosen involution and $\Gamma_0$ for the sign kernel. Let $A$ be the algebra of **finite sums of homogeneous elements** of the complete marked matrix ring, and $B=A_0$ its complete local coefficient ring. The weights are those for diagonal change of marked basis. An entry below the diagonal has negative weight and an entry above it has positive weight. In rank three an entry between the middle line and the outer plane has odd weight. Write $J_-$ for the lower-entry ideal. We use the locally closed set
$$
 C=V(\mathfrak m_B A)\setminus V(J_-).
$$
A prime of type $I$ has a surviving entry in each direction and, in rank three, a surviving entry between the two blocks. Write $M$ for the linked ordinary Hecke ideal in $B$.

## Every component of interest reaches the residual fibre

<!--
% BEGIN LFP1
-->

<span id="claim:LFP1"></span>Every homogeneous type $I$ prime specializes to a point of $C$. In particular every irreducible component whose generic point has type $I$ meets $C$. [Graded matrix algebra][grading] · [Specialization at the lower-entry ideal][negative] · [Homogeneity of a minimal prime][minimal]

In a homogeneous presentation of the marked complete ring let the finitely many variables have weights $d_s$. Among exponent vectors with $\sum_s a_s d_s=j$ there are only finitely many coordinatewise minimal vectors, by Dickson's lemma. Assign every monomial of weight $j$ to the first minimal vector dividing it. Within each group we can factor out that monomial and the remaining **series** has weight zero. Thus $A_j$ is finite over $B$ for each $j$. The entries generate $A$ as a $B$-algebra in the marked presentation. One can also see finite type from the preceding argument applied to the finitely many variable weights and the original presentation. The ring $A$ is Noetherian.

Let $Q$ be homogeneous and suppose $V(Q)$ misses $C$. Then $J_-^s\subset Q+\mathfrak m_B A$ for some $s$. All entry weights have absolute value at most two. Each monomial of weight $j<-2(s-1)$ therefore has at least $s$ lower-entry factors. In degree $j$ the containment gives $(A/Q)_j=\mathfrak m_B(A/Q)_j$. Nakayama's lemma kills this finite module. Every lower entry now has a sufficiently high power in $Q$. If $Q$ is prime this contradicts type $I$. Finally, every minimal prime is homogeneous. Indeed the homogeneous elements of a prime generate a prime ideal inside it. For two sums outside that ideal take the highest terms outside the original prime in each sum. In the product their product is the only surviving summand of its degree modulo that prime. Minimality gives the assertion.

<!--
% END LFP1
-->

## A single point to which all residual points are joined

<!--
% BEGIN LFP2
-->

<span id="claim:LFP2"></span>The set $C$ is nonempty and connected in both ranks. The same strict residual class gives an explicit common point in the two constructions. [Original rank-two path][path2] · [Original rank-three path and specialization][path3] · [Comparison with the Roadmap's two paths][roadpath]

At any point of $C$, select a surviving lower entry $l$ of weight $-\beta$. For an upper entry $u$ of weight $\alpha$, $u^\beta l^\alpha$ has weight zero and zero residue. Thus $u=0$ there. The diagonals are their prescribed residual values. This description works over the residue field $K$ of any prime in $C$.

By GLE1 there is a nonzero strict local cohomology class with coefficient character $\eta P^{-2}$. For a representing cocycle $z$, subtraction of a coboundary makes $z(c)=0$ since $c$ acts as $-1$ and $2$ is invertible in $k$. If the restriction to $\Gamma_0$ vanished, the cocycle would vanish on both cosets. Its strict local scalars would also vanish since each local group contains an element with $P^2\ne1$. Put $b(g)=P(g)z(g)$ and $g^*=cg^{-1}c^{-1}$. The cocycle identity, the normalization at $c$ and the strict coboundary law on the ordinary subgroup $D_v$ give respectively
$$
 b(gh)=P(h)b(g)+P(g)^{-1}b(h),\qquad
 b(g^*)=b(g),\qquad b|_{D_v}=\gamma_v(P-P^{-1})
$$
for scalars $\gamma_v$. These are exactly the product, polarization and local lower-unipotent conjugation laws for the lower-left entry with diagonals $P,P^{-1}$. In particular $b\ne0$.

In rank two, join an arbitrary lower entry $a$ to $b$ by $ta+(1-t)b$. All three laws are linear. In rank three the diagonals are $P,1,P^{-1}$ and the entries in positions $(10,21,20)$ can be written $(y(g),y(g^*),a(g))$. Take
$$
 y_t=ty,\qquad a_t=t^2a+(1-t)b.
$$
Multiplying two lower triangular matrices produces a single extra term $y(g^*)y(h)$ in position $20$. This accounts for the square of $t$. The marking is homogeneous in $y$. Locally, scale the two adjacent entries of the conjugating unipotent by $t$ and its corner entry by $t^2$, then add $(1-t)\gamma_v$ to the corner. These give the required flag and leave the ordered diagonal characters fixed. In each rank the formulas give a map $A\to K[t]$. In the residual lower triangular presentation only negative-weight entry variables survive after subtracting the residual diagonal. For fixed weight only finitely many monomials in these variables can occur, so homogeneous series can be evaluated in this polynomial family. The original construction of the marked points and their uniqueness is given in [rank two][make2] and [rank three][make3].

Both endpoints lie in $C$. Its inverse image in the parameter line is open since the family kills $\mathfrak m_B$ and a lower entry must survive. It contains both endpoints and hence their common generic point. After extension to $K$, the endpoint at zero always has image the same prime over $k$, represented by $b$ in rank two and by $(0,b)$ in rank three. Every point of $C$ is thus joined to this point inside a connected subset of $C$.

<!--
% END LFP2
-->

## Moving off the middle-line block

<!--
% BEGIN LFP3
-->

<span id="claim:LFP3"></span>Every block point of the rank-three set $C$ is a specialization of a nonblock point of $C$. The ordinary flags and the marked equation hold along the deformation. [Original marked lower cocycle][lower] · [Density in the residual fibre][path3]

Take the second nonzero strict class from GLE1, now for $\eta P^{-1}$. With $x(c)=0$ put $u=Px$ on $\Gamma_0$. Then $u\ne0$ by the same two-coset argument, and
$$
 u(gh)=P(h)u(g)+u(h),\qquad
 u(g^*)=u(g)/P(g),\qquad u|_{D_v}=\alpha_v(P-1).
$$
For $p=P(g)$ start with a lower triangular matrix $R(g)$ with diagonals $(p,1,p^{-1})$ and lower entries $(u,u/p,u^2/(2p))$ in positions $(10,21,20)$. The product law follows by squaring $u(gh)=P(h)u(g)+u(h)$, whose cross term gives precisely $R(g)_{21}R(h)_{10}$. Locally this matrix is conjugate to its diagonal by the lower unipotent with entries $(\alpha_v,\alpha_v,\alpha_v^2/2)$.

Let $g_0$ denote the marking element. Select $\delta$ by
$$
 \delta(P(g_0)^2-1)=-u(g_0)(P(g_0)-1).
$$
The square test makes this possible. Conjugate $R$ by the constant lower unipotent with entries $(\delta,-\delta,-\delta^2/2)$. Direct multiplication gives
$$
 \begin{aligned}
 y_0&=u+\delta(p-1),\qquad R'_{21}=y_0(g^*),\\
 a_0&=u^2/(2p)-\delta(1+p^{-1})u+
                \delta^2\big(1-(p+p^{-1})/2\big).
 \end{aligned}
$$
In particular $a_0(g^*)=a_0(g)$. The defining equation for $\delta$ gives $y_0(g_0)=y_0(g_0^*)$. Multiplying the two local conjugators gives entries $(\alpha_v+\delta,\alpha_v-\delta,\alpha_v^2/2-\delta\alpha_v-\delta^2/2)$, checking the ordered local condition. If $y_0$ vanished identically, we would have $u=-\delta(P-1)$ and also $u(g^*)=u(g)/P(g)$. At the marking element these force $2\delta(P(g_0)-1)=0$. Thus $\delta=0$ and $u=0$, a contradiction. This construction works in characteristic three as well.

At a block point $(0,a)$ the entry $a$ satisfies the linear laws in LFP2. Use the family $(t y_0,t^2a_0+a)$ over its residue field. The product law, polarization and marking follow just as in LFP2, and adding $a$ adds its local conjugation parameter in position $20$. At $t=0$ we recover the given point. At the generic point the $10$ entry survives. This proves the density statement, including at block points with nonzero corner and zero adjacent entries.

<!--
% END LFP3
-->

## From a classical seed to a branch of the expected dimension

<!--
% BEGIN LFP4
-->

<span id="claim:LFP4"></span>An irreducible seed in the prescribed ordinary Hecke module gives a completed type $I$ prime containing the pullback of $M$ and having quotient dimension $nd+2$, where $d=[F:\mathbf Q]$. [Generic determinant and coefficient-ring map][seedof] · [Homogeneous lift of its contraction][corner] · [Dimension at a closed residual point][seedpt]

Write $B_0$ for the ordinary determinant ring before transport to the marked frame, $J$ for its Hecke ideal, and $\Phi:B_0\to B$ for the link. Take a minimal prime of $B_0/J$ through the given seed and denote its domain quotient by $D$. The Hecke algebra acts faithfully on the localized ordinary module, finite free of positive rank over the weight algebra $O[[X_1,\ldots,X_{nd}]]$. It is finite over that algebra. A minimal prime in the support of the module is an associated prime, and its contraction on the weight algebra is zero by freeness. Consequently $\dim D=nd+1$. The ordinary module and classical detection here are for the very level giving $J$.

Choose group elements whose matrices at the seed are a basis of the full matrix algebra, using absolute irreducibility. The determinant of their trace-pairing matrix is nonzero there and hence at the generic point of $D$. A matrix realization of the generic determinant over an algebraic closure of $\operatorname{Frac}D$ therefore also spans the full matrix algebra. By the classical detection and inertia calculation in LAC5, for every excluded inertia element $g$ the determinant identities on the Hecke quotient say, after the prescribed untwist, that $\operatorname{tr}(r(h)(r(g)-1))=0$ for all $h$. Nondegeneracy gives $r(g)=1$, so the untwisted generic representation factors through the linked frame. Its ordered ordinary characters, polarization and marked basis give an evaluation $A\to\overline{\operatorname{Frac}D}$ of type $I$. In the marked coefficient construction the invariant evaluation lands in $D$. This is the integral coefficient assertion in the original field-point lemma, including the ordered characters. Composing $B\to D$ with $\Phi$ recovers $B_0\twoheadrightarrow D$ by universality of the determinant and its characters. Thus $B\to D$ is onto. Its prime kernel $Z$ contains $M$ and $\dim B/Z=nd+1$. [Marked field-point realization][pointfield]

Lift $Z$ to a homogeneous prime $Q$ of $A$. Indeed $(ZA)_0=Z$ and after localization at $B\setminus Z$ the extended ideal remains proper. Take a prime above it and pass to the homogeneous elements of that prime. For any upper and lower entries $u,l$ surviving at the generic matrix evaluation, their opposite-weight product $u^\beta l^\alpha$ survives modulo $Z$. Both therefore survive modulo $Q$. This works with an odd entry as one factor in rank three. Hence $Q$ has type $I$. Any surviving element of nonzero weight is transcendental over $B/Z$ since its powers have different degrees. Conversely choose surviving entries $u,l$ of weights $\alpha,-\beta$. Over $\operatorname{Frac}(B/Z)(u)$ the equation for $u^\beta l^\alpha$ makes $l$ algebraic. Pair each nonzero-weight generator with an entry of opposite weight to get the same conclusion for every generator. Thus the relative transcendence degree is one. [Dimension of the matrix fibre][fibone]

LFP1 gives a point of $V(Q)\cap C$. This is a locally closed subset of a finite-type $k$-scheme, so we can take a point closed in the residual fibre, with finite residue field. At that point use the local dimension formula for the finite-type domain $A/Q$ over the complete local domain $B/Z$. The closed residue-field extension has transcendence degree zero and the generic extension has transcendence degree one. Universal catenarity gives local dimension $\dim B/Z+1$. Passing to the completion and, for the residue field, the finite unramified coefficient extension preserves this dimension. A minimal prime of maximal quotient dimension over the extended $Q$ contracts to $Q$ by flatness. Its type and coefficient kernel follow by contraction. This gives the claimed prime. [Original local dimension comparison][localdim]

<!--
% END LFP4
-->

## Passing from completed local rings to all components

<!--
% BEGIN LFP5
-->

<span id="claim:LFP5"></span>Suppose the local propagation argument holds at each closed point of $C$ for the Hecke ideal of the chosen level. Then every type $I$ prime contains $MA$. This implication uses the rank-two conclusion first when the rank-three block components require a rank-two Hecke supplier. [Rank-two assembly][global2] · [Rank-three assembly][global3] · [Finite closed cover argument][global]

In a completed chart a good prime means one containing the extended $M$. LFP4 starts with a good type $I$ prime of quotient dimension $nd+2$. A minimal prime below it is again type $I$, because nonvanishing of entries persists under generalization. To get a **good** minimal prime, first take an admissible curve above the starting prime, using the dimension bound $nd+1$. Apply irreducible-curve propagation, or the one-curve case of the two-block assertion, to the starting prime and the minimal prime below it. This is the step that transfers goodness in the direction of generalization. Flatness and contraction then give at least one good global type $I$ component. [Local starting step][localstart]

There are finitely many irreducible components. Every closed residual point outside the middle-line block in rank three lies on a type $I$ component. In its local chart the upper triangular locus is empty and the lower triangular locus has dimension strictly below the minimum component dimension. The block ideal also contains an entry invertible at this point. In rank two the same dimension argument applies without the block ideal. Contract any minimal prime of such a chart. Flat going-down makes its contraction a minimal prime in the localization and hence in $A$. Closed points outside the block are dense there since the residual fibre is of finite type over $k$. By LFP3 in rank three, and directly in rank two, the union of the type $I$ components therefore covers $C$.

Partition these components according to containment in $V(MA)$. Each part is a finite union of closed sets, and every component meets $C$ by LFP1. If both parts occurred, connectedness from LFP2 would give a point in their intersection in $C$. Take a closed point there. Faithful flatness lifts both generic primes through the completion at that point, and we can take minimal primes above them with the same contractions. Their type is preserved. The local component bound in LTC2 gives quotient dimension at least $nd+2$ for the first type $I$ branch (in rank three it is also minimal in the determinant section). Thus local propagation, starting with this branch, puts the second prime on the Hecke locus once the first is on it. Contracting contradicts the choice of the second component. Thus every component in question is on the Hecke locus. Every type $I$ point generalizes to a type $I$ minimal prime, and containment now passes to the point. This argument concerns one fixed Hecke ideal throughout. It can be run again for the second exceptional place.

<!--
% END LFP5
-->
[grading]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/FrobeniusSmoothVectors/IsInternalCongr.lean#L43-L86
[negative]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/FrobeniusSmoothVectors/MonMemPow.lean#L54-L112
[minimal]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/FrobeniusSmoothVectors/MinHom.lean#L26-L30
[path2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/FrobeniusSmoothVectors/PreconnectedRankTwo.lean#L206-L264
[path3]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/FrobeniusSmoothVectors/ExistsNonzeroLowCocycle.lean#L144-L194
[roadpath]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40693-L40726
[make2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/FrobeniusSmoothVectors/PreconnectedRankTwo.lean#L139-L205
[make3]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/FrobeniusSmoothVectors/ExistsNonzeroLowCocycle.lean#L86-L143
[lower]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/FrobeniusSmoothVectors/ExistsNonzeroLowCocycle.lean#L14-L85
[seedof]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/SeedOf.lean#L501-L546
[corner]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/FrobeniusSmoothVectors/FrobeniusCornerLiftTwoToThree.lean#L133-L180
[seedpt]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/FrobeniusSmoothVectors/Seedpt.lean#L9-L30
[pointfield]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/FrobeniusSmoothVectors/PointField.lean#L213-L257
[fibone]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/FrobeniusSmoothVectors/TrdegQuotLeOne.lean#L16-L71
[localdim]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/FrobeniusSmoothVectors/LocDim.lean#L47-L106
[global2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/ComponentsGoodRankTwo.lean#L129-L163
[global3]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/PropagationTheoremGL3.lean#L150-L229
[global]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/GlobProp.lean#L3-L46
[localstart]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/CurveDVRSpecialization/LocProp.lean#L60-L75
