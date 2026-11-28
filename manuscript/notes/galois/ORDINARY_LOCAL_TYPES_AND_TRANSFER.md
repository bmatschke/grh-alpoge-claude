# Compact types and definite base change on the fitted field

The Hecke module on the fitted CM field $L/F$ needs an integral compact type away from $\ell$. At a classical point it also needs a list of Galois representations in the same normalization as its spherical operators. Both constructions take place over the actual field and level of the point. We give the compact type and track every norm power in the Galois list.

## Selecting the tame-place inertia and zero monodromy

<!--
% BEGIN OBC1
-->

<span id="claim:OBC1"></span>At each prescribed split type place $u\nmid\ell$ of $F$, write $D=L_w$ for the chosen completion above it. Lift each residual diagonal character to its Teichmüller character $t_i$ over the given coefficient DVR $O$. This is the unique prime-to-$\ell$ lift with these values, since the residue map identifies the prime-to-$\ell$ roots of unity with the multiplicative group of the residue field on these lifts. The desired inertial type has inertia $\bigoplus_i t_i|_{I_D}$ and monodromy zero. This prescription allows wild ramification at the residue characteristic of $D$. [The integral type required by the original problem][type] · [Nonzero type criterion][types]

For $C=\mathrm{GL}_n(O_D)$ apply Shotton's Theorem 3.7(1),(2) to this type. In his partition order it has the least partition $(1,\ldots,1)$ for each distinct inertia constituent with its multiplicity. Occurrence of his irreducible compact type forces the parameter of the normalized local correspondence to have partition at most this one and the same underlying constituents. Every part is then one and the monodromy is zero. Conversely equality gives occurrence. For example, with two trivial characters the required type is spherical; the single Jordan block of Steinberg fails the test. The characters extend to the decomposition group, so Frobenius preserves their inertia spaces. At zero monodromy Frobenius semisimplification therefore decomposes the Weil representation into characters even on a repeated inertia space. This puts it within the toral case of the archive's restricted local correspondence. [Shotton, Theorem 3.7 and Example 3.8][shotton] · [Comparison with the restricted correspondence][weak]

To keep the coefficient ring $O$, realize the compact type over a finite extension $E$ of $\operatorname{Frac}O$. Indeed it factors through a finite group, whose representations in characteristic zero are defined over a number field after choosing an isomorphism of algebraic closures. Sum the translates of an $O_E$-lattice by this finite group. The sum is stable, free and spans. Restrict scalars to $O$. Over the algebraic closure the resulting representation is the sum of its conjugates over $\operatorname{Frac}O$. Each conjugate detects the same type because the algebraically normalized local correspondence is equivariant under coefficient automorphisms and all the $t_i$ are defined over $O$. The resulting covariant lattice is $V$; use $V^\vee$ as the coefficient representation, since a vector of coefficient-valued functions invariant under the simultaneous action gives an intertwiner from its dual. Tensor these lattices over all the prescribed places. In characteristic zero, the isotypic subspace for each finite quotient is cut out by its central idempotent. Those projectors for distinct places commute. On a product of fixed irreducible local constituents their product selects exactly the simultaneous prescribed compact types. No degree or rank of these lattices enters the final trace count. [Integral type with its dual coefficient convention][type] · [Brox, integral type construction][broxtype]

<!--
% END OBC1
-->

## The definite group on this tower

<!--
% BEGIN OBC2
-->

<span id="claim:OBC2"></span>The CM quadratic extension $L/F$ in Case II is unramified at finite places by RTF1 and base change to the later real layers. At a nonsplit completion the standard hermitian form on $L^n$ defines the quasi-split group: the norm on units of the unramified quadratic extension is surjective, so pairs of unit diagonal terms form hyperbolic planes. The self-dual lattice defines the unramified group and its hyperspecial compact subgroup. At split places the group is $\mathrm{GL}_n$ in the chosen factor. It is compact at infinity. The quadratic idèle class character of $L/F$ takes value $+1$ at the local unit $-1$ at every finite place and $-1$ at every real place. Triviality on the global element $-1$ gives even $[F:\mathbf Q]$. These checks apply at every auxiliary level, since changing a subgroup at a split place preserves the ambient group. [Initial unramified fields](RANK_FOUR_CASE_TWO_FIELDS.md#claim:RTF1) · [Archive transfer][frame]

Take a classical automorphic constituent on that definite group. Labesse's strong base change, in Guerberoff's Theorem 2.2, gives an isobaric sum of conjugate-self-dual discrete representations on general linear groups over $L$, with the split local factors, spherical inert parameters and archimedean infinitesimal character of the transfer. Compactness at infinity gives the discrete-series and isolation conditions in the forward transfer. At places where the unitary constituent is spherical inert the parameters match the standard base change. All the finite type and coefficient places in this application are split. By the discrete-spectrum classification for $\mathrm{GL}$, each discrete component is the Speh representation of a unitary cuspidal base $\rho_i$ of rank $a_i$ and a string of length $d_i$. One has $\sum_i a_i d_i=n$. Uniqueness of cuspidal support identifies $\rho_i^c$ with $\rho_i^\vee$. In normalized induction its string of norm shifts, as a multiset, is $(d_i-1)/2-j$, $0\le j<d_i$. At a good place $w$ let $q_w$ be its residue cardinality. These constituents thus determine the full multiset of spherical eigenvalues. [Guerberoff, §2.4 and Theorem 2.2][guer] · [Discrete-spectrum normalization in the manuscript][speh] · [Comparison, B6.04a][rdtransfer]

<!--
% END OBC2
-->

## Attaching the Galois strings in both parities

<!--
% BEGIN OBC3
-->

<span id="claim:OBC3"></span>Fix a coefficient embedding. For each block in OBC2 there are Galois representations $r_{i,j}$ with, at good places away from $\ell$, inverse arithmetic Frobenius roots
$$
 q_w^{(n-d_i)/2+j}\,B_w(\rho_i),\qquad 0\le j<d_i,
$$
where $B_w(\rho_i)$ is the unitary Satake multiset. Adjacent representations differ by $\epsilon_\ell^{-1}$. At a split coefficient place where the toral potentially semistable comparison applies, the labelled filtration jumps are $(n-d_i)/2+j-z$ for the infinitesimal weights $z$ of $\rho_i$. [The normalized spherical attachment](SPHERICAL_GALOIS_ATTACHMENT.md#claim:GSPH1) · [Original use at the Hecke module][ordinary] · [Comparison, B6.04aa][rdstrings]

The infinitesimal character of the definite transfer is regular and has entries in $(n-1)/2+\mathbf Z$. Each $z+(d_i-1)/2-j$ occurs in it with multiplicity, so the $z$ are distinct and lie in $(n-d_i)/2+\mathbf Z$. Write $a=a_i$, $d=d_i$ and $D=n-a-d+1$. If $D$ is even, $\rho_i$ is regular algebraic in rank $a$. Its conjugate self-duality supplies the polarized datum: the $a$-th power of the quadratic character of $L/F$ supplies the required sign at real places and has trivial pullback by norm. Attach $r_i$ as in GSPH1. Put $r_{i,j}=r_i\otimes\epsilon_\ell^{-D/2-j}$. Inverse arithmetic Frobenius evaluates $\epsilon_\ell$ at $q_w^{-1}$. Its exponent on the Satake roots therefore becomes $(a-1)/2+D/2+j=(n-d)/2+j$. The same shift adds $D/2+j$ to the initial jumps $(a-1)/2-z$.

If $D$ is odd, use a unitary CM character $\mu$ restricting to the quadratic character of $L/F$, of type $z/|z|$ along a chosen CM type, and unramified at the finite set of places to be tested. The CM character existence statement is the one used in the strong transfer. Since $\mu^c=\mu^{-1}$, the twist $\rho_i\otimes\mu$ is conjugate self-dual. Its weights shift by $s_\tau/2$, where $s_\tau=1$ on the CM type and $-1$ on its conjugate, giving regular algebraic weights in rank $a$. Let $\widetilde r_i$ be its attachment. The Hecke character $\mu|\cdot|^{1/2}$ is algebraic, with exponents $(1+s_\tau)/2$; denote its Galois realization by $\psi$. Set
$$
 r_{i,j}=\widetilde r_i\otimes\psi^{-1}\otimes
           \epsilon_\ell^{-(D-1)/2-j}.
$$
At a good inverse Frobenius, canceling $\mu$ contributes $q_w^{1/2}$ along with its inverse unitary character. The resulting exponent is $(a-1)/2+1/2+(D-1)/2+j=(n-d)/2+j$. At $\ell$ the half shift $-s_\tau/2$ in the jump of the cuspidal factor combines with $(1+s_\tau)/2$ from $\psi^{-1}$ to give $1/2$. This gives the same filtration jumps as in the even case. Choosing another allowed $\mu$ to test more places gives the same semisimple Galois representation by good Frobenius polynomials and Chebotarev. With $\mu$ unramified at a specified place, local compatibility supplies the spherical crystalline or the toral potentially semistable comparison of the cuspidal factor there. Unramified twists away from $\ell$ preserve zero monodromy and inertia. Summing the strings recovers $q_w^{(n-1)/2}$ times the unitary Satake multiset of the definite transfer, with multiplicities. [Character correcting the parity][mu] · [Local comparison and twists in the original argument][ordinary] · [CM character calculation and local jumps][rdodd]

<!--
% END OBC3
-->
## Why the classical detection points satisfy the local comparisons

<!--
% BEGIN OBC4
-->

<span id="claim:OBC4"></span>Consider the weight-zero classical points used to detect the integral Hecke action in OAL4, at base or auxiliary level. At each chosen place over $\ell$ their finite ordinary unit characters are pairwise distinct. For these points the local parameter of the strong transfer and the normalized Galois sum of OBC3 satisfy the local hypotheses in OAL4. [The original classical detection argument][ordinary] · [The local calculation on this set of weights][rdlocal]

Indeed an ordinary vector with these ordered characters has nonzero image in the Jacquet module by the contraction argument of OAL4. Its supercuspidal support consists of characters of the diagonal torus. Since their restrictions to the units are pairwise distinct, no two are related by an unramified norm twist. The corresponding principal series is irreducible and has this multiset with multiplicity one. In a Speh block of length $d_i>1$ each member of the cuspidal support at this place would have a norm twist with the same unit restriction. Uniqueness of supercuspidal support for parabolic subquotients excludes such a block. This uses just one chosen place over $\ell$, and therefore gives $d_i=1$ in the global transfer. Its factors $\rho_i$ are now unitary cuspidal. At any split finite place their normalized induction is irreducible by the unitary induction theorem. It is the local strong transfer, and its local Langlands parameter is the direct sum of their parameters. This last assertion follows also by arranging their Langlands data in standard order: the irreducible product has the Langlands quotient for the joined multiset. The common algebraic normalization of all these parameters is the one in OBC3. [Bernstein, unitary induction][uni] · [The split-place transfer][guer]

At a coefficient place each cuspidal summand thus has a subset of the distinct inertia characters. Apply the semisimplified local–global compatibility theorem of Barnet-Lamb, Gee, Geraghty and Taylor to its regular algebraic polarized representative in OBC3. The Galois representation is de Rham, hence potentially semistable; its semisimplified Weil representation contains precisely these characters in the indicated norm normalization. Each inertia character extends to the Weil group and has multiplicity one. Inertia acts through a finite group on Weil–Deligne space, so its isotypic lines are genuine lines. Monodromy commutes with inertia and is nilpotent, hence zero on each line. Frobenius preserves each line and its eigenvalue is determined by the semisimplified Weil representation. The multiset of labelled filtration jumps for the direct sum follows from OBC3. This proves exactly the information needed for the ordered weak-admissibility argument in OAL4, also in weights outside the stronger Frobenius-semisimplified form of the compatibility theorem. [Local–global compatibility, Theorem A][lgii] · [Construction of the ordinary flag](ORDINARY_AUXILIARY_HECKE_LEVELS.md#claim:OAL4)

At a split tame type place the full general linear representation contains the compact type OBC1. Its Langlands parameter therefore has zero monodromy and the specified inertia. Both assertions pass to every summand of its direct-sum parameter, with the union of inertia multisets giving precisely the requested labels. Local–global compatibility away from $\ell$ gives these assertions for the actual Galois representations; in the formula for Galois inertia the exponential monodromy factor is then the identity. At an added split auxiliary place the same comparison identifies the multiset of Frobenius and tame characters on the Jacquet factors with the semisimple Weil parameter. This supplies the local data in OAL6: when the roots and their norm translates are separated, Frobenius distinguishes the individual lines and monodromy is zero. On the remaining generalized eigenspaces OAL6 annihilates the ambiguity by the indicated power of the product of the differences. [Compatibility away from the coefficient prime][blggt] · [Nilpotence on the auxiliary eigenspaces](ORDINARY_AUXILIARY_HECKE_LEVELS.md#claim:OAL6)

<!--
% END OBC4
-->

[type]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TTypeEx.lean#L18-L21
[types]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TypesNZeroFinal.lean#L23-L46
[frame]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/Foundations/BaseChangeIdentities/FrameMatching/GelfandReading/FrameRead.lean#L16-L17
[rdtransfer]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L36981-L37010
[rdstrings]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L12159-L12176
[ordinary]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/OrdCoreH.lean#L20-L61
[rdodd]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L37017-L37062
[weak]: ../../../archive/rounds/v72/continuation_v72/aut.tex#L368-L407
[shotton]: https://doi.org/10.1215/00127094-2017-0039
[broxtype]: https://github.com/JoseBrox/GRH_distillation/blob/cb86f1ca250903bd5930a3d2116c74344691e883/notes/selmer-integral-frontier-type-construction.md
[guer]: https://doi.org/10.1112/S0010437X10005154
[speh]: ../../../archive/rounds/v72/continuation_v72/aut.tex#L300-L366
[mu]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/WeilBound/RepresentationTheoryGL/ArchimedeanBaseChange/ArchimedeanBaseChangeProof/SatakeExponents/UniformizerValuations/QuadraticCharacterNorms/QuadCharNorm.lean#L24-L56
[uni]: https://doi.org/10.1007/BFb0073145
[lgii]: https://virtualmath1.stanford.edu/~rltaylor/lg2.pdf
[blggt]: https://annals.math.princeton.edu/wp-content/uploads/annals-v179-n2-p03-p.pdf
[rdlocal]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39265-L39274
