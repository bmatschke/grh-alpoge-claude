# A Hilbert cusp form with opposite ordinary refinements

Use the auxiliary real quadratic field $k_0$ in the original symplectic Case II. The following are the field data used here. The odd prime $\ell$ splits as $vv'$, and a fixed identification $\overline{\mathbf Q}_\ell\simeq\mathbf C$ assigns the real embeddings to these places. Let $\omega_0$ denote the finite Hecke character corresponding by reciprocity to $\xi|_{G_{k_0}}$, with $\iota^{-1}\omega_0(\varpi_w)=\xi(\mathrm{Frob}_{w,\mathrm{arith}}^{-1})$ at unramified places. It is odd at both real places, unramified at $v,v'$, and ramified at a place $u$ of norm two. Write $z_w=\omega_0(\varpi_w)$ at unramified places. The input needed at $\ell$ is $\bar z_v\ne1$ and $\bar z_{v'}\ne1$. The fourth-power separation proved in [the tower construction](RANK_FOUR_CASE_TWO_FIELDS.md) implies both inequalities. We construct a mixed-weight cusp eigensystem with ordinary eigenvalues congruent to $z_v$ and $1$ in this order. The argument follows the original double stabilization and the two-weight trace comparison detailed in the Roadmap. [Case II in the Roadmap][road] · [Two-place trace calculation][roadtrace]

## A parallel-weight cuspidal lift

<!--
% BEGIN RHS1
-->

<span id="claim:RHS1"></span>Take the weight-one Eisenstein series $E=E_1(1,\omega_0)$ at the conductor of $\omega_0$. Its normalized coefficient at a nonzero ideal $\mathfrak a$ is $\sum_{\mathfrak d\mid\mathfrak a}\omega_0(\mathfrak d)$, extending the primitive character by zero at ideals not coprime to its conductor. The normalized constant at infinity on each narrow class component is the same, $2^{-2}L(0,\omega_0)$. The second weight-one constant-term contribution is absent since $\omega_0$ has nontrivial finite conductor. Let $V_w$ be the degeneracy operator taking the coefficient at $\mathfrak a$ to that at $\mathfrak a/\mathfrak p_w$, interpreted as zero at a nonintegral ideal. In this normalization it permutes the component constants at infinity. Put
$$
              E^*=(1-V_v)(1-z_{v'}V_{v'})E .
$$
The first factor kills the common constant. All nonconstant coefficients are integral at $\ell$ and the unit-ideal coefficient is one. In enlarged level, $U_w$ acts by replacing the index $\mathfrak a$ by $\mathfrak p_w\mathfrak a$. On the pair $E,V_wE$ it satisfies $U_wV_wE=E$, $U_wE=(1+z_w)E-z_w V_wE$, by the divisor sum. Thus $1-V_v$ retains eigenvalue $z_v$ and $1-z_{v'}V_{v'}$ retains eigenvalue $1$. Divisions of ideal indices at distinct primes commute. At primes away from the enlarged level the eigenvalue is $1+z_w$. At primes in the conductor the divisor sum gives $U_w$-eigenvalue one. [Dasgupta–Kakde, §§2 and 4][eisen] · [Stabilization in the original proof][emix]

Choose a characteristic-zero form $H$ of level one, trivial character and parallel weight $a$ divisible by $\ell-1$, whose expansion is congruent to one modulo the coefficient maximal ideal on every component. Here is the geometric construction used in the Roadmap. The total Hilbert Hasse invariant has parallel weight $\ell-1$ and expansion one at every cusp. At sufficiently small prime-to-$\ell$ auxiliary level a high power lifts integrally. Pull the lift to a normal full tame level and multiply over its translates under the finite deck group of level one. This product descends in characteristic zero to level one. Its expansion remains integral there and its reduction is a power of the invariant, since each factor has that reduction. No division by the order of the deck group is involved. Raising to a further power gives $h=a+1\ge4$. The original proof constructs a multiplier by theta series. Both constructions allow the same two primes of stabilization and the original tame character. [Goren, Theorem 2.1][goren] · [Deo–Dimitrov–Wiese, Lemmas 2.2–2.3][ddw] · [Original multiplier][mult]

The form $HE^*$ of weight $(h,h)$ now gives a nonzero residual eigensystem. Indeed its component expansions agree with those of $E^*$ after reduction. At good primes the extra multiplier in the Fourier formula for $T_w$ is $(\mathrm Nw)^a\equiv1\bmod\ell$. At primes of the level the $U_w$ formula is independent of $a$. To lift the eigensystem, use the coefficientwise integral lattice in the holomorphic space over a finite coefficient field containing the forms and the level character. On positive-weight forms the nonconstant coefficients determine a form: vanishing of these coefficients would leave only constant functions on the components, and invariance under lower unipotent congruence elements in positive weight forces these constants to vanish. Finitely many such coefficients therefore detect the whole finite-dimensional space. The module of forms with integral nonconstant coefficients is contained in a finite free module via these evaluations, hence is finite free over the coefficient DVR. The Hecke recurrence preserves it. Simultaneous congruence at every coefficient is congruence modulo the maximal ideal in this lattice, because one can divide all the coefficients by a uniformizer. The unit-ideal coefficient ensures a nonzero residual vector. Deligne–Serre lifting for commuting operators gives a characteristic-zero eigenform with the same residual eigenvalues, possibly after coefficient extension. [Coefficient-space argument][hollift] · [Deligne–Serre, Lemma 6.11][ds]

This eigenform is cuspidal. Otherwise the characteristic-zero Eisenstein quotient supplies finite inducing characters $\eta_1,\eta_2$ with $\eta_1\eta_2=\omega_0$ and eigenvalues $\eta_1(w)+(\mathrm Nw)^a\eta_2(w)$ at good primes. Reducing gives $(\bar\eta_1(w)-1)(\bar\eta_2(w)-1)=0$. Reciprocity and Chebotarev give this equation on the finite joint character group. A group covered by two subgroups is one of them: if both were proper, multiplying elements belonging to opposite differences gives an element outside their union. Thus one residual character is trivial. At a level prime over $\ell$ an Eisenstein $U$-eigenvalue is zero, or is one of the available local roots $\eta_1(\varpi_w)$ and $(\mathrm Nw)^a\eta_2(\varpi_w)$, omitting a root whose inducing character is ramified there. This is the oldform recurrence, or the local Euler factor of the Eisenstein newform followed by stabilization. Since $a>0$ the only possible unit root comes from $\eta_1$. At $v,v'$ its reductions are consequently $\bar z_v,1$. The product character gives $1,\bar z_{v'}$ for $\bar\eta_2$. Both residual characters are nontrivial, a contradiction. This uses vanishing of the component constants at infinity for the congruence calculation only. Cuspidality follows from the opposite local choices. [Eisenstein decomposition, §2.3][eisdec] · [Original exclusion of Eisenstein eigenforms][cusp]

<!--
% END RHS1
-->

## Comparing the two weights on a definite quaternion algebra

<!--
% BEGIN RHS2
-->

<span id="claim:RHS2"></span>Use level $K_1(\mathfrak n)$ with conductor exponents of $\omega_0$ away from $\ell$ and exponent one at $v,v'$. Its local bottom rows are $(0,1)$ modulo the corresponding level ideal. Write $D_w$ for the sum of right translates attached to $\operatorname{diag}(\varpi_w,1)$, each right coset counted once. In weight $(h+2t,h)$ use the operators
$$
 T_w(t)=(\mathrm Nw)^{h/2-1}\ell^{t\mathbf1_{w=v}}D_w.
$$
Let a word $W$ in these operators contain $b_w$ copies of the letter at $w$. If $b_v,b_{v'}\ge r\ge1$ and $(\ell-1)\ell^m\mid t$, then
$$
  \operatorname{tr}T_W(t)\equiv\operatorname{tr}T_W(0)
             \pmod {\ell^{\min(m,r)}\mathcal O_{\overline{\mathbf Q}_\ell}} .
$$
Both traces are integral. They are taken on the full cusp spaces at the indicated two weights with character $\omega_0$. [Original trace comparison][trcong]

To compute them take the quaternion algebra $B/k_0$ ramified at exactly the two real places. Global Jacquet–Langlands, including multiplicities, identifies the indicated cusp Hecke modules with the finite-level spaces for $B^\times$ having the corresponding archimedean types. All finite places are split in $B$. At a real place of weight $k$ the compact archimedean type is $\operatorname{Sym}^{k-2}\otimes\operatorname{nrd}^{1-k/2}$ on positive norms. Its central sign agrees with $\omega_0$. Both weights exceed two, so the quaternionic space of this type has no character representations. The finite double cosets modulo rational elements, the finite adelic center and level are the same in both weights. Each fiber is the space of invariants in the indicated archimedean type, twisted by the finite character, under its finite projective stabilizer. This stabilizer embeds at $u$ into the projectivization of a conjugate of the level subgroup. Its reduction is contained in the upper triangular subgroup of $\mathrm{PGL}_2(\mathbf F_2)$, and the reduction kernel is pro-two. Thus every stabilizer order is a unit at $\ell$. [Jacquet–Langlands, §16][jl] · [Roadmap's finite-coset calculation][roadtrace]

Expand the trace into returning cosets and average over each stabilizer. The terms in both traces have the same character factors and denominators. In a given return write $x a=\gamma x z k$ with $a$ a representative of the word, $z$ central and $k$ in the level. One inserts each stabilizer element into $\gamma$ when taking the fiber trace. Then $\gamma_w$ is conjugate to $s'_wM_w$, where $s'_w$ is the inverse of the $w$-component of $z$ and $M_w=a_w k_w^{-1}$ is integral with determinant valuation $b_w$. At $w=v,v'$ the word representatives have local matrix with rows $(\varpi_w^{b_w},c)$, $(0,1)$. The bottom-row level condition gives $\operatorname{tr}M_w\equiv1\bmod\ell$. Since $k_{0,w}=\mathbf Q_\ell$, Hensel's lemma gives two roots $A_w,B_w\in\mathbf Z_\ell$ with $A_w$ a unit and $v_\ell(B_w)=b_w$.

Put $C_k(A,B)=\sum_{i=0}^{k-2}A^{k-2-i}B^i$, $P=\prod_w(\mathrm Nw)^{b_w}$ and $Z=\prod_w(\mathrm Nw)^{v_w(s'_w)}$. The positive rational norm of $\operatorname{nrd}\gamma$ is $Z^2P$ by the product formula. Thus after applying the word normalizations the parallel archimedean character factor becomes
$$
 (s'_v s'_{v'}/Z)^{h-2} C_h(A_v,B_v)C_h(A_{v'},B_{v'}).
$$
The prefactor is an $\ell$-adic unit. In mixed weight the sole replacement is
$$
 C_h(A_v,B_v)\quad\longmapsto\quad
 C_{h+2t}(A_v,B_v)\bigl(\ell^{b_v}/(A_v B_v)\bigr)^t .
$$
Indeed the extra determinant power cancels the two extra central-scalar powers inside the symmetric-power character, while the operator at $v$ contributes $\ell^{b_v t}$. Modulo $\ell^{b_v}$ only the term $A_v^{k-2}$ survives in $C_k$. The ratio of the remaining unit terms is the $t$-th power of $A_v^2\ell^{b_v}/(A_vB_v)\in\mathbf Z_\ell^\times$. Its $(\ell-1)$-st power is $1\bmod\ell$, and each further $\ell$-th power raises that precision by at least one. The claimed congruence follows termwise, then after division by the stabilizer orders and summation. [Original geometric and valuation factors][gterm] · [Original trace congruence][trcong]

<!--
% END RHS2
-->

## Recovering an ordinary mixed-weight eigensystem

<!--
% BEGIN RHS3
-->

<span id="claim:RHS3"></span>Let $d>0$ be the dimension of the parallel cusp space in RHS1. Put $t=2(\ell-1)\ell^d$ and let $(s_w)_w$ be the integral eigensystem given there, with $s_v,s_{v'}$ units. In weight $(h+2t,h)$ there is a cusp eigensystem for the operators $T_w(t)$ with the same reductions at every finite prime.

Over an algebraic closure, triangularize the commuting operators on both finite-dimensional spaces. For each joint system $u$ in these spaces differing from $s$ by absolute value at least one in some coordinate, choose such a coordinate $j(u)$. Define the polynomial
$$
 Q(X)=\frac{X_vX_{v'}}{s_vs_{v'}}\prod_u
                \frac{X_{j(u)}-u_{j(u)}}{s_{j(u)}-u_{j(u)}} .
$$
All coefficients are integral, even if an excluded system has a nonintegral coordinate. For a linear factor the denominator has absolute value at least one and the constant coefficient equals $1-s_j/(s_j-u_j)$. At the excluded systems $Q$ is zero. At every other system it is one modulo the maximal ideal. For all sufficiently large $n$ the $\ell^n$-th powers of the latter values equal one modulo $\ell^d$, since $v_\ell((1+y)^\ell-1)\ge\min(1+v_\ell(y),\ell v_\ell(y))$ for $v_\ell(y)>0$. Each monomial of $Q^{\ell^n}$ contains at least $\ell^n$ copies of each ordinary letter. Taking $\ell^n\ge d$, RHS2 shows that the two traces of this polynomial agree modulo $\ell^d$. Their residues count the respective multiplicities of systems congruent to $s$. The parallel multiplicity is at least one and at most $d<\ell^d$. The mixed multiplicity is therefore positive. A simultaneous upper triangular form, or the common kernel of the commuting nilpotent parts on that joint generalized eigenspace, yields a joint eigenvector. The two retained unit roots have the required orientations. [Original finite-system argument][finite] · [Original normalized weight change][weightcomp]

This gives the Hilbert cusp eigensystem on $k_0$. In the normalization of the ordinary rank-two Galois attachment, its determinant after the indicated cyclotomic twist is $\epsilon_\ell^a\xi|_{G_{k_0}}$. The two weight differences are $h+2t-1$ and $h-1$ and the determinant weight is $a$ at both places. Thus its weight pairs are $(a+t,-t)$ and $(a,0)$. The ordinary attachment must carry the two chosen residual roots in the orders $(\bar\xi,1)$ and $(1,\bar\xi)$. We use this normalization in the induction and marked-lattice calculations of RHS4 and RHS5. [Roadmap's next Galois and lattice step][next]

<!--
% END RHS3
-->

## The induced symplectic representation

<!--
% BEGIN RHS4
-->

<span id="claim:RHS4"></span>Let $F,K,k_0,L=FK$ and $\phi$ be as in RTF1, and let $\tau$ be the element of $G_{L(\mu_{\ell^\infty})}$ specified in RTF2. It acts nontrivially on $k_0$. Let $\varepsilon=\varepsilon_\ell$. Use the ordinary Galois attachment for the regular algebraic Hilbert cusp eigensystem of RHS3. We specify the local-global inputs. In the source normalization the determinant before twisting is $\varepsilon^{-a}\xi$, Frobenius polynomials at good primes are the normalized Hecke polynomials, and the ordinary filtration attached to the unit refinement gives the inertia exponents $(t,-a-t)$ and $(0,-a)$. Its characters on the full decomposition groups reduce in the orders $(\bar\xi,1)$ and $(1,\bar\xi)$. At primes away from $\ell$ the minimal conductor and local compatibility give inertia conjugate to the direct sum of $1,\xi$. We use this last assertion for the representation itself, including vanishing of monodromy. The source invokes these attachment, ordinary filtration and conductor theorems separately. [Rank-two attachment and refinements][att2] · [Original use of ordinarity and inertia][ord2] · [Saito on local-global compatibility][saito]

Twist by $\varepsilon^a$ and denote the result by $r$. The determinant is now $\varepsilon^a\xi$. The change preserves the residual system since $\ell-1\mid a$. By the good Frobenius polynomials and Chebotarev, the residual semisimplification is $1\oplus\bar\xi$. The labelled inertia exponents are $(a+t,-t)$ and $(a,0)$. They imply absolute irreducibility on $G_{k_0}$. Indeed, a one-dimensional subrepresentation would have to choose one exponent at each place. A global de Rham character of a real quadratic field has the same exponent at its two split coefficient places. To see this, take a totally positive unit $u$ of infinite order. After taking a power one kills the finite inertia factors of the character at the ramified places away from $\ell$, and the finite factors of its locally algebraic characters on units at $\ell$. Global reciprocity then gives $u_v^{n_v}u_{v'}^{n_{v'}}=1$. Since $u_vu_{v'}=1$ and $u_v$ has infinite order, $n_v=n_{v'}$. Here the two sets of possible exponents are disjoint.

In fact $r$ is absolutely irreducible on every open subgroup. Pass to its normal core. A unique invariant line there would be invariant globally. Three distinct invariant lines would make every element scalar, contrary to the distinct inertia exponents on every open inertia subgroup. In the remaining reducible case exactly two lines are permuted transitively. Changing the sign on one line gives a self-twist by the nontrivial quadratic permutation character. Its reduction would interchange the two residual characters $1,\bar\xi$, forcing $\bar\xi^2=1$ on $G_{k_0}$. The local fourth-power test in RTF2 excludes this. [Original irreducibility input and restriction][ord2]

Set $J=G_{Fk_0}$. Use a $J$-stable integral lattice in the two-dimensional representation, over a finite coefficient extension as necessary. The residual eigenvalues $1,\bar\xi(\tau)^2$ of $r(\tau^2)$ are distinct. The two spectral projectors therefore preserve the lattice and split it into eigenlines. In their ordered basis, compare the traces of $r(g)$ and $r(\tau^2g)$ for $g\in J$. The resulting two equations, whose determinant is a unit modulo the maximal ideal, identify the diagonal entries modulo that ideal as $1,\bar\xi(g)$. Matrix multiplication then gives $r_{01}(g)r_{10}(h)\equiv0$ for all $g,h\in J$. Some upper entry is nonzero, by irreducibility. By compactness choose one of maximal absolute value and rescale a basis vector so this maximum becomes one. The products and diagonal entries are unchanged. Now every lower entry is strictly smaller than one in absolute value, the lattice remains integral on $J$, and some upper entry is a unit **already on $J$**. Conjugation by $\tau$ preserves $J$, so the same basis handles both blocks of the induced representation on $J$. [Original lattice on the indicated subgroup][rib2]

Take $A$ to be the square root of the first marked eigenvalue congruent to one. Put $\mu=\varepsilon^a\xi\phi$ and $B=\mu(\tau)/A$. Then $B^2$ is the second eigenvalue by the determinant, and $\bar B=-\bar\xi(\tau)$. On $G_{k_0}$ the induction $R=\operatorname{Ind}_{G_{k_0}}^{G_{\mathbf Q}}r$ has blocks $r(g),r(\tau^{-1}g\tau)$. The matrix at $\tau$ sends $(x,y)$ to $(r(\tau^2)y,x)$. Change coordinates by the columns of
$$
 P=\begin{pmatrix}0&A&0&A\\B&0&-B&0\\0&-1&0&1\\1&0&1&0\end{pmatrix}.
$$
The marked matrix becomes $\operatorname{diag}(B,-A,-B,A)$. The block alternating form $\operatorname{diag}(J_2,ABJ_2)$, with $J_2$ of upper entry one, has multiplier $\mu$ on $G_{k_0}$ by the determinant identity. It also has multiplier $AB=\mu(\tau)$ at $\tau$. In the displayed basis its matrix is $-2AB$ times the alternating matrix with antidiagonal $(1,1,-1,-1)$. Since $2,A,B$ are units, the change of basis is integral with integral inverse. On $G_F$ the quotient $\nu/\mu$ reduces to one by RMD1 and RTF1. Taking its unique square root $\delta$ congruent to one gives a continuous character by Hensel's lemma and uniqueness. Thus $R_F=\delta\otimes R|_{G_F}$ has the prescribed similitude $\nu$. [Original induction and Gram calculation][ind2] · [Original polarizing twist][seed2]

The required irreducibility holds even on $U=G_{L(\mu_{\ell^\infty})}$. Write $V=G_{Lk_0}$ and $U_0=U\cap V$. The identity component of the projective Zariski closure of $r(V)$ must be $\mathrm{PGL}_2$. Any proper connected algebraic subgroup is solvable and fixes a line, contrary to irreducibility on the open preimage of that component. Since $V/U_0$ is abelian, the closure of the projective image of $U_0$ contains the commutator of $\mathrm{PGL}_2$. In particular $r|_{U_0}$ and its conjugate are irreducible. If they were equivalent, their intertwiner would transform under $V$ by a scalar character by Schur's lemma and normality. Equality of their determinants forces this character to have square one. On its open kernel the representations would have equal inertia exponents, contradicting the two different pairs at the exchanged places of $k_0$. An invariant subspace for $U_0$ in their multiplicity-one sum is a sum of constituents. The element $\tau\in U$ exchanges them, proving irreducibility on $U$. [Original cyclotomic-kernel argument][irr2]

Over $Lk_0$ use solvable base change for the Hilbert cusp representation, then automorphic induction for $Lk_0/L$. The intermediate cyclic base changes stay cuspidal. The cuspidality criterion in cyclic base change would otherwise give a nontrivial inducing character self-twist, contradicting absolute irreducibility of the Galois representation on the corresponding open subgroup via the good Frobenius polynomials. Distinct weights at the two conjugate places make the final quadratic induction cuspidal and regular. The good local parameters of this induction are those of $R|_{G_L}$ with the normalized Tate shifts in the attachment theorem. Consequently the representation supplied by this argument is $\delta^{-1}\otimes R_F|_{G_L}$. The finite-place compatibility and regularity witnesses used in the source come from the printed local compatibility, base-change and induction inputs. The common shift of the inertia exponents of $R_F$ is $(e+1-a)/2$, since $\delta^2$ on open inertia has exponent $e+1-a$. Doubling the four exponents gives $2(a+t,a,0,-t)+(e+1-a)(1,1,1,1)$, valid for either parity. The gaps before doubling are $t,a,t$, all at least two. [Arthur–Clozel on base change and automorphic induction][ac] · [Norms and regularity in the original application][indaut] · [Final attachment with the inverse twist][finishseed]

<!--
% END RHS4
-->

## The residual root entries and the two ordinary flag charts

<!--
% BEGIN RHS5
-->

<span id="claim:RHS5"></span>Write $c=\bar\xi(g)$ for $g\in J$, and let $x,y$ be the upper entries of the residual matrices of $r(g),r(\tau^{-1}g\tau)$ in RHS4. Both blocks are upper triangular with diagonal $(1,c)$. Write $C=B/A$, $D=(\bar Cx-y)/2$, and $S=(\bar Cx+y)/2$. Conjugating their direct sum by $P$ and reducing gives
$$
 \bar R_F(g)=
 \begin{pmatrix}c&0&0&0\\D&1&-S&0\\0&0&c&0\\S&0&-D&1\end{pmatrix}.
$$
This follows by multiplying the columns of $P$ and resolving in the same sum-and-difference pairs. Multiplying by the diagonal marked matrix covers the other coset in $G_F$. As the square-root twist reduces to one, the full residual diagonal is $(\bar\nu,\bar\Psi,\bar\alpha,1)$. Choose $g\in J$ with $x\ne0$. If $D\ne0$, the $10$ entry of root character $\alpha^{-1}$ survives. If $D=0$, then $S=\bar Cx\ne0$, giving both $12$ and $30$ of root characters $\Psi/\alpha$ and $\nu^{-1}$. The integral lattice supplies the needed element in the actual restricted group. [Original residue calculation][res2]

At a place of $F$ over $\ell$, splitting in $Fk_0/F$ puts the decomposition group in $J$. Label the ordinary line of residual character $\bar\xi$ by $(u,1)$ and that of residual character $1$ by $(1,w)$. In the first case the second coordinate of a primitive line generator is a unit, since otherwise the reduction would be the first coordinate line and have character one. In the second case the residual line must be the first coordinate line, since the quotient has character $\bar\xi$. The separation on the full local group furnished by RTF2 is used here. Hence $u$ is integral and $w$ is in the maximal ideal. The two summands supply these lines in opposite orders at conjugate places.

In the basis of RHS4 the ordinary flag has lower unitriangular frame
$$
 N=\begin{pmatrix}1&0&0&0\\p&1&0&0\\q&s&1&0\\r_1&d_1&-p&1\end{pmatrix}.
$$
Take the filtration by the line of highest exponent, the sum of the two ordinary lines, and that sum enlarged by the quotient of exponent zero. Resolving the columns in this ordered filtration and normalizing the successive pivots gives the following coordinates. If the first block has line $(u,1)$ then
$$
 (p,q,r_1,s,d_1)=
 \left(Cu,-1,Cu,\frac{-2w}{1+Cuw},\frac{-(1-Cuw)}{1+Cuw}\right).
$$
If the second block has this line then
$$
 (p,q,r_1,s,d_1)=
 \left(-u,1,u,\frac{-2w}{C+uw},\frac{C-uw}{C+uw}\right).
$$
For example, in the first order $P$ sends the first column to $(2Bu,2B,0,0)$. The first two columns span that line and the second block line $(1,w)$. The first three columns project in the first block to multiples of $(u,1)$ and include the whole second block. The second order exchanges the blocks with the respective pivot signs above. Thus $N^{-1}R_FN$ is upper triangular with exponents in the order specified in RHS4. In both formulas $d_1+ps=q$, precisely the equation for this lower matrix to preserve the alternating form. All denominators are units and the two required entries satisfy $N_{20}=\pm1$ and $N_{21}\equiv0$. [Original flag formulas][flag2] · [Their use on decomposition groups of the tower][dec2]

There is also an away-from-$\ell$ inertia condition. At the places outside the designated exceptional set take $g$ in inertia with $\bar r_0(g)=1$. Since $Fk_0/F$ is unramified at finite places, $g$ belongs to $J$. The cyclotomic and Teichmüller characters are unramified, and the residual $22$ entry gives $\bar\xi(g)=1$. The order of $\xi$ is prime to $\ell$, so $\xi(g)=1$. The tower kills the $\ell$-primary finite character $\kappa_b$, and reduction detects the prime-to-$\ell$ factor of $\theta$; hence $\Psi(g)=1$. The inertia type in RHS4 gives the identity on the two blocks, since conjugation preserves $\xi$. Here $\delta^2(g)=1$ and $\delta(g)\equiv1$, so $R_F(g)=1$ as required. This completes the marked Case II seed subject to the classical attachment and local inputs stated in RHS4. Passing from this seed to an automorphy or rigidity statement for the whole ordinary deformation problem requires a separate support argument. [Original inertia-kernel proof][kill2] · [Precise seed conclusion][finishseed] · [Roadmap B6.49, both charts and branch alternatives][chartroad]

<!--
% END RHS5
-->

[eisen]: https://services.math.duke.edu/~dasgupta/papers/Eisenstein.pdf
[goren]: https://www.math.mcgill.ca/goren/PAPERSpublic/Hasse.pdf
[ddw]: https://msp.org/ant/2024/18-8/ant-v18-n8-p02-s.pdf
[ds]: https://doi.org/10.24033/asens.1277
[eisdec]: https://doi.org/10.4007/annals.2011.174.1.12
[jl]: https://doi.org/10.1007/BFb0058988
[road]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40226-L40247
[roadtrace]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L39999-L40058
[next]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40249-L40265
[emix]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/IdeleGenerators/HolomorphicIrreducibility/NotDvdMul.lean#L270-L299
[mult]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/GaussSumFiltrations/HasQOfSmallSubOne.lean#L33-L75
[hollift]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/THolLift.lean#L129-L207
[cusp]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/MPropMHol.lean#L169-L223
[gterm]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/PositivityTheory/AutomorphicForms/PublishedInputs/JacquetLanglands/TorusKernels/PfGTerm.lean#L65-L112
[trcong]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/PositivityTheory/AutomorphicForms/PublishedInputs/JacquetLanglands/TorusKernels/PfTrCong.lean#L101-L128
[finite]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/PositivityTheory/AutomorphicForms/PublishedInputs/JacquetLanglands/TorusKernels/FiniteSystemProof.lean#L206-L255
[weightcomp]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/PositivityTheory/AutomorphicForms/PublishedInputs/JacquetLanglands/TorusKernels/PfHolWC.lean#L174-L304
[att2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/SVRPropMV.lean#L97-L152
[ord2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/BirthMix.lean#L54-L120
[rib2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/BuildingsResidueChars/ExistsRibetLattice.lean#L7-L42
[ind2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/BuildingsResidueChars/SymmetricSquareMixedExists.lean#L10-L49
[seed2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/BirthSeedII.lean#L58-L119
[irr2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/BuildingsResidueChars/InducedIrreducible.lean#L64-L141
[indaut]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/IndAutLOfSplit.lean#L14-L15
[finishseed]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/BirthSeedII.lean#L120-L148
[res2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/BuildingsResidueChars/MixMatrixResidueProperties.lean#L37-L106
[flag2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/BuildingsResidueChars/MixFlagExists.lean#L62-L144
[dec2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/BuildingsResidueChars/InducedFlagCondition.lean#L59-L138
[kill2]: https://github.com/CocoSgt/riemann-hypothesis-lean/blob/7cbf7a0c32fca1badf05931879a37c3f8a2b03b4/src/Development/AutomorphicArithmetic/AutomorphicVarieties/BuildingsResidueChars/InducedRepresentationConstituentVanishing.lean#L65-L115
[saito]: https://www.cambridge.org/core/journals/compositio-mathematica/article/hilbert-modular-forms-and-padic-hodge-theory/371E54163DD7DA47DD2661B677166655
[ac]: https://doi.org/10.1515/9781400882403
[chartroad]: https://github.com/rh-lean-roadmap/rh-lean-roadmap/blob/7278a66e0dff075ca2c42e65edcf503824ac2f44/docs/src/book/main.tex#L40249-L40272
