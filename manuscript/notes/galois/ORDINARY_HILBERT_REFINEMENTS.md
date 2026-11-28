# The two ordinary lines of the mixed-weight Hilbert seed

Let $k_0$ be the real quadratic field of the Case II seed and write $v,v'$ for its two places over $\ell$. Put $a=h-1$, $t_v=t$ and $t_{v'}=0$, where $h$ and $t$ are the integers in [RHS3](RANK_FOUR_HILBERT_SEED.md#claim:RHS3). Thus $h\ge4$ and $a,t$ are multiples of $\ell-1$. The Hilbert cusp representation has local weights $k_w=h+2t_w$ for $w=v,v'$, finite central character $\omega_0$, and a vector fixed by $K_1$ at the prescribed level. Its eigenvalues for the operators normalized in RHS2 reduce to the chosen weight-one Eisenstein eigenvalues. We determine the corresponding Galois lines and the inertia of this representation at the tame level, including the places over two.

## The Hilbert Galois representation and its conductor

<!--
% BEGIN OHR1
-->

<span id="claim:OHR1"></span>Take the unitary realization of the Hilbert cusp representation, and use geometric Frobenius for Hecke polynomials. For a spherical place of norm $q$ with unitary Satake roots $b_1,b_2$, use the Galois normalization with roots $q^{a/2}b_1,q^{a/2}b_2$. The constant of the polynomial is $q^a\omega_0(\varpi_w)$. In terms of arithmetic Frobenius $s_w$, the reciprocity convention in the archive is
$$
             \iota^{-1}\omega_0(\varpi_w)=\xi(s_w^{-1}).
$$
There is a continuous semisimple rank-two representation $r_0$ with these polynomials, de Rham and potentially semistable at both coefficient places. At every place away from $\ell$, its restriction to inertia is conjugate to $1\oplus\xi$. [Original normalization of the finite character][rec] · [Rank-two attachment in the original archive][attach]

For existence and local compatibility use the Hilbert modular attachment in Skinner, equation (1) and Theorem 1. Both holomorphic discrete-series weights are at least two and have the same parity. The norm twist in the attachment is fixed by the displayed good polynomials. Its local Langlands parameter is that of the unitary representation times $|\cdot|^{-a/2}$. Equivalently include the factor $|\det|^{-(a-1)/2}$ before applying the rank-two $|\det|^{-1/2}$ normalization. Its archimedean central norm exponent has the required parity since $a-1=h-2$. The gap of the two filtration jumps at $w$ is $k_w-1$. The theorem applies for a totally real field of even degree, including when the finite local components are all principal series. This case is important here since the level conditions do not provide a discrete-series component. There is no residual irreducibility or upper bound on the weights in this local comparison. [Skinner, pp. 241–243, equation (1) and Theorem 1][skin]

Write $T_w$ for the mixed Hecke eigenvalue of RHS3 at a good prime away from $\ell$. The spherical sum of the $q+1$ right translates has eigenvalue $q^{1/2}(b_1+b_2)$ in unitary normalization. The factor $q^{h/2-1}$ in RHS2 gives $T_w=q^{a/2}(b_1+b_2)$. Thus $\det r_0=\varepsilon_\ell^{-a}\xi$ by Frobenius density. The residual good polynomials factor as $(X-1)(X-\bar\xi(s_w^{-1}))$, using $q^a\equiv1\pmod\ell$ and the congruence of RHS3. Compactness gives a stable integral lattice and Brauer–Nesbitt gives residual semisimplification $1\oplus\bar\xi$.

Fix $w\nmid\ell$. The level exponent there is exactly $c=a_w(\omega_0)$, the local conductor exponent of the central character. The nonzero $K_1(\mathfrak p_w^c)$-vector and the newvector theorem give $a_w(\pi_w)\le c$. The local Langlands correspondence preserves conductor. Write $(V,N)$ for the Frobenius-semisimplified Weil–Deligne parameter, so its finite Weil inertia acts on $V$. Then
$$
 c=a_w(\det V)\ \le\ a_w(V)\ \le\
 a_w(V,N)=a_w(V)+\dim V^{I_w}-\dim(\ker N)^{I_w}\ \le\ c .
$$
Indeed on every ramification group the codimension of the determinant invariants is at most the codimension of the vector invariants. Apply this both to the inertia term and to the weighted higher-ramification terms of the Artin conductor. The unramified norm twist does not change any of the conductors. If $c=0$, equality gives trivial inertia and $N=0$. If $c>0$, the determinant is ramified. Equality in the term for inertia then forces $\dim V^{I_w}=1$. Semisimplicity on finite inertia gives $V|_{I_w}=1\oplus\xi$, with distinct characters. Since $N$ commutes with inertia, it preserves each of the two lines. Its nilpotence on each line forces $N=0$. Local compatibility now gives the same inertia for the Galois representation itself. The argument uses the full higher ramification filtration, so it applies also to the wild characters at residue characteristic two. [Casselman's local newvector theorem][cass] · [Original away-place comparison][away] · [Skinner, equation (1)][skin]

<!--
% END OHR1
-->

## From the two unit eigenvalues to ordered local characters

<!--
% BEGIN OHR2
-->

<span id="claim:OHR2"></span>At $w=v,v'$ let $u_w$ denote the $\ell$-adic eigenvalue in the RHS2 normalization, so $u_v\equiv z_v$ and $u_{v'}\equiv1$ modulo the coefficient maximal ideal, with $z_v=\iota^{-1}\omega_0(\varpi_v)$. On $D_w$ the representation $r_0$ has a stable line of character $\eta_w\varepsilon_\ell^{t_w}$, where $\eta_w$ is unramified and takes geometric Frobenius to $u_w$. Its quotient has inertia character $\varepsilon_\ell^{-a-t_w}$. After the twist $r=r_0\varepsilon_\ell^a$ the ordered pairs of inertial exponents and residual decomposition characters are
$$
 \begin{array}{c|c|c}
   &\text{inertia exponents (line, quotient)}&
     \text{residual characters (line, quotient)}\\ \hline
   v &(a+t,-t)&(\bar\xi,1)\\
   v'&(a,0)&(1,\bar\xi).
 \end{array}
$$
In particular the same conclusion holds at $\ell=3$. [Ordinary line at the coefficient place in the source][above] · [Both ordered twists in the induced seed][orders]

Here the local field is $\mathbf Q_\ell$ and the central character is unramified. A $K_1(\ell)$-fixed vector is Iwahori-fixed because scalar units together with $K_1(\ell)$ generate the Iwahori. On the local component its $U$-eigenvalue is nonzero. The irreducible generic representations with Iwahori invariants are spherical principal series and unramified Steinberg twists. This follows also from the ordinary projection to the Jacquet module as in OAL4. The unit eigenvalue makes the vector survive projection, its compact torus characters are unramified, and the reducible rank-two unramified principal series has only a character and a Steinberg twist as constituents. Cuspidal automorphic representations of $\mathrm{GL}_2$ are generic at all finite places, excluding the character.

The eigenvalues of the sum for $\operatorname{diag}(\ell,1)$ on Iwahori refinements of an unramified normalized principal series belong to $\{\ell^{1/2}b_1,\ell^{1/2}b_2\}$. The $\ell$ upper-unipotent cosets contribute the index $\ell$ and normalized induction contributes $\ell^{-1/2}$ on this chamber. The same set contains every eigenvalue on any constituent, using its Jacquet filtration. For a Steinberg twist the inducing roots are $\gamma(\ell)\ell^{1/2},\gamma(\ell)\ell^{-1/2}$ and $\gamma^2$ is the finite central character. The two possible eigenvalues before the RHS2 factor therefore have $\ell$-adic valuations $1,0$. Multiplication by $\ell^{h/2-1+t_w}$ gives strictly positive valuation in either case. Since $u_w$ is a unit, the local representation must be spherical. [Original local Jacquet test and refinement][jacq] · [Integral ordinary projection](ORDINARY_AUXILIARY_HECKE_LEVELS.md#claim:OAL4)

For the selected Satake root $b$ the operator formula gives $u_w=\iota^{-1}(\ell^{a/2+t_w}b)$. By OHR1 and the spherical local comparison, $r_0|_{D_w}$ is crystalline. Geometric Weil Frobenius on its unramified parameter has the eigenvalues of crystalline Frobenius over $\mathbf Q_\ell$. Thus the selected crystalline eigenvalue is $\lambda=\ell^{-t_w}u_w$. The other has valuation $a+t_w$ by the determinant. In particular the two eigenlines are distinct. The two filtration jumps have sum $a$ by the determinant and difference $h+2t_w-1=a+2t_w$ by the Hilbert weight. They are $-t_w$ and $a+t_w$, using the convention that $\varepsilon_\ell$ has filtration jump $-1$.

Give the $\lambda$-eigenline its induced filtration. Its Hodge number is at least the smaller jump $-t_w$. Weak admissibility bounds this Hodge number above by its Newton number $v_\ell(\lambda)=-t_w$. Equality makes the line a weakly admissible subobject, so the crystalline equivalence gives an actual Galois line. On removing the twist $\varepsilon_\ell^{t_w}$ its Frobenius eigenvalue becomes $\ell^{t_w}\lambda=u_w$ and its filtration jump is zero. The rank-one crystalline comparison identifies this with the unramified character of geometric Frobenius value $u_w$. This uses weak admissibility over the coefficient field, uniformly for all gaps. [Colmez–Fontaine, weakly admissible filtered modules][cf] · [Original character values at Frobenius][frob]

Finally $\ell-1$ divides $a$ and $t$, so all cyclotomic powers by these two integers disappear in residual characters on the entire decomposition group. The two unramified values of $\eta_w$ are given by RHS3. Comparing with $\bar\xi$ on geometric Frobenius by OHR1 and taking determinant quotients proves the table. Intersecting the Galois line with a stable lattice over the coefficient DVR gives a saturated line, hence the ordinary flag survives integrally. This recovers the exact rank-two local data used by RHS4 and RHS5. [Original residual ordering at the two places][orders]

<!--
% END OHR2
-->

[rec]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/SVRPropMV.lean#L41-L49
[attach]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/SVRPropMV.lean#L96-L125
[away]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/RROrdAway.lean#L21-L76
[above]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/RROrdAbove.lean#L22-L52
[orders]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/BirthMix.lean#L59-L86
[jacq]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/IdeleGenerators/HolomorphicIrreducibility/OrdAbove.lean#L129-L157
[frob]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/RROrdAbove.lean#L83-L111
[skin]: https://doi.org/10.4171/DM/272
[cass]: https://doi.org/10.1007/BF01428197
[cf]: https://webusers.imj-prg.fr/~pierre.colmez/CF.pdf
