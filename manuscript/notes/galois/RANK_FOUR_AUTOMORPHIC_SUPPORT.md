# The cyclotomic restriction and rigidity of a marked symplectic point

For an original Case II character $\theta$ of the moving host, put $k=e\ge2$ and write $\epsilon$ for the $\ell$-adic cyclotomic character, $\omega$ for the Teichmüller lift of its reduction, and $C=\overline{\mathbf Q}_\ell$. The good datum has an odd dyadic character $\xi$ of order prime to $\ell$. Its distinguished representation has four diagonal characters
$$
 \delta=(\alpha\Psi,\Psi,\alpha,1),\qquad
 \Psi=\epsilon^k\theta,\qquad \alpha=\epsilon\omega^{-1}\xi .
$$
The fixed similitude is $\nu=\alpha\Psi$. The representations below take values in the similitudes of the alternating form $J$ with antidiagonal $(1,1,-1,-1)$. A point is a characteristic-zero specialization of the marked integral deformation ring. In particular it has a stable lattice specializing to the ordered residual characters $\bar\delta_i$. The two planes in its marking have indices $\{0,2\}$ and $\{1,3\}$. The choice and automorphy of points are separate arithmetic questions. Here we prove the rigidity needed for the count from a cuspidal attachment on a single imaginary quadratic field. [Original level and multiplier][level] · [Roadmap, proof of B6.31][road31]

## A separating element on the full cyclotomic kernel

<!--
% BEGIN RAS1
-->

<span id="claim:RAS1"></span>In the original Case II tower let $K$ be the initial imaginary quadratic field, $F$ the initial totally real abelian field, and $L_0=FK$. For every irreducible allowed point $r$ over $C$, its restriction to $G_{L_0(\mu_{\ell^\infty})}$ is absolutely irreducible. The same holds on $G_{K(\mu_{\ell^\infty})}$ and on the full cyclotomic kernel of any of the cyclotomic tower layers. This uses only the residual marking of the tower and irreducibility over $\mathbf Q$. [Original Case II marking][mark] · [Its four diagonal values][values] · [Roadmap, B6.48k][roadk]

Here is a general criterion. Suppose a group $G$ has a representation over an algebraically closed characteristic-zero valued field, preserving a lattice with residual semisimplification $\bigoplus_{i=1}^n\chi_i$ a sum of characters of $G$. Let $H\triangleleft G$ contain an element $h$ for which $\chi_i(h)$ are pairwise distinct. If the representation is irreducible on $G$, it stays irreducible on $H$.

Indeed $r(h)$ has distinct eigenvalues since its characteristic polynomial has distinct roots after reduction. Every $H$-invariant subspace is a sum of some of its eigenlines. Take an irreducible $H$-subspace of least positive dimension. Its $G$-translates are irreducible $H$-subspaces by normality. Two distinct translates intersect in zero and hence have disjoint sets of eigenlines. Their sum is $G$-stable, so they give a direct-sum decomposition of the whole space into transitively permuted summands. If there is more than one summand, some $g$ fixes none of them: in a finite transitive permutation group the average number of fixed points is one, and the identity fixes more than one. We then have $\operatorname{tr}r(gh^j)=0$ for $0\le j<n$. Reducing gives
$$
  \sum_i \chi_i(g)\chi_i(h)^j=0\qquad (0\le j<n).
$$
The Vandermonde determinant is a unit in the residue field, whereas every $\chi_i(g)$ is nonzero. This contradiction proves the criterion.

The original marking, also constructed directly in [RTF2](RANK_FOUR_CASE_TWO_FIELDS.md#claim:RTF2), gives $t\in G_{L_0}$ with $\omega(t)=1$, $\bar\Psi(t)=-1$ and $b=\bar\xi(t)$ satisfying $b^2\ne1$. In the source, the initial $t$ with $\bar\Psi(t)=-1$ can be multiplied by an element $u$ of the same group with $\bar\Psi(u)=1$, $\omega(u)=1$ and $\bar\xi(u)^4\ne1$ if the initial $b^2=1$. The four residual values at the resulting element are $-b,-1,b,1$. Set $U=G_{L_0}\cap\ker\omega$ and $H=G_{L_0}\cap\ker\epsilon$. The quotient $U/H$ embeds as a closed subgroup of $1+\ell\mathbf Z_\ell$, a pro-$\ell$ group. The tuple $(\bar\delta_i)_i$ has finite image of order prime to $\ell$. Its images on $U$ and $H$ agree, since their quotient would be both an $\ell$-group and of order prime to $\ell$. Thus the four displayed values occur simultaneously at an element of $H$. The field $L_0(\mu_{\ell^\infty})$ is Galois over $\mathbf Q$. The criterion applies; enlarging the subgroup preserves irreducibility. Adjoining a cyclotomic layer to $L_0$ leaves its compositum with all $\ell$-power roots of unity unchanged. The criterion also works in any finite Galois $\ell$-power enlargement of $L_0$ by taking a suitable $\ell$-power of $t$ before applying it. [Initial abelian tower][tower]

<!--
% END RAS1
-->

## The finite local condition for a tangent vector

<!--
% BEGIN RAS2
-->

<span id="claim:RAS2"></span>Let $r'=(1+\tau z)r$ be an allowed lift to $C[\tau]/(\tau^2)$ of a characteristic-zero point. Its fixed similitude makes $z$ a continuous cocycle with values in $\mathfrak{sp}_4$ under conjugation by $r$. Its restrictions satisfy the Bloch–Kato finite local conditions at every finite place of $\mathbf Q$. Work in a finite coefficient extension $E/\mathbf Q_\ell$ containing the entries of a model for the point and the lift. At $p\ne\ell$ the inertia action of the lift factors through a finite quotient: the local conditions kill the prescribed inertia kernels, with the remaining characters of finite order. Averaging over the quotient splits the extension on inertia. [Original tangent at the coefficient prime][tangent] · [Roadmap, local flag and finite condition][roadlocal]

At $\ell$ the ordinary equations give a flag with ordered quotient characters $\lambda_i$. On inertia they equal $\delta_i$, and on the decomposition group their reductions agree with $\bar\delta_i$. To see the last assertion when specializing a local domain $B$, use the eigenprojectors of the marked inertia element $s_0$. Its eigenvalues are the distinct powers of $\epsilon(s_0)$ of exponents $w=(k+1,k,1,0)$. The trace of the $i$-th projector times the universal matrix at $g$ is an eigenvalue, so is integral over $B$. The algebra obtained by adjoining it is a finite domain over the complete local ring $B$, hence local. The two specializations, to the distinguished representation and to $r$, therefore give the same residual eigenvalue. Explicitly, an element of the maximal ideal has image of absolute value less than one at a characteristic-zero specialization: otherwise its inverse is integral over $\mathbf Z_\ell$, and a reversed monic equation would send a unit in the local algebra to zero. The same eigenprojector polynomials over $E[\tau]/(\tau^2)$ give the lifted flag, since the differences of the fixed eigenvalues are nonzero in $E$. [Projectors and reduction on the local domain][flags]

The flag is unlinked on every open subgroup $U\le D_\ell$ containing the marked Frobenius lift $\sigma_\ell$: no $\lambda_i|_U$ equals $(\epsilon\lambda_j)|_U$. A power of $s_0$ belongs to $U$, so an equality would give $w_i-w_j=1$. Indices in the same marked plane have difference $0$ or $\pm k$. In different planes the ratio at $\sigma_\ell$, up to inversion and reduction, is $\bar\xi\bar\Psi^a(\sigma_\ell)$ for some $a\in\{-1,0,1\}$. The marking makes this different from one, while $\epsilon(\sigma_\ell)=1$. In particular this check also deals with the consecutive weights when $k=2$. [Unlinking and level][level]

Choose an unramified character $f$ into the finite image of $(\theta,\omega)$ taking on $\sigma_\ell$ the same value as $(\theta,\omega)$. Its quotient with $(\theta,\omega)$ has open normal kernel $U$ containing $\sigma_\ell$. On the inertia of $U$ the finite parts of all the lifted diagonal characters are trivial, since $\xi$ is unramified at $\ell$. Thus the diagonal $E[\tau]/(\tau^2)$-lines, viewed over $E$, are crystalline on $U$: after removing $\epsilon^{w_i}$ they are unramified. Induct up the flag, writing $P$ for its preceding part and $W$ for the next quotient. With $K_\ell$ the local field fixed by $U$, put $V=\operatorname{Hom}_E(W,P)$. It is crystalline by induction. Every constituent of $V$ has positive cyclotomic weight $w_i-w_j$, so $\operatorname{Fil}^0D_{\rm dR}(V)=0$ in the convention that $\mathbf Q_\ell(1)$ has jump $-1$. Unlinking gives $H^0(K_\ell,V^\vee(1))=0$ by filtering the dual-number lines by $\tau$. The Bloch–Kato dimension formula, Tate duality and the local Euler characteristic give
$$
 \dim_E H^1_f(K_\ell,V)
 =\dim_E H^0(K_\ell,V)+[K_\ell:\mathbf Q_\ell]\dim_E V
 =\dim_E H^1(K_\ell,V).
$$
Each extension in the flag is consequently crystalline. Both $r$ and its lifted self-extension are crystalline on $U$ and the latter splits over $B_{\rm cris}$ there (equivalently, apply exactness of crystalline periods to these three crystalline representations). Average a $B_{\rm cris}$-linear splitting over the finite quotient $D_\ell/U$. This supplies the finite condition over $\mathbf Q_\ell$ in the full endomorphism space. The projection $Y\mapsto(Y-J^{-1}Y^tJ)/2$ is equivariant for conjugation by similitudes and fixes $z$. It supplies the same condition in $\mathfrak{sp}_4$. [Original descent of the crystalline self-extension][crdesc] · [Bloch–Kato, Corollary 3.8.4][bk]

<!--
% END RAS2
-->

## Rigidity from one quadratic attachment

<!--
% BEGIN RAS3
-->

<span id="claim:RAS3"></span>Let $K$ be the initial imaginary quadratic field of RAS1. Suppose $r$ is irreducible and $r|_{G_K}$ has a regular algebraic cuspidal attachment $\pi$ for one isomorphism $C\simeq\mathbf C$, in the original normalization. Then every allowed tangent has $z(g)=X-\operatorname{Ad}(r(g))X$ for an $X\in\mathfrak{sp}_4(C)$.

We verify polarization in the hypothesis of Thorne's Theorem 6.1. At a good place $w$ of $K$ the roots of $r$ at geometric Frobenius are $q_w^{3/2}$ times the Satake roots of $\pi_w$. Conjugation of $w$ leaves the Galois polynomial unchanged since $r$ extends to $G_{\mathbf Q}$. Its roots are stable as a multiset under $z\mapsto\nu(\mathrm{Frob}_w)z^{-1}$, with geometric Frobenius throughout. Thus the Satake roots for $\pi^c$ are those of $\pi^\vee$ multiplied by $q_w^{-3}\nu(\mathrm{Frob}_w)$. This factor is the norm pullback of an algebraic Hecke character of $\mathbf Q$: its good rational values are a finite Dirichlet character times $p^{-(k+4)}$. Strong multiplicity one gives the required global identity. Multiplication of the rational character by the sign character of $K/\mathbf Q$, if necessary, gives the archimedean parity for rank four without affecting its norm pullback. The associated Galois representation and $r|_{G_K}$ agree by their good Frobenius polynomials, Chebotarev and semisimplicity. RAS1 verifies irreducibility on $G_{K(\mu_{\ell^\infty})}$. Thorne's theorem now gives vanishing of the Bloch–Kato finite group over $K^+=\mathbf Q$ for the polarized adjoint. [Thorne, Theorem 6.1][thorne] · [Newton–Thorne, conventions for polarization][nt] · [Original adjoint comparison through the CM tower][ad]

On $G_K$ this polarized adjoint is ordinary conjugation on $M_4(C)$. For complex conjugation $c$, take $P=Jr(c)^{-1}$; then $r(g)^tP r(cgc^{-1})=\nu(g)P$ for $g\in G_K$, and $P^t=P$ because $\nu(c)=-1$. Any polarizing matrix for this character differs by a scalar, by irreducibility and Schur's lemma. At $c$ the extended action is
$$
       Y\longmapsto-P^{-1}Y^tP
       =-\operatorname{Ad}(r(c))(J^{-1}Y^tJ).
$$
On $\mathfrak{sp}_4(C)$ this is $\operatorname{Ad}(r(c))$. The symplectic projection of RAS2 therefore exhibits this summand equivariantly over $\mathbf Q$. Its finite Selmer group injects into the one just proved zero, and RAS2 puts $z$ in this kernel. This proves the assertion. A regular algebraic cuspidal attachment on this particular $K$ remains an arithmetic input. For the fixed exceptional set RAS6–7 give one field, independent of the window, on which an attachment supplies both rigidity and the spectrum bound. [Original innerness conclusion][rigid] · [Roadmap, the global finite condition][roadad]

<!--
% END RAS3
-->

## The marked tangent line and the multiplicity of an orbit

<!--
% BEGIN RAS4
-->

<span id="claim:RAS4"></span>Suppose a two-sided point $x$ of the first-degree-zero algebra of the marked model lifts, after torus scaling, to an allowed irreducible point $r$ as in RAS3. Assume the bidegree-zero algebra is finite over $O$ and that the model is generated by the representation entries in the sense of the marked presentation. Then the tangent space to the equations at $x$ is exactly the tangent line to its graded torus orbit. Moreover two such points giving isomorphic representations belong to the same orbit.

Indeed, irreducibility gives full matrix span over $C$. Choose entries $u=r(g)_{01}$ and $v=r(h)_{10}$ nonzero at a lift of $x$, of first degrees $1,-1$. Localize the bigraded algebra of the entries at $uv$. Here $u$ is invertible, and every homogeneous element of first degree $a$ is $u^a$ times an element of first degree zero. The localization is a Laurent polynomial algebra in $u$ over this first-degree-zero part; a Laurent relation would have terms in distinct first degrees. Thus a tangent at $x$ lifts by giving $u$ its value at the chosen lift, with zero infinitesimal part. Apply the same constant torus scaling that makes the centered coordinates of the ordinary point topologically nilpotent. Power series converge also at the dual-number lift: their first derivatives involve all but one factor from these topologically nilpotent scalar coordinates. This gives an allowed tangent of the representation. [Lifting the derivation][tlift]

By RAS3 its infinitesimal conjugator is some $X\in\mathfrak{sp}_4(C)$. The off-block equations for $[X,r(\phi)]$ force $X$ to preserve both marked planes, since the two blocks of $r(\phi)$ have relatively prime characteristic polynomials by residual separation. Within the first plane the marking $r(g_0)+\nu(g_0)r(g_0^{-1})$ is diagonal with distinct entries, their difference reducing to $(\bar\alpha(g_0)-1)(\bar\Psi(g_0)-1)$. The two marked corners of its commutator with $X$ vanish. Thus $X_{02}=X_{20}=0$ and the symplectic equation also gives $X_{13}=X_{31}=0$. For diagonal $X$ the differences of its four diagonal values have the form $a d_1+b d_2$ on an entry of bidegree $(d_1,d_2)$: the sole relation needed is $X_{00}+X_{33}=X_{11}+X_{22}$. On any first-degree-zero element $y$ of remaining degree $j$ the derivative is therefore $bjx(y)$. Equality extends from entries to their monomials and homogeneous elements of the model. Conversely this derivative occurs from torus scaling and is nonzero for $b\ne0$, since $x$ has a nonzero value in strict degree. [The two marked corners and the tangent action][diagtan]

If $U$ intertwines two such irreducible points, separation of their spectra at $\phi$ again makes it block diagonal, and the distinct marked values across the two points make its first plane diagonal. Both $J$ and $U^tJU$ transform under the same multiplier. Schur's lemma gives $U^tJU=cJ$, $c\ne0$. Consequently the other plane is diagonal too, and $u_0u_3=u_1u_2$ for the four diagonal entries. Up to a scalar the matrix is $\operatorname{diag}(st,t,s,1)$. The entries of the two representations differ by the corresponding bidegree action, and on the first-degree-zero algebra this is just the remaining one-dimensional torus. Thus one representative per orbit counts pairwise nonisomorphic representations. [Original intertwiner and torus][conj]

<!--
% END RAS4
-->

## One integer bounds all trace differences at a good prime

<!--
% BEGIN RAS5
-->

<span id="claim:RAS5"></span>Fix the original character $\chi$ and a finite set of odd exceptional primes $P$. Write $N$ for the original host level. Work with the marked presentation of the preceding sections and suppose its bidegree-zero image is finite and its block points satisfy the exclusion of RMS3. Assume cuspidal attachments for the irreducible allowed points and, for this first form of the bound, the following quantitative spectrum statement in rank four. At level $M$, weights $(k+1,k,1,0)$ and a good prime $p\ge5$, the count gives a Galois-stable finite set $S$ of at most $C[M(k+1)]^A$ labels, with algebraic integral forward traces $t_s$. For every label and its conjugates the four forward roots have modulus at most $\sqrt p\,x_0$ and the product of their moduli is $x_0^4$, with $x_0=p^{(k+1)/2}$. Pairwise nonisomorphic admissible representations have distinct labels. Then for the Case II characters of the three moving quadratic signs the total logarithmic order over $\ell\in P$, $2\le k<t$, fits every fixed allowance $\exp(\delta x^\varepsilon)$, $\delta>0$, on the original window. The construction in RAS6–7 below supplies the required label count, with the possible quadratic multiplicity included in the product, from a weak cuspidal attachment on one fixed imaginary quadratic field. [Original use of the spectrum][spec] · [Roadmap, rank-four trace count][roadcount]

In Case II the auxiliary odd tame modulus is one. Write $b=c_2(\theta)$ for the dyadic conductor exponent, $f,o$ for the fixed conductor and order of $\chi$, and $n_0=v_2(\ell^{f_0}-1)$ with $f_0\le\varphi(4o)$. Let $n'$ be the ceiling of the base-two logarithm of $\max(\ell N4^{n_0},2^{b+6}o\ell^3f^2)$. The level that kills the finite inertia factors is $M=\ell 2^{n'}N$. The powers of the finite factors in the distinguished Frobenius trace all divide $h=(\ell-1)2^{n'}(2o)$ since $2^b\mid2^{n'}$ and the odd-modulus factors have order dividing $2o$. At $p\ne\ell$ the allowed inertia action factors through the finite abelian cyclotomic quotient of level $M$ and hence is diagonalizable. At $\ell$ the ordinary flag, its weights and unlinking are those of RAS2. The fixed similitude gives the required duality. Take any prime divisor $p$ of $3\ell N+1$; $N$ is even, so $p\ge5$ and $p\nmid M$. The distinguished trace evaluated at arithmetic Frobenius is
$$
      T=p^{k+1}z_1+p^kz_2+pz_3+1,\qquad z_i^h=1.
$$
These choices give $M\ll_{\chi,P}N^2$, $h\ll_{\chi,P}N$ and $p\le3\ell N+1$, since $2^b\mid N$. [Host levels and orders][roadlevel] · [Level and duality][level]

To see separation and the integral estimate simultaneously, put $y=p^k$. At least one of the four roots has modulus at most $x_0$. Hence $|t_s|\le(3\sqrt p+1)x_0\le7y/2$; the last inequality follows from $k\ge2$ and $p\ge5$. For $a\in(\mathbf Z/h)^\times$ form $T_a$ by replacing each $z_i$ by $z_i^a$. The leading term has modulus $py$, while the other terms together with $t_s$ have total modulus at most $9y/2+p+1<py$. Consequently $0<|t_s-T_a|\le p^{2(k+1)}$. The nonzero product
$$
             D=\prod_{s\in S}\prod_{a\in(\mathbf Z/h)^\times}(t_s-T_a)
$$
is an algebraic integer fixed by every Galois automorphism, hence a rational integer. We obtain $\log|D|\le2(k+1)\varphi(h)|S|\log p$. A chosen embedding at $\ell$ sends the factors at $a=1$ for the orbit representatives to their trace differences. These labels are distinct by RAS4 and the spectrum assignment; every complementary factor is integral. With $v_\ell(\ell)=1$ this gives
$$
  \sum_r v_\ell\big(\operatorname{tr}r(\mathrm{Frob}_p)-T\big)\log\ell
  \le v_\ell(D)\log\ell\le\log|D|.
$$
The product also covers the empty family, when it is one. [Original separation and invariant integer][integer]

RSL3 bounds the strict length by the length of the saturated negative cotangent quotient. RIM4 bounds that length by twice the sum of the uniformizer valuations of the separating trace difference, one term per two-sided orbit. RMS4 supplies rational spanning, RMS5 gives the strict-sign condition on fixed fibres, and RAS4 bounds the tangent dimension. Dividing by the ramification index of $O$ changes the uniformizer valuations to $v_\ell$; multiplication by $\log\ell$ yields twice the displayed sum. [Integral cotangent comparison](RANK_FOUR_STRICT_LENGTH.md#claim:RSL3) · [Intersection multiplicity and factor two](RANK_FOUR_INTERSECTION_MULTIPLICITY.md#claim:RIM4)

The bound obtained is polynomial in $Nk$, uniformly at the fixed primes. At most $N$ characters occur for each $k$, and $\log(Nt)=o(x^\varepsilon)$ on the original interval. Summing the bound and applying the integral restriction and transfer comparison in XPM1 proves the assertion. In particular a proof of the attached-point and spectrum inputs at the indicated levels suffices on the same window even for characters ramified at $\ell$ or of order divisible by $\ell$. [Integral orbit and length inequality][orbit] · [Restriction at added primes][sha] · [Transfer on the moving host](EXCEPTIONAL_PRIMES_ON_THE_MOVING_HOST.md#claim:XPM1)

<!--
% END RAS5
-->

## Counting the moving Case II family over one fixed quadratic field

<!--
% BEGIN RAS6
-->

<span id="claim:RAS6"></span>Fix the exceptional set $P$ and $\chi$. There exists one imaginary quadratic field $K$, independent of the window, $\ell\in P$ and $k$, such that every late irreducible Case II point stays irreducible on $G_{K(\mu_{\ell^\infty})}$. Suppose its restriction has a regular algebraic cuspidal attachment over this $K$, in the original Frobenius normalization. Let $M=\ell 2^{n'}N$ as in RAS5. The unramified Hecke systems of these restrictions and their conjugates, for a fixed datum and $k$, then number at most
$$
 C_K (3M)^{32}\left(\frac{k^2(k^2-1)}{12}\right)^2.
$$
Each system comes from at most two isomorphism classes of rational points. These assertions give the cardinality and multiplicity estimates needed in the original trace argument. [Original CM cohomology count][cardk] · [Roadmap, CM and rational counts][roadlabels]

Choose a prime $r\equiv-1\pmod{8\prod_{\ell\in P}\ell}$ outside the conductor of $\chi$, and set $K=\mathbf Q(\sqrt{-r})$. All primes in $P$ split in $K$. Take the original window sufficiently late that $q,d>r$. The field cut out by the residual tuple $(\bar\delta_i,\bar\epsilon)$ is unramified at $r$: the original finite character is supported on $2fq d$, the Case II auxiliary character is dyadic, and $\ell\ne r$. It is linearly disjoint from $K$, which ramifies at $r$. Thus $G_K$ realizes the four distinct residues at the marking of RAS1 with $\bar\epsilon=1$. The pro-$\ell$ and Vandermonde arguments in RAS1 give the assertion on the full cyclotomic kernel and hence RAS3 over this single $K$. Fix the coefficient embedding for the comparison. Equal spherical systems give the same characteristic polynomials of the restricted representations at all common good places of $K$, by the attachment normalization. Chebotarev density gives equality of their traces on $G_K$, and Brauer–Nesbitt identifies the restrictions because they are irreducible. This applies to the entire unramified system used as the label; the trace at a single test prime may coincide for different labels. If two representations agree on $G_K$ after conjugation, an intertwiner on this subgroup is unique up to scalar by Schur's lemma. The two possible extensions differ by a character of $G_{\mathbf Q}/G_K$: for any $g$ the ratio of the two matrices commutes with the common subgroup image, so is scalar, and the scalar is multiplicative and trivial on $G_K$. This gives the bound two.

The attachment in this claim need only match the Galois polynomials at almost all places, with the $q_w^{3/2}$ geometric-Frobenius normalization used in RAS3. That argument supplies the polarization; Chebotarev and Brauer–Nesbitt identify $r|_{G_K}$ with the representation associated to $\pi$. Theorem 2.1.1(2),(3) of Barnet-Lamb, Gee, Geraghty and Taylor gives the Frobenius-semisimplified comparison at every $w\nmid\ell$ and identifies the weights at both embeddings. In particular the comparison applies at the particular later test prime even when that prime was omitted from the initial almost-everywhere attachment. At $w\mid\ell$ their separate local–global compatibility theorem gives the equality of semisimplified Weil representations for every regular algebraic essentially conjugate self-dual cuspidal $\pi$. The marked flag makes this sufficient at every weight considered here. [Barnet-Lamb–Gee–Geraghty–Taylor, Theorem 2.1.1][blggt] · [Local–global compatibility at the coefficient prime, Theorem A][blggt2]

Indeed $K$ splits at $\ell$, so its completion is $\mathbf Q_\ell$. RAS2 gives potential crystallinity on the marked flag. Write each graded character as $\lambda_i=\epsilon^{w_i}\tau_i u_i$, where $\tau_i$ is the finite factor of $\delta_i$ and $u_i$ is an unramified character with unit values. The semisimplification of the Weil representation has these four rank-one parameters, by exactness of potentially semistable periods. The parameter of $\epsilon$ is the Weil norm or its inverse according to Frobenius convention; its value at local degree one has $\ell$-valuation of absolute value one. The parameters of $\tau_i u_i$ have unit values. If the ratio of two parameter characters were a Weil norm or its inverse, its valuation at degree one would force $w_i-w_j=\pm1$, with the corresponding sign. After removing this cyclotomic power the parameters of $\tau_i u_i$ and $\tau_j u_j$ would coincide. Finite times unramified unit-valued characters are determined by their values on inertia and one Frobenius lift under local reciprocity, hence $\lambda_i/\lambda_j=\epsilon^{\pm1}$. RAS2 excludes this. The Weil–Deligne relation makes any nonzero monodromy operator map between two Weil characters differing by a norm. It follows that the *automorphic* monodromy is zero too. Thus the semisimplified comparison supplies the full Frobenius-semisimplified parameter at $\ell$ in this problem.

Away from $\ell$ the marked inertia factors through a finite cyclotomic quotient and the Galois monodromy is zero. At all places the inertia characters extend from the finite abelian cyclotomic quotient to the local Weil group; at $\ell$ these are the finite parts of the ordinary characters. On each inertia isotypic space Frobenius semisimplification diagonalizes the remaining operator. The parameter is consequently a direct sum of characters. The cuspidal local component is generic. Under the local Langlands classification a generic component with this semisimple parameter and zero monodromy is the irreducible principal series of those characters. For clarity, segments of length greater than one would have nonzero monodromy, and a reducible standard induction of length-one segments has nongeneric Langlands quotient. For $w$ of residue characteristic $v$ dividing $M$, every character on units is trivial on $1+M\mathcal O_{K_w}$: the norm to $\mathbf Q_v$ carries this subgroup into $1+M\mathbf Z_v$, which acts trivially on the $v$-power roots of unity of order dividing $M$; prime-to-$v$ roots give an unramified extension. For $v\nmid M$ all character factors on inertia are trivial. In the induced model the function supported on $B(K_w)K_w(M)$ with value one at the identity therefore provides a principal-congruence fixed vector. The global attachment has level $K(M)$. Both archimedean weight lists come from $(k+1,k,1,0)$; the finite inertia factors leave those weights unchanged. [Original level of the Galois representation][level] · [Roadmap, local comparison and principal-congruence vectors][roadparam]

Take all conjugates of the unramified systems of these cuspidal attachments. Clozel's conjugation theorem preserves their level, cuspidality and archimedean weights up to the permutation of the two embeddings. The cohomological coefficient system $\Xi$ therefore has the same dimension for all of them. In fact both infinitesimal multisets are fixed, so one choice of $\Xi$ suffices. The four shifted highest weights at each embedding have the pairwise differences of the four prescribed weights, up to reversal and common translation. Weyl's formula gives dimension $k^2(k^2-1)/12$ at each embedding, using the six differences $1,k,k+1,k-1,k,1$ and denominator $12$. Each cuspidal system contributes independently to the cohomology at level $K(3M)$, by cuspidal cohomology injection and strong multiplicity one. The level-three locally symmetric space has a finite cell model by Borel–Serre, after dividing out the positive split centre; principal level three is torsion-free by the congruence lemma on the underlying integral lattice. A covering of index $j$ multiplies the cell count by $j$. Here $j\le\#M_4(\mathcal O_K/3M)=(3M)^{32}$. With local coefficients the dimension of the total cochain space is at most the cell count times $\dim\Xi$. This proves the bound even after including every algebraic conjugate. [Clozel, §3.5, Theorem 3.13, p. 112][clozel] · [Cuspidal cohomology, Lemma 3.15, p. 121][clozellem] · [Borel–Serre, finite cell model][bs]

<!--
% END RAS6
-->

## The integral forward trace at a split prime

<!--
% BEGIN RAS7
-->

<span id="claim:RAS7"></span>Under the single-field cuspidal attachment in RAS6 the spectrum input in RAS5 can be eliminated for the fixed exceptional primes. Choose any $p\mid1+r(6\ell N)^2$. Then $p\ge5$, $p\nmid M$, and $-r$ is the square of $(6\ell N)^{-1}$ modulo $p$. Thus $p$ splits in the fixed field $K$ and $p\ll_K(\ell N)^2$. Fix one $w\mid p$. A Frobenius at $w$ is a rational Frobenius at $p$, so the restricted Hecke trace at this place recovers the rational trace of every lift of the same system.

Let $S$ be the conjugation-stable set in RAS6. With $B_s$ the Satake multiset at $w$ of its representative, put $t_s=p^{-3/2}\sum_{\beta\in B_s}\beta^{-1}$. For a point this is its forward trace, by compatibility at this spherical place. With maximal compact of volume one the double coset of $\operatorname{diag}(p^{-1},1,1,1)$ has eigenvalue $p^{3/2}\sum\beta^{-1}$; equivalently use the inverse of the usual first minuscule cocharacter in the spherical Satake transform. Thus $t_s$ is $p^{-3}$ times the eigenvalue of a rational Hecke operator. In particular the assignment $s\mapsto t_s$ commutes with all scalar conjugations.

Every member of $S$ has a regular algebraic cuspidal representative of the same infinitesimal character and level. Its conjugate polarization holds by transporting the finite Hecke characters in the identity of RAS3 and applying strong multiplicity one. Thus the spherical comparison already proved in the manuscript applies for *every* coefficient prime to each member of $S$. At a coefficient place not over $p$, the forward roots are units, since the Frobenius matrix and its inverse preserve a lattice. At a coefficient place over $p$, choose the corresponding embedding of the algebraic coefficients. The place $w$ is spherical and $K_w=\mathbf Q_p$, so the comparison gives a crystalline representation whose Frobenius roots are the geometric roots $p^{3/2}B_s$. The filtration jumps are $-(k+1),-k,-1,0$ by the weight computation in RAS6. Write $n_1\le\cdots\le n_4$ for the valuations of geometric crystalline Frobenius, with $v_p(p)=1$, and $h_1\le\cdots\le h_4$ for these jumps. Weak admissibility gives $\sum_i n_i=\sum_i h_i$ and $\sum_{i\le3} n_i\ge\sum_{i\le3} h_i$. For the second inequality take a Frobenius-stable three-dimensional subspace with the three smallest slopes after a coefficient extension splitting the Frobenius polynomial. Its induced filtration has Hodge number at least the sum of the three smallest jumps, by the dimension inequalities for intersections with filtered subspaces, and weak admissibility bounds this Hodge number by its Newton number. Subtraction from the total equality gives $n_i\le n_4\le h_4=0$ for every $i$. The reciprocals of the geometric roots therefore have nonnegative valuation. This proves that $t_s$ itself is an algebraic integer. [Crystallinity and Frobenius normalization at every spherical place](SPHERICAL_GALOIS_ATTACHMENT.md#claim:GSPH4) · [Original CM comparison][cmcount]

For any such conjugate the four forward roots have geometric mean in modulus $p^{(k+1)/2}$. Indeed their product for a point is its similitude squared, a root of unity times $p^{2(k+1)}$; the normalized determinant is given by a central spherical Hecke eigenvalue times a rational power of $p$, so the same modulus holds under every scalar conjugation. The unramified parameters are pure by Theorem 2.1.1(2) of Barnet-Lamb, Gee, Geraghty and Taylor, applied using a coefficient prime different from $p$. At a spherical place monodromy is zero, so purity makes all four moduli equal to this geometric mean. In particular RAS5 gives separation from every $T_a$ for all conjugate labels. [Purity at places away from the coefficient prime][blggt]

For the same roots of unity $z_i$ and $T_a$ as in RAS5 form
$$
 D_K=\prod_{s\in S}\prod_{a\in(\mathbf Z/h)^\times}
                (t_s-T_a)^2 .
$$
This is a nonzero rational integer. The square accounts for the two possible rational lifts of one restricted isomorphism class. Its logarithm in absolute value is at most $4\varphi(h)|S|(k+1)\log p$. Since $p\ne\ell$, its $\ell$-valuation bounds the sum of the valuations of the original trace differences with their full multiplicities. This proves the polynomial length estimate in RAS5 under the fixed-field attachment of RAS6 and the bidegree-zero finiteness and block exclusion in RAS5. The spectral cardinality, integrality and complex trace separation have all been obtained over this single $K$. [Original use of an integral trace product][integer] · [Integral length inequality][orbit]

<!--
% END RAS7
-->

[level]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/LevBasis.lean#L116-L188
[mark]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FrobeniusFields/Elts2.lean#L19-L52
[values]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/FrobeniusFields/OddPowNe.lean#L159-L177
[tower]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/WeakShimuraTheory/CompactIntegralFields/ExistsTameTowerOkTwo.lean#L22-L59
[tangent]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/TbTriDiag.lean#L287-L374
[flags]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PadicHodgeTheory/SplAdjUnit.lean#L199-L330
[crdesc]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/PadicHodgeTheory/CrystallineTransferSurjection.lean#L70-L97
[ad]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/ExistsCmFieldTwistH1.lean#L28-L103
[rigid]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/RigSp4.lean#L128-L195
[tlift]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ExistsLiftOfDerivationOnIdeal.lean#L179-L250
[diagtan]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/RigidDiag.lean#L99-L171
[conj]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ConjTorus.lean#L189-L246
[spec]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/CountNormInt.lean#L67-L123
[integer]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/VWinNumN.lean#L94-L155
[orbit]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/GaloisRepIneqOfAllIrreducibleNonvanishing.lean#L141-L186
[sha]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SymplecticGSp4/ValProd.lean#L95-L105
[road31]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38429-L38599
[roadk]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39144-L39165
[roadlocal]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39115-L39142
[roadad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40852-L40870
[roadcount]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40437-L40447
[roadlevel]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L13205-L13228
[bk]: https://math.stanford.edu/~conrad/BSDseminar/refs/BKTamagawa.pdf
[thorne]: https://www.dpmms.cam.ac.uk/~jat58/adequate_new.pdf
[nt]: https://doi.org/10.4171/JEMS/1228
[cardk]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TCardK.lean#L10-L37
[cmcount]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/FrobeniusTraceCountBoundOfCmEigensystemCount.lean#L63-L125
[roadparam]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L38985-L39003
[roadlabels]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39006-L39018
[clozel]: https://www.jmilne.org/math/Books/AA1988a.pdf#page=123
[clozellem]: https://www.jmilne.org/math/Books/AA1988a.pdf#page=132
[bs]: https://www.e-periodica.ch/cntmng?pid=com-001%3A1973%3A48%3A%3A32
[blggt]: https://annals.math.princeton.edu/wp-content/uploads/annals-v179-n2-p03-p.pdf#page=38
[blggt2]: https://virtualmath1.stanford.edu/~rltaylor/lg2.pdf#page=2
