# The real and imaginary fields for the Case II lift

The Hilbert modular construction in Case II needs a real quadratic field split at two and at the coefficient prime, a CM field over which to compare lifts, and an element of its absolute Galois group separating four residual characters. They can all be chosen explicitly in terms of abelian characters. In particular the element can already be chosen to fix every $\ell$-power root of unity.

## The two unramified quadratic extensions

<!--
% BEGIN RTF1
-->

<span id="claim:RTF1"></span>Keep the Case II notation of RMD1. Start with the rational primes dividing $2\ell N$. Choose a fresh prime $p_0$ congruent to $1$ modulo eight times their product. Add $p_0$ to the list, choose a fresh $p_-$ congruent to $-1$ modulo eight times the new product, add $p_-$, and repeat to obtain $p'_-$ with the negative sign. Each choice is available by Dirichlet's theorem. Let $\phi,\eta,\eta'$ be the quadratic characters of discriminants $p_0,-p_-,-p'_-$, respectively. Their signs are $+,-,-$. Each of the three quadratic fields splits at every prime on its preceding list, by reduction of its discriminant modulo every odd listed prime and modulo eight at two. These auxiliary primes play no role in the original host $E$ or its group of characters. [Original choice by quadratic reciprocity][fresh] · [Roadmap B6.49][road]

Let $\kappa_b=\kappa/\kappa_\ell$ be the part of the $\ell$-power character away from $\ell$. In the absolute Galois group of $\mathbf Q$ define
$$
 G_F=\ker(\bar\Psi\phi^{-1})\cap\ker(\eta/\eta')\cap\ker\kappa_b,
 \qquad K=\mathbf Q(\sqrt{-p_-}),\quad k_0=\mathbf Q(\sqrt{p_0}),\quad L=FK.
$$
All these extensions are abelian and $F$ is totally real, since complex conjugation belongs to all three kernels. Its degree is exactly
$$
             [F:\mathbf Q]=2\,\operatorname{ord}(\bar\Psi)\,
                                     \operatorname{ord}(\kappa_b).
$$
Indeed $\theta_P$ has even order and conductor prime to $\ell$. On the subgroup fixing $\mu_\ell$ it takes the value $-1$, so $-1\in\operatorname{im}\bar\Psi$. Varying the fresh $p_0$ coordinate independently shows that $\bar\Psi\phi^{-1}$ has the same image as $\bar\Psi$. The fresh $p_-$ coordinate gives a sign in the second factor while fixing the first. The first two images have order prime to $\ell$ and the remaining one has $\ell$-power order. A subgroup projecting onto each of two finite groups of coprime orders and lying in their product is their full product, by taking powers. This proves the formula. At $\ell$ the character $\kappa_b$ is unramified, so inertia in $F/\mathbf Q$ has prime-to-$\ell$ order. [Subgroup, even degree and tameness][sub]

Both $FK/F$ and $Fk_0/F$ are unramified at every finite place. For the former only $p_-$ needs checking; inertia in $G_F$ there satisfies $\eta=\eta'=1$ since $\eta'$ is unramified there. For the latter only $p_0$ needs checking, and on the restricted inertia $\phi=\bar\Psi=1$ because $p_0\nmid\ell N$. The first extension has degree two by the signatures. For the second, choose a rational Galois element on which $\bar\Psi=-1$ and $\kappa_b=1$ (take a suitable odd $\ell$-power of one with $\bar\Psi=-1$). Set the three fresh character values to $(-1,1,1)$ without affecting the old ones, using the Chinese remainder theorem on their conductors. The adjusted element fixes $F$ and acts nontrivially on $k_0$. In particular the field of $\bar\Psi|_{G_F}$ is the nontrivial extension $Fk_0/F$. Every prime of $F$ above $2$ or $\ell$ splits in this extension, and all primes above the original marked set split in $FK/F$. The choices of the three fresh primes depend only on $2\ell N$. For fixed $\ell,N,\theta$ they work for every admissible $e$, and $F$ depends on $e$ only modulo $\ell-1$. [Identification of the quadratic root][root] · [Construction on the original host][tower]

<!--
% END RTF1
-->

## A marking on the full cyclotomic kernel

<!--
% BEGIN RTF2
-->

<span id="claim:RTF2"></span>There exists $t\in G_{L(\mu_{\ell^\infty})}$ for which
$$
       \bar\Psi(t)=-1,\quad z=\bar\xi(t),\quad z^2\ne1.
$$
The same $t$ works for all Case II exponents of the fixed $\theta,\ell,N$ and the same choice of $\xi$. To see this directly, prescribe the $\ell$-coordinate of a cyclotomic automorphism to be the identity in $\mathbf Z_\ell^\times$. On the prime-to-$\ell$ conductor of $\theta_P$ prescribe a unit with value $-1$. These prescriptions are independent. Raising the resulting automorphism to the order of $\kappa_b$ preserves the two values and kills $\kappa_b$. Assign $\phi,\eta,\eta'$ the values $-1,1,1$ at the fresh primes. This is possible without changing $\theta$, $\xi$ or the $\ell$-coordinate. Lift the cyclotomic automorphism to $G_{\mathbf Q}$; equivalently, use the product description $\operatorname{Gal}(\mathbf Q^{\rm cyc}/\mathbf Q)=\prod_p\mathbf Z_p^\times$. The lift fixes $L$ by RTF1, and fixes all $\ell$-power roots of unity. [Original marking before cyclotomic restriction][elts]

There is an independent inertia element $u$ at two, with dyadic coordinate $5^{2^b}$ and trivial coordinates at all odd primes. Inertia maps onto the dyadic units because the dyadic cyclotomic tower is totally ramified, whereas roots of unity of odd order are unramified there. The dyadic character $\theta_2$ is killed by $2^b$. Thus $\bar\Psi(u)=1$, and $u$ also fixes $L(\mu_{\ell^\infty})$. The order of $\xi(u)$ is $2^{n-2-b}\ge16$, since $n\ge b+6$. If the previous mark has $z^2=1$, multiply it by $u$. Reduction preserves the order of $\xi(u)$, so the assertion follows. At this element the four residual diagonal values are $-z,-1,z,1$, pairwise distinct. In addition one can take the cyclotomic action of complex conjugation at the old coordinates and choose the three fresh character values to be $1,1,1$. This gives an element in $G_L$ with $\Psi=1$, $\xi=-1$, and $\omega=-1$, the other sign needed in the original tower. [The nontrivial fourth power at two][two]

At each place over $\ell$ in $F$ there is a decomposition element with $\bar\xi^4\ne1$. Choose a power $m=2^s u_0$ as in RMD2, with $u_0$ odd, killing $\theta$ and $\kappa_b$. The marked rational Frobenius $\sigma_\ell$ has $\varepsilon_\ell=1$. Its $m$-th power belongs to $G_F$ since $\bar\Psi=1$ there and the three fresh fields split at $\ell$. If $\xi(\ell)^{4m}=1$, faithfulness on principal units gives $2^n\mid\ell^{8m}-1$. But $v_2(\ell^{8m}-1)=s+2+v_2(\ell^2-1)<n$, by the second term in the Case II lower bound for $M$ in RMD1. Conjugating gives the assertion at any prolongation. At two the element $u$ proves the corresponding inertia assertion. In particular the finite character on the real quadratic seed field is nontrivial modulo $\ell$ on Frobenius at both places above $\ell$ and on inertia at a place of norm two. These are the local inequalities needed for the two different ordinary stabilizations of the Hilbert Eisenstein series. [Source fourth-power test at the coefficient prime][ell] · [Two places for the real quadratic construction][root]

<!--
% END RTF2
-->
[fresh]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FrobeniusFields/QuadEx.lean#L75-L118
[sub]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FrobeniusFields/CharacterSubgroupOpenEvenIndexTamePower.lean#L28-L114
[root]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FrobeniusFields/Two2.lean#L7-L62
[tower]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/ExistsTameTowerOkTwo.lean#L22-L59
[elts]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FrobeniusFields/Elts2.lean#L19-L52
[two]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FrobeniusFields/ExistsInertiaElementAtTwoXiPowFourNeOne.lean#L48-L91
[ell]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FrobeniusFields/ExistsDecompositionElementAtLXiPowFourNeOne.lean#L82-L121
[road]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40205-L40218
