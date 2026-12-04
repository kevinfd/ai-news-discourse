---
id: "e0fbf9a1eae7ca5c"
title: "The Riemann Hypothesis for humans"
url: "https://arxiv.org/html/2612.03144v1"
link: "https://arxiv.org/html/2612.03144v1"
source: "Lobsters"
domain: "arxiv.org"
source_type: "community"
collector: "rss"
date: "2026-12-03T19:45:25Z"
published_date: "2026-12-03"
collected_at: "2026-12-04T13:04:28Z"
authors: ["arxiv.org via bitshift"]
language: "en"
summary: "Comments"
tags: ["math", "ai"]
orgs: ["Anthropic"]
topics: []
content_source: "fulltext"
word_count: 2595
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# The Riemann Hypothesis for humans

Lobsters · arxiv.org via bitshift · 2026-12-03

The Riemann Hypothesis for humans
Abstract.
Following Alpöge/Claude Lean proof [1], its simplification by Sernau [6], and Rubinstein’s exposition [5], we provide a short derivation of the Riemann Hypothesis from a one-sided average of a weighted inert-prime sum at the integers \(j^{4}\). The sampling preserves every pole of the relevant Mellin transform in \(\Re s>1/2\). A quadratic large sieve supplies a twist for which a proposed zeta zero survives in that transform. For a construction by iterated theta lifts, we express the remaining arithmetic estimate on a single space of columns, in a form invariant under change of basis. The arithmetic bound for its signed finite-place contribution is not derived here.
Key words and phrases:
Riemann hypothesis, quadratic twists, prime powers, Mellin transform, theta lifts
2020 Mathematics Subject Classification
Primary 11M26. Secondary 11M06, 11N13, 11F27.
1. Introduction
Our goal is a human-readable derivation of the Riemann Hypothesis (RH) from mathematical literature available before 20 November 2026, as short as clarity permits. Here RH asserts that every zero \(\rho\) of the Riemann zeta function in \(0<\Re\rho<1\) has \(\Re\rho=1/2\). The argument below proves the implication from a specific inequality for primes to RH. The highly technical arithmetic problem to establish that inequality is not addressed here.
All sums over \(j\) use positive integers. Fix \(Q=18480\). Call a prime \(d\) admissible if \(d\equiv 9239\pmod{Q}\), and write \(\chi_{d}=(\,\cdot\,/d)\). Let \(\Lambda\) denote the von Mangoldt function. For \(y\geq 1\), center the weighted sum by setting
The prime number theorem in fixed progressions gives the constant \(c_{d}\). At an odd power of an inert prime of \(\mathbb{Q}(\sqrt{-d})\) the weight is \(2\log p\). Powers of the ramified prime \(d\) have weight \(\log d\).
Theorem 1.1 (Fourth-power criterion).
Suppose that for every \(\epsilon>0\) and each admissible \(d\) there is a constant \(C_{d,\epsilon}\) such that
Then RH holds. For each \(\epsilon\) it also suffices that (2) hold for a set \(\mathcal{D}_{\epsilon}\) of admissible primes containing \(Z^{1-o(1)}\) primes in \((Z,2Z]\) along an unbounded sequence of \(Z\). The constant and the starting scale may depend on \(d\).
An off-line zero implies a pole of a Mellin transform. The weight \(1/a-1/y\) vanishes at \(y=a\), so fourth-power sampling preserves that pole. Untwisted zeros contribute with the same sign. One can choose a single \(d\) whose twists have no zero at the proposed pole or on the real interval used below.
Sections 2 and 3 prove the criterion. Sections 4 and 5 then identify the finite-place estimate needed to apply it. The weights and unitary groups come from work of Alpöge/Claude [1]. Sernau’s formalization [6] and Rubinstein’s exposition [5] guided our reading. The required calculations are outside the scope of this note. All theorems quoted here predate November 20, 2026.
2. Sampling the Mellin transform
Fix \(d\) and abbreviate \(w(a)=\Lambda(a)(1-\chi_{d}(a))\). For \(l=1,Q\) put
Here \(R_{Q}=R_{d}\) and \(c_{Q}=c_{d}\). Integrating each jump of \(\Psi_{l}\) gives the weight in (1). Since \((d,Q)=1\), the mean of \(1-\chi_{d}\) on the reduced residue classes above \(1\bmod l\) is one. The powers of \(d\) contribute \(O_{d}(\log(2y))\) to \(\Psi_{l}\). The prime number theorem modulo \(ld\) gives \(\Psi_{l}(y)=y/\varphi(l)+O_{d,A}(y/\log^{A}(2y))\) for every \(A\) [4, Cor. 11.19]. Integrating the error from \(y\) to infinity gives the asserted unique constants and
Write \(R=R_{d}\), \(\Psi=\Psi_{Q}\), \(\phi=\varphi(Q)\). Let \(\mathcal{M}(s)=\int_{1}^{\infty}R(y)y^{-s}\,dy\) for \(\Re s>1\). We need to transfer its poles to a sum supported on fourth powers.
Lemma 2.1 (Fourth-power quadrature).
The difference
extends holomorphically to \(\Re s>1/2\).
Proof.
Put \(f_{s}(t)=4t^{3-4s}R(t^{4})\) and partition its integral into unit intervals. On \(Y\leq y\leq 16Y\), \(R=O_{d}(1)\), and the right derivative
has supremum norm and total variation \(O_{d}(Y^{-1})\). For the variation, \(\Psi\) is nondecreasing with total increase \(O_{d}(Y)\), while \(y^{-2}\) has supremum and variation \(O(Y^{-2})\). In particular \(R\) has bounded variation \(O_{d}(1)\) on this interval.
For \(J\leq t\leq 2J\) take \(Y=J^{4}\). The identity
gives \(\operatorname{Var}_{[J,2J]}f_{s}^{\prime}\ll_{d,\mathcal{K}}J^{2-4\Re s}\) uniformly for \(s\) in any compact set \(\mathcal{K}\). Indeed the supremum and variation of a complex power \(t^{z}\) on that interval are both \(O_{\mathcal{K}}(J^{\Re z})\). On each unit interval the integral of \(f_{s}\) differs from the mean of its endpoint values by at most the variation of \(f_{s}^{\prime}\) there. To see this, subtract the chord. Its slope is the mean of \(f_{s}^{\prime}\), so the derivative of the difference is bounded in modulus by that variation almost everywhere. Summing these entire errors over dyadic blocks converges locally uniformly for \(\Re s>1/2\). For \(\Re s>1\) the trapezoidal sum differs from the displayed series by the single endpoint term \(-f_{s}(1)/2\). This proves the continuation. ∎
3. Excluding a zero
A twist is useful only if it works at the proposed zero and along the real interval needed for Landau’s theorem. We give the choice explicitly.
Lemma 3.1 (Choice of \(d\)).
Fix \(\rho\) with \(1/2<\beta=\Re\rho<1\). There is \(\delta>0\) such that all but \(O_{\rho}(Z^{1-\delta})\) admissible primes \(d\in(Z,2Z]\) satisfy
Proof.
Put \(H=1+|\Im\rho|\) and choose \(0<2\eta<\beta-1/2\). Set \(U=\lfloor Z^{\eta/2}\rfloor\), \(V=\lfloor Z/U\rfloor\). For a fixed \(\psi\) put \(\xi=\psi\chi_{d}\). In the \(\eta\)-neighbourhood of \(\{\rho\}\cup[\beta,1]\), Pólya–Vinogradov and partial summation give \(L(s,\xi)=\sum_{n\leq V}\xi(n)n^{-s}+O_{Q,H}(\sqrt{Z}\log Z\,V^{-1/2-\eta})\) [4, Thm. 9.18]. Multiply the polynomial by \(\sum_{m\leq U}\mu(m)\xi(m)m^{-s}\) and subtract one, calling the result \(P_{d}(s)\). The multiplier is \(O(U^{1/2-\eta})\) there. At a zero in the indicated set, \(P_{d}(s)=-1+O_{Q,H}(Z^{-\eta}U\log Z)=-1+o(1)\).
The coefficients through \(U\) vanish by Möbius inversion, since \(V\geq U\). Thus \(P_{d}(s)=\sum_{U<n\leq Z}a_{n}(s)\chi_{d}(n)\) with \(|a_{n}(s)|\leq\tau(n)n^{-1/2-\eta}\), independently of \(d\). Heath-Brown’s quadratic large sieve [3, Cor. 2, p. 238] bounds its second moment over these primes by
Indeed, write \(h=lr^{2}\), \(k=lt^{2}\) with \(l\) squarefree. Since \(lrt=\sqrt{hk}>U\) and \(\tau(n)\ll_{\eta}n^{\eta/4}\), each term is \(\ll_{\eta}U^{-\eta}(lrt)^{-1-\eta/2}\), a summable majorant. If a twisted function vanishes in the indicated set, the disk mean-value inequality for \(|P_{d}|^{2}\) gives a fixed positive lower bound for its integral over the neighbourhood. Integrating the moment bound, summing over the finitely many \(\psi\), and taking \(\varepsilon<\eta^{2}/4\) proves the lemma. ∎
Proof of Theorem 1.1.
Suppose \(\zeta(\rho)=0\) with \(1/2<\beta=\Re\rho<1\). Take \(\epsilon>0\) with \(\theta=(2+\epsilon)/4<\beta\). Lemma 3.1 supplies a good \(d\) in \(\mathcal{D}_{\epsilon}\), since \(Z^{1-o(1)}>CZ^{1-\delta}\) eventually on the given sequence. If all admissible primes are allowed, the prime number theorem in the fixed progression gives the same choice.
In \(\Re s>1\), integrating a single weighted prime power gives \(a^{-s}/[s(s-1)]\). Character orthogonality and the Euler products now give
The right side is meromorphic in \(\Re s>0\) [4, Ch. 10]. It is regular at one by (3), which bounds the integral as real \(s\downarrow 1\). At \(\rho\) the principal character contributes the zeta zero, with its omitted Euler factors nonzero there. All other untwisted zeros add with the same sign, and the chosen twists contribute none.
Set \(B(y)=\sum_{j^{4}\leq y}4j^{3}R_{d}(j^{4})\). By hypothesis \(g(y)=Cy^{\theta}-B(y)\geq 0\) for all \(y\geq 1\) after increasing \(C\). For \(\Re s>1\), termwise integration gives
Lemma 2.1 and (4) continue the right side meromorphically to \(\Re s>1/2\) with a pole at \(\rho\). Thus the real abscissa of convergence \(v\) lies in \([\beta,1]\). By Landau’s theorem the transform is singular at \(v\) [4, Lem. 15.1, p. 463]. Indeed, if the transform were regular at \(v\), its Taylor series about a real \(s_{0}>v\) sufficiently close to \(v\) would reach some \(s_{0}-h<v\). Evaluated there, its terms are the integrals of the nonnegative functions \(g(y)y^{-s_{0}-1}(h\log y)^{k}/k!\). Monotone convergence would give a finite integral to the left of \(v\). The transform is regular at \(1\), so \(v<1\). Every twisted function is nonzero there. The only possible pole is simple and has residue
where \(N\) is the total multiplicity of untwisted zeros at \(v\). This would make the transform negative for real \(s\) just above \(v\), contradicting \(g\geq 0\). The classical zero-free line and the functional equation of \(\zeta\) complete the proof [4, Thm. 6.6 and Cor. 10.4]. ∎
The same argument also proves the integer-average criterion \(\sum_{j\leq T}R_{d}(j)\leq C_{d,\epsilon}T^{1/2+\epsilon}\) under the same quantifiers. Indeed \(R^{\prime}_{d}(y)\ll_{d}y^{-1}\) makes the difference between \(\mathcal{M}(s)\) and \(\sum_{j}j^{-s}R_{d}(j)\) holomorphic for \(\Re s>0\), by comparison on each unit interval with error \(O_{d,s}(j^{-1-\Re s})\). In the preceding proof take \(B(y)=\sum_{j\leq y}R_{d}(j)\) and \(\theta=1/2+\epsilon\).
4. Two cutoffs in the prime sum
Retain the notation \(w,\Psi_{l},S_{l},R_{l}\) of Section 2. The arithmetic construction sums the weight \(w\) over embeddings. We record the exact conversion. For an integer \(x\geq 2\), fix \(0<\alpha<1/100\) and choose \(X\) with \(\log X\asymp x^{\alpha/6}\). Let \(q\) be a multiple of \(Q\) supported on its prime divisors, \(\Phi=(\mathbb{Z}/q\mathbb{Z})^{\times}\), \(f=|\Phi|\). Write \(\Phi_{a}\) for the fibre above \(1\bmod Q\) and choose \(\Phi_{b}\) in the fibre above \(-1\bmod Q\). Set \(A_{0}=|\Phi_{a}|=f/\varphi(Q)\) and \(B_{0}=|\Phi_{b}|>0\). The construction uses \(a=xb\), \(B=\log b\asymp x^{\alpha}\) and \(A_{0}/B_{0}\leq B\). Assign the weight \(\kappa_{\tau}=b\) on \(\Phi_{b}\) and \(a/X\) elsewhere. Let \(\bar{\kappa}\) be their geometric mean. Define the excess
where \(z_{+}=\max(z,0)\). The subscript \(x\) on auxiliary parameters will be understood.
Lemma 4.1 (Removal of the auxiliary scale).
For these data, \(u_{x}=R_{Q}(x)-R_{Q}(X)+(A_{0}/B_{0})R_{1}(X)=R_{d}(x)+O_{d,\alpha}(x^{-2})\).
Proof.
Every prime dividing \(q\) splits in \(\mathbb{Q}(\sqrt{-d})\). Indeed \(-d\equiv 1\pmod{8}\) and \(-d\equiv 1\) modulo each odd prime dividing \(Q\). Thus \((h,q)=1\) whenever \(w(h)\neq 0\). Multiplication by \(-h\) carries \(\Phi_{a}\) onto the fibre over \(-h\bmod Q\). Exactly \(B_{0}\) weights there change the cutoff from \(X\) to \(x\) if \(h\equiv 1\pmod{Q}\), and none do otherwise. The double sum is therefore \(a[A_{0}S_{1}(X)+B_{0}(S_{Q}(x)-S_{Q}(X))]\). Substitute \(\log(a/\bar{\kappa})=\log X+(B_{0}/f)\log(x/X)\) to cancel the main terms. In (3) choose \(A\) with \(\alpha A/6>2+\alpha\). ∎
The error is summable even with the sampling weights, since \(\sum j^{3}(j^{4})^{-2}<\infty\). Thus the theta construction may work directly with \(u_{j^{4}}\).
5. What the determinant estimates must prove
At scale \(x\) the tower has \(\sqrt{x}\leq m<2\sqrt{x}\) stages. Put \(F=faB^{4}\). Its common main term is denoted by \(h\). The only size conversion needed later is
A list of \(n>0\) independent source columns \(Y\) has terminal matrices \(X_{\xi}\) at auxiliary twists \(\xi\), with \(1\) the untwisted case. Their complex and finite norms are measured in the prescribed terminal metrics and lattices. The supplement constructs columns using a Bessel period, evaluates their lifts in a definite space and compares their squared volumes at different twists. We give the linear algebra in a form that only involves the selected subspace.
The two estimates on the same subspace
Let \(W\) be the span of \(Y\). Over a finite normal coefficient field \(K\subset\mathbb{C}\) containing the relevant data, put \(w_{\xi}=\bigwedge^{n}X_{\xi}\) (the wedge of the columns). At a complex embedding use the induced Hermitian norm. At \(\nu:K\hookrightarrow\overline{\mathbb{Q}}_{p}\) set \(t_{\nu,\xi}=\log\|\nu w_{\xi}\|_{p}\), the logarithm of the largest absolute value of its coordinates in an integral exterior basis, with \(|p|_{p}=p^{-1}\). Averages below give equal weight to the embeddings over the indicated base place. Define the height of the untwisted image by
A basis change \(Y\mapsto YC\) multiplies every wedge by \(\det C\). The product formula makes \(H(W)\) independent of the basis and of finite extension of \(K\) [2, §1.3].
Let \(j\) denote complex conjugation on \(K\). Suppose algebraic pairing matrices \(P_{\xi}\) satisfy
At infinity suppose \(\sigma P_{1}\) has bilinear operator norm at most \(e^{K_{\infty}}\) in the metrics of the two slots. For each \(p,\nu\) choose a twist \(\xi=\xi_{\nu}\) unramified above \(p\), equal to \(1\) outside a finite set of rational primes. Let \(L_{\nu,n}(\xi)\) bound the logarithm of the norm of the induced exterior pairing on the two integral lattices containing the columns at \(\nu j\) and \(\nu\). In integral bases one can take the logarithm of the largest \(n\)-minor in absolute value. Take the natural norm bound, equal to zero at almost all places, or other bounds with finite support. Put \(d_{\nu}(\xi)=t_{\nu,\xi}-t_{\nu,1}\) and define
The same twist occurs in both slots of each summand. Each difference of wedge norms in (8) is already independent of the basis at that place.
Proposition 5.1 (Comparison of volumes).
For every such choice, \(G(W)\leq H(W)/n+K_{\infty}\).
Proof.
At a finite place the exterior pairing gives \(\log|\nu\Delta_{\xi}|_{p}\leq L_{\nu,n}(\xi)+t_{\nu,\xi}+t_{\nu j,\xi}\). At infinity the two slots of \(\sigma\Delta_{1}\) have lengths \(\|\sigma w_{1}\|\) and \(\|j\sigma jw_{1}\|\) in the corresponding conjugate metrics. The exterior pairing has norm at most \(e^{nK_{\infty}}\), since each of the first \(n\) singular values is at most \(e^{K_{\infty}}\). This bounds the absolute determinant by the product of the two lengths times \(e^{nK_{\infty}}\). Substitute \(\Delta_{\xi}=\beta_{\xi}^{n}\Delta_{1}\) in the finite inequality and sum. The product formula for \(\Delta_{1}\) replaces \(-\sum_{p}\operatorname{av}_{\nu}\log|\nu\Delta_{1}|_{p}\) by \(\operatorname{av}_{\sigma}\log|\sigma\Delta_{1}|\). The permutations \(\sigma\mapsto j\sigma j\) and \(\nu\mapsto\nu j\) preserve the respective averages. This gives (7) on the right. ∎
For example, an integral change of columns at \(\nu\) of determinant absolute value \(\geq e^{-b_{p}}\) which makes \(X_{1}\) integral gives \(t_{\nu,1}\leq b_{p}\). Thus upper bounds for short columns and their denominators give an upper bound for \(H(W)\). Proposition 5.1 itself only uses the selected twists and the relative minors in (8).
If \(H(W)/n\leq h-mr_{x}+E_{U}\) and \(G(W)\geq h-E_{L}\), the proposition gives
Both estimates must hold on the selected subspace. The comparison is valid at every positive rank.
The finite-place sum for the theta columns
Write \(c(Y)=\max_{\sigma}\log\|\sigma w_{1}\|^{2}\). On one list of theta columns, with common clearing cost \(\delta_{0}\), the supplement obtains
The contribution from the finite places is
The first term is the logarithm of the largest \(n\)-minor of the terminal trace pairing on the saturated lattices in the span of all marked columns, after clearing the class metric by its stabilizer integer. These lattices are fixed before selecting the list. The index \(i\) runs over the main rank-one torus comparisons. The number \(e_{i,\nu}\) is minus the normalized valuation of the pairing of the two integral tests projected onto that torus line. At primes \(p\) splitting in \(\mathbb{Q}(\sqrt{-d})\) and prime to \(2qdM\) (with \(M\) the product of the two old level primes), the torus norm comparison allows \(e_{i,\nu}=0\). The supplement specifies the pairings, twists and lattices and accounts for their normalizations. One may keep the signs of both terms.
Subtracting (11) from (10) gives \(mr_{x}\leq\mathcal{R}_{n}/n+o(F)\). This leaves the following precise arithmetic problem. For each sufficiently small fixed \(\alpha>0\), choose a list, twists and tests at each scale, fixed for every endpoint \(T\), so that for the admissible primes required in Theorem 1.1,
All data in a summand are taken at the displayed \(x\). A pointwise upper bound \(\mathcal{R}_{n_{x}}\leq C_{d,\alpha}n_{x}F\) suffices by (6). The signed sum in (A) allows cancellation across places and scales. For fixed twists and tests, \(\mathcal{R}_{n}/n\) decreases weakly with \(n\), since its minor term averages the \(n\) largest logarithmic elementary divisors. We can select \(n\) independent columns from translates of total source dimension \(O(n)\), giving \(\delta_{0}=o(nfaB^{3})\). At an eligible odd prime \(p\), the relevant strict Tate classes killed by \(p^{\ell}\) (\(\ell\geq 1\)) can be identified with equivariant homomorphisms from the class group of an explicit real abelian field with \(p\) inverted. A bound for that contribution together with the other non-ordinary terms and the terminal pairing at the strength of (A) is, however, outside the scope of this note.
Corollary 5.2 (Arithmetic sufficient condition).
If the signed finite-place estimate (A) holds for each sufficiently small fixed \(\alpha>0\) and all admissible \(d\), then the Riemann Hypothesis holds. The same implication holds with the sets of admissible primes allowed in Theorem 1.1, taking \(20\alpha\leq\epsilon\).
AI Use Acknowledgment
This work, including the writing, was performed using ChatGPT Astra 6.2 Max. The author takes full responsibility for the accuracy of all results presented here.
Bibliography
- [1] L. Alpöge (with Claude), Announcement of a proof of the Riemann hypothesis and Dirichlet GRH, with accompanying Lean formalization, 20 November 2026, 4 pp. https://alpo.ge/remark.pdf
- [2] E. Bombieri and W. Gubler, Heights in Diophantine Geometry, Cambridge University Press, 2006, §1.3. .
- [3] D. R. Heath-Brown, A mean value estimate for real character sums, Acta Arith. 72 (1995), 235–275, Corollary 2. https://doi.org/10.4064/aa-72-3-235-275.
- [4] H. L. Montgomery and R. C. Vaughan, Multiplicative Number Theory I. Classical Theory, Cambridge Studies in Advanced Mathematics 97, Cambridge University Press, 2007. https://doi.org/10.1017/CBO9780511618314.
- [5] M. O. Rubinstein, An outline of the shortened proof of the Riemann Hypothesis, expository manuscript, version 1.5.7, 29 November 2026, 49 pp. https://math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/rh-outline.pdf
- [6] L. Sernau, with colleagues at Anthropic and Claude, GRH for Dirichlet \(L\)-functions, in Lean 4, GitHub research artifact, 2026, https://github.com/lsernau/grh-lean/commit/72fead102f663d5c7a407964a13dc0cf9d977207 revision 72fead1.
