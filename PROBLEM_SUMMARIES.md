# Plain-Language Summaries of the 376 Problem Families in openai/math

One entry per problem family, in catalog order. Each gives the field, the problem in a sentence, and what the result solves, in plain terms. Source: the `overview.tex` catalog. The repo holds OpenAI's math research collection: 376 families. Catalog numbers run 001-381; retired numbers are absent.

## Number theory

### 001 — Milne's rationality conjecture
- **Field:** Number theory
- **Problem:** For abelian varieties (the higher-dimensional cousins of elliptic curves, which carry both geometry and a group law) defined over the algebraic numbers with good reduction, Milne conjectured a precise rationality property: Hodge classes, the cohomology classes the Hodge conjecture expects to come from algebraic subvarieties, must pair with complementary divisor classes to give rational numbers, no matter which cohomology theory you compute in.
- **What it solves:** It proves Milne's rationality conjecture: those pairings are indeed rational, independently of the cohomology theory. Combined with entry 032, every specialized Hodge class is represented by one single rational algebraic cycle at the same time in all prime-to-p and crystalline realizations, for every residue characteristic p. In plain terms, one geometric object accounts for the Hodge class in all these arithmetic lenses simultaneously.

### 002 — Full Birch and Swinnerton-Dyer formula in Selmer corank zero and one
- **Field:** Number theory
- **Problem:** The Birch and Swinnerton-Dyer (BSD) conjecture predicts the exact leading coefficient of the L-function of an elliptic curve, a power series built from the curve's point counts modulo primes, in terms of arithmetic data of the curve. The full formula, including the claim that the Tate-Shafarevich group (which measures local solutions that fail to glue into global rational points) is finite, was open for most curves.
- **What it solves:** It proves the full BSD leading-term formula for every elliptic curve over the rationals whose full q-power Selmer group, a linear-algebra object built from the curve's rational and local data, has corank zero or one for some prime q. Finiteness of the Tate-Shafarevich group is included. Together with entry 006 this gives full BSD for a density-one set of quadratic twists, the natural variant curves, of every elliptic curve over the rationals.

### 003 — The quasi-Riemann hypothesis
- **Field:** Number theory
- **Problem:** L-functions are infinite series, built from arithmetic data, whose zeros control how primes are distributed. The Riemann hypothesis says the zeros of the zeta function and its relatives all sit on the line Re s = 1/2. A far weaker "quasi" version, asking only that no zeros exist somewhere in a fixed half-plane Re s > 1 minus epsilon, was open for general Dirichlet L-functions.
- **What it solves:** It proves every Dirichlet L-function, including the zeta function, has no zeros with real part greater than 7/8, resolving the quasi-Riemann hypothesis. The same zero-free half-plane also holds for every finite-order Hecke L-function over the field of rational numbers adjoined with the square root of -3. A companion paper gives a second, different proof of a weaker zero-free region, real part greater than 11/12.

### 004 — Hilbert's tenth problem over the rationals
- **Field:** Number theory
- **Problem:** Hilbert's tenth problem asks for an algorithm that decides whether a polynomial equation with integer coefficients, in any number of variables, has a solution. The integer version was answered negatively decades ago, but the version where solutions must be rational numbers stayed open.
- **What it solves:** It proves no such algorithm exists over the rationals, resolving Hilbert's tenth problem over the rationals with a definite no. So there is no mechanical procedure that can always tell whether a given polynomial system has a rational solution.

### 005 — Irrationality of Catalan's constant
- **Field:** Number theory
- **Problem:** Catalan's constant is the infinite alternating sum 1 - 1/9 + 1/25 - 1/49 + ..., an object that appears throughout combinatorics and number theory. Nobody could prove it is not a fraction.
- **What it solves:** It proves Catalan's constant is irrational, so it cannot be written as a ratio of integers. This settles a long-standing basic question about one of the most familiar named constants in mathematics.

### 006 — Goldfeld's conjecture
- **Field:** Number theory
- **Problem:** Take an elliptic curve over the rationals and form its quadratic twists, a large family of closely related curves. The analytic rank is the order in which the L-function vanishes at its central point. Goldfeld conjectured that, ordered by the size of the twist parameter, exactly half of the twists have analytic rank zero and half have analytic rank one.
- **What it solves:** It proves Goldfeld's conjecture for quadratic twists of every elliptic curve over the rationals: ranks zero and one each occur with density one half, and the average analytic rank tends to one half. Both counts order the signed squarefree twist parameters by absolute value. Combined with entry 002 this yields the full BSD formula for almost all twists of every such curve.

### 007 — Two-point Chowla and the corrected binary Elliott conjecture
- **Field:** Number theory
- **Problem:** The Liouville function records the parity of the number of prime factors of an integer. Chowla's conjecture says this parity is essentially random: correlations like the sum over n of the product of Liouville(n) and Liouville(n+h) should be small. Even the two-point case was open.
- **What it solves:** It proves the ordinary two-point Chowla conjecture, with an explicit saving of O(X/(log X)^c) for Liouville correlation sums along any fixed pair of nonproportional linear forms, for an absolute constant c > 0. More generally it proves the corrected binary Elliott conjecture for complex multiplicative functions bounded by one, provided one factor does not mimic any fixed Dirichlet character times n^{it} for |t| up to X. In plain terms, bounded multiplicative functions that are not secretly character-like have vanishing two-point correlations.

### 008 — The Deligne-Drinfeld conjecture
- **Field:** Number theory
- **Problem:** The Grothendieck-Teichmuller Lie algebra is a large algebraic object governing symmetries of braid groups and deformation problems in arithmetic geometry. Deligne and Drinfeld conjectured its shape: with the natural Ihara bracket, it should be freely generated by one element in each odd weight 3, 5, 7, and so on.
- **What it solves:** It proves the rational Grothendieck-Teichmuller Lie algebra, with the Ihara bracket, is freely generated by one element in each odd weight at least three. This resolves the Deligne-Drinfeld conjecture and pins down the algebra's structure completely.

### 009 — Bogomolov-Pop and Milnor K-theoretic reconstruction
- **Field:** Number theory
- **Problem:** In the anabelian spirit, one asks whether a field can be rebuilt from algebraic invariants attached to it, such as its Milnor K-groups (algebraic objects built from the field's multiplicative structure) or its Galois group (the symmetry group of its polynomial equations). Bogomolov and Pop proposed reconstructions of function fields, the fields of rational functions on algebraic varieties, from mod-l K-theory data.
- **What it solves:** It reconstructs function fields of transcendence degree at least two over algebraically closed constant fields from the mod-l Milnor K-groups K_1 and K_2 and their product pairing. When l differs from the characteristic these data recover the perfect closure and the constants; in equal characteristic they recover the original field and its base. It also proves the Bogomolov-Pop reconstruction from abelian-by-central pro-l Galois data away from the characteristic.

### 010 — Fontaine-Mazur modularity at the prime 2
- **Field:** Number theory
- **Problem:** The Fontaine-Mazur conjecture predicts which symmetry groups of polynomial equations (p-adic Galois representations) come from automorphic objects like modular forms. The case p = 2 was the stubborn remaining one, because 2-adic Hodge theory is more delicate at the prime it names.
- **What it solves:** It proves every continuous odd absolutely irreducible two-dimensional 2-adic representation of the absolute Galois group of the rationals, unramified outside finitely many primes, occurs in a completed Hecke algebra at some odd tame level. It also proves classical modularity, up to a Tate twist, for such representations that are de Rham at 2 with distinct Hodge-Tate weights. This resolves the dyadic Fontaine-Mazur case with no restrictions on the residual representation.

### 011 — Poisson-Dirichlet law for prime factors of p-1
- **Field:** Number theory
- **Problem:** Look at p-1 for a random prime p and record the sizes of its prime factors. Ford, Konyagin and Luca conjectured that these factor sizes, properly normalized and sorted, follow the Poisson-Dirichlet law PD(1), the classic probability law describing how a unit interval splits at random points.
- **What it solves:** It proves that the normalized ordered logarithms of the prime factors of p-1, counted with multiplicity, converge jointly to the Poisson-Dirichlet law PD(1) as p ranges uniformly over primes up to x and x tends to infinity. This resolves the Ford-Konyagin-Luca conjecture. As a second result it proves that for every epsilon > 0, infinitely many integers n have more than n^{1-epsilon} solutions to Euler's totient equation phi(x) = n.

### 012 — Largest prime factors of consecutive integers are independent
- **Field:** Number theory
- **Problem:** Let P+(n) be the largest prime factor of n. Erdos and Pomerance conjectured that the logarithmic sizes of P+(n) and P+(n+1) behave like independent random variables as n ranges over the integers, a statement about a joint Dickman-type distribution.
- **What it solves:** It resolves the Erdos-Pomerance joint Dickman conjecture: the log sizes of the largest prime factors of n and n+1 are asymptotically independent in ordinary natural density. In particular the set of n with P+(n) < P+(n+1) has density exactly 1/2, so the comparison is a genuine coin flip.

### 013 — Ostmann's inverse Goldbach conjecture
- **Field:** Number theory
- **Problem:** The primes are the building blocks of addition in the sense of Goldbach-type questions. Ostmann asked the inverse question: could the primes, up to changing finitely many of them, be written as a sumset A+B, meaning every element is uniquely a + b with a in A and b in B?
- **What it solves:** It proves that no finite modification of the primes can be decomposed as a direct sum A+B where A and B are subsets of the nonnegative integers each containing at least two elements. This resolves Ostmann's inverse Goldbach conjecture: the primes are additively indecomposable.

### 014 — Restricted geometric Langlands, generic Ramanujan and Arthur parameters
- **Field:** Number theory
- **Problem:** The Langlands program predicts dictionaries between arithmetic (Galois-side) objects and analytic (automorphic) objects. Three pieces were open: the geometric Langlands equivalence in positive characteristic under restricted hypotheses, the Ramanujan conjecture (bounds on how far automorphic representations can deviate from temperedness) in function fields, and the lifting of local Arthur parameters to global ones.
- **What it solves:** It proves the restricted geometric Langlands equivalence for connected reductive groups on smooth projective connected curves over the algebraic closure of a finite field, under four stated Lie-theoretic characteristic hypotheses, and over any algebraically closed field of characteristic p > 0 when p is very good for the group and does not divide the Weyl group order. Over global function fields it proves the Ramanujan conjecture at every place for globally generic cuspidal representations of split adjoint absolutely simple exceptional groups, with no characteristic or ramification restrictions, and at unramified places more generally. Assuming the finite-level Ramanujan-Arthur decomposition, it also constructs global Arthur enhancements of the cuspidal excursion parameters that occur, recovering them by diagonal specialization on the whole Weil group including inertia.

### 015 — Equidistribution of torus packets in prime, quartic and sextic degrees
- **Field:** Number theory
- **Problem:** Families of number fields come with families of compact torus orbits, called torus packets, sitting in a fixed homogeneous space. One expects these packets to spread out uniformly (equidistribute) as the field discriminant grows, a statement with arithmetic consequences for class groups and field counts.
- **What it solves:** It proves Haar equidistribution, with no escape of mass, for complete volume-weighted torus packets arising from totally real fields: arbitrary lattices and prescribed local types in any fixed prime degree at least five, arbitrary-order Picard packets in primitive quartic fields, and maximal-order ideal-class packets in primitive sextic fields. Primitive means the field has no proper intermediate field, and the relevant order or field discriminant tends to infinity.

### 016 — Zilber-Pink for abelian varieties and the Siegel threefold
- **Field:** Number theory
- **Problem:** The Zilber-Pink conjecture says that "unlikely intersections" in Shimura varieties, subvarieties containing more special points (like torsion points) than expected, are controlled by a finite list of atypical subvarieties. For subvarieties of abelian varieties it was largely open.
- **What it solves:** It proves the abelian Zilber-Pink conjecture over the algebraic numbers: every irreducible subvariety contains only finitely many maximal atypical subvarieties, relative to the smallest torsion coset containing it. It also proves the full curve case in the Siegel threefold (the moduli space of two-dimensional abelian varieties) for Hodge-generic curves defined over the algebraic numbers, with no boundary or reduction assumptions.

### 017 — The irrationality exponent of pi is 2
- **Field:** Number theory
- **Problem:** The irrationality exponent measures how closely rationals p/q can approach a number, as a power of q. Every irrational has exponent at least 2, and almost every real has exactly 2, but for pi the best known upper bound had been above 7 for decades. Equivalently, nobody could rule out absurdly good rational approximations to pi.
- **What it solves:** It proves the irrationality exponent of pi is exactly 2: for every epsilon > 0 and all sufficiently large q, every rational p/q satisfies |pi - p/q| at least q^{-2-epsilon}. So pi is approximable no better than almost every real number. The proof also settles the convergence of the Flint-Hills series, the sum over n of 1/(n^3 sin^2 n) with angles in radians, which had been open.

### 018 — Margulis-Platonov conjecture over global fields
- **Field:** Number theory
- **Problem:** Given a simply connected absolutely almost simple algebraic group G over a global field k (a number field or a function field), what are the abstract normal subgroups of the group G(k) of its k-points? Margulis and Platonov conjectured a complete description.
- **What it solves:** It proves the Margulis-Platonov conjecture over every global field, including function fields of characteristic two, the last stubborn case. Every noncentral abstract normal subgroup of G(k) is exactly the inverse image of an open normal subgroup in the finite product of the anisotropic nonarchimedean local groups. In short, all normal subgroup structure is explained by completions.

### 019 — The p-adic section conjecture
- **Field:** Number theory
- **Problem:** Grothendieck's section conjecture proposes a way to recover rational points on a curve of genus at least two from the splitting behavior of a fundamental group extension, the arithmetic etale fundamental group being a profinite analogue of the topological fundamental group that remembers arithmetic. Grothendieck also proposed a p-adic variant over p-adic fields.
- **What it solves:** It proves the p-adic section conjecture: for every smooth proper geometrically connected curve of genus at least two over a finite extension of the p-adic numbers, rational points correspond bijectively to conjugacy classes of sections of its full arithmetic etale fundamental group sequence. It also proves Grothendieck's original section conjecture over the rationals for the modular curves X_0(N) and X_1(N) of genus at least two.

### 020 — Squarefree values of quartic polynomials
- **Field:** Number theory
- **Problem:** A polynomial with integer values should be squarefree (divisible by no perfect square larger than 1) with a specific predicted density, provided no prime square divides all its values. For quadratic polynomials this was classical, but the quartic case resisted every method.
- **What it solves:** It proves the squarefree-values conjecture for irreducible integer quartics with no fixed prime-square divisor: the squarefree values on positive integers have the predicted positive density given by an Euler product. More generally it establishes the predicted density of (d-2)-power-free values for irreducible integer polynomials of degrees four through eight under the necessary local condition, which together with Browning's higher-degree theorem covers every degree d at least 4.

### 021 — A quadratic bound for Jacobsthal's function
- **Field:** Number theory
- **Problem:** Jacobsthal's function asks how long an interval of consecutive integers must be to guarantee it contains an integer coprime to a given number n. If n has k distinct prime divisors, classical bounds carried an extra logarithmic loss, and a pure quadratic bound in k was asked.
- **What it solves:** It answers the quadratic-bound question yes: every interval of Ck^2 consecutive integers contains an integer coprime to any prescribed positive integer with at most k distinct prime divisors, for an absolute constant C. The bound is uniform in the choice of primes and the interval position, and it removes the classical logarithmic loss.

### 022 — Weak inhomogeneous Duffin-Schaeffer conjecture
- **Field:** Number theory
- **Problem:** How well can a typical real number x be approximated by rationals p/q within error psi(q), allowing a fixed shift gamma? The Duffin-Schaeffer framework says divergence of the sum over q of phi(q)psi(q)/q, with phi Euler's totient, should force infinitely many such approximations for almost every x. The inhomogeneous version with a shift and unrestricted numerators was open.
- **What it solves:** It proves the weak inhomogeneous form: for every real shift gamma and every finite-valued psi, divergence of the sum of phi(q)psi(q)/q implies the distance from qx - gamma to the nearest integer is below psi(q) for infinitely many q, for almost every x. Numerators are unrestricted, and no monotonicity or Diophantine condition on gamma is needed.

### 023 — Patterson's first moment for cubic Gauss sums
- **Field:** Number theory
- **Problem:** Gauss sums are exponential sums over finite fields that encode cubic residue information. Patterson conjectured an asymptotic for the average (first moment) of cubic Gauss sums over the Eisenstein primes, the primes in the ring of integers of the field obtained by adjoining a cube root of unity, and his prediction had resisted proof because it required deep L-function input.
- **What it solves:** It proves unconditionally the all-primary-prime form of Patterson's first-moment asymptotic: the normalized cubic Gauss sums over primary Eisenstein primes of norm at most X, including both conjugate families, have an explicit positive main term of order X^{5/6}/log X. Every fixed nonzero prime-angle Fourier mode has strictly smaller order.

### 024 — An asymptotic formula for the number of totients
- **Field:** Number theory
- **Problem:** Euler's totient phi(n) counts the integers up to n that are coprime to n. Let V(x) be the number of distinct totient values at most x. Erdos and Hall asked how V behaves under scaling, for instance whether V(2x)/V(x) tends to a limit, which requires a real asymptotic formula.
- **What it solves:** It gives an asymptotic equivalent for V(x), with a positive bounded factor that depends on the fractional part of log-scale x and is determined by convergent arithmetic approximations. In particular V(cx)/V(x) tends to c for every fixed c > 0, answering the Erdos-Hall scaling question.

### 025 — Erdos's short Egyptian-fraction conjecture
- **Field:** Number theory
- **Problem:** An Egyptian fraction is a sum of distinct unit fractions like 1/2 + 1/3. Every rational a/b can be written this way, and Erdos conjectured a strong bound: O(log log b) terms always suffice, no matter how adversarial a/b is.
- **What it solves:** It proves every rational a/b with 1 <= a < b is a sum of O(log log b) distinct positive unit fractions. It also shows the worst-case minimum number of terms has exactly this order, so the conjecture is resolved and the bound is optimal.

### 026 — Positive lower density of large prime gaps
- **Field:** Number theory
- **Problem:** Let p_n be the n-th prime. Since the average gap near p_n is about log p_n, one asks whether a positive proportion of consecutive gaps are larger than C times log p_n, for each fixed C. This had been open in this uniform, positive-density form.
- **What it solves:** It proves that for every fixed C > 0, a positive proportion of consecutive prime gaps exceed C log p_n, and the statement holds throughout every sufficiently large initial segment of the primes. The proportion may depend on C. As a consequence the indices n where p_n/n increases have positive lower density, answering a question of Erdos and Prachar.

### 027 — Integral points are dense on character varieties of curves
- **Field:** Number theory
- **Problem:** The SL_r character variety of a curve parametrizes representations of the curve's fundamental group into the r-by-r determinant-one matrices. Litt asked whether the integral points, representations whose matrix entries are algebraic integers in some fixed sense, are Zariski dense, meaning they are not trapped inside any smaller algebraic subset.
- **What it solves:** It resolves the determinant-one curve case of Litt's integral-density question. For every smooth connected complex algebraic curve and every rank, integral points become Zariski dense in every component of the SL_r character variety over the full ring of integers of a suitable number field. Prescribed quasi-unipotent boundary conjugacy classes are allowed, including nonsemisimple ones.

### 028 — Gaussian moat conjecture
- **Field:** Number theory
- **Problem:** Gaussian primes are the prime elements among the complex numbers a+bi with integer coordinates a and b. The Gaussian moat problem, posed by Weinberger, asked whether one can walk to infinity from a Gaussian prime to Gaussian prime with steps of some uniformly bounded length, leaping across the moats of composite numbers.
- **What it solves:** It proves the Gaussian moat conjecture: no infinite walk through distinct Gaussian primes can have uniformly bounded steps. More strongly, for every distance bound D, the graph that joins Gaussian primes at distance at most D has all component sizes bounded by a constant depending only on D, including the primes lying on the coordinate axes. The moats eventually become uncrossable.

### 029 — Infinitude in Artin's primitive root conjecture
- **Field:** Number theory
- **Problem:** A primitive root mod p is a number whose powers run through all nonzero remainders mod p. Artin conjectured in 1927 that every integer a other than -1 and perfect squares is a primitive root for infinitely many primes p, in fact a positive proportion of them. Even the word "infinitely" was open for general a.
- **What it solves:** It proves the infinitude part of Artin's conjecture for every admissible integer base: for each a that is neither -1 nor a square, at least c_a x/(log x)^2 primes in every sufficiently large interval (x, 2x) have a as a primitive root, with c_a > 0 depending on a. A companion gives a conditional lower bound for the simultaneous primitive-root problem for prime bases.

### 030 — Modularity over imaginary quadratic fields
- **Field:** Number theory
- **Problem:** An elliptic curve is modular if its L-function matches the L-function of an automorphic form. Modularity over the rationals, the heart of the proof of Fermat's Last Theorem, was completed around 2000. Over imaginary quadratic fields, the natural next setting, modularity of every elliptic curve was open.
- **What it solves:** It proves the modularity conjecture for elliptic curves over imaginary quadratic fields: every elliptic curve over every imaginary quadratic field is modular, with matching local parameters at every place. This extends the Langlands correspondence for elliptic curves from the rationals to all imaginary quadratic fields.

### 031 — Uchida's conjecture for open Galois homomorphisms
- **Field:** Number theory
- **Problem:** Absolute Galois groups remember the arithmetic of their fields. Uchida conjectured a strong form of this: every continuous open homomorphism between Galois groups of solvably closed Galois extensions of number fields (extensions with no further solvable extensions) comes from a unique field embedding in the opposite direction, with no side conditions.
- **What it solves:** It proves Uchida's conjecture as stated, for extensions that may be infinite. No restriction on the kernel is needed and no separate compatibility with cyclotomic (roots-of-unity) data must be assumed. So the Galois-theoretic maps are exactly the arithmetic ones.

## Algebraic and complex geometry

### 032 — Rational Hodge conjecture for CM abelian varieties
- **Field:** Algebraic and complex geometry
- **Problem:** The Hodge conjecture predicts that on a smooth projective complex variety, every Hodge class, a cohomology class of the right type detected by complex analysis, comes from an algebraic subvariety. It is wide open in general, including for abelian varieties, the higher-dimensional group-like varieties built from elliptic curves.
- **What it solves:** It proves the rational Hodge conjecture for every complex CM abelian variety, in every dimension and codimension. CM means "complex multiplication," having an unusually large ring of symmetries. Through Milne's theorems this also yields the Tate conjecture for all abelian varieties over finite fields and the Hodge standard conjecture for abelian varieties in every characteristic.

### 033 — Campana's orbifold Iitaka conjecture and logarithmic subadditivity
- **Field:** Algebraic and complex geometry
- **Problem:** Iitaka's subadditivity conjecture says the Kodaira dimension of the total space of a fibration, a measure of its birational complexity built from pluricanonical differential forms, is at least the sum of the Kodaira dimensions of the general fiber and the base. Campana proposed a sharper orbifold version, and Popa proposed a logarithmic version where boundary divisors are counted and variation of the fibration enters.
- **What it solves:** It proves Campana's orbifold Iitaka subadditivity conjecture for smooth Fujiki class-C manifolds (compact complex manifolds bimeromorphic to Kahler ones) with rational simple-normal-crossing boundaries. For projective fibrations of smooth complex quasi-projective varieties with connected fibers and base log Kodaira dimension at least zero, it proves Popa's inequality: the log Kodaira dimension of the total space is at least the Kodaira dimension of the fiber plus the maximum of the base's log Kodaira dimension and the fibration's variation, where variation measures the whole geometric generic fiber.

### 034 — Log abundance and effective Iitaka fibrations
- **Field:** Algebraic and complex geometry
- **Problem:** The abundance conjecture, central to the minimal model program, says that if the canonical class (the basic curvature-type divisor of a variety) plus boundary is nef, meaning it has nonnegative intersection with every curve, then it is semiample, meaning some multiple has enough sections to define a map to projective space. Effectivity asks for a computable bound on the needed multiple. Both were open beyond low dimensions in the log Kahler setting.
- **What it solves:** Using logarithmic Iitaka subadditivity it proves log abundance in every dimension for normal compact Kahler log canonical pairs with effective rational boundary: an analytically nef Q-Cartier adjoint divisor is semiample. It also proves projective log abundance over every algebraically closed field of characteristic zero, and the effective Iitaka fibration conjecture there for smooth projective varieties of nonnegative Kodaira dimension. A further result settles the finite-rational-coefficient index conjecture for connected projective semi-log-canonical log Calabi-Yau pairs, giving a uniform index independent of the number of boundary components.

### 035 — Threefold log abundance in numerical dimension one in positive characteristic
- **Field:** Algebraic and complex geometry
- **Problem:** In the minimal model program over fields of positive characteristic, abundance (nef implies semiample) is largely unproven. For three-dimensional pairs it was open even for the mildest measurement of positivity, numerical dimension one, which quantifies how much volume the adjoint divisor's powers retain.
- **What it solves:** It proves log abundance for projective log canonical threefold pairs over algebraically closed fields of characteristic p > 3, when the effective boundary is rational and the Q-Cartier adjoint is nef of numerical dimension one: the adjoint is semiample. No terminal or Q-factorial hypothesis on the original variety is required. A companion proves abundance in numerical dimension one for terminal threefolds in positive characteristic.

### 036 — Numerical semiampleness and generalized minimal models
- **Field:** Algebraic and complex geometry
- **Problem:** Two related gaps in the minimal model program: whether nef adjoint classes with the weakest numerical form of positivity are numerically semiample (approximated by semiample classes), and whether generalized pairs, which carry an extra nef "b-data" divisor, always admit minimal models or Mori fiber spaces (the terminal outputs of the program).
- **What it solves:** It proves numerical semiampleness for nef adjoints K_X + B + M with K_X + B pseudo-effective and M a nef Q-divisor, for projective klt rational pairs in characteristic zero and for smooth compact Kahler klt snc rational pairs, using Bott-Chern cohomology in the Kahler case. Separately, it proves that projective generalized log canonical rational pairs over algebraically closed characteristic-zero fields admit minimal models when the adjoint is pseudo-effective, and Mori fiber spaces otherwise, with the nef b-data fixed.

### 037 — The sharp ordinary-double-point volume gap
- **Field:** Algebraic and complex geometry
- **Problem:** The normalized volume of a singularity is a measure of how bad the singularity is, with smaller volume meaning worse. Among klt singularities, the mild singularities allowed by the minimal model program, one expects a sharp gap at the top of the possible range, and conjecturally the ordinary double point, the simplest quadratic singularity, should sit at the maximum.
- **What it solves:** It proves the ordinary-double-point volume-gap conjecture: every singular complex algebraic klt germ of dimension n at least 2, with zero boundary, has normalized volume at most 2(n-1)^n. Equality holds precisely for an analytic ordinary double point. So the simplest singularity is exactly the largest possible, in every dimension.

### 038 — Fujita's freeness conjecture
- **Field:** Algebraic and complex geometry
- **Problem:** Given a smooth projective complex variety X of dimension n and an ample line bundle L (a positivity ingredient for building maps to projective space), Fujita asked when the adjoint bundle K_X + mL has enough global sections to be basepoint-free, meaning its sections define a genuine map everywhere. The predicted sharp threshold was m at least n+1.
- **What it solves:** It proves Fujita's freeness conjecture at its sharp bound in every dimension: for m at least n+1 the adjoint K_X + mL is globally generated. No ampleness assumption stronger than "ample" is needed, and the bound n+1 cannot be improved.

### 039 — Nagata's conjecture and maximal Seshadri constants
- **Field:** Algebraic and complex geometry
- **Problem:** How many times, counting multiplicity, can a plane curve of a fixed degree pass through many points placed in general position?
- **What it solves:** Nagata's conjecture sets a limit. A curve of degree d that passes through r general points, with r at least 10, and meets each point with multiplicity m_i must have the sum of the m_i strictly below d times the square root of r. The work proves this inequality for every such curve over the complex numbers. It also computes a related quantity, the multipoint Seshadri constant, which measures how much positivity a line bundle keeps after you blow up r general points. That constant equals the n-th root of the top self-intersection number of the bundle divided by r, for any smooth polarized projective variety of dimension n at least 2, once r is large enough. This holds at very general points over the complex numbers and over any algebraically closed field of positive characteristic.

### 040 — Bloch's conjecture for complex surfaces
- **Field:** Algebraic and complex geometry
- **Problem:** On a surface that carries no holomorphic 2-forms, are the degree-zero collections of points fully read off from an abelian variety built from the surface?
- **What it solves:** A zero-cycle is a formal integer combination of points, and degree zero means the coefficients sum to zero. The Albanese variety is an abelian variety attached to a surface, and there is a natural map from degree-zero zero-cycles to its complex points. Bloch's conjecture says that when the geometric genus of the surface is zero, this map is an isomorphism. The work proves the remaining case where the geometric genus and the irregularity are both zero. Pairing this with the classical theorem of Bloch, Kas, and Lieberman gives the full conjecture.

### 041 — Hyperkähler SYZ and projective-space bases
- **Field:** Algebraic and complex geometry
- **Problem:** On certain higher-dimensional symplectic manifolds, do natural maps to a base produce simple torus fibers, and what shapes can the base take?
- **What it solves:** It proves the strong hyperkähler SYZ conjecture. That conjecture says a line bundle whose first Chern class is nonzero, nef, and isotropic on a compact irreducible holomorphic symplectic manifold is semiample, so some power of it defines a map to a projective space. A hyperkähler manifold here means a compact Kähler manifold carrying a nowhere-degenerate holomorphic 2-form. The work also shows that a projective Lagrangian fibration whose base is a normal projective variety must have projective space as its base, in every dimension and deformation type. A Lagrangian fibration is a map whose generic fiber is a half-dimensional torus.

### 042 — Oka classification for K3 surfaces and other compact complex surfaces
- **Field:** Algebraic and complex geometry
- **Problem:** Which compact complex surfaces are Oka, meaning holomorphic maps into them are as flexible as topology allows?
- **What it solves:** An Oka manifold is one where every continuous map from a Stein space can be deformed through continuous maps into a genuine holomorphic map. It is a strong flexibility property. The work proves every complex K3 surface is Oka, including the surfaces that are not projective. It also gives a classification among minimal compact complex surfaces. Every such surface of Kodaira dimension zero is Oka, and a surface of class VII is Oka exactly when it is a Hopf surface or an Enoki surface.

### 043 — P=W for fixed-determinant moduli spaces
- **Field:** Algebraic and complex geometry
- **Problem:** Are two natural ways of filtering the cohomology of Higgs moduli spaces and character varieties actually the same?
- **What it solves:** The P=W conjecture says a perverse filtration, coming from a map to an integrable system, matches a weight filtration from Hodge theory once you shift the index. The work proves that the k-th perverse piece equals the 2k and 2k+1 weight pieces on the full rational cohomology of the fixed-determinant, trace-free Higgs moduli space and its character variety. It handles composite ranks over smooth projective curves of genus at least two in the coprime setting, and it covers variant cohomology. Combined with the known theorems for prime rank, this settles the fixed-determinant P=W conjecture in every coprime rank.

### 044 — The equivariant cohomological Hikita conjecture for quivers
- **Field:** Algebraic and complex geometry
- **Problem:** Does the cohomology of a Nakajima variety match the algebra of functions on a related Coulomb branch in a precise symmetry-respecting sense?
- **What it solves:** A quiver is a directed graph, and a quiver gauge theory built from it produces two geometric objects: a Nakajima variety and a Coulomb branch. The Hikita conjecture predicts that the cohomology of the Nakajima variety is the coordinate ring of a fixed-locus piece of the Coulomb branch. The work proves this correspondence using cohomology that remembers the group action, called equivariant cohomology, for every finite quiver, including graphs with loops and multiple arrows, for any dimension and framing vectors, and with a commuting flavor torus. Under stability and freeness conditions, the equivariant cohomology of the Nakajima variety is exactly the coordinate ring of the scheme-theoretic cocharacter-fixed locus of the flavor-deformed Coulomb branch.

### 046 — Counterexamples to Shafarevich holomorphic convexity
- **Field:** Algebraic and complex geometry
- **Problem:** Is the universal cover of a smooth projective variety always holomorphically convex, a mild finiteness property?
- **What it solves:** A space is holomorphically convex when its holomorphic functions separate points well enough to produce a well-behaved reduced space. Shafarevich conjectured the universal cover of a smooth projective variety has this property. The work builds a smooth projective complex fourfold with a large fundamental group whose universal cover contains no positive-dimensional compact analytic subset, yet is neither Stein nor holomorphically convex. A separate smooth projective surface already rules out the unrestricted version of the conjecture in dimension two.

### 047 — Complex counterexamples to cancellation and affine fibrations
- **Field:** Algebraic and complex geometry
- **Problem:** If a space times a line is affine space, must the space itself be affine space? And is every map whose fibers are affine spaces a locally trivial bundle?
- **What it solves:** The cancellation problem asks whether the product of a space X with the affine line being affine space forces X to be affine space. The work builds a complex affine fourfold X that is not affine 4-space, yet whose product with the line is affine 5-space, so cancellation fails in dimension four over the complex numbers. It also disproves the Dolgachev-Weisfeiler affine-fibration conjecture. It gives smooth surjective maps from X to a line, and from affine 5-space to a plane, whose fibers over every residue field are affine 3-space but which are not locally trivial in the Zariski topology.

### 048 — A characteristic-zero counterexample to Lipman-Zariski
- **Field:** Algebraic and complex geometry
- **Problem:** If the sheaf of derivations on a space is free and well behaved, must the space be smooth?
- **What it solves:** The tangent sheaf of a space is the sheaf of derivations, the algebraic vector fields on it. The Lipman-Zariski conjecture asks whether a space whose tangent sheaf is locally free is necessarily smooth. The work builds a singular normal affine complex surface whose rank-two tangent sheaf is free. That disproves the characteristic-zero form of the conjecture.

### 049 — A stable-coordinate counterexample in four variables
- **Field:** Algebraic and complex geometry
- **Problem:** If a polynomial becomes a coordinate after you adjoin one more variable, was it already a coordinate?
- **What it solves:** A polynomial is a coordinate when you can extend it to a full polynomial coordinate system, equivalently when a polynomial change of variables carries it to one of the plain variables. The Stable Coordinate conjecture asked whether a polynomial that becomes a coordinate after adding a single variable must have been a coordinate already. The work builds a polynomial in four complex variables that is not a coordinate but becomes one after adjoining one variable, disproving the conjecture in four variables. Each of its fibers is affine 3-space, yet no embedding of the fiber is rectifiable, meaning no polynomial change of variables straightens it. That also disproves the Abhyankar-Sathaye conjecture even in the case where every fiber is an affine space.

### 050 — A counterexample to Griffiths' positivity conjecture
- **Field:** Algebraic and complex geometry
- **Problem:** On an ample vector bundle, can you always find a metric whose curvature is positive in Griffiths' sense?
- **What it solves:** Griffiths' positivity conjecture proposed that every ample vector bundle carries a smooth Hermitian metric whose curvature is strictly positive in the sense Griffiths defined. Ampleness is an algebraic positivity condition on the bundle. The work builds ample rank-two bundles on the quadric surface, the product of two projective lines, that carry no smooth metric of strictly Griffiths-positive curvature. So the conjecture fails already on this simplest surface.

### 051 — Kobayashi's canonical-ampleness conjecture
- **Field:** Algebraic and complex geometry
- **Problem:** If a compact space admits no nonconstant holomorphic curve from the complex plane, is its canonical bundle ample?
- **What it solves:** An entire curve is a holomorphic map from the whole complex line into the space. Kobayashi conjectured that a compact complex manifold carrying no nonconstant entire curve has an ample canonical bundle, which means the top exterior power of its cotangent directions is positive in a strong sense and the space is projective. The work proves this for compact connected Kähler manifolds of positive dimension. Any such manifold with no nonconstant entire curve has ample canonical bundle, hence is projective.

### 052 — Tangent-bundle splittings and universal covers
- **Field:** Algebraic and complex geometry
- **Problem:** If the tangent directions of a compact space split into two integrable pieces, does the covering space split as a product?
- **What it solves:** A subbundle of the tangent bundle is integrable when its vector fields close under the Lie bracket, so it traces out a foliation. Beauville's splitting conjecture says that a splitting of the tangent bundle into two integrable holomorphic subbundles should come from a product structure on the universal cover. The work proves the two-summand case for compact Kähler manifolds. On smooth rationally connected projective manifolds, meaning manifolds where any two points are joined by rational curves, it shows both summands are automatically integrable. That establishes Horing's conjecture and the matching product decomposition.

### 053 — A counterexample to Pixton's original completeness conjecture
- **Field:** Algebraic and complex geometry
- **Problem:** Does Pixton's list of relations capture every relation among tautological classes on moduli spaces of curves?
- **What it solves:** The moduli space of stable pointed curves parametrizes curves with marked points. It carries geometrically natural cohomology and Chow classes called tautological classes. Pixton proposed a broad family of relations among these classes and conjectured the family generates all of them. The work finds a tautological relation on such a moduli space that vanishes in the rational Chow ring, and therefore in rational cohomology, but that lies outside Pixton's original span. This disproves both the Chow and the rational-cohomological versions of his original completeness conjecture.

### 054 — Counterexamples to Kuznetsov's rationality conjecture
- **Field:** Algebraic and complex geometry
- **Problem:** Does a cubic fourfold with an associated K3 category have to be rational?
- **What it solves:** A cubic fourfold is the zero locus of one cubic equation in complex projective 5-space. It is rational when it is birational to projective 4-space. Kuznetsov attached a derived-category piece, the K3 category, to each cubic fourfold and proposed that rationality is equivalent to a certain integral Hodge-theoretic condition, called an associated K3. The work shows that for every sufficiently large admissible Hassett discriminant, a very general smooth cubic fourfold is irrational even though it has both an untwisted geometric K3 category and an integral Hodge-theoretic K3 association. This disproves the conjecture and shows the associated-K3 condition is not sufficient for rationality. The threshold on the discriminant is ineffective, so it is proved to exist but not computed.

### 055 — Toda's Gepner conjecture and large-volume stability
- **Field:** Algebraic and complex geometry
- **Problem:** Do certain Calabi-Yau spaces carry a special stability condition that matches a prediction from physics?
- **What it solves:** A Bridgeland stability condition is a structure on a derived category that says which objects are stable, and these conditions form a geometric space. Toda's Gepner conjecture predicts a stability condition on the quintic threefold with a specific phase shift of 2/5, matching a special point from mirror symmetry. The work proves this for every smooth quintic threefold by constructing a numerical version of such a stability condition. It also constructs numerical Bridgeland stability conditions at every sufficiently large volume on all smooth projective complex threefolds with trivial canonical bundle. These conditions use the exact central charge built from the ordinary and square-root Todd class.

### 056 — Termination of fourfold minimal model programs
- **Field:** Algebraic and complex geometry
- **Problem:** Do the sequences of contractions and flips that simplify four-dimensional spaces always stop after finitely many steps?
- **What it solves:** The minimal model program rewrites a variety through a run of divisorial contractions, flips, and fiberations, and termination asks whether every such run is finite. The work proves termination of every existing generalized log canonical flip sequence on globally Weil Q-factorial compact Kähler fourfolds, with a rational boundary, fixed rational analytically nef b-data, and projective small flip diagrams with prescribed ample signs. It also proves termination of any permitted minimal model program for projective log canonical fourfolds with rational boundary in characteristic zero.

### 057 — Campana's abelianity conjecture and special varieties
- **Field:** Algebraic and complex geometry
- **Problem:** Do special spaces, which sit at the opposite extreme from hyperbolic ones, have nearly abelian fundamental groups?
- **What it solves:** Campana defined a class of special manifolds that generalize rationally connected spaces and tori, capturing the non-hyperbolic end of the classification. His abelianity conjecture says the fundamental group of a special compact Kähler manifold is virtually abelian, meaning it contains an abelian subgroup of finite index. The work proves this. Using it, the same conclusion holds for order-two root orbifolds of smooth projective fourfolds taken along one nonempty smooth connected divisor, when the pair is special in a stated differential-line sense. For smooth special complex quasi-projective varieties, it proves every finite-dimensional complex linear representation of the fundamental group has a virtually nilpotent image of class at most two.

### 058 — The Kollár-Pardon universal-cover conjecture
- **Field:** Algebraic and complex geometry
- **Problem:** What do the universal covers of normal projective varieties look like once you give them the right semialgebraic structure?
- **What it solves:** Kollár and Pardon conjectured that the semialgebraic universal covers of connected normal projective complex varieties are exactly products of three factors: a bounded symmetric domain, a complex Euclidean space, and a simply connected normal projective variety. The work proves this description. It also shows a universal cover is quasi-projective exactly when the bounded symmetric factor is absent. As a consequence, a smooth projective variety covered by complex n-space has a finite étale cover by an abelian variety.

### 059 — Counterexamples to Zariski's multiplicity conjecture
- **Field:** Algebraic and complex geometry
- **Problem:** If two hypersurface singularities look the same topologically near a point, must they have the same multiplicity?
- **What it solves:** The multiplicity of a hypersurface singularity is the order of its first nonzero term, a basic algebraic measure of how sharply the surface pinches. Zariski conjectured that multiplicity is a topological invariant, preserved when the germs are sent to each other by a homeomorphism of the surrounding space. The work builds reduced holomorphic hypersurface germs that are ambiently homeomorphic yet have different multiplicities. The examples include hypersurfaces in complex 4-space with isolated critical points, in pairs of multiplicities two and three, and four and five.

### 060 — The Global Spherical Shell conjecture
- **Field:** Algebraic and complex geometry
- **Problem:** Do certain class VII surfaces with positive second Betti number always contain a particular embedded spherical neighborhood?
- **What it solves:** A global spherical shell is a holomorphic copy of a neighborhood of the standard 3-sphere, sitting inside complex 2-space with the origin removed, whose complement in the surface is connected. The conjecture says every connected minimal compact complex surface of class VII with positive second Betti number contains such a shell. The work proves this positive-b2 case. Class VII surfaces are one of the last hard classes in the Enriques-Kodaira classification of surfaces.

### 062 — The LeBrun-Salamon conjecture and projective contact classification
- **Field:** Algebraic and complex geometry
- **Problem:** Are positive quaternionic-Kähler manifolds in high dimension forced to be symmetric spaces, and what are the projective contact manifolds?
- **What it solves:** The LeBrun-Salamon conjecture says every closed connected positive quaternionic-Kähler manifold of real dimension at least eight is a compact symmetric Wolf space, up to rescaling the metric. The work proves it. A quaternionic-Kähler manifold is a Riemannian manifold whose holonomy lies in a quaternionic unitary group, and positivity fixes the sign of its scalar curvature. The work also proves that contact Fano manifolds are homogeneous, and it classifies smooth connected complex projective contact manifolds of dimension at least three. Those with second Betti number one are adjoint varieties with their canonical contact structures, and those with second Betti number at least two have underlying manifold the projectivized cotangent bundle of a smooth projective variety.

### 063 — The generalized Mukai conjecture
- **Field:** Algebraic and complex geometry
- **Problem:** Is there a bound tying together the Picard number, the pseudoindex, and the dimension of a Fano manifold?
- **What it solves:** A Fano manifold is a smooth projective variety whose anticanonical bundle is ample. Its Picard number counts independent divisor classes, and its pseudoindex is the smallest anticanonical degree among rational curves on it. The generalized Mukai conjecture says the Picard number times one less than the pseudoindex is at most the dimension, with equality only for a product of projective spaces. The work proves this bound and the equality case for every positive-dimensional smooth complex projective Fano manifold.

### 064 — The mu-constant problem for surface singularities
- **Field:** Algebraic and complex geometry
- **Problem:** If a family of isolated surface singularities keeps its Milnor number constant, is the family topologically trivial?
- **What it solves:** The Milnor number of an isolated singularity counts the vanishing cycles in a nearby smooth fiber, so it measures the singularity's complexity. The mu-constant problem asks whether a holomorphic one-parameter family of isolated hypersurface singularities with constant Milnor number must be topologically trivial, meaning locally a product over the parameter. The work proves this for singularities in complex 3-space, which is the surface case. After shrinking the parameter disk and the representatives, the ambient homeomorphisms vary jointly continuously, fix the origin section, and preserve the defining functions.

### 065 — Virasoro constraints for complete intersections and projective bundles
- **Field:** Algebraic and complex geometry
- **Problem:** Do the Virasoro constraints, an infinite system of equations, hold for the curve-counting theory of complete intersections?
- **What it solves:** Gromov-Witten invariants count curves in a space, and their generating functions are predicted to obey an infinite family of symmetries called the Virasoro constraints. The work proves the full ordinary unreduced descendant Virasoro conjecture for smooth complete intersections in complex projective space, in every genus and curve class, with arbitrary cohomology insertions. It also shows the constraints pass from any smooth projective complex base that satisfies them to the projectivization of every algebraic vector bundle of rank at least two, and therefore to towers of projective bundles.

### 066 — Bounded klt complements for Fano contractions
- **Field:** Algebraic and complex geometry
- **Problem:** Do Fano-type fibrations admit well-controlled complement divisors with coefficients from a bounded set?
- **What it solves:** A complement is an effective divisor you add to the boundary of a pair so the resulting pair has only mild singularities, called klt, and the anticanonical-type divisor becomes well behaved near the fibers. Shokurov's bounded-complement conjecture predicted such complements with coefficients drawn from a fixed finite set of rationals. The work proves the finite-rational-coefficient form of this conjecture for epsilon-lc complex Fano-type pairs whose antilog-canonical divisor is nef. For epsilon-lc Fano contractions over any algebraically closed field of characteristic zero, it produces klt complements near every base point, with an index bounded only by the dimension and the constant epsilon.

### 067 — The Campana-Peternell conjecture in dimension six
- **Field:** Algebraic and complex geometry
- **Problem:** Is a Fano manifold whose tangent bundle is nef always a homogeneous space?
- **What it solves:** A vector bundle is nef when its restriction to every curve has nonnegative degree, a weak form of positivity. The Campana-Peternell conjecture says every Fano manifold with nef tangent bundle is rational homogeneous, meaning it is a quotient of an algebraic group by a parabolic subgroup. The work proves this conjecture in complex dimension six, for every smooth connected complex projective Fano sixfold with nef tangent bundle.

### 068 — Anticanonical nonvanishing under smooth semipositivity
- **Field:** Algebraic and complex geometry
- **Problem:** If the anticanonical bundle carries a smooth metric of nonnegative curvature, does some positive power have a nonzero section?
- **What it solves:** The anticanonical bundle is the dual of the canonical bundle of a variety. For a smooth connected complex projective variety, if the anticanonical bundle admits a smooth Hermitian metric with nonnegative curvature, the work proves some positive multiple of it has a nonzero global section. The result holds in every dimension, so smooth semipositivity of curvature forces a nonzero section of a positive anticanonical power.

### 069 — Quantum geometric Langlands at irrational level
- **Field:** Algebraic and complex geometry
- **Problem:** Is there a duality equivalence between categories of D-modules on a curve for a group and its Langlands dual, at irrational levels?
- **What it solves:** The quantum geometric Langlands correspondence predicts an equivalence between categories of twisted D-modules on the moduli stack of bundles for a group and for its Langlands dual group, at a shifted level parameter. A D-module is a system of linear differential equations treated as a geometric object. The work proves the unramified de Rham form of this equivalence for every connected simple complex algebraic group, on every smooth projective connected complex curve, at every irrational shifted level. It identifies the full derived categories of twisted D-modules and keeps all global forms and connected components.

## Real and complex analysis

### 071 — Koebe's circle-domain conjecture and circle-domain rigidity
- **Field:** Real and complex analysis
- **Problem:** Can every planar domain be reshaped by a conformal map into one whose complementary pieces are round disks or points?
- **What it solves:** A circle domain is a domain in the Riemann sphere whose complementary components are round disks or single points. Koebe's circle-domain conjecture asked whether every domain is conformally equivalent to a circle domain. The work resolves the existence part in the affirmative. It also proves that a circle domain whose boundary is conformally removable is rigid, meaning every conformal equivalence from it to another circle domain is a Möbius transformation. A boundary is conformally removable when it does not change which conformal maps can exist. This establishes one direction of the He-Schramm conjecture.

### 072 — Brennan's conjecture and a counterexample to Kraetzer's prediction
- **Field:** Real and complex analysis
- **Problem:** How integrable is the derivative of a conformal map from a simply connected domain onto the disk?
- **What it solves:** Brennan's conjecture concerns a conformal bijection from a simply connected plane domain onto the unit disk. It says the area integral of the derivative raised to a power s is finite for every s strictly between 4/3 and 4. The work proves this. It also gives the sharp universal integral-means identity for the relevant quantity, which equals the absolute value of the exponent minus 1 for exponents at most -2. A strict bound of 1/4 for bounded univalent functions at exponent -1 disproves Kraetzer's prediction at that parameter.

### 073 — The Falconer distance conjecture
- **Field:** Real and complex analysis
- **Problem:** If a set is large enough in the fractal-dimension sense, does the collection of distances between its pairs of points fill out a set of positive length?
- **What it solves:** Take a compact set in real d-space and look at all Euclidean distances between pairs of its points. The Falconer distance conjecture says that if the set has Hausdorff dimension greater than d/2, this collection of distances has positive Lebesgue measure, so it contains a nonzero range of lengths. The work resolves the conjecture in every dimension at least two.

### 074 — Kakeya in three and four dimensions
- **Field:** Real and complex analysis
- **Problem:** How small can a set be if it contains a unit line segment in every direction, and does a maximal inequality hold for the thin tubes around those segments?
- **What it solves:** A Kakeya set is one that contains a unit line segment pointing in every direction. The work proves the Kakeya maximal conjecture in three dimensions. It shows the maximal operator that averages a function over radius-delta tubes maps L^3 of 3-space to L^3 of the direction sphere, with operator norm growing slower than any fixed negative power of delta. It also proves the Hausdorff-dimension form of the conjecture in four dimensions, namely that every 4-dimensional Kakeya set has Hausdorff dimension four.

### 075 — The L log L Fourier-convergence conjecture
- **Field:** Real and complex analysis
- **Problem:** Does the Fourier series of a function converge almost everywhere when the function is only slightly more integrable than an L^1 function?
- **What it solves:** The space L log L on the circle is a borderline class sitting just above L^1, made of functions whose size times a logarithm is still integrable. Carleson and Hunt proved almost-everywhere convergence of Fourier partial sums for L^p when p is greater than 1, and the natural endpoint question was whether L log L suffices. The work proves that the ordinary symmetric Fourier partial sums of every complex-valued function in L log L converge almost everywhere along the full sequence of partial sums.

### 076 — Ultraflat real Littlewood polynomials
- **Field:** Real and complex analysis
- **Problem:** Can you build polynomials with all coefficients equal to plus or minus 1 whose size on the unit circle is as flat and as small as possible everywhere at once?
- **What it solves:** A Littlewood polynomial is one whose every coefficient is plus or minus 1. The work constructs such polynomials of length N, meaning N consecutive coefficients of plus or minus 1, whose modulus stays close to the square root of N uniformly across the entire unit circle, including at the two real endpoints, for every sufficiently large N. This makes real Littlewood polynomials ultraflat. The binary merit factors of these polynomials, a measure of how far the largest peak rises above the average size, tend to infinity. That disproves Turyn's conjecture that these merit factors stay bounded.

### 077 — Fourier extension for surfaces that curve in every direction
- **Field:** Real and complex analysis
- **Problem:** The Fourier restriction conjecture asks how far estimates for waves built from data on a curved surface extend. It predicts exact bounds for the "extension operator," which takes a function living on a surface and produces a wave filling the surrounding space.
- **What it solves:** The work proves the diagonal form of this conjecture for every compact, smooth, positively curved surface in three dimensions, including surfaces with boundaries. Positive curvature means the surface bends away in every direction, the way a sphere does rather than a cylinder. The extension operator is bounded from L^p on the surface to L^p in space for every p > 3, which is the full expected range.

### 078 — The Bochner-Riesz conjecture in three dimensions
- **Field:** Real and complex analysis
- **Problem:** Ordinary ways of summing a multi-dimensional Fourier integral can diverge, so analysts soften the summing window. The Bochner-Riesz conjecture specifies exactly how much softening is needed for the sums to behave well in every L^p norm.
- **What it solves:** The work resolves the three-dimensional conjecture in its strict range. It proves the Bochner-Riesz averaging operators of order delta are bounded on L^p in three dimensions whenever delta exceeds the threshold max(3 times |1/p - 1/2| minus 1/2, 0). This covers every p from 1 to infinity, including p = 1 and p = infinity.

### 079 — Local smoothing for the wave equation
- **Field:** Real and complex analysis
- **Problem:** Sogge's local smoothing conjecture asks whether a sound wave, when observed over a finite time and a bounded region, looks slightly smoother than the roughness of its starting data suggests.
- **What it solves:** The work proves the conjecture in every spatial dimension n at least 2, with only an arbitrarily small loss above the sharp smoothness threshold. Several famous conjectures then follow from it. These include the Bochner-Riesz conjecture, Fourier restriction estimates for the sphere, paraboloid, and cone throughout the interior of the conjectured range, local smoothing for the Schrödinger equation, and the Kakeya and Nikodym maximal conjectures. In particular, every Euclidean Kakeya set (a set containing a unit segment in every direction) has full Hausdorff dimension.

### 080 — The sharp smoothness threshold in Carleson's Schrödinger problem
- **Field:** Real and complex analysis
- **Problem:** Carleson-type questions ask when a wave reconstruction recovers its starting picture point by point. For the Schrödinger equation, which governs quantum wave motion, the open question was how rough the starting data can be while the solution still returns to it almost everywhere as time tends to zero.
- **What it solves:** The work proves convergence almost everywhere for every starting function in the Sobolev space H^(n/(2(n+1))) in every dimension n at least 2. Sobolev spaces measure smoothness in an average sense, and n/(2(n+1)) is the sharp threshold, so the equality case is attained rather than merely approached. In the plane this is the endpoint space H^(1/3).

### 081 — When a bounded singular integral forces a measure to be geometrically flat
- **Field:** Real and complex analysis
- **Problem:** The David-Semmes problem asks whether boundedness of the Riesz transform, a model singular integral, forces a measure to be rectifiable, meaning concentrated on countably many smooth n-dimensional surfaces. The case where the measure fills the whole ambient space was settled; the "higher codimension" case, where the measure lives on an n-dimensional set inside a fatter ambient space, remained open.
- **What it solves:** For ambient dimension d at least 4 and set dimension n between 2 and d minus 2, the work shows that a measure with regular mass growth (an n-Ahlfors-David regular Radon measure, so each ball gets mass comparable to its radius to the n) is uniformly n-rectifiable whenever its n-dimensional Riesz transform is uniformly bounded in L^2 across all positive hard truncations. The rectifiability bounds depend only on dimension, the regularity constant, and the operator bounds.

### 082 — Convergence and variation bounds for the triangular Hilbert transform
- **Field:** Real and complex analysis
- **Problem:** The triangular Hilbert transform feeds two functions on the plane into a single integral that samples them along the edges of a triangle. A basic open question was whether its truncated versions converge when you vary the truncation, which is controlled by maximal and variational estimates.
- **What it solves:** The work proves maximal and annular r-variation bounds, for every r greater than 2, mapping two inputs in L^3 of the plane to an output in L^(3/2). The maximal estimate controls both hard truncation endpoints and gives convergence both almost everywhere and in norm. Pairing this with a separate third-input result settles the triangular Hilbert transform estimate at the symmetric L^3 by L^3 by L^3 point.

### 083 — Stein's conjecture on Hilbert transforms with turning directions
- **Field:** Real and complex analysis
- **Problem:** Stein asked whether the planar Hilbert transform, taken along a direction that varies from point to point, remains uniformly bounded in L^2. Here the direction field is Lipschitz, meaning it turns at a bounded rate.
- **What it solves:** The work proves a uniform strong L^2 bound whenever the integration length is at most an absolute multiple of the reciprocal of the field's Lipschitz constant. The estimate is uniform over inner truncations, which yields an L^2-bounded principal value operator. This establishes Stein's weak-type conjecture at this short scale.

### 084 — Large sets that avoid every copy of a geometric progression
- **Field:** Real and complex analysis
- **Problem:** The Erdős similarity conjecture predicts that no infinite sequence going to zero can be forced into every set of positive size, in the sense that for any sequence there is a positive-measure set containing no translated and rescaled copy of it. The case of the geometric sequence 1, q, q^2, and onward was open.
- **What it solves:** For every fixed ratio q between 0 and 1, the work builds compact subsets of the interval [0,1] whose measure can be made arbitrarily close to 1 while containing no translated and nontrivially dilated copy of the sequence, with dilations of either sign allowed. This resolves the geometric-progression case of the conjecture for every ratio.

### 085 — An integrable-gradient bound for the centered disk maximal function
- **Field:** Real and complex analysis
- **Problem:** The Hajłasz-Onninen problem asks whether taking a maximal function preserves Sobolev smoothness at the integrable-gradient endpoint. The maximal function of f records, at each point, the largest average of f over disks centered there, and the question is whether its gradient stays as integrable as the gradient of f.
- **What it solves:** The work resolves the planar centered-disk case. For every real-valued function f whose gradient is integrable (f in W^(1,1) of the plane), the centered disk maximal function Mf also belongs locally to W^(1,1), has a globally integrable weak gradient, and satisfies the bound: the L^1 norm of the gradient of Mf is at most an absolute constant times the L^1 norm of the gradient of f.

### 086 — An L^3 bound for the trilinear Hilbert transform
- **Field:** Real and complex analysis
- **Problem:** The trilinear Hilbert transform takes three functions and averages them along a shared parameter, each sampled at a shifted point. The standard conjecture predicts boundedness for a full range of input and output exponents, and the endpoint at equal L^3 inputs was open for the classical slope choice.
- **What it solves:** The work proves that the principal-value trilinear Hilbert transform with shifts x minus t, x minus 2t, and x minus 3t is bounded from triples of L^3 functions to L^1. This resolves the L^3 exponent case of the standard conjecture for slopes 1, 2, 3.

## Convex and metric geometry

### 087 — The Mahler volume-product conjectures, with equality cases, plus a symplectic width result
- **Field:** Convex and metric geometry
- **Problem:** The volume product of a convex body measures how far it is from an ellipsoid: it multiplies the body's volume by the volume of its polar body, the set of vectors having dot product at most 1 with every point of the body. The Mahler conjectures predict which shapes minimize this product: Hanner polytopes among symmetric bodies, and the simplex among all bodies.
- **What it solves:** The work resolves both the symmetric and nonsymmetric geometric Mahler conjectures in every dimension, names the minimizers, and classifies every equality case. The matching sharp functional Mahler inequalities also hold. A related symplectic statement follows: for n at least 2, every symmetric polar product K times K-circle in dimension 2n has Gromov width 4, meaning the largest symplectic ball it contains has that fixed size.

### 088 — Petty's projection conjecture proved, and a candidate for its opposite refuted
- **Field:** Convex and metric geometry
- **Problem:** The projection body of a convex shape records the areas of its shadows in every direction. Petty conjectured that, at fixed body volume, ellipsoids uniquely minimize the volume of the projection body. Separately, Brannen proposed that simplices maximize a normalized version of the same quantity.
- **What it solves:** The work proves Petty's conjecture in the remaining dimensions n at least 4, and it also proves the full sharp Lutwak-Petty projection inequalities. In contrast, it shows products of simplices exceed Brannen's proposed simplex maximum for the normalized projection-body volume by an exponential factor in every sufficiently large dimension, so the conjectured maximum was wrong.

### 089 — Graph distance metrics that embed into L1 with bounded distortion
- **Field:** Convex and metric geometry
- **Problem:** The conjecture of Gupta, Newman, Rabinovich, and Sinclair asks whether shortest-path distances on planar graphs can be represented inside L1 (the geometry where distance is the sum of coordinate differences) with only a bounded stretching of distances.
- **What it solves:** The work resolves the planar and bounded-treewidth cases. Path lengths of finite connected graphs with arbitrary positive edge lengths embed into real L1 with a universal distortion for planar graphs, and with distortion depending only on treewidth for graphs of bounded treewidth. As a consequence, the corresponding multicommodity flow-to-cut gaps are uniformly bounded, meaning total flow value and bottleneck cut size differ by at most a fixed factor.

### 090 — Why the triangular lattice is the optimal arrangement of particles
- **Field:** Convex and metric geometry
- **Problem:** Many physics and geometry problems ask how identical repelling particles should spread out in the plane. A classical conjecture says the familiar triangular lattice wins for a very large family of repulsive forces, but proofs were known only case by case.
- **What it solves:** The work proves the triangular lattice minimizes the limiting energy per particle for every nonnegative completely monotone potential of squared distance, among planar arrangements of unit disk density. It also minimizes the renormalized Riesz energies for exponents between 0 and 2 and the Coulomb energy. That resolves a conjecture of Sandier and Serfaty and the two-dimensional Brauchart-Hardin-Saff conjecture about the linear term of optimal logarithmic energy on the sphere.

### 091 — The logarithmic Brunn-Minkowski inequality
- **Field:** Convex and metric geometry
- **Problem:** Brunn-Minkowski-type inequalities compare the volume of a combination of two shapes to the volumes of the shapes themselves. The logarithmic Brunn-Minkowski conjecture proposed a sharper logarithmic form for origin-symmetric convex bodies.
- **What it solves:** The work proves the logarithmic Brunn-Minkowski inequality for origin-symmetric convex bodies in every dimension, and it proves the scalar-dilation B-conjecture for all even log-concave Radon measures. As a bonus for Lebesgue volume, it proves the additive L_p Brunn-Minkowski inequality for full-dimensional origin-symmetric convex bodies throughout the range 0 < p < 1.

### 092 — The true cost of covering space with copies of a shape
- **Field:** Convex and metric geometry
- **Problem:** To cover space with translated copies of a given convex shape, some overlap is unavoidable. The covering density measures the worst-case waste, and the open question was how large that waste must be, in the worst case over shapes, as the dimension grows.
- **What it solves:** The work determines the optimal worst-case covering density as order n log n, for both lattice coverings (copies placed on a repeating grid) and arbitrary translative coverings. Every convex body in dimension n at least 2 admits a lattice covering of density at most C n log n, while centrally symmetric examples in every sufficiently large dimension require at least c n log n even without the lattice rule, for absolute constants c and C.

### 093 — A dimension-free log-Sobolev inequality for subgaussian log-concave measures
- **Field:** Convex and metric geometry
- **Problem:** A logarithmic Sobolev inequality is a tool that makes a probability distribution's measure of concentration precise. Whether a centered log-concave distribution satisfies one with a constant that does not worsen as dimension grows was open in general.
- **What it solves:** The work proves such a dimension-free inequality for centered log-concave densities whose one-dimensional projections are uniformly subgaussian, meaning their tails decay at least as fast as a Gaussian's. The constant is bounded by a universal multiple of the squared subgaussian parameter of the linear marginals.

### 094 — Shrinking high-dimensional L_p geometry with almost no distortion
- **Field:** Convex and metric geometry
- **Problem:** Given a finite set of points inside a huge L_p space, how low a dimension can you drop into while keeping all pairwise distances almost intact? Naor asked whether a sublinear number of coordinates always suffices when p is not 2.
- **What it solves:** For every fixed 1 < p < infinity and every distortion target D greater than 1, the work shows any n-point subset of real L_p embeds into ordinary d-dimensional L_p space with distortion at most D, where d grows subpolynomially in n (written n^o(1)). That answers Naor's sublinear-dimension question for p not equal to 2. In contrast, exact distance-preserving embeddings need dimension of order n^2 when p is not 2, so the approximate result is dramatically better.

### 095 — Hyperbolicity cones that no semidefinite program can describe
- **Field:** Convex and metric geometry
- **Problem:** Hyperbolicity cones come from real algebraic polynomials and are convex by a theorem of Garding. The generalized Lax conjecture, and its stronger "projected" form, asked whether every such cone can be built from the standard cone of positive semidefinite matrices, either directly or as a projection of one.
- **What it solves:** The work disproves the Projected Lax conjecture by building hyperbolicity cones that are not spectrahedral shadows. These examples admit no exact finite affine semidefinite lift, no matter how many auxiliary variables are added or which real coefficients are used. That also disproves the generalized Lax conjecture that every hyperbolicity cone is spectrahedral.

### 096 — The Gaussian propeller bound
- **Field:** Convex and metric geometry
- **Problem:** The Gaussian space version of a "best way to cut the plane into sectors" question asks for a bound on the summed squared Gaussian first moments of a partition. The propeller conjecture predicted the specific bound and the shape that attains it.
- **What it solves:** The work proves the bound: for any finite measurable partition, the sum of its squared Gaussian first moments is at most 9/(8 pi). In dimension at least two, three planar sectors of angle 2 pi/3, extended orthogonally, attain equality, which is why the shape is called a propeller. Combined with the separate Unique Games theorem, it proves NP-hardness of improving the loss factor (8 pi/9)(1 - 1/k) for identity-target kernel clustering with fixed k at least 3 on rational centered positive semidefinite inputs.

### 097 — Signing and ordering vectors with bounded partial sums
- **Field:** Convex and metric geometry
- **Problem:** The Euclidean Steinitz problem asks: given many vectors inside the unit ball of d-dimensional space, can you choose signs so no running partial sum strays far from the origin, with a bound independent of how many vectors there are? A companion question asks the same for rearranging a zero-sum family without choosing signs.
- **What it solves:** The work proves that signs exist so that every partial sum stays within C times the square root of d, regardless of the length of the sequence. As a consequence, every zero-sum family can be reordered so its unsigned partial sums obey the same bound. A matching lower bound shows the optimal order is square root of d, so the answer is exact up to constants.

### 098 — A compact doubling set that no finite-dimensional space can hold
- **Field:** Convex and metric geometry
- **Problem:** A doubling metric is one where every ball of radius 2r can be covered by boundedly many balls of radius r. Lang and Plaut asked whether every compact doubling subset of an infinite-dimensional Banach space must embed, with distances stretched by at most a fixed factor, into some finite-dimensional normed space.
- **What it solves:** The work answers no. Every infinite-dimensional real Banach space contains a compact doubling set that admits no bi-Lipschitz embedding into any finite-dimensional normed space. The doubling constant is universal, and the counterexample holds even for compact subsets of Hilbert space.

### 099 — How badly edit distance fits into L1
- **Field:** Convex and metric geometry
- **Problem:** Edit distance counts the cheapest way to turn one word into another by insertions, deletions, and substitutions. The question was the exact amount of distortion needed to represent edit distance on words of length at most d inside L1, where distance is a sum of coordinate differences.
- **What it solves:** The work determines the least distortion exactly up to constants in the exponent: it is exp(Theta(sqrt(log d times log log d))), with unit costs for all three edit operations. The constants are uniform over all finite alphabets with at least two symbols, even when the alphabet grows with d, and binary words alone already force the lower bound.

### 100 — Covering a tetrahedron with thin cylinders below Bang's bound
- **Field:** Convex and metric geometry
- **Problem:** Bang's theorem concerns covering a convex body by cylinders oriented in various directions. Bang proposed that such a cylinder cover of a body must have total cross-sectional area at least half the area of the body's smallest orthogonal projection.
- **What it solves:** The work disproves that half-area bound in dimension three. It covers the entire closed regular tetrahedron with finitely many cylinders whose perpendicular bases are compact triangles, with total base area less than half the area of the tetrahedron's smallest shadow. This also refutes the stronger directionwise normalized conjecture in three dimensions.

### 101 — The simplex has the largest isotropic constant, uniquely
- **Field:** Convex and metric geometry
- **Problem:** The isotropic constant of a convex body is a numerical measure of how spread out its uniform mass distribution is, and it is central in asymptotic convex geometry. The strong isotropic constant conjecture says the simplex is the unique maximizer.
- **What it solves:** The work proves that simplices uniquely maximize the isotropic constant among convex bodies in every dimension, resolving that conjecture. The proof also establishes the sharp entropy lower bound for log-concave probability densities, with equality exactly for invertible affine images of products of one-sided exponential laws.

## Theoretical computer science

### 102 — The Unique Games Conjecture, and optimal hardness for classic problems
- **Field:** Theoretical computer science
- **Problem:** Khot's Unique Games Conjecture says a certain constraint-satisfaction problem is NP-hard to approximate beyond any fixed threshold even when nearly satisfiable. For two decades it stood as the master hypothesis behind most known approximation thresholds.
- **What it solves:** The work proves the Unique Games Conjecture. Independent direct reductions also establish NP-hardness, on unweighted graphs, of approximating Max-Cut beyond the Goemans-Williamson ratio, Vertex Cover below factor two, and Min-UnCut and directed feedback vertex set within any fixed constant factor. These direct proofs use established PCP and Label Cover hardness results. If an approximation algorithm beat any of these thresholds, P would equal NP.

### 103 — Randomness adds no power to logarithmic space
- **Field:** Theoretical computer science
- **Problem:** Can a computer that uses only logarithmic memory and a coin-flip source solve decision problems that no deterministic logarithmic-memory computer can solve? Classes: L (deterministic), RL (one-sided error), BPL (two-sided error).
- **What it solves:** The work proves L = RL = BPL, resolving derandomization for bounded-error logarithmic-space computation. An effective compiler converts each randomized polynomial-time, logarithmic-space machine, deciding a language with either one-sided or two-sided error, into a deterministic logarithmic-space decider with explicit polynomial running-time bounds.

### 104 — Quasipolynomial algorithms for mean-payoff, stochastic, and parity games
- **Field:** Theoretical computer science
- **Problem:** Mean-payoff games model two players steering a system to optimize long-run average reward, and related variants add chance moves or parity winning conditions. Their exact solution was known only through exponential worst-case or pseudo-polynomial algorithms.
- **What it solves:** The work gives deterministic algorithms using 2^O((log(L+2))^2) bit operations, for complete binary input length L, for ordinary mean-payoff games and two extensions. They compute exact values and optimal positional (history-free) strategies in ordinary games, the value set of the expectation-of-liminf objective in turn-based stochastic games, and the winning set when a nonnegative liminf mean-payoff condition is conjoined with parity. Signed rewards, rational chance probabilities, and parity priorities are unrestricted and binary-encoded.

### 105 — The 2-to-1 Games Conjecture with perfect completeness
- **Field:** Theoretical computer science
- **Problem:** Khot's 2-to-1 Games Conjecture is a strengthened Unique-Games-style hypothesis in which each constraint maps labels two-to-one. The hardest version demands perfect completeness: satisfiable instances must be distinguished from far-from-satisfiable ones with certainty.
- **What it solves:** The work proves that conjecture with perfect completeness. For every fixed rational delta in (0,1), distinguishing satisfiable games from games whose optimum is at most delta is NP-hard, on explicit unweighted instances. The alphabet depends only on delta, and every right-hand label has exactly two preimages under each constraint map.

### 106 — Coloring graphs that admit three colors is still hard
- **Field:** Theoretical computer science
- **Problem:** Deciding whether an arbitrary graph is three-colorable is NP-complete, but graphs guaranteed to be three-colorable could plausibly be easier. The open question was whether, given such a graph, one can efficiently find any valid coloring with a fixed number of colors.
- **What it solves:** The work proves it is NP-hard to color a three-colorable graph using any fixed number c of colors, even when c is allowed to be large relative to three. More strongly, for every fixed delta below 1/3, a deterministic polynomial-time reduction from 3SAT produces simple unweighted graphs that are three-colorable when the formula is satisfiable, and otherwise have no independent set (no set of mutually non-adjacent vertices) of size delta times n, where n is the vertex count.

### 107 — Matrix multiplication in n^2.25 time
- **Field:** Theoretical computer science
- **Problem:** The matrix multiplication exponent omega is the infimum of powers such that two n-by-n matrices can be multiplied in roughly n^omega operations. Whether omega can be pushed to 2, matching the trivial n^2 lower bound up to lower-order terms, is a central open problem.
- **What it solves:** The work proves omega at most 9/4 over the complex numbers, so square matrix multiplication takes O-epsilon(n^(9/4 + epsilon)) arithmetic operations. In characteristic zero, some rectangular shape with inner dimension n^a, for a above 0.465, multiplies in n^(2+o(1)) operations. Further square-matrix bounds give omega below 2.258 outside finitely many positive characteristics, and omega below 2.371054886006746 over every fixed field.

### 108 — The permanent needs cubic-size determinants
- **Field:** Theoretical computer science
- **Problem:** The determinant is efficiently computable while the permanent, its close cousin, is #P-hard to compute. Valiant's framework asks how large a determinant must be to express the n-by-n permanent, even in relaxed limiting senses. Prior lower bounds grew only quadratically.
- **What it solves:** The work proves an Omega(n^3) lower bound on the border determinantal complexity of the n-by-n permanent over the complexes. Even coefficientwise limits of determinants of affine-linear matrices need matrix size at least c n^3, for an absolute c > 0 and all sufficiently large n. Exact representations obey the same bound a fortiori.

### 109 — Multiplying n-bit integers faster than n log n
- **Field:** Theoretical computer science
- **Problem:** Since Schönhage and Strassen in 1971, n log n was conjectured to be the optimal worst-case time for multiplying two n-bit integers on a standard multitape Turing machine. Every later improvement matched n log n rather than beating it.
- **What it solves:** The work multiplies two n-bit integers exactly, at every input length, in deterministic worst-case time O(n (log n)^(1 - kappa)) with kappa = 2^-182, on one fixed finite-alphabet Turing machine with finitely many one-dimensional tapes. This disproves the Schönhage-Strassen n log n optimality conjecture in the ordinary multitape bit model.

### 110 — The optimal randomized k-server algorithm on any metric
- **Field:** Theoretical computer science
- **Problem:** In the k-server problem, k servers occupy points of a metric space and must serve a stream of requests by moving one server to each requested point, minimizing total travel against an offline competitor. The open goal was a randomized algorithm whose competitive ratio (regret factor versus the offline optimum) matches the known lower-bound order on every metric space.
- **What it solves:** The work establishes a randomized competitive ratio of O(log^2(k+1)) for k-server on every metric space, matching the worst-case lower-bound order. One policy serves every finite oblivious request sequence, including on infinite unbounded metrics. On finite rational metrics, a uniform implementation has polynomial preprocessing and per-request bit cost polynomial in the input length and in log(t+1) at request t, plus a finite instance-dependent additive movement constant.

### 111 — One sample per item suffices for matroid prophet inequalities against a strong adversary
- **Field:** Theoretical computer science
- **Problem:** In a matroid prophet inequality, items with random values arrive one by one, an online algorithm must accept or reject each immediately, and accepted items must form an independent set of a known matroid (a structure axiomatizing "no-cycles" independence, as in graphs and linear algebra). The question was how large a guaranteed fraction of the offline optimum an online rule can secure using only one sample per element, even against an adversary that knows everything.
- **What it solves:** For every finite matroid known in advance, the work gives a distribution-independent online rule using one independent sample per element that earns a universal constant fraction of the expected offline optimum. Values are independent and nonnegative, with finite expected optimum. The guarantee holds even when the arrival-order adversary sees all samples, all values, and the rule's entire random seed. No polynomial-time implementation is asserted.

### 112 — Depth-three circuit lower bounds beyond the square-root exponent
- **Field:** Theoretical computer science
- **Problem:** Explicit depth-three Boolean circuit lower bounds (circuits of unbounded-fan-in OR gates over AND gates over OR gates) had been stuck at the square-root-exponent barrier for decades: nothing explicit was known to require more than 2^(O(sqrt n)) gates.
- **What it solves:** The work constructs a single language decidable in deterministic polynomial time whose n-bit membership function needs 2^(omega(sqrt n)) total gates in such OR-AND-OR circuits, at every sufficiently large input length. That crosses the square-root-exponent threshold for explicit depth-three lower bounds.

### 113 — Fast approximate counting of perfect matchings, and the entropy conjecture
- **Field:** Theoretical computer science
- **Problem:** Exactly counting perfect matchings (ways to pair up all vertices of a graph along edges) is #P-hard in general graphs, so the target was an efficient randomized approximation: an algorithm whose output is within a constant factor with high probability and runs in time polynomial in the input size and the log of 1/epsilon. A related conjecture of Anari, Oveis Gharan, and Vinzant bound the entropy of matchings by an explicit formula.
- **What it solves:** The work gives a fully polynomial randomized approximation scheme for counting perfect matchings in arbitrary finite simple graphs, with exact detection of zero counts. It also proves the perfect-matching entropy conjecture, bounding the maximum entropy of a probability law on matchings at every feasible edge-marginal vector in a loopless labelled multigraph, including boundary points.

### 114 — Fast approximate counting of common integer polymatroid bases
- **Field:** Theoretical computer science
- **Problem:** A polymatroid generalizes a matroid by allowing integer capacity functions instead of 0-1 rank independence. Finding or counting common integer bases of two polymatroids is a far-reaching common generalization of classic problems such as counting perfect matchings and counting contingency tables, and efficient counting was open.
- **What it solves:** The work gives a fully polynomial randomized approximation scheme for counting common integer bases of two integral polymatroids of equal total rank, where the polymatroids are supplied through exact rank-value oracles. Capacities are binary-encoded, each integer vector counts once, and oracle calls plus all other bit operations are polynomial on every execution. For matroids presented by independence oracles, the results also cover common independent sets of prescribed, unrestricted, or maximum cardinality, even when the two ranks differ.

### 115 — Sampling and counting contingency tables with arbitrary margins
- **Field:** Theoretical computer science
- **Problem:** Given fixed row and column totals, how can you quickly draw a random table of nonnegative integers with exactly those totals, or count how many such tables exist?
- **What it solves:** The work gives an algorithm that samples these tables (called contingency tables in statistics) exactly uniformly in expected polynomial time, and almost uniformly in worst-case polynomial time. The table dimensions and the totals are unrestricted, and totals may be given in binary. It also counts tables that carry extra per-cell upper limits, including cells forced to be zero, to any chosen relative accuracy with high probability in polynomial time.

### 116 — Uniform identity testing for noncommutative formulas
- **Field:** Theoretical computer science
- **Problem:** Can a computer efficiently and reliably decide whether an algebraic formula built from variables that do not commute, where order of multiplication matters, is secretly the zero formula?
- **What it solves:** For every choice of field characteristic, the work builds a polynomial-dimensional tuple of matrices, in deterministic polynomial time, that catches every nonzero formula of bounded size that uses no division. Substituting the tuple into such a formula gives a nonzero matrix whenever the formula is not identically zero, so one fixed test works uniformly over all fields of that characteristic. It also shows that rational formulas over the rationals have polynomial-size lists of matrix test points whenever a rational-matrix evaluation is defined.

### 117 — Constant-factor hardness for Uniform Sparsest Cut
- **Field:** Theoretical computer science
- **Problem:** Sparsest cut asks how to split a weighted graph into two parts so that few edges cross relative to the weighted pairs of vertices they separate. How well can any fast algorithm approximate the best possible split, and how tight is the standard semidefinite relaxation?
- **What it solves:** It proves that approximating Uniform Sparsest Cut within any fixed constant factor is NP-hard, even when capacities are nonnegative rationals and every demand pair weighs one. So no efficient algorithm can guarantee a solution within, say, twice optimal, unless P equals NP. Separately, it shows the classic Goemans-Linial semidefinite relaxation can overestimate the true optimum by about the square root of log n, divided by a small power of log log n. That nearly matches the known upper bound, so this relaxation is close to the best of its kind.

### 118 — Bin packing can beat every configuration-model prediction
- **Field:** Theoretical computer science
- **Problem:** When packing items into unit-capacity bins, the configuration linear program is the strongest standard planning model. The Scheithauer-Terno modified integer round-up conjecture asked whether its fractional answer always sits within a fixed additive distance of the true integer optimum.
- **What it solves:** The conjecture is false. The true optimal number of bins can exceed the configuration model's value by an arbitrarily large additive amount. The work also proves a matching hardness result: no efficient algorithm can approximate the optimal bin count within any fixed additive constant, even in the restricted case where every item is larger than one sixth and each bin holds at most five items.

### 119 — The Courtade-Kumar and Hellinger conjectures on information through noisy bits
- **Field:** Theoretical computer science
- **Problem:** Take independent fair bits, flip each one at random to add noise, and then compute some yes-or-no function of the original bits. Which function keeps the most information about its own input after the noise?
- **What it solves:** It proves the Courtade-Kumar conjecture: reading just one input bit is the best possible strategy. No clever combination of bits beats simply copying a single coordinate. A stronger theorem covers randomized two-valued summaries of the input at a fixed amount of initial information. The same style of sharp bound, the Hellinger conjecture, is also proved for every output bias and every noise level. These results pin down exactly how information decays under bit-flip noise.

### 120 — Near-linear-time exact matching in general graphs
- **Field:** Theoretical computer science
- **Problem:** A matching is a set of edges in a graph that share no endpoints. Can an algorithm find a largest possible matching in a general undirected graph in time barely above linear in the input size?
- **What it solves:** It gives a randomized algorithm that finds an exact maximum matching on any simple undirected graph in (n+m) to a power just above one word-RAM time, where n and m count vertices and edges. It succeeds with probability at least two thirds, and the time guarantee holds on every computation path rather than only on average. The same guarantees extend to the harder task of finding a spanning subgraph where each vertex must take an allowed degree, or proving none exists.

### 121 — Near-linear expected-time approximation of edit distance
- **Field:** Theoretical computer science
- **Problem:** Edit distance counts the cheapest sequence of insertions, deletions, and substitutions turning one string into another. Can it be approximated in time barely above linear in the combined string length?
- **What it solves:** For every fixed accuracy level between 0 and 1, it gives a randomized algorithm that returns an answer within a factor 1+epsilon of the true unit-cost edit distance. The worst-case expected running time is near-linear in the total string length N, and success probability is at least two thirds. The strings use integer symbols of polynomially bounded size. The guarantee is asymptotic at fixed accuracy.

### 122 — Trace reconstruction needs superpolynomial samples, and quasipolynomial time suffices
- **Field:** Theoretical computer science
- **Problem:** A deletion channel takes an unknown n-bit string and independently deletes each bit, leaving a shorter "trace." How many independent traces does it take to reconstruct the original string?
- **What it solves:** At any fixed deletion probability strictly between 0 and 1, some length-n strings need n to the power roughly log log n traces. So no reconstruction method can succeed with only polynomially many samples. On the positive side, a uniform decoder achieves quasipolynomial sample and time bounds, meaning n to a power of log n, for known fixed rational retention probabilities. When deletions are rare, at probability at most n to a negative fixed power, both bounds drop to polynomial.

### 124 — Polynomial-time scheduling on three identical machines
- **Field:** Theoretical computer science
- **Problem:** Unit-length jobs with precedence constraints must run on three identical parallel machines, and each job is preempted never. Garey and Johnson asked whether scheduling these jobs to finish as early as possible can be solved in polynomial time.
- **What it solves:** It resolves that classic open problem with a deterministic polynomial-time algorithm that minimizes the finishing time of the last job for any precedence structure on three machines. Given an explicitly listed precedence graph and a deadline, the algorithm decides exactly whether the deadline is reachable and writes down a feasible schedule when it is.

### 125 — The exact approximation threshold for metric k-median
- **Field:** Theoretical computer science
- **Problem:** In metric k-median, you open k facilities among candidates and pay the average distance from every point to its nearest open facility. Assuming P is not NP, what is the best approximation ratio any polynomial-time algorithm can guarantee?
- **What it solves:** It gives a deterministic polynomial-time algorithm with approximation ratio 1 + 2/e + epsilon, about 1.736 plus epsilon, for every fixed epsilon above zero, on finite instances with rational distances and a specified candidate facility list. It also proves that no polynomial-time algorithm can beat a ratio of 1 + 2/e unless P equals NP. The threshold is therefore known exactly.

### 126 — Perfect matching needs exponentially large semidefinite descriptions
- **Field:** Theoretical computer science
- **Problem:** The perfect matching polytope has exponentially many facets, but could it be the shadow of a much smaller higher-dimensional object defined by matrix inequalities? Rothvoss asked whether a polynomial-size semidefinite lift exists.
- **What it solves:** It proves every exact semidefinite lift of the perfect matching polytope is exponentially large, so the answer to Rothvoss's question is no. The engine is the positive semidefinite rank of the matrix of odd-cut slack values: that rank stays exponential even after every entry is shifted by any fixed factor between 0 and 1, and even when arbitrary real positive semidefinite factor matrices are allowed.

### 127 — The asymptotic Gotsman-Linial conjecture
- **Field:** Theoretical computer science
- **Problem:** A polynomial threshold function computes the sign of a degree-d polynomial in n bits. Gotsman and Linial conjectured its average sensitivity, the expected number of output flips caused by flipping one random bit, grows at most like d times the square root of n.
- **What it solves:** It proves the bound: average sensitivity is at most 8d times the square root of n, uniformly for every degree d from 1 to n. The proof allows the polynomial to vanish, resolving ties by declaring the sign of zero to be +1. This settles the conjectured link between a polynomial's degree and how noise-sensitive its sign is.

### 128 — A factor-two approximation for shortest common superstring
- **Field:** Theoretical computer science
- **Problem:** Given finitely many strings, the shortest common superstring is the shortest single string that contains each of them. The task is to build one close to the shortest possible in polynomial time.
- **What it solves:** It gives a deterministic polynomial-time algorithm that always produces a common superstring at most twice as long as the optimal one. The running time is polynomial in the full encoded input length, including the bit cost of the symbol labels. A clean factor-two guarantee had been the standing target for this problem's approximation theory.

### 129 — Exponential state costs for two-way automata
- **Field:** Theoretical computer science
- **Problem:** Finite automata can read their input in both directions. How many extra states does it cost to complement a two-way nondeterministic automaton, and can a two-way deterministic automaton efficiently imitate a one-way nondeterministic one? The latter was the Sakoda-Sipser conjecture on state succinctness.
- **What it solves:** Both tasks cost exponentially. Complementing a two-way nondeterministic finite automaton can force exponentially many states, and simulating a one-way nondeterministic automaton by a two-way deterministic one can too. The simulation result resolves the Sakoda-Sipser conjecture over growing finite alphabets. Neither task admits a polynomial state bound that ignores alphabet size.

### 130 — Fourier transforms below n log n
- **Field:** Theoretical computer science
- **Problem:** The fast Fourier transform computes the discrete Fourier transform of n numbers in O(n log n) operations, and that bound stood as the standard for exact general-length transforms. Can any exact algorithm beat n log n?
- **What it solves:** It gives a deterministic exact algorithm for every length n that uses only n times (log n) to the power 1 minus delta operations, with an explicit delta of 10 to the minus 13. The model allows exact complex arithmetic and unrestricted coefficients plus a supplied root of unity, and it charges for scalar preparation and for indexing with logarithmic-size words. So the classical barrier is provably not optimal.

### 131 — Polynomial mixing of graph switches with prescribed degrees
- **Field:** Theoretical computer science
- **Problem:** To generate a random simple graph with a fixed degree sequence, one repeatedly performs edge swaps, replacing two edges with two others while keeping every vertex degree. Kannan, Tetali, and Vempala conjectured this Markov chain reaches the uniform distribution in polynomial time for every degree sequence realizable by a simple graph.
- **What it solves:** The conjecture is true for simple undirected graphs. The lazy swap chain mixes in O(n^8) steps for every graphical degree sequence. The work also gives an algorithm that samples exactly uniformly from all such graphs, terminates with probability one, and runs in expected polynomial bit time. This settles a central question about when a natural local random process truly explores all degree-constrained graphs.

### 132 — A counterexample to the quadratic sensitivity conjecture
- **Field:** Theoretical computer science
- **Problem:** Sensitivity s(f) counts the individual input bits whose flip changes a Boolean function's output. Block sensitivity bs(f) instead counts disjoint groups of bits that, flipped together, change the output. A strengthened form of the Sensitivity Conjecture asked whether bs(f) is at most roughly s(f) squared.
- **What it solves:** It constructs total Boolean functions where bs(f) is at least s(f) to a fixed power alpha greater than 2. The quadratic bound is therefore false, and the gap between block sensitivity and sensitivity can grow faster than quadratic. The definitions differ only in allowing group flips, so the separation shows how much those groups can matter.

### 133 — The complexity of Weisfeiler-Leman refinement
- **Field:** Theoretical computer science
- **Problem:** The k-dimensional Weisfeiler-Leman test repeatedly recolors k-tuples of vertices to measure how indistinguishable two graphs are. How much time does deciding k-dimensional equivalence, or graph identification by refinement, really require?
- **What it solves:** For every sufficiently large fixed k, it proves unconditional deterministic time lower bounds of n to the power a constant times k, in the stated sequential adjacency-list models. No algorithm can avoid an exponent that grows with k. When the dimension is part of the input, joint equivalence becomes EXPTIME-complete even on graphs of maximum degree three, and deciding whether the refinement identifies a graph uniquely is also EXPTIME-complete.

### 134 — Generalized star height is at most three
- **Field:** Theoretical computer science
- **Problem:** Regular expressions describe regular languages using union, concatenation, and the Kleene star for repetition. Allowing complement as a third operation, the generalized star-height problem asks how deeply stars must nest, and whether a uniform bound exists at all.
- **What it solves:** Every regular language over any finite alphabet has a generalized regular expression whose stars nest at most three deep. The bound is absolute; it does not grow with the size of the automaton recognizing the language. This resolves the uniform-boundedness version of the generalized star-height problem.

### 135 — Sharp homogeneous depth-five complexity of matrix products
- **Field:** Theoretical computer science
- **Problem:** How many gates does a depth-five homogeneous arithmetic circuit need to compute the top-left entry of a product of n independent symbolic n-by-n matrices?
- **What it solves:** Over every field of characteristic zero, such circuits need n to the power a constant times square root of n gates. The lower bound survives generous rules: gates may be shared across the circuit, and the bottom layer may take linear forms in all variables. The catalog records the estimate as sharp, so the complexity of this natural circuit class is now pinned down.

### 136 — The quasilinear PCP-for-PPAD conjecture
- **Field:** Theoretical computer science
- **Problem:** PPAD is a class of search problems whose solutions are endpoints of directed paths that circuits describe implicitly, with End-of-Line as the canonical task. PCP theory lets NP solutions be checked by reading a few random bits of a proof. The conjecture asked whether PPAD search problems get the same local verification with only near-linear proof overhead.
- **What it solves:** The conjecture is resolved. An End-of-Line instance of length N is converted into numerical circuit constraints of total length near N times a polynomial in log N. Any assignment of polynomially encoded rationals that satisfies all but a fixed fraction of the constraints, to fixed accuracy, can be turned into an endpoint solution. Such nearly satisfying assignments always exist. The result gives robust local verification of PPAD witnesses at quasilinear size cost.

### 137 — One-tape time simulation in two-fifths-power space
- **Field:** Theoretical computer science
- **Problem:** To determine what a one-tape Turing machine does during T steps, a simulator needs memory. Earlier simulations needed about square root of T space. How low can the space exponent go?
- **What it solves:** It decides whether a fixed deterministic machine with one writable tape halts or enters a repeating finite-control state within time T, using only T to the two-fifths power times a polylogarithmic factor of space. That beats the square-root exponent. Heads move at most one cell per step, and any fixed number of read-only input heads is allowed. The machine's initial tape contents do not depend on T, tape contents and input symbols are readable in polylogarithmic space, and the simulator's own running time is unrestricted.

### 138 — Subset Sum in O(2^{0.49n}) time
- **Field:** Theoretical computer science
- **Problem:** Subset Sum asks whether some sub-collection of n given integers adds to a target value. The classical exact method, meet in the middle, takes about 2 to the n/2 time. Can the exponent drop below one half?
- **What it solves:** It gives a uniform randomized classical algorithm that solves worst-case Subset Sum in 2 to the 0.49n power word-RAM time on inputs whose numbers have polynomially many bits. The time bound holds on every execution, and success probability is at least two thirds on every input. Repeated positive integers are allowed, and words of length about n plus b bits suffice when inputs have at most b bits. The exponent 0.49 beats the classical one-half barrier.

### 139 — Subpolynomial queries for log-concave sampling
- **Field:** Theoretical computer science
- **Problem:** To draw a sample from a smooth, well-conditioned log-concave distribution in d dimensions, an algorithm may repeatedly ask an oracle for the potential function's value and gradient. How many such queries does it need as dimension grows?
- **What it solves:** When the potential is twice continuously differentiable, its minimizer is supplied, and its Hessian, the matrix of second derivatives, is pinched between the identity matrix and twice the identity, C-epsilon times d to the epsilon queries suffice for every fixed epsilon above zero. That is fewer than any fixed power of the dimension. The bound holds on every run, with unlimited computation between queries. A matching logarithmic lower bound shows the optimal power-law exponent on d in this query model is zero.

### 140 — Memory-sample lower bounds for noiseless Gaussian regression
- **Field:** Theoretical computer science
- **Problem:** A learner streams noiseless Gaussian samples that reveal an unknown unit direction in d dimensions, keeps only about d squared bits of persistent memory, and outputs its guess at the end. How many samples does the memory cap force it to collect?
- **What it solves:** It proves that a learner holding A times d squared bits needs on the order of d times log(1/epsilon) samples to recover the direction within angular error epsilon, with probability two thirds, for any fixed A and small epsilon. The learner's computation is unrestricted and may randomize freely, but its answer can depend only on the terminal memory state, the stopping index, and fresh randomness. Limited memory therefore still costs nearly d samples even when the data carry no noise.

### 141 — The existential theory of the reals sits in the counting hierarchy
- **Field:** Theoretical computer science
- **Problem:** The existential theory of the reals asks whether a system of polynomial equations and inequalities over the real numbers has a solution. Which established complexity class captures how hard such questions are, and what about sentences that mix "there exists" with "for all"?
- **What it solves:** It proves the existential theory of the reals lies inside the counting hierarchy, a tower of classes built by adding counting power to NP. More generally, truth of sentences of the form "there exists" followed by "for all," interpreted over the reals, is decidable at one fixed level of that hierarchy. This holds even when the integer polynomials are given succinctly by arithmetic circuits rather than written out.

### 142 — Deterministic polynomial factorization over prime fields
- **Field:** Theoretical computer science
- **Problem:** Factoring a degree-n polynomial over the field of p elements into irreducible pieces is a basic computational task. Could it be done deterministically in polynomial time, without randomness or unproven hypotheses?
- **What it solves:** It gives a uniform deterministic algorithm that computes the complete factorization, including repeated factors, with bit complexity polynomial in (n+1) times log p. The prime p arrives in binary. The algorithm needs no randomness, no oracle for integer factorization or primitive roots, and no assumption of the generalized Riemann hypothesis.

### 378 — Disproof of the Exponential Time Hypothesis
- **Field:** Theoretical computer science
- **Problem:** The Exponential Time Hypothesis (ETH) is a pillar of complexity theory: it says that solving SAT-type problems (deciding whether a Boolean formula in k-CNF form is satisfiable) essentially requires time exponential in the number of variables, about 2 to a constant times n. Nearly all fine-grained hardness results are built on believing this.
- **What it solves:** For every fixed k at least 2, the work gives a deterministic algorithm that counts all satisfying assignments of a k-CNF formula (n variables, m clauses) in time polynomial in (n+m) times 2 raised to n divided by (log n) to the power 1/2+o(1). That exponent beats every constant fraction of n, so no exponential-time barrier remains. As a consequence, there is a problem solvable in exponential time with an NP oracle whose circuits need superlinear size at infinitely many input lengths, a rare unconditional-style lower bound. If correct, this overturns the standard assumption behind much of modern hardness theory.

### 379 — Euclidean tensor geometry and its applications to complexity and combinatorics
- **Field:** Theoretical computer science
- **Problem:** Many central questions about computational efficiency, such as separating the classes VP and VNP in Valiant's algebraic analogue of P versus NP, bounding how fast matrix multiplication can be done, and bounding sunflower-free set systems, have resisted separate attacks for decades.
- **What it solves:** It builds one geometric framework, "Euclidean tensor prices," that settles a batch of these at once. It yields strict separations in the arithmetic hierarchy, circuit lower bounds for the Hamiltonian cycle problem over every field and for the permanent outside characteristic two, and an exponential bound for sunflower-free families with a fixed number of petals. It proves the square matrix multiplication exponent equals 9/4 over every field, pins the logarithmic exponent of finite abelian Fourier transforms at 1/2, and shows integer multiplication on a Turing-style tape takes n times (1+log n) to the 1/2+o(1) time on one fixed machine, with a matching lower bound from a variable-count Weak Exponential Time Hypothesis. For a complexity theorist this replaces a grab bag of ad hoc methods with one reusable geometric tool.

### 380 — Strongly polynomial-time linear programming
- **Field:** Theoretical computer science
- **Problem:** Linear programming asks how to optimize a linear objective subject to linear inequality constraints. Smale's ninth problem asked whether a deterministic algorithm can solve every linear program in a number of steps polynomial only in the counts of variables and constraints, regardless of the sizes of the numerical coefficients. That kind of algorithm is called strongly polynomial.
- **What it solves:** It gives such an algorithm, answering Smale's question affirmatively: linear programs with arbitrary real coefficients are solved in steps polynomial in the numbers of variables and constraints. As a companion result it refutes the polynomial Hirsch conjecture: bounded simple rational polytopes can have graph diameter superpolynomial in the number of facets, and for any prescribed subpolynomial face-dimension bound, examples exist where even moving across such faces needs superpolynomially many steps. So efficient linear programming is achievable, but not via the classical hope that polytope networks are always shallow.

## Dynamical systems and ergodic theory

### 143 — Uniform limit-cycle bounds in Hilbert's sixteenth problem
- **Field:** Dynamical systems and ergodic theory
- **Problem:** A planar polynomial vector field can have isolated closed orbits called limit cycles. Hilbert's sixteenth problem asked whether, for a fixed degree, the number of limit cycles is bounded by a constant depending only on that degree.
- **What it solves:** It resolves the uniform boundedness half of the problem: for each degree, a finite upper bound on the number of isolated periodic orbits exists. It also settles a concrete case exactly: the classical quintic Lienard systems have at most two limit cycles, and two is attainable.

### 144 — Banach's simple Lebesgue-spectrum problem
- **Field:** Dynamical systems and ergodic theory
- **Problem:** Banach asked whether a smooth, volume-preserving transformation can have the simplest possible continuous spectrum, called simple Lebesgue spectrum. Concretely: is there a system where observing one quantity, then observing it at all past and future times, produces a complete orthonormal list of signals?
- **What it solves:** It builds a smooth volume-preserving diffeomorphism of the three-dimensional torus, with the standard volume, whose spectral behavior is exactly that simple Lebesgue type across the whole complex mean-zero square-integrable function space. The forward and backward time iterates of a single real-valued observable form an orthonormal basis of that space. This resolves the probability-preserving form of Banach's problem within smooth dynamics.

### 145 — Rokhlin's multiple-mixing problem
- **Field:** Dynamical systems and ergodic theory
- **Problem:** In ergodic theory, "mixing" means two regions of a system lose correlation as time evolves. Rokhlin asked whether pairwise mixing for a single transformation forces mixing of all higher orders, where any finite number of sets decorrelate simultaneously.
- **What it solves:** It proves the answer is yes: every invertible mixing measure-preserving transformation is mixing of every finite order. Concretely, for any finite collection of measurable sets, their joint correlation converges to the product of their individual measures as soon as every pairwise time gap grows without bound.

### 146 — Sinai's positive-entropy conjecture for the standard map
- **Field:** Dynamical systems and ergodic theory
- **Problem:** The standard map is a one-parameter family of area-preserving maps of the two-dimensional torus, a model for the transition to chaos. Sinai conjectured that for large positive parameter values the map is chaotic in the sense of positive metric entropy on a set of positive measure.
- **What it solves:** It proves the standard sine map has positive metric entropy with respect to area for every sufficiently large positive parameter. That establishes Sinai's conjecture for the original family, and the conclusion holds for an entire tail of parameter values, which is stronger than the conjectured positive-measure statement.

### 147 — The near-boundary Birkhoff conjecture
- **Field:** Dynamical systems and ergodic theory
- **Problem:** In a billiard, a point mass reflects elastically off the boundary of a region. Birkhoff's conjecture holds that only the ellipse has fully integrable billiard motion. The near-boundary version asks: if trajectories close to the wall organize into invariant curves called caustics, must the table be an ellipse?
- **What it solves:** It resolves the near-boundary conjecture for smooth strictly convex planar tables with positive curvature. If a full annulus of grazing trajectories is continuously foliated, layer by layer, by individually invariant essential curves, the table must be an ellipse. A continuous physical collar of smooth closed convex caustics near the boundary is already enough to force the same conclusion.

### 148 — The dimension formula for self-similar measures on the line
- **Field:** Dynamical systems and ergodic theory
- **Problem:** A self-similar measure on the line comes from finitely many contracting similarity maps, each carrying a probability weight. Its Hausdorff dimension, a fractal exponent describing how the mass is spread, was predicted by an entropy formula, but earlier proofs required the pieces not to overlap exactly.
- **What it solves:** It proves the formula dim(mu) = min{1, h/chi} in full generality, where h is the entropy rate of the random process of composed maps and chi is the average logarithmic contraction rate. No separation condition is needed. The formula stands even when different map compositions land on exactly the same piece and when contraction ratios differ. This resolves the entropy-rate dimension conjecture.

### 149 — Permanence for weakly reversible reaction networks
- **Field:** Dynamical systems and ergodic theory
- **Problem:** Chemical reaction networks following mass-action kinetics, where every reaction path can be traversed back in a cycle (weakly reversible), were conjectured to be permanent: concentrations of all species should eventually stay bounded away from zero and from infinity.
- **What it solves:** It proves the permanence conjecture for every finite weakly reversible mass-action system with fixed positive rate constants. Each positive stoichiometric compatibility class, the set of states reachable while respecting the reactions' conservation laws, even an unbounded one, contains a common compact convex absorbing set that trajectories enter and never leave. Consequently every positive trajectory in the class eventually lies between shared positive lower bounds and finite upper bounds on all concentrations.

### 150 — Weak mixing of irrational triangular billiards
- **Field:** Dynamical systems and ergodic theory
- **Problem:** Billiard flow inside a triangle whose angles are rational multiples of pi behaves tamely, while triangles with an angle irrational relative to pi were recently shown to be ergodic, meaning trajectories eventually spread over the whole phase space. Does the flow actually mix, at least weakly?
- **What it solves:** It proves weak mixing for the billiard flow of every nondegenerate Euclidean triangle with at least one angle irrational relative to pi, under the natural measure of area times uniform direction. Weak mixing rules out any hidden periodic component in the flow. The result needs no genericity assumption on the triangle and no Diophantine condition on its angles, so it covers the entire irrational-angle class.

### 151 — A C1 counterexample to Shub's entropy conjecture
- **Field:** Dynamical systems and ergodic theory
- **Problem:** Shub's entropy conjecture predicts that a smooth self-map of a manifold has topological entropy, a measure of how many distinguishable orbits it creates, at least as large as the logarithm of its biggest homology eigenvalue. Does the bound hold for maps that are only once continuously differentiable?
- **What it solves:** It constructs a noninvertible once-continuously-differentiable self-map of a compact smooth manifold with zero topological entropy but eigenvalue 2 on its second homology. Homological growth therefore does not force orbit complexity, and the conjectured lower bound fails for general C1 self-maps.

### 152 — Zero entropy does not guarantee a smooth positive-volume model
- **Field:** Dynamical systems and ergodic theory
- **Problem:** Ergodic theorists ask whether abstract measure-preserving systems can be modeled by smooth ones. Specifically: is every zero-entropy ergodic invertible transformation, up to measurable conjugacy, a smooth diffeomorphism of a compact manifold preserving a smooth probability density that is strictly positive?
- **What it solves:** It constructs a zero-entropy ergodic invertible transformation of a standard nonatomic probability space that admits no such model. It is not measurably conjugate to any infinitely smooth diffeomorphism preserving a strictly positive smooth density on any compact finite-dimensional manifold. A single example rules out every finite dimension at once, so zero entropy alone cannot buy a smooth positive-volume realization.

### 153 — A full arithmetic classification of Bernoulli convolutions
- **Field:** Dynamical systems and ergodic theory
- **Problem:** For a parameter λ between 0 and 1, add random signs to the powers λ^n with fair coin flips; the resulting random sum defines a measure on the line, and the puzzle is whether that measure spreads out smoothly over intervals or concentrates on a thin, fractal-like set.
- **What it solves:** The work classifies every parameter λ in (0,1) into one of the two behaviors, using an explicit test: a one-sided approximation condition checked against named finite sets of algebraic units (numbers that solve monic polynomial equations with integer coefficients and constant term 1). It also proves the measure concentrates for the reciprocal of every quartic Salem number in (1,2), a degree-four algebraic number whose conjugates sit on the unit circle. These give singular examples outside the previously known family built from reciprocals of Pisot numbers.

### 154 — Multiple ergodic averages converge pointwise for mixing systems
- **Field:** Dynamical systems and ergodic theory
- **Problem:** For a mixing, measure-preserving transformation of a probability space, do averages of products like f1(Tx) times f2(T^2 x) times so on converge to the product of the individual averages at almost every starting point, for any number of factors?
- **What it solves:** It proves this for averages of every fixed length: at almost every point, the average converges along all lengths, and the limit is exactly the product of the integrals of the functions. The result assumes nothing about how fast the system mixes and no regularity of the underlying probability space. Companion papers settle the fourfold case and triple averages along distinct integer slopes.

## Combinatorics

### 155 — A three-dimensional tile with no periodic tiling
- **Field:** Combinatorics
- **Problem:** If a finite shape can tile space by translations alone, must it also admit a fully periodic tiling, one repeating in every independent direction?
- **What it solves:** It builds a finite tile in the three-dimensional integer lattice whose translations cover all of 3-space, yet no tiling by it is fully periodic. This disproves the periodic tiling conjecture in the smallest possible lattice dimension. Thickening each lattice cell to a unit cube gives the same counterexample in ordinary Euclidean 3-space, even when arbitrary real translation vectors are allowed.

### 156 — Borsuk's covering conjecture fails in dimension nine
- **Field:** Combinatorics
- **Problem:** Borsuk asked whether every bounded set of diameter 1 in d-dimensional space can be covered by d+1 sets of strictly smaller diameter.
- **What it solves:** It constructs a compact set in 9-dimensional space that cannot be covered by 10 sets of smaller diameter, so the conjecture already fails in dimension nine. The set consists of projection matrices that project onto lines in 4-dimensional space, with distance measured entry by entry through the Frobenius metric, the usual Euclidean distance applied to the matrix entries.

### 157 — Fractional versions of Hadwiger's and Colin de Verdière's coloring conjectures fail
- **Field:** Combinatorics
- **Problem:** Hadwiger conjectured that a graph with no clique minor on t vertices can be colored with t-1 colors, and two weakened fractional versions ask whether the fractional chromatic number, where colors can be split among vertices in a weighted sense, is bounded by the largest clique-minor order h(G), or by the Colin de Verdière invariant μ(G) plus one.
- **What it solves:** Both fractional bounds are false. Arbitrarily large graphs with independence number at most two, meaning no three vertices are mutually non-adjacent, have fractional chromatic number strictly above h(G), which disproves the fractional Hadwiger conjecture. The same family also breaks the bound χf ≤ μ+1. In a positive direction, the list chromatic number, where each vertex gets its own permitted color list, is always at most a universal constant times h(G).

### 158 — The plane needs at least six colors
- **Field:** Combinatorics
- **Problem:** The Hadwiger-Nelson problem asks how many colors are needed to color every point of the plane so that no two points at distance one share a color.
- **What it solves:** It proves that every five-coloring of the plane produces a monochromatic pair at distance one, with no regularity assumptions on the color classes. Combined with the classical construction that seven colors suffice, the chromatic number of the plane is now known to be six or seven.

### 159 — Sets with divergent reciprocal sums contain every progression length
- **Field:** Combinatorics
- **Problem:** Erdős conjectured that any set of positive integers whose reciprocals sum to infinity must contain arithmetic progressions of every finite length, a strengthening of density-based results like Szemerédi's theorem.
- **What it solves:** The conjecture is proved: divergent reciprocal sums force arbitrarily long arithmetic progressions. Quantitatively, a subset of {1,...,N} with no k-term progression has size at most a constant times N divided by e raised to a small positive power of log N, where the power depends only on k. This decay is much slower than the best previous bounds and is called quasipolynomial.

### 160 — van der Waerden numbers grow superexponentially
- **Field:** Combinatorics
- **Problem:** Let W_r(k) be the smallest N such that every r-coloring of {1,...,N} contains a one-colored arithmetic progression of length k; Erdős asked how fast W_r(k) grows in k, and specifically whether its k-th root tends to infinity.
- **What it solves:** It proves the lower bound W_r(k) > k^(c·k·⌊log2 r⌋) for an absolute constant c, for all r ≥ 2 and large k, uniformly in the number of colors. In particular, for each fixed r, the k-th root of W_r(k) goes to infinity, so the growth is genuinely superexponential.

### 161 — A bipartite pattern rarer than in a random graph
- **Field:** Combinatorics
- **Problem:** Sidorenko's conjecture claimed that every bipartite graph H appears in any graph of edge density p at least as often as it does in a random graph of that density.
- **What it solves:** A specific connected bipartite graph on 35 vertices and 66 edges appears less often than the random benchmark, so the conjecture is false. The same pattern also disproves the Skokan-Thoma forcing conjecture: a sequence of graphs can match this pattern's density and the edge density of a constant graphon, a limit object for dense graphs, without being forced to be quasirandom.

### 162 — Hypergraph covers larger than Ryser predicted, and a tree-cover failure
- **Field:** Combinatorics
- **Problem:** Ryser conjectured that in an intersecting r-partite, r-uniform hypergraph, where every edge meets every other edge and each edge takes one vertex from each of r parts, a set of at most r-1 vertices can meet every edge.
- **What it solves:** For every sufficiently large prime q, the work builds an intersecting (q+1)-partite, (q+1)-uniform hypergraph whose smallest covering set has q+1 vertices, one more than the predicted bound q. A separate construction over finite extension fields also disproves Gyárfás's monochromatic tree-cover conjecture, though the catalog gives no further detail on that conjecture.

*Note: entry 163 does not exist in overview.tex; numbering jumps from 162 to 164.*

### 164 — Monochromatic finite sums and products
- **Field:** Combinatorics
- **Problem:** Hindman conjectured that in any finite coloring of the positive integers, and for any prescribed size, one can find a set of that many integers whose nonempty subset sums and nonempty subset products are all the same color.
- **What it solves:** The conjecture is proved. No finite coloring can destroy both additive and multiplicative monochromatic structure at once, at any fixed finite size: one finite set always yields a single color shared by all of its subset sums and all of its subset products.

### 165 — Exact crossing numbers for complete and complete bipartite graphs
- **Field:** Combinatorics
- **Problem:** How many crossings are unavoidable when drawing the complete graph in the plane (the Harary-Hill conjecture), and the complete bipartite graph (Turan's brickyard problem in the Zarankiewicz formulation)?
- **What it solves:** Both conjectures are resolved, giving exact formulas for the crossing number of every complete graph and every complete bipartite graph. The classical drawings use as few crossings as any drawing with continuous edge arcs, so they are optimal among all drawings.

### 166 — The higher-dimensional distinct distances conjecture
- **Field:** Combinatorics
- **Problem:** How few distinct distances can n points in d-dimensional space determine, when d is at least three? Erdős conjectured the answer matches the order achieved by the integer grid.
- **What it solves:** For every fixed d ≥ 3, n distinct points in d-space determine at least c_d · n^(2/d) distinct distances, where c_d depends only on the dimension. The integer grid shows this order is best possible, so the conjecture is resolved up to the constant factor.

### 167 — Most points see almost all distances, and fewer unit distances
- **Field:** Combinatorics
- **Problem:** Does almost every point of a planar n-point set determine nearly n distinct distances to the others (the pinned Erdős distance problem), and can the classical bound on unit-distance pairs be improved?
- **What it solves:** The weak pinned conjecture is proved: for any fixed ε > 0, all but o(n) points of any n-point planar set determine at least n^(1-ε) distinct nonzero distances. A second theorem shows the number of unit-distance pairs is at most O(n^(4/3-δ)) for an absolute δ > 0, a genuine power saving below the classical exponent.

### 168 — Kazhdan-Lusztig polynomials are determined by order
- **Field:** Combinatorics
- **Problem:** Kazhdan-Lusztig polynomials, attached to pairs of elements in a Coxeter group and central in representation theory and geometry, were conjectured to depend only on the combinatorial shape of the interval between the two elements in the Bruhat order, not on the ambient group.
- **What it solves:** The full combinatorial invariance conjecture is resolved: isomorphic Bruhat intervals in arbitrary Coxeter systems have identical equal-parameter Kazhdan-Lusztig polynomials. The abstract order structure of the interval determines the polynomial, even when the intervals live in different Coxeter systems.

### 169 — Elementary positivity for chromatic quasisymmetric functions
- **Field:** Combinatorics
- **Problem:** The Shareshian-Wachs conjecture predicted that the chromatic quasisymmetric function of a natural unit interval graph, a q-refined symmetric function that counts proper colorings of the graph, expands with nonnegative polynomial coefficients in the elementary symmetric function basis.
- **What it solves:** The elementary-positivity part is resolved: those coefficients lie in the polynomials in q with nonnegative integer coefficients. The coefficients count explicitly described permutations, so the positivity has a direct combinatorial explanation rather than being a formal accident.

### 170 — The sharp logarithmic correction in off-diagonal Ramsey numbers
- **Field:** Combinatorics
- **Problem:** Let r(s,t) be the least N such that every graph on N vertices contains a clique of size s or an independent set of size t. For fixed s at least five, what is the exact logarithmic correction to the classical upper bound of order t^(s-1)?
- **What it solves:** It proves r(s,t) equals t^(s-1) divided by (log t)^(s-2+o(1)) as t grows, for every fixed s ≥ 5. The logarithmic exponent is therefore exactly determined and matches the classical upper bound at that scale. A companion paper treats r(5,t) specifically.

### 171 — The hypercube Ramsey number is linear in its vertex count
- **Field:** Combinatorics
- **Problem:** The Burr-Erdős hypercube Ramsey conjecture asked whether the two-color Ramsey number of the n-dimensional cube graph grows linearly in the cube's own number of vertices, which is 2^n.
- **What it solves:** The conjecture is resolved: the Ramsey number is Θ(2^n). Every red-blue coloring of the complete graph on a universal constant times 2^n vertices contains a monochromatic copy of the n-dimensional cube, and this order cannot be improved.

### 172 — Which point configurations are Euclidean Ramsey
- **Field:** Combinatorics
- **Problem:** Which finite point configurations are guaranteed to appear monochromatically, at their original size, in every finite coloring of sufficiently high-dimensional Euclidean space?
- **What it solves:** A complete classification is given: the property is an algebraic condition over the field generated by the configuration's coordinates. The same work disproves the Leader-Russell-Walters conjecture that every such configuration must sit inside a finite transitive set, a highly symmetric reference set.

### 173 — Seymour's second-neighborhood conjecture
- **Field:** Combinatorics
- **Problem:** Seymour conjectured that every nonempty finite oriented graph, one with no loops and no pair of edges pointing both ways between two vertices, has a vertex with at least as many vertices at directed distance exactly two as at directed distance one.
- **What it solves:** The conjecture is proved for arbitrary oriented graphs beyond the basic exclusions of loops and opposite edge pairs. Every such graph has a vertex whose second out-neighborhood is at least as large as its first.

### 174 — Thin spanning trees exist and can be built fast
- **Field:** Combinatorics
- **Problem:** Does every k-edge-connected graph contain a spanning tree that uses at most a constant times 1/k of the edges of every cut, and can such a tree be found efficiently?
- **What it solves:** The strong thin-tree conjecture is resolved constructively. Every finite loopless k-edge-connected multigraph on at least two vertices has a spanning tree meeting each cut in at most a universal C/k fraction of the cut's edges. A deterministic polynomial-time algorithm finds such a tree, even when parallel-edge multiplicities are given in binary.

### 175 — Integral and fractional expectation thresholds match, and Talagrand's convexity
- **Field:** Combinatorics
- **Problem:** For the question of when a random graph first contains a given pattern, researchers defined two threshold estimates, one integral and one fractional, and Talagrand conjectured precise relations between them, including a discrete-convexity statement.
- **What it solves:** The integral and fractional expectation thresholds are proved to differ by at most a universal constant factor, and Talagrand's discrete-convexity conjecture is resolved. As an application, the Ascoli-He-Park-Talagrand graph-decomposition conjecture follows: every graph's edges split into a universally bounded number of fixed pieces, each having containment threshold at most a universal constant times the original graph's integral expectation threshold. The pieces' embeddings need not agree on shared vertices.

### 176 — The second Kahn-Kalai conjecture
- **Field:** Combinatorics
- **Problem:** Kahn and Kalai conjectured that the probability threshold at which a random graph G(n,p) starts containing a fixed graph H is within a small logarithmic factor of a natural expectation-based estimate.
- **What it solves:** The second conjecture is proved: the appearance threshold is at most C times p_E times (1 + log2 h), where h is the number of edges of H and C is universal. Here p_E is the least edge density at which every subgraph of H has expected copy count at least one half.

### 177 — Bounded-degree coboundary expanders in every dimension
- **Field:** Combinatorics
- **Problem:** Beyond ordinary graphs and two-dimensional complexes, do bounded-degree expander analogues exist in higher dimensions, with expansion measured cohomologically?
- **What it solves:** For every d ≥ 3, arbitrarily large finite d-dimensional simplicial complexes are constructed with uniformly bounded vertex degrees and uniform coboundary expansion over the two-element field in every degree below d. With the known graph and two-dimensional cases, bounded-degree expanders now exist in every positive dimension.

### 178 — Deterministic nonbipartite Ramanujan graphs in every degree
- **Field:** Combinatorics
- **Problem:** Can one build, efficiently and deterministically, d-regular graphs with the best possible spectral expansion, where every nontrivial adjacency eigenvalue stays within ±2√(d-1), that are nonbipartite and exist at every large even vertex count?
- **What it solves:** For every fixed d ≥ 3, a simple d-regular nonbipartite Ramanujan graph is constructed on every sufficiently large even n, with every nonconstant adjacency eigenvalue strictly between -2√(d-1) and 2√(d-1). A deterministic algorithm outputs the full adjacency list in polynomial time, with the exponent depending on d.

### 179 — The circulant Hadamard conjecture
- **Field:** Combinatorics
- **Problem:** For which sizes do Hadamard matrices exist whose rows are cyclic shifts of the first row? These are square matrices with ±1 entries whose rows are mutually orthogonal, and the conjecture said only sizes 1 and 4.
- **What it solves:** Real circulant Hadamard matrices are proved to exist exactly in orders 1 and 4, resolving the conjecture. Combined with classical results on Barker sequences, this also pins down the lengths where a binary sequence has all nontrivial aperiodic autocorrelations of magnitude at most 1: exactly n in {2, 3, 4, 5, 7, 11, 13}.

### 180 — Barnette's Hamiltonian cycle conjecture
- **Field:** Combinatorics
- **Problem:** Barnette conjectured that every finite simple cubic, bipartite, planar graph that stays connected after removing any two vertices contains a cycle visiting every vertex exactly once.
- **What it solves:** The conjecture is proved. Every such graph is Hamiltonian. An equivalent formulation is also established: every three-edge path in a finite simple cubic, 3-vertex-connected, bipartite Pfaffian graph lies inside some Hamiltonian cycle.

### 181 — Every graph splits into linearly many cycles and edges
- **Field:** Combinatorics
- **Problem:** Erdős and Gallai conjectured that the edges of every n-vertex graph can be partitioned into O(n) pieces, each a simple cycle or a single edge.
- **What it solves:** The conjecture is proved with an absolute constant C: at most Cn cycles and edges suffice for every finite simple graph. The linear bound holds even for dense graphs, where previous approaches fell short.

### 182 — Power savings for sets avoiding polynomial differences
- **Field:** Combinatorics
- **Problem:** How large can a subset of {1,...,N} be if it avoids pairs whose difference equals a nonzero value of a fixed polynomial, for example perfect squares? The hard case is when the polynomial has a root modulo every modulus, a property called intersective, because then local obstructions do not thin the set.
- **What it solves:** For every fixed intersective polynomial of degree k ≥ 2 with positive leading coefficient, such a set has size at most a constant times N^(1-c_k), where c_k depends only on the degree. That is a power saving, the set is a genuine fraction thinner than N. A companion result gives the same kind of saving for values at prime arguments when the polynomial has a root coprime to every modulus, though the exponent may then depend on the polynomial. A separate paper treats square differences.

### 183 — Power savings for planar halving lines and k-sets
- **Field:** Combinatorics
- **Problem:** For an n-point set in the plane with no three points on one line, how many halving lines, lines splitting the remaining points evenly, or more generally k-sets, k-point subsets separable from the rest by a line, can it have?
- **What it solves:** The halving-line bound improves to O(n^(4/3-ε)) for an absolute ε > 0. More generally, such a set has at most O(n(k+1)^(1/3-ε0)) strictly separable k-subsets for 1 ≤ k ≤ n/2, with an absolute ε0 > 0. The constants and exponents are proved to exist but are not computed.

### 184 — Coloring and independence with forbidden subgraphs
- **Field:** Combinatorics
- **Problem:** The Alon-Krivelevich-Sudakov conjecture says a graph with large maximum degree Δ that avoids some fixed subgraph F can be colored with about Δ/log Δ colors. Separately, the Ajtai-Erdős-Komlós-Szemerédi independence conjecture predicts that a graph with no clique of size r and average degree d has an independent set of order n log d / d.
- **What it solves:** Both are proved in strong forms. The coloring conjecture holds in the stronger correspondence-coloring setting, where color compatibility between neighbors is prescribed edge by edge: O_F(Δ/log Δ) colors suffice. And for fixed r ≥ 4, every n-vertex K_r-free graph of average degree d ≥ 2 has an independent set of size at least a constant (depending on r) times n log d / d.

### 185 — Infinite matroid intersection and packing/covering can fail
- **Field:** Combinatorics
- **Problem:** Classical theorems of matroid theory describe when two matroids share a large common independent set (intersection) and when packing and covering numbers match. The question was whether these theorems extend to arbitrary infinite matroids.
- **What it solves:** The unrestricted infinite versions are disproved within ordinary set theory (ZFC), using two self-dual partitional matroids on a countably infinite ground set. The same examples answer negatively a question of Joó about partitional matroids. The examples are neither finitary nor cofinitary, so Nash-Williams's original finitary conjecture remains open.

### 186 — Sharp thresholds for graph and hypergraph properties
- **Field:** Combinatorics
- **Problem:** Friedgut and Kalai conjectured that every nontrivial monotone property of graphs, one preserved under relabeling, has a sharp threshold: the probability crosses from ε to 1-ε within a window of width about 1/(log n)^2, with an analogous prediction for hypergraphs.
- **What it solves:** The threshold-width conjectures are proved for graphs and for hypergraphs of fixed uniformity. For fixed ε between 0 and 1/2, the transition window has width O((log n)^-2) for graphs and O_r((log n)^(-r/(r-1))) for r-uniform hypergraphs with r ≥ 3. The hypergraph influence bound used in the proof also applies to nonmonotone properties.

### 187 — Maker wins Snaky in 21 moves
- **Field:** Combinatorics
- **Problem:** In the achievement game on the empty infinite square grid, where two players alternately claim one free cell and Maker wins by claiming all six cells of the Snaky shape, a particular six-cell figure, can Maker force a win when translated, rotated, and reflected copies all count?
- **What it solves:** The Snaky achievement problem is settled: Maker, moving first, can force the Snaky within 21 of Maker's own moves. The result covers all placements of the shape, since translations, rotations, and reflections count as wins.

### 188 — The sharp constant in random triangle removal
- **Field:** Combinatorics
- **Problem:** Start with the complete graph on n vertices and repeatedly delete a uniformly chosen remaining triangle, removing its three edges. When no triangles remain, how many edges are left, with the exact leading constant?
- **What it solves:** The terminal edge count is asymptotic to n^(3/2)/(2√2), and the result holds with mean-square convergence after normalization by n^(3/2). This proves the triangle case of the Joos-Kühn sharp-constant conjecture for random greedy packing processes.

### 189 — Exact cycle-clique Ramsey numbers
- **Field:** Combinatorics
- **Problem:** Erdős, Faudree, Rousseau, and Schelp conjectured the exact number of vertices that forces every red-blue edge-coloring of a complete graph to contain either a red cycle of length m or a blue clique of size n.
- **What it solves:** The conjecture is proved: R(C_m, K_n) = (m-1)(n-1) + 1 for every m ≥ n ≥ 3, with the single exception R(C_3, K_3) = 6. This gives the exact threshold for forcing a red m-cycle or a blue n-clique.

### 190 — Matrix removal needs more than polynomial savings
- **Field:** Combinatorics
- **Problem:** Removal-type statements say that a structure with few copies of a fixed pattern becomes pattern-free after a small change. Does such a polynomial-type relation hold for ordered binary matrices, where a copy of a fixed 0-1 pattern must preserve row and column order and match both zeros and ones?
- **What it solves:** It fails for one fixed 66-by-66 zero-one pattern. Matrices exist whose pattern copy density is smaller than every proposed polynomial bound in the distance to pattern-freeness, yet which need many entry changes to remove all copies. So no polynomial removal lemma holds for ordered binary matrices in general.

### 191 — A power improvement in the Heilbronn triangle problem
- **Field:** Combinatorics
- **Problem:** Place n points in a unit square. Any three of them form a triangle, and the smallest such triangle has some area. How large can that smallest area be made, no matter how cleverly the points are placed? Heilbronn's triangle problem asks this, and the conjectured answer was about 1/n^2.
- **What it solves:** The work builds, for every large n, a configuration of n points where every triangle determined by three of the points has area at least n^(-2+c), for one fixed absolute constant c greater than zero. That beats the old best bound by an actual power of n. Since the conjecture said the truth was essentially 1/n^2, the construction disproves that conjecture.

### 192 — A counterexample to the Gopalan–Servedio conjecture
- **Field:** Combinatorics
- **Problem:** A Boolean function reads input bits and outputs a value. Its degree-1 Fourier coefficients measure how much the function correlates with individual input bits. Gopalan and Servedio conjectured this total signed correlation is at most a constant times the square root of the function's polynomial degree.
- **What it solves:** The work disproves that square-root bound. For every constant C, it produces a sign-valued Boolean function whose total signed correlation with individual input bits exceeds C times the square root of its degree. The violation can be as large as one likes, so no universal constant multiple of the square root can work.

## Algebra

### 193 — Serre's intersection-multiplicity conjecture
- **Field:** Algebra
- **Problem:** When two geometric objects meet inside a well-behaved (regular) space, Serre defined an intersection multiplicity, a single number built from modules over a regular local ring, that captures how they intersect. He conjectured this number is strictly positive whenever both objects are nonzero and they meet in the expected finite way.
- **What it solves:** The proof shows the intersection multiplicity is strictly positive whenever the tensor product of the two finitely generated modules has finite length and their dimensions add up correctly. This settles the positivity part of Serre's conjecture in full generality. It also covers the hard ramified mixed-characteristic cases that earlier approaches could not reach.

### 194 — Lech's multiplicity conjecture
- **Field:** Algebra
- **Problem:** The Hilbert–Samuel multiplicity of a local ring is a number measuring the size of its singularity. Lech conjectured that a flat local homomorphism from one nonzero Noetherian local ring to another never decreases this number, that is, the multiplicity of the source is at most the multiplicity of the target.
- **What it solves:** The work proves exactly that inequality for every flat local homomorphism of nonzero Noetherian local rings. This resolves Lech's conjecture in all dimensions and in every characteristic, so multiplicity is now known to grow monotonically along these maps.

### 195 — A counterexample to the small Cohen–Macaulay module conjecture
- **Field:** Algebra
- **Problem:** A maximal Cohen–Macaulay module is, loosely, the best-behaved kind of module over a local ring, one that sees the ring's full dimension. The small Cohen–Macaulay module conjecture held that every complete local ring, and even every complete local domain, carries such a module.
- **What it solves:** The work constructs a three-dimensional complete Noetherian normal local domain over the complex numbers that has no nonzero finitely generated maximal Cohen–Macaulay module at all. A three-dimensional local domain essentially of finite type over the complex numbers with the same property is also built. Together these disprove the domain form of the conjecture.

### 196 — A counterexample to Kaplansky's zero-divisor conjecture
- **Field:** Algebra
- **Problem:** Given a group, its group algebra over a field replaces numbers with formal sums of group elements. Kaplansky's zero-divisor conjecture said that if the group is torsion-free (no element has finite order except the identity), then the group algebra over any field has no zero divisors, meaning two nonzero elements can never multiply to zero.
- **What it solves:** The work builds a finitely presented torsion-free group whose group algebra over the field with two elements does have nonzero zero divisors. The group even has a finite two-dimensional classifying space, a finite topological model encoding it, so the counterexample is as tame as these things get. This settles the conjecture negatively.

### 197 — Nonsofic groups and group-ring counterexamples
- **Field:** Algebra
- **Problem:** Several of Kaplansky's conjectures about group rings predicted good behavior for torsion-free groups. Direct finiteness asks whether "AB = 1 forces BA = 1" in a group ring. Gottschalk's surjunctivity conjecture asked whether every injective cellular automaton on a group is automatically surjective. The Determinant Conjecture predicted Fuglede–Kadison determinants of such matrices are either 1 or 0.
- **What it solves:** The work constructs a finitely presented torsion-free nonsofic group (nonsofic means it cannot be approximated by finite symmetric groups) whose group algebra over the two-element field is not directly finite, so Kaplansky's direct-finiteness conjecture fails even without torsion. Companion examples give injective but nonsurjective cellular automata on the full configuration space, refuting Gottschalk's conjecture. A further example is a matrix over an integral group ring, invertible over the rational group ring, whose Fuglede–Kadison determinant is strictly between zero and one, disproving the unrestricted Determinant Conjecture.

### 198 — A counterexample to the little finitistic-dimension conjecture
- **Field:** Algebra
- **Problem:** For a finite-dimensional algebra, the little finitistic dimension is the largest projective dimension among its finite-dimensional modules that have finite projective dimension. Projective dimension measures how many steps a projective resolution of a module needs. The little finitistic-dimension conjecture predicted this supremum is always finite.
- **What it solves:** The work constructs a finite-dimensional algebra over the complex numbers whose finite-dimensional modules of finite projective dimension have unbounded projective dimensions. So the little finitistic dimension is infinite for this algebra, and the conjecture is false.

### 199 — Counterexamples to conjectures of Auslander–Reiten, Tachikawa, and Nakayama
- **Field:** Algebra
- **Problem:** Several long-standing conjectures in the representation theory of finite-dimensional algebras claimed that vanishing homological conditions force strong structural conclusions. These include the Auslander–Reiten conjecture, the Gorenstein-projective conjecture, Tachikawa's second conjecture, three Nakayama conjectures, the Auslander–Gorenstein conjecture, and the Wakamatsu tilting conjecture.
- **What it solves:** The work builds finite-dimensional algebras over a characteristic-two rational function field that disprove the Auslander–Reiten and Gorenstein-projective conjectures and Tachikawa's second conjecture. An associated endomorphism algebra also disproves the classical, generalized, and strong Nakayama conjectures, the Auslander–Gorenstein conjecture, and the Wakamatsu tilting conjecture. The counterexamples survive any extension of the base field, so they are not artifacts of a small ground field.

### 200 — Eisenbud–Green–Harris and lex-plus-powers in characteristic zero
- **Field:** Algebra
- **Problem:** Given a homogeneous ideal in a polynomial ring, one can ask which ideal shape is the most complicated, in the sense of graded Betti numbers, once the Hilbert function (the dimensions of each graded degree) is fixed. The Eisenbud–Green–Harris and lex-plus-powers conjectures predicted that the extreme examples are ideals generated by pure powers of the variables together with the lexicographically first remaining monomials.
- **What it solves:** Both conjectures are proved over every field of characteristic zero. Any homogeneous ideal that contains a regular sequence, of arbitrary length and with degrees at least two, admits a lex-plus-powers ideal with the same Hilbert function and graded Betti numbers no smaller. So the most symmetric monomial shape really does maximize the homological complexity in this setting.

### 201 — A counterexample to Kurosh's division-ring problem
- **Field:** Algebra
- **Problem:** A division ring is like a field except multiplication need not commute. Kurosh asked whether a division ring that is algebraic over its center and generated by finitely many elements over the center must be finite-dimensional over the center. This is a local-finiteness question in the noncommutative setting.
- **What it solves:** The work constructs a countable division ring of characteristic zero that is algebraic over its center and generated by just two elements over that center, yet has infinite dimension over it. This answers Kurosh's problem negatively: algebraicity plus finite generation over the center does not force finite dimension.

### 202 — The blockwise Alperin weight conjecture
- **Field:** Algebra
- **Problem:** In modular representation theory, the representations of a finite group in characteristic p organize into blocks. Alperin's weight conjecture predicts that for each block, the number of irreducible Brauer characters (the ordinary irreducible characters reduced mod p) equals the number of conjugacy classes of a local combinatorial object called a weight.
- **What it solves:** The numerical blockwise form of the conjecture is proved for every prime and every finite group. The count of irreducible Brauer characters in any block now provably matches the count of its weight classes, connecting a global character count to local subgroup data across all groups at once.

### 203 — Donovan's conjecture over fields and discrete valuation rings
- **Field:** Algebra
- **Problem:** Blocks of finite group algebras with the same local structure were expected to fall into finitely many Morita equivalence classes (equivalence of module categories). Donovan's conjecture said that over a fixed algebraically closed field of characteristic p, blocks whose defect group has bounded order come in only finitely many Morita classes.
- **What it solves:** The conjecture is proved over each fixed algebraically closed field of characteristic p, for every prime p. The integral form is also proved over each fixed complete discrete valuation ring of mixed characteristic whose residue field is algebraically closed. So bounding the defect group now genuinely bounds the block up to Morita equivalence, both mod p and integrally.

### 204 — Tensor saturation for even spin groups
- **Field:** Algebra
- **Problem:** For a compact Lie group, take three irreducible representations. If some tensor power rule allows invariants (a nonzero invariant vector) at scaled-up highest weights, does it allow them at the original weights? The saturation constant measures the dilation factor always needed, and the simply-laced saturation conjecture predicted this constant is 1 for all simply-laced types.
- **What it solves:** Saturation factor one is proved for the even spin groups Spin(2n) with n at least 2. If three dominant integral weights sum to a point of the root lattice and an invariant exists at any common positive integral dilation of the weights, then an invariant already exists at the original weights. This finishes the type-D case of the simply-laced saturation conjecture.

### 205 — Saxl's conjecture and universal tensor squares
- **Field:** Algebra
- **Problem:** A staircase representation of a symmetric group is the irreducible representation labeled by a staircase shape, a partition of the form (k, k-1, ..., 2, 1). Saxl conjectured that its tensor square, the space formed by pairing the representation with itself, contains every irreducible representation of that symmetric group.
- **What it solves:** Saxl's conjecture is proved. The tensor square of every staircase representation is universal in this sense. The work also proves a stronger statement: every symmetric group on n letters, except for n equal to 2, 4, or 9, has at least one irreducible representation whose tensor square contains all irreducibles.

### 206 — Finite lattice representation: counterexamples and undecidability
- **Field:** Algebra
- **Problem:** Every finite algebra has a congruence lattice, the lattice of its compatible equivalence relations ordered by refinement. The finite lattice representation problem asked whether every finite lattice arises this way from some finite algebra.
- **What it solves:** Some finite lattices are not congruence lattices of any finite algebra, so the representation problem has a negative answer. The work goes further and proves undecidability: no algorithm can decide, given a finite lattice, whether it has such a representation. No algorithm can decide either whether a given finite lattice is a full subgroup interval of a finite group.

### 207 — The l1-Bass and complex Bass trace conjectures
- **Field:** Algebra
- **Problem:** Bass's trace conjecture predicts that for an idempotent matrix (a matrix equal to its own square) over a group ring, the coefficients of its trace vanish on every conjugacy class except the identity one. Versions ask this for l1 group algebras (summable functions on the group) and for complex group rings.
- **What it solves:** The l1-Bass conjecture is proved for every discrete group: the Hattori–Stallings trace of an idempotent matrix over the l1 group algebra is supported on finitely many conjugacy classes of finite-order elements. The algebraic companion proves the integral Bass trace conjecture and Kaplansky's idempotent conjecture, the claim that group rings of torsion-free groups have no nontrivial idempotents, over every commutative unital ring of characteristic zero.

### 208 — The finite Benson–Etingof–Ostrik conjecture
- **Field:** Algebra
- **Problem:** In positive characteristic p, ordinary vector spaces behave badly for representation-theoretic purposes, and higher Verlinde categories are proposed replacements. Benson, Etingof, and Ostrik conjectured that every finite symmetric tensor category in characteristic p admits a faithful, exact, symmetric comparison functor into some higher Verlinde category.
- **What it solves:** The finite case is proved. Every finite symmetric tensor category over an algebraically closed field of characteristic p greater than zero admits such a fiber functor into a higher Verlinde category, with the level allowed to depend on the category. The theorem includes characteristic two, where many standard tools fail.

### 209 — Integral counterexamples to Gersten's conjecture
- **Field:** Algebra
- **Problem:** Gersten's conjecture predicts that algebraic K-theory classes of a regular local ring are detected by passing to its fraction field; the restriction map should be injective. Rationally this is known, so the subtle question is injectivity with integral coefficients.
- **What it solves:** Unrestricted integral Gersten injectivity is disproved in degrees 3 and 5. Two explicit two-dimensional ramified regular local rings of mixed characteristic (0,5) carry nonzero integral K-theory classes that become zero over their fraction fields. So integral torsion can hide from the fraction field, and the conjecture fails without restrictions.

### 210 — Foulkes' conjecture for sixth powers and quadratic stabilization
- **Field:** Algebra
- **Problem:** Sym^a(Sym^b V) means first taking symmetric b-th powers of a vector space V and then symmetric a-th powers of the result. Foulkes' conjecture predicts that whenever a is at most b, the smaller-first version embeds equivariantly (compatibly with all linear changes of coordinates) into the larger-first version.
- **What it solves:** The sixth case is proved: Sym^6(Sym^b V) embeds into Sym^b(Sym^6 V) for every b at least 6 and every finite-dimensional complex V. More generally, the canonical multiplication map from Sym^b(Sym^a V) to Sym^a(Sym^b V) is shown to be surjective whenever a is at least 2 and b is at least a(a-1). This threshold is quadratic in a and does not depend on the dimension of V, a stabilization phenomenon physicists had anticipated.

## Probability and statistical mechanics

### 211 — Geometry, diffusion, and spectra of random planar maps
- **Field:** Probability and statistical mechanics
- **Problem:** Random planar maps are random graphs drawn on a surface, weighted by statistical mechanics models such as the Fortuin–Kasteleyn (FK) random cluster model with parameter q. The question is what continuous random surface geometry, random walk behavior, and spectrum these maps converge to as the number of vertices grows.
- **What it solves:** Critical FK planar maps converge to Liouville quantum gravity spheres when q is between 0 and 4, and to the Brownian continuum random tree when q exceeds 4. This proves a sharp geometric transition from surface-like to tree-like behavior at q = 4. For FK-Ising and spanning-tree-weighted maps, random walks started from their stationary distribution converge to Liouville Brownian motion on the limiting sphere, and the FK-Ising case also gives convergence of eigenvalues and heat traces.

### 212 — No bigeodesics and smooth limit shapes in planar first-passage percolation
- **Field:** Probability and statistical mechanics
- **Problem:** In first-passage percolation, edges of the plane grid get random travel times, and geodesics are paths of minimal total travel time between their endpoints. A bigeodesic is a path that is infinite in both directions while staying shortest-path everywhere. It was open whether planar first-passage percolation admits any bigeodesic.
- **What it solves:** No bigeodesics exist for independent identically distributed nonnegative nonatomic edge weights, assuming the minimum of four weights has finite second moment. For exponential weights, the limit shape, the large-scale boundary of the region reached by a given time, is strictly convex with a continuously differentiable boundary. The same differentiability holds for every Gamma distribution of weights.

### 213 — No infinite critical clusters on quasi-transitive graphs
- **Field:** Probability and statistical mechanics
- **Problem:** In percolation, edges or vertices of a graph are randomly opened, and an infinite connected component can appear past a critical probability. The Benjamini–Schramm criticality conjecture says that at the critical probability itself, no infinite cluster exists, at least on graphs where percolation can happen at all.
- **What it solves:** The conjecture is resolved for bond percolation on every infinite, connected, locally finite, quasi-transitive graph whose critical probability is below one: at criticality there is almost surely no infinite cluster. The family of results also establishes the same conclusion for both nearest-neighbor bond and site percolation on the three-dimensional integer lattice.

### 214 — The Benjamini–Schramm nonuniqueness conjecture
- **Field:** Probability and statistical mechanics
- **Problem:** Percolation has two thresholds: the probability where an infinite cluster first appears, and the higher one where it becomes unique. Benjamini and Schramm conjectured that on every nonamenable quasi-transitive graph (a graph with exponential-volume growth and lots of symmetry), these two thresholds genuinely differ.
- **What it solves:** The strict inequality between the two thresholds is proved for Bernoulli bond percolation on every infinite, connected, locally finite, nonamenable, quasi-transitive graph. So there is a real range of probabilities where infinitely many infinite clusters coexist. A stronger operator bound in the same work also establishes the critical triangle condition, a key hypothesis for mean-field behavior.

### 215 — Massive continuum limits and exact mass asymptotics for planar O(n) models
- **Field:** Probability and statistical mechanics
- **Problem:** In the two-dimensional O(n) model, each lattice site carries a unit vector in n dimensions, and neighbors prefer alignment. The questions are whether the classical O(3) model has a rigorous continuum limit as a quantum field theory, what its mass gap (the energy needed to create the lightest excitation) is, and whether spin correlations decay exponentially at positive temperature.
- **What it solves:** The canonical continuum limit of the nearest-neighbor O(3) model is constructed: a non-Gaussian local relativistic theory with a unique vacuum state and a positive mass gap. For the square-lattice O(4) model, the exact leading asymptotic of the full transfer gap is found, namely the mass behaves like 32 times e to the (pi/4 - 1/2) times sqrt(beta) times e to the (-pi beta). The family also proves exponential decay of spin correlations for every nearest-neighbor planar O(n) model with n at least 3, at every positive temperature.

### 216 — Critical logarithmic corrections and BKT scaling for the planar XY model
- **Field:** Probability and statistical mechanics
- **Problem:** The planar XY model places an angle (a spin on a circle) at each lattice site. Physics predicts that at its critical temperature, spin correlations decay like a power law times a logarithmic correction, and that the correlation length diverges with the special exponential rate of the Berezinskii–Kosterlitz–Thouless (BKT) transition. Neither had been proved.
- **What it solves:** For the square-lattice nearest-neighbor cosine XY model, the critical correlations along an axis are proved to behave like a constant times r^(-1/4) times (log r)^(1/8), and the BKT law is proved: the product of sqrt(beta_c - beta) and log of the correlation length tends to a positive constant, after a free-box thermodynamic limit. For a broad class of square-symmetric interactions containing nearest neighbors, discrete Gaussian height fields converge to Gaussian fields throughout the rough phase, including at its threshold, along a sequence of torus sizes growing geometrically. The center-magnetization and spin-field results keep the height, renormalization, and field-input assumptions stated in the papers.

### 217 — The low-temperature Sherrington–Kirkpatrick fluctuation law
- **Field:** Probability and statistical mechanics
- **Problem:** The Sherrington–Kirkpatrick model puts Ising spins all-to-all coupled with independent Gaussian random strengths. In the low-temperature phase, statistical physics predicted that the free energy of an n-spin system fluctuates on the scale n^(1/6), but the true fluctuation scale and limiting distribution were open.
- **What it solves:** For every fixed inverse temperature greater than 1, the fluctuation scale and limiting law of the zero-field Gaussian SK log partition function are determined. The variance is asymptotic to a positive constant (depending on temperature) times n^(1/3), which confirms the predicted n^(1/6) standard-deviation scale. With exact centering and standardization, the whole sequence converges to a single nondegenerate law characterized uniquely by the theory.

### 218 — Conformal universality for weakly interacting and disordered Ising models
- **Field:** Probability and statistical mechanics
- **Problem:** The critical square-lattice Ising model has universal scaling limits: bulk correlation limits and interfaces converging to the random fractal curve SLE_3. Universality asks whether these limits survive when the model is modified by small extra interactions or by random noise in the couplings.
- **What it solves:** Weak finite-range, square-symmetric, even multispin perturbations preserve the critical bulk spin and energy limits. Weak square-symmetric contour interactions also give chordal SLE_3 interface limits. When iid bond disorder of any fixed bounded, nondegenerate, mean-zero law is added with sufficient smallness, the critical spin interfaces still converge to the same SLE_3 law, in probability over the random environment. This is a quenched (frozen disorder) universality statement.

### 219 — GOE universality for random regular graphs with weak disorder
- **Field:** Probability and statistical mechanics
- **Problem:** The bulk eigenvalue statistics of large random matrices are predicted to follow the Gaussian orthogonal ensemble (GOE), the law of symmetric random matrices with Gaussian entries. For adjacency matrices of uniform random d-regular graphs with fixed degree, this fixed-energy form of the prediction was open, including for cubic graphs.
- **What it solves:** For every fixed degree of at least 3, the point process of bulk adjacency eigenvalues of a uniform simple random d-regular graph converges to the GOE law, cubic graphs included. The same fixed-energy universality survives when a sufficiently weak iid uniform random number is added to each diagonal entry, throughout any compact energy band strictly inside the clean spectral edges. So weak Anderson-type disorder does not disturb bulk eigenvalue statistics here.

### 220 — Directional zero–one laws and ballisticity in random environments
- **Field:** Probability and statistical mechanics
- **Problem:** A random walk in a random environment moves on the grid with transition probabilities chosen randomly and frozen. Does the walker escape to infinity in a given direction with probability zero or one, and does such directional escape force genuine directed motion (a nonzero average velocity)? These were the directional zero–one law and ballisticity problems.
- **What it solves:** In dimension at least 3, directional escape has probability zero or one for iid strictly elliptic nearest-neighbor environments, and also for stationary ergodic environments with finite-range dependence under uniform ellipticity. In dimensions at least 2 with iid uniformly elliptic environments, almost-sure directional transience implies a deterministic limiting velocity whose projection in that direction is positive. This resolves the ballisticity conjecture: transient in some direction means genuinely ballistic in that direction.

### 221 — The Mézard–Parisi formula for diluted spin glasses
- **Field:** Probability and statistical mechanics
- **Problem:** Diluted spin glasses, such as random constraint satisfaction problems, have interactions placed by a random sparse pattern. Mézard and Parisi predicted their limiting free energy via a hierarchical cavity formula built from finite-depth trial distributions on trees. Proving it required handling models where standard Gaussian-based techniques fail.
- **What it solves:** The Mézard–Parisi hierarchical cavity formula is proved for Poisson-diluted even-arity Ising models that satisfy the Panchenko–Talagrand factorization and positivity assumptions, assuming only first-moment integrability. The limiting free energy equals the infimum over finite-depth hierarchical trial laws. Covered cases include the Viana–Bray model, symmetric diluted even-spin models, and weighted soft even-K satisfiability.

### 222 — Perceptron free energies and microscopic jamming
- **Field:** Probability and statistical mechanics
- **Problem:** A perceptron stores random patterns by choosing weights, either Ising weights (plus or minus one) or spherical weights (a continuous vector on a sphere). Questions: what is the exact thermodynamic free energy at finite temperature, and what happens at the jamming point where solutions first become feasible?
- **What it solves:** Finite-temperature variational free energies are determined for Gaussian Ising perceptrons with bounded Borel log-potentials and Gaussian spherical perceptrons with bounded continuous potentials, at every positive pattern density. A spherical extension handles more general disorder that is bi-orthogonally invariant, with compact limiting singular-value distributions and no outliers. At margin -1, the spherical model with a quadratic penalty shows a sharp feasibility threshold and limiting laws for the constraint gap and force size, with system size, zero temperature, and critical density taken as limits in that order.

### 223 — Conformal limits of square-lattice random-cluster interfaces
- **Field:** Probability and statistical mechanics
- **Problem:** At its critical point, the square-lattice random-cluster (FK) model with cluster weight q should have interfaces described by the canonical random fractal curve SLE, with parameter determined by q, and a full nested family of loops described by the conformal loop ensemble CLE. This was proved only for Ising-type cases before.
- **What it solves:** Chordal SLE_kappa limits are proved for critical square-lattice FK interfaces for every q between 0 and 4, with kappa equal to 4 pi divided by arccos(-sqrt(q)/2). Bounded Jordan domains suffice when q is at least 1, and smooth Jordan domains when q is below 1, under stated marked-boundary approximations. For q between 1 and 4, the complete ensemble of nested plane loops converges to CLE_kappa.

### 224 — Critical and near-critical universality for Voronoi percolation
- **Field:** Probability and statistical mechanics
- **Problem:** In Poisson–Voronoi percolation, random points fill the plane, their Voronoi cells are colored open or closed, and one asks for crossing probabilities of regions. Proving Cardy's formula (the exact conformal expression for crossing probabilities at criticality) for this dependent-percolation model was open, as was near-critical universality.
- **What it solves:** Cardy's formula is proved for annealed critical Poisson–Voronoi crossing probabilities in every bounded Jordan quadrilateral. Near criticality, normalizing each model by its own expected number of pivotal points in a unit square, the conditional joint laws of crossing thresholds for rational polygonal quadrilaterals converge, in probability over the environment, to the triangular-lattice reference law. This establishes quenched near-critical universality for crossing thresholds.

### 225 — Gaussian free field limits for the balanced six-vertex model
- **Field:** Probability and statistical mechanics
- **Problem:** The six-vertex model assigns arrow configurations to grid edges with weights a, b, c, and its height function records accumulated arrow flow. The question is whether the height field of the balanced model (a = b = 1) converges, in the whole regime 0 < c at most 2, to the Gaussian free field, the canonical random generalized surface.
- **What it solves:** Convergence to the Gaussian free field is proved for the balanced square-lattice six-vertex height field across the full range including the difficult endpoint c = 2, with the infinite-plane state defined through balanced-torus limits. The exact variance multiplier is identified as 1/arcsin(c/2), relative to unit height increments and the standard logarithmic Green kernel.

### 226 — The double-dimer CLE4 conjecture in the half-plane
- **Field:** Probability and statistical mechanics
- **Problem:** Superimpose two independent perfect matchings (dimer coverings) of a square grid region. The union forms closed loops. The double-dimer scaling-limit conjecture predicted these loops converge to the nested conformal loop ensemble CLE4. Previous results covered only loop observables, not the loops themselves.
- **What it solves:** The half-plane Temperleyan form of the conjecture is resolved. The complete loop ensemble of two independent dimer coverings of the Temperleyan square lattice converges to nested CLE4. The convergence matches every macroscopic loop as an unparametrized curve, which upgrades prior observable-level convergence to convergence of the actual random curves.

### 227 — The dynamical phase transition in the Sherrington–Kirkpatrick model
- **Field:** Probability and statistical mechanics
- **Problem:** Run heat-bath (Glauber) dynamics on the Sherrington–Kirkpatrick spin glass, updating each spin at rate one. How long does it take to reach equilibrium as the number of spins n grows, above, at, and below the critical temperature? Physics predicted a dynamical phase transition at criticality that lacked proof.
- **What it solves:** For fixed inverse temperature below 1, worst-start cutoff on the log n scale is proved. At the critical temperature, the mixing time is n^(2/3+o(1)). Above criticality, mixing from a fixed configuration drawn from the Gibbs state takes stretched-exponential time, in probability over the disorder. At criticality, rescaled stationary and quench autocorrelation processes converge to universal random limits for both Gaussian and Rademacher disorder, and the quench limit relaxes to the stationary one.

### 228 — Continuum phase transitions for radial pair potentials
- **Field:** Probability and statistical mechanics
- **Problem:** Do classical particles in three-dimensional continuous space, interacting only through a fixed distance-dependent pair potential, admit a genuine first-order phase transition? Simon's continuum problem asked for a stable pair potential whose thermodynamics shows such a transition, especially one with a well-behaved potential.
- **What it solves:** Stable radial pair potentials are constructed whose equilibrium free energy has a derivative jump at one temperature, across an entire open interval of densities. That jump is precisely a first-order phase transition. One example potential has a divergent repulsive core; the other is bounded and continuous with an integrable power-law tail, and this bounded one realizes the kind of transition Simon's problem sought.

### 229 — Exact reconstruction thresholds for three and four state color spreading on trees
- **Field:** Probability and statistical mechanics
- **Problem:** How noisy can a tree-shaped information channel get before the color at the root becomes impossible to guess from the colors at the far-out leaves?
- **What it solves:** For a channel that spreads one of three or four colors down a tree, the work pins down the exact dividing line: the root can be guessed better than chance exactly when d times lambda squared exceeds 1, and guessing fails right at equality. Here d is the tree's branching number and lambda measures how strongly the channel favors keeping the same color. The result covers regular trees and random Poisson-family trees, and the three-state case also settles the exact point where community detection becomes possible in the symmetric three-community stochastic block model.

### 230 — An exact size gauge for SLE curves
- **Field:** Probability and statistical mechanics
- **Problem:** Schramm asked for the correct ruler for measuring the size of the random fractal curve drawn by chordal Schramm-Loewner evolution (SLE), the canonical random interface in the plane.
- **What it solves:** For SLE with parameter kappa between 0 and 8, the curve has Hausdorff dimension d = 1 + kappa/8, and ordinary d-dimensional length is the wrong gauge. The work supplies the exact corrected gauge, r^d times a double-logarithmic factor, and shows it gives every interior stretch of the curve a size that is positive but finite. It also shows the whole curve inside a bounded disk has finite average size.

### 231 — The free uniform spanning forest can be built from independent labels
- **Field:** Probability and statistical mechanics
- **Problem:** Can the free uniform spanning forest of an infinite graph be produced by a rule that reads independent random labels on the vertices, uses no distinguished root, and adds no extra randomness? Such a construction is called a factor of IID.
- **What it solves:** The answer is yes on every infinite connected graph where each vertex has finitely many neighbors. One rule does it, and the rule respects relabelings of the graph. The same method also proves that a broad family of dependent 0-1 processes on countable groups, the strongly Rayleigh ones that are translation invariant, are factors of IID. That includes many invariant determinantal processes.

### 232 — Gaussian free field limits and SLE interfaces for lattice height models
- **Field:** Probability and statistical mechanics
- **Problem:** Do random stepped surfaces on the triangular lattice approach the Gaussian free field, the standard random generalized surface, and do their boundary lines between height levels approach SLE, as Schramm predicted for real-valued height models?
- **What it solves:** The work proves the Gaussian free field limit for two triangular-lattice integer height models, one with odd heights and two-arc boundary data, one with integer Lipschitz heights and a fixed weight. It also proves a Gaussian limit for real-valued Lipschitz heights. For that real model, with the boundary heights tuned to opposite values, the interface between levels converges to chordal SLE with parameter 4. That confirms Schramm's real-field interface prediction.

### 233 — The combined critical limit of the Ashkin-Teller model
- **Field:** Probability and statistical mechanics
- **Problem:** The Ashkin-Teller model is a two-layer spin system with a whole line of critical points. What do its height function and its two families of current clusters converge to together, along that whole line, including the four-state Potts point?
- **What it solves:** The work identifies the joint limit. On nice bounded planar regions with suitable lattice approximations and standard boundary conditions, the height converges to the Gaussian free field that physics predicts. At the same time both cluster collections converge to the natural nested level-set sets built from that same field, keeping the full nesting structure at every depth rather than only the outermost layer.

### 234 — Exact free energy for a class of Ising spin glasses at every temperature
- **Field:** Probability and statistical mechanics
- **Problem:** What is the exact limiting pressure, that is the normalized free energy, of mean-field Ising spin glasses whose coupling randomness is invariant under orthogonal changes of basis, at every fixed temperature?
- **What it solves:** The work gives a variational formula that is exact for the limiting pressure, both with probability one and on average. The coupling matrix is a uniformly random rotation of a fixed list of eigenvalues whose distribution approaches a compactly supported limit, with the extreme eigenvalues approaching the edges of that support. Letting the temperature go to zero then yields the ground-state energy at zero external field.

### 235 — Thresholds, variance, and computability for random 3-SAT and k-SAT
- **Field:** Probability and statistical mechanics
- **Problem:** Random k-SAT is the model where k-CNF formulas are drawn at random. Does a sharp satisfiability threshold exist as the number of variables grows, and can that threshold number actually be computed?
- **What it solves:** For formulas built from independent uniformly signed proper clauses drawn with replacement, the work proves a finite and positive limiting threshold exists for every fixed k at least 3. It also proves the variance of the hitting time, the clause count at which the formula becomes unsatisfiable, grows linearly in the number of variables, and it proves the 3-SAT threshold is a computable number. The catalog credits Gaia Carenini with independent priority on the existence of the threshold, and this family supplies a second proof plus the sharper variance and computability statements.

### 236 — When the free Ising state on a regular tree comes from independent labels
- **Field:** Probability and statistical mechanics
- **Problem:** For the ferromagnetic Ising model with no external field on the infinite d-regular tree, using free boundary conditions, when is the resulting infinite-volume state obtainable from independent random vertex labels by a rootless rule? That is the ferromagnetic case of a question of Lyons.
- **What it solves:** Exactly when the hyperbolic tangent of the inverse temperature beta is at most (d-1) to the power minus one half, with equality included, for d at least 3. The construction uses no root and is equivariant, up to a null set, for each fixed symmetry of the tree.

### 237 — Honeycomb self-avoiding walks have diameter exponent three quarters
- **Field:** Probability and statistical mechanics
- **Problem:** How wide is a uniformly chosen n-step self-avoiding walk on the honeycomb lattice, meaning a walk that never visits the same vertex twice? Nienhuis predicted from physics that its diameter, the largest distance between two of its points, grows like n to the three quarters.
- **What it solves:** The work proves that prediction up to a subpolynomial factor: the diameter is n to the power 3/4 plus o(1). It also shows the local mass and covering numbers, which count how much of the lattice the walk touches and how many small sets cover it, have exponent 4/3. These bounds hold simultaneously across scales for every sufficiently large fixed length, with probability as close to one as any fixed polynomial rate demands.

### 238 — The Thorp shuffle mixes in logarithmically many steps
- **Field:** Probability and statistical mechanics
- **Problem:** The Thorp shuffle is a card shuffling scheme. How many physical shuffles does it take to bring a deck of N cards close to uniformly random?
- **What it solves:** For decks of size N = 2^d, the work proves the answer is on the order of log N shuffles, which settles the optimal mixing order for those deck sizes. The guarantee is in total variation distance, it starts from the worst possible initial ordering, and it applies to the whole permutation of the deck rather than only to where individual cards land.

### 239 — The exact singularity rate for random symmetric sign matrices
- **Field:** Probability and statistical mechanics
- **Problem:** Take a symmetric random matrix whose entries on and above the diagonal are independent and equal to plus or minus one. How likely is it to be singular, in the sense of an exact exponential rate as the size grows?
- **What it solves:** With unbiased signs the probability that the n-by-n matrix is singular is (1/2 plus a vanishing error) to the power n. With a fixed bias p other than 1/2, the rate is (p squared plus (1 minus p) squared, plus a vanishing error) to the power n. In the biased case the dominant way to become singular is for two rows to agree.

## Mathematical logic

### 240 — Shelah's eventual categoricity conjecture
- **Field:** Mathematical logic
- **Problem:** An abstract elementary class is a broad framework for a class of mathematical structures closed under substructure-like relations. Shelah conjectured that if such a class has exactly one structure, up to isomorphism, in some very large size, then it must have exactly one in every larger size.
- **What it solves:** The conjecture is proved in ordinary set theory (ZFC). For each bound on the class's Lowenheim-Skolem number, the relevant size scale, there is a uniform threshold such that uniqueness at one cardinal above it forces uniqueness throughout that whole tail of cardinals. A companion result shows that, assuming the continuum hypothesis, one specific proposed numerical threshold need not be enough.

### 241 — The Turing degrees have no nontrivial symmetries
- **Field:** Mathematical logic
- **Problem:** The Turing degrees classify computational problems by how hard they are relative to one another. Is there any way to rearrange the degrees that preserves the ordering without leaving everything in place?
- **What it solves:** No. Every order automorphism of the Turing degrees is the identity map. So no nontrivial relabeling of degrees preserves the ordering by relative computability. This settles the long-standing rigidity problem for the degrees.

### 242 — Every computably enumerable set has a one-witness polynomial description
- **Field:** Mathematical logic
- **Problem:** A Diophantine representation describes a set of number tuples as the projection of the solution set of a polynomial equation. The single-fold conjecture asked whether every computably enumerable set has such a description with exactly one witness for each member and no witness for each nonmember.
- **What it solves:** The answer is yes, which settles both the single-fold conjecture and the weaker finite-fold conjecture that allowed finitely many witnesses. A separate consequence is that deciding whether a polynomial equation has a solution in the nonnegative integers stays undecidable even when you are promised there is at most one solution.

### 243 — Choiceless polynomial time with counting does not capture all of P
- **Field:** Mathematical logic
- **Problem:** Choiceless polynomial time (CPT) is a logic for computing on unordered finite structures, where no ordering of the elements is available. Blass, Gurevich, and Shelah conjectured that even CPT augmented with counting cannot express every polynomial-time query on such structures.
- **What it solves:** The conjecture is confirmed. Consistency of a linear system over the field with three elements defines a polynomial-time query on unordered structures that CPT with counting cannot express. A second result shows that adding witnessed symmetric choice strictly increases expressive power. Both separations hold for the full counting formalism, which permits hereditarily finite sets of any finite rank.

### 244 — The partition principle does not imply the axiom of choice
- **Field:** Mathematical logic
- **Problem:** The partition principle says that whenever a set X maps onto a set Y, the set Y embeds back into X. It is plainly implied by the axiom of choice. Does it imply the axiom of choice? This was open for decades.
- **What it solves:** No. Assuming ZF set theory is consistent, the work builds a model in which the partition principle holds for every set yet the axiom of choice fails. Choice for families indexed by ordinals still holds in that model. A separate construction starts from any countable transitive model of ZFC and produces a transitive symmetric extension with the same properties and no new countable sequences made of elements of the original model.

### 245 — Weak normalization implies strong normalization for pure type systems
- **Field:** Mathematical logic
- **Problem:** In typed lambda calculi, weak normalization says every well-typed expression has some terminating reduction path, while strong normalization says every reduction path terminates. The beta-Barendregt-Geuvers-Klop conjecture asked whether the weak version implies the strong one for every pure type system, the unifying framework for typed lambda calculi.
- **What it solves:** It does. If every legal expression in every valid context has a beta-normal form, then every beta-reduction sequence terminates. The proof covers the general case, including systems with nonfunctional typing rules and open contexts.

## Group theory

### 246 — Cannon's conjecture
- **Field:** Group theory
- **Problem:** A word-hyperbolic group is a finitely generated group whose large-scale geometry resembles negatively curved space. Cannon conjectured that if such a group's boundary at infinity is shaped like the 2-sphere, the group is essentially the symmetry group of hyperbolic 3-space.
- **What it solves:** The conjecture is proved. Every such group acts properly, cocompactly, and isometrically on hyperbolic three-space, with finite kernel. Consequently every torsion-free example is the fundamental group of a closed hyperbolic three-manifold, so a purely group-theoretic condition forces a geometric manifold structure.

### 247 — An infinite, finitely presented, residually finite group of 2-power exponent
- **Field:** Group theory
- **Problem:** Burnside-type questions ask whether a finitely generated group in which every element has finite order must be finite. The finitely presented Burnside problem asks this among finitely presented groups, and it was open even when restricting to residually finite groups, meaning groups where nonidentity elements survive in some finite quotient.
- **What it solves:** The work constructs an infinite, finitely presented, residually finite group in which every element has order a power of 2. That gives a negative answer even in this well-behaved class. The same construction yields an infinite-dimensional finitely presented associative algebra over the field with two elements in which a long enough product always vanishes, and a finitely presented infinite-dimensional algebraic unitization. So the matching nilpotence and Kurosh finiteness questions also have negative answers.

### 248 — Thompson's group F is nonamenable
- **Field:** Group theory
- **Problem:** Thompson's group F consists of the piecewise linear homeomorphisms of the interval whose breakpoints are dyadic rationals and whose slopes are powers of 2. Whether F is amenable, meaning it admits a finitely additive invariant notion of averaging, was a famous open problem.
- **What it solves:** The group is nonamenable. This resolves the amenability problem for F in the negative, which settles a question that had driven substantial work in geometric group theory.

### 249 — A finitely generated counterexample to the Eilenberg-Ganea conjecture
- **Field:** Group theory
- **Problem:** A group's cohomological dimension is the smallest length of resolutions needed for algebraic computations, while its geometric dimension is the smallest dimension of a topological space realizing it as classifying space. Eilenberg and Ganea conjectured the two always agree, so a group of cohomological dimension two should have a two-dimensional classifying space.
- **What it solves:** The conjecture is false. The work constructs a finitely generated, residually finite group with integral cohomological dimension two and geometric dimension three. It has no two-dimensional classifying space even if infinitely many cells are allowed.

### 250 — The Boone-Higman conjecture and higher finiteness properties
- **Field:** Group theory
- **Problem:** Boone and Higman conjectured that every finitely generated group whose word problem is decidable, meaning equality of words can be algorithmically tested, embeds in a finitely presented simple group, where a simple group has no nontrivial normal subgroups.
- **What it solves:** The conjecture is proved, in both directions: a finitely generated group has decidable word problem exactly when it embeds in a finitely presented simple group. The containing group can even be chosen of type F-infinity, meaning it has a classifying space with finitely many cells in each dimension. Separately, one single group of type F-infinity contains every finitely presented group.

### 251 — Amenability, unitarizability, and Ulam stability
- **Field:** Group theory
- **Problem:** Dixmier's problem asked whether a group on which every uniformly bounded representation by operators on Hilbert space is similar to a unitary representation must be amenable. A related question asked whether approximate unitary representations must be near genuine ones.
- **What it solves:** Both hold, and they characterize amenability. For every discrete group, amenability is equivalent to all uniformly bounded Hilbert-space representations being similar to unitary ones. For countable discrete groups, amenability is also equivalent to strong Ulam stability: any unitary-valued approximate representation accurate enough is uniformly close, in operator norm, to a true representation on the same Hilbert space, which may be infinite-dimensional.

### 252 — A torsion-free hyperbolic group that is not residually finite
- **Field:** Group theory
- **Problem:** Residual finiteness means nonidentity elements can always be detected in some finite quotient. Whether every torsion-free word-hyperbolic group is residually finite was a central open question.
- **What it solves:** It is not. The work constructs a torsion-free word-hyperbolic group that is not residually finite. In fact one fixed nonidentity element is sent to the identity by every finite-dimensional linear representation over every commutative field, so the group is not linear over any field either.

### 253 — An infinite, finitely presented, simple, amenable group
- **Field:** Group theory
- **Problem:** Finitely presented groups, simple groups, and amenable groups each have strong structural consequences, and it was open whether a single group can be infinite and have all three properties at once.
- **What it solves:** Such a group exists. The construction gives an infinite group that is finitely presented, simple, and amenable simultaneously, answering the longstanding question in the affirmative.

### 254 — Classifying spaces and geometric obstructions for Artin groups
- **Field:** Group theory
- **Problem:** An Artin group is defined from a graph by braid-like relations, and its Salvetti complex is a standard topological model for it. The Artin K(pi,1) conjecture asked whether that complex is aspherical, meaning all its higher homotopy groups vanish, so it is the group's classifying space. Related questions asked whether intersections of the standard parabolic subgroups are again parabolic, and whether Artin groups always act nicely on nonpositively curved spaces.
- **What it solves:** The Salvetti complex of every finite-rank Artin group is aspherical, which proves the Artin K(pi,1) conjecture. Arbitrary intersections of parabolic subgroups are parabolic, proving the Parabolic Intersection Conjecture. On the other hand, an explicit Artin group admits no proper cocompact isometric action on any nonempty proper CAT(0) space, so not all Artin groups have such nonpositive curvature models.

### 255 — Quasi-isometric rigidity of virtually polycyclic groups
- **Field:** Group theory
- **Problem:** Two groups are quasi-isometric if their large-scale geometry agrees up to bounded error. Eskin, Fisher, and Whyte conjectured that a finitely generated group looking large-scale like a virtually polycyclic group, one with a polycyclic subgroup of finite index, must itself be virtually polycyclic.
- **What it solves:** The conjecture is proved. Equivalently, a group quasi-isometric to a lattice in a connected, simply connected solvable Lie group is virtually a uniform lattice in some such Lie group, though possibly a different Lie group than the original. So this group class is recognized purely from coarse geometry.

### 256 — Howie's conjecture on equations over groups
- **Field:** Group theory
- **Problem:** Given finitely many equations whose coefficients come from a fixed group, when can they be solved simultaneously in some larger group? Howie conjectured that full row rank of the exponent-sum matrix over the rationals is enough. The exponent-sum matrix records the total exponent of each variable in each equation.
- **What it solves:** The conjecture is proved for equations over an arbitrary group: such a system always has a simultaneous solution in an overgroup, and the original coefficient group embeds in the group presented by the system and the solution. A companion paper proves Kervaire's conjecture, that adjoining one generator and one relation cannot reduce a nontrivial group to the trivial group.

### 257 — A hyperbolic group with no geometric CAT(0) action
- **Field:** Group theory
- **Problem:** A CAT(0) group acts properly and cocompactly by isometries on a CAT(0) space, which is a geodesic space of nonpositive curvature. Whether every word-hyperbolic group is a CAT(0) group was a basic open question.
- **What it solves:** No. The work constructs a word-hyperbolic group with a finite classifying space that admits no proper cocompact isometric action on any proper complete CAT(0) space, in any dimension. So hyperbolicity alone does not give a nonpositively curved model.

### 258 — Gersten's conjecture for one-relator groups
- **Field:** Group theory
- **Problem:** A one-relator group has a presentation with a single defining relation. Gersten conjectured that such a group is word-hyperbolic, meaning it has negatively curved large-scale geometry, as soon as it contains no Baumslag-Solitar subgroup BS(m,n) with nonzero m and n. Those subgroups are the standard obstructions to hyperbolicity.
- **What it solves:** The conjecture is proved. Every finitely generated one-relator group with no such Baumslag-Solitar subgroup is word-hyperbolic. A companion result proves that every word-hyperbolic one-relator group is virtually compact special, meaning it has a finite-index subgroup that embeds in a right-angled Artin group in a geometrically controlled way. That hands over the strong algorithmic tools available for those groups.

### 259 — A group whose actions have different costs
- **Field:** Group theory
- **Problem:** Levitt's cost of a probability-measure-preserving group action measures, roughly, the average number of generators needed per point to build the orbit relation. Gaboriau showed the cost is the same for all essentially free actions of many groups, prompting the general fixed-price problem: is the cost an invariant of the group?
- **What it solves:** It is not. The work constructs a finitely generated group with two essentially free probability-measure-preserving actions of different costs. Its Bernoulli action has cost bounded away from one, while a sequence of finite-height extensions has costs tending to one. So this group has no fixed price.

## Mathematical physics

### 260 — Spacetime Penrose inequalities and rigidity
- **Field:** Mathematical physics
- **Problem:** The Penrose inequality predicts that the total mass of a spacetime region containing a trapped surface, the signature of a black hole, is at least a fixed function of that surface's area. Making this rigorous in the spacetime setting, with electric charge and with a description of the equality cases, was the open problem.
- **What it solves:** The sharp spacetime inequality is proved in every spatial dimension at least 3, for smooth initial data with one end that is asymptotically flat, assuming the dominant energy condition, weak future trapping, positive enclosing area, and the stated decay. It bounds the invariant ADM mass, the total mass measured at infinity, from below by the least enclosing area, and identifies rigidity, meaning the data must be the model example, under additional horizon assumptions. Charged versions are treated for dyonic data in three spatial dimensions, and the higher-dimensional purely electric case is reduced to a matched neutral theorem. The family also covers Kerr-Newman, anti-de Sitter, asymptotically hyperbolic, and local variants.

### 261 — Localization and delocalization in the Anderson model
- **Field:** Mathematical physics
- **Problem:** The lattice Anderson model describes a quantum particle on a lattice with a random potential at each site. Physics predicted a sharp contrast: the spectrum should be localized in two dimensions at any disorder strength, and spread out in three or more dimensions at weak disorder. Both halves were open.
- **What it solves:** Both are proved for independent, uniformly distributed site potentials. In dimension two, every positive disorder strength gives, with probability one, a pure-point spectrum, which is the localized case where the particle's states are confined. In every fixed dimension d at least 3, sufficiently weak disorder gives purely absolutely continuous spectrum on a fixed open energy interval with nonzero spectral weight, which is the conducting case.

### 262 — Sharp one-dimensional Lieb-Thirring inequalities
- **Field:** Mathematical physics
- **Problem:** Lieb-Thirring inequalities bound sums of powers of the negative eigenvalues of a Schrodinger operator by an integral of the potential, and they underpin the stability of matter. The task was to find the best constant in one dimension for matrix-valued potentials, where the potential is a positive matrix at each point rather than a number, and to describe when equality holds.
- **What it solves:** For the exponent range 1/2 less than gamma less than 3/2 and matrix potentials W with finite integral of the trace of W to the power gamma plus 1/2, the sharp inequality is proved. The optimal constant equals the value from the single bound state in the scalar case, so it does not grow with the matrix size. Every equality case is a direct sum, in one fixed unitary basis, of scalar sech-squared soliton potentials with independent scales and centers, together with zero channels.

### 263 — The ionization and generalized ionization conjectures
- **Field:** Mathematical physics
- **Problem:** Can a positively charged molecule or atom bind far more electrons than its positive charge requires? The ionization conjecture predicts a bound on the excess. Companion conjectures predicted universal bounds on first ionization energies and on the outer radius of a neutral atom, plus asymptotics for removing many electrons.
- **What it solves:** For the full nonrelativistic Coulomb model with two electron spin states, a molecule with M fixed nuclei of charge at least one and total nuclear charge Z binds at most Z plus C times M electrons. First ionization energies for neutral atoms, and the radii enclosing all but an expected half electron, have universal positive upper and lower bounds. The energy needed to strip m electrons follows Thomas-Fermi asymptotics as m grows with Z/m also growing, and neutral-atom outer radii have the matching asymptotics in the iterated limit where Z grows first.

### 264 — Strong cosmic censorship near two-ended Kerr data
- **Field:** Mathematical physics
- **Problem:** Strong cosmic censorship says that, for generic initial data for Einstein's equations, the maximal evolution cannot be extended further, so general relativity stays deterministic. The task here was to establish this near the rotating, non-extremal Kerr black hole solutions, without assuming symmetry.
- **What it solves:** Local strong cosmic censorship is proved near each fixed rotating subextremal Kerr bridge. A dense G-delta subset of a weighted smooth neighborhood of the smooth, complete, two-ended asymptotically flat vacuum data has maximal globally hyperbolic developments that admit no future continuous nondegenerate extension whose weak connection is locally square-integrable. No symmetry is imposed, and candidate extensions need not satisfy the vacuum equations. Companion papers give C-1 and C-2 versions of the same inextendibility statement.

### 265 — The two-dimensional gapped area law
- **Field:** Mathematical physics
- **Problem:** The area law says the entanglement entropy of a ground state grows with the boundary of a region rather than its volume. Proving it in two spatial dimensions from the physically natural assumption of a spectral gap was open.
- **What it solves:** An entropy area law is proved for unique ground states of finite-range Hamiltonians on arbitrary finite induced domains of the square lattice, using only a uniform spectral gap for the whole system and bounds on the local interaction terms. In addition, on open L-by-L squares, ground states of uniformly gapped nearest-neighbor Hamiltonians are approximated by projected entangled-pair states (PEPS), the standard two-dimensional tensor-network ansatz, with polynomial bond dimension and total vector error at most L to the power minus 1.

### 266 — Exactly three mutually unbiased bases in dimension six
- **Field:** Mathematical physics
- **Problem:** Two orthonormal bases of complex n-space are mutually unbiased if measuring in one gives a completely uniform outcome distribution in the other. A complete set has at most n plus 1 bases, and existence is known when n is a prime power. How many exist for n = 6 was open, with Zauner conjecturing the answer is 3.
- **What it solves:** It is proved that N(6) = 3: three mutually unbiased bases exist in complex 6-space and four cannot. The impossibility of four is a complete certified computation, valid under the stated binary64 floating-point arithmetic and compiler conditions. An independent companion paper proves the Matolcsi-Ruzsa-Weiner Fourier-vanishing conjecture for complex Hadamard matrices of order six lying outside Tao's cubic equivalence class.

### 267 — Bose-Einstein condensation at positive temperature and quantum depletion
- **Field:** Mathematical physics
- **Problem:** Does a gas of hard spherical bosons, treated exactly rather than through an approximation, really undergo Bose-Einstein condensation (a macroscopic share of the particles piling into one lowest-energy quantum state) at any temperature above absolute zero, and do the old perturbative predictions for how interactions knock particles out of the condensate hold up?
- **What it solves:** It proves Bose-Einstein condensation for the exact canonical (fixed particle number) Gibbs state of the three-dimensional hard-sphere gas. For each fixed sphere size and each sufficiently small density, there is a temperature strictly above zero, not shrinking as the box grows, at which a positive fraction of the particles condenses in the thermodynamic limit (the idealization of an infinitely large box). Separately, at zero temperature it proves Bogoliubov's leading law for quantum depletion, the fraction of particles interactions push out of the condensate, for hard spheres and for fixed bounded repulsive potentials, a long-held prediction from 1947 made rigorous.

### 268 — The spin-one Haldane gap
- **Field:** Mathematical physics
- **Problem:** Haldane's 1983 prediction says a one-dimensional chain of quantum spins of size one, coupled antiferromagnetically, has an energy gap above its ground state that persists as the chain becomes arbitrarily long, unlike chains with half-integer spins. A rigorous proof for the ideal Heisenberg chain was missing.
- **What it solves:** It proves the spin-one Haldane gap conjecture for the pure antiferromagnetic Heisenberg chain on even-length periodic rings: the gap between the ground state and the first excited state stays uniformly positive no matter how long the chain gets. A companion paper handles odd-length open chains with a boundary magnetic field of strength 3/5, proving a gap there and constructing infinite-volume states picked out by the boundaries with topological index -1. This confirms a central prediction about how quantum magnets behave in one dimension.

### 269 — The Laughlin gap and its stability under disorder
- **Field:** Mathematical physics
- **Problem:** The Laughlin state is the model wavefunction for the fractional quantum Hall effect at filling 1/3. Physicists predicted it has a spectral gap, an energy cost to create excitations that survives in large systems and under weak impurities, but proofs were lacking.
- **What it solves:** It proves the gap conjecture for the standard spherical model: fermions confined to the lowest Landau level (the ground-state band of charged particles in a strong magnetic field) interacting through the full V1 two-body potential at filling 1/3 have a unique ground state separated from all excitations by a positive gap. The gap also survives weak bounded scalar disorder, and both the gap size and the allowed disorder strength are uniform over all large particle numbers and all normalized impurity profiles. The incompressibility behind the fractional quantum Hall effect is now a theorem for this model.

### 270 — Threshold and positive-energy bound states of the BFSS model
- **Field:** Mathematical physics
- **Problem:** The BFSS model, a quantum-mechanical matrix model of D0-branes in M-theory, was conjectured to have exactly one bound state at zero energy after removing the free center-of-mass motion, for each matrix size N. The original 1997 paper also claimed no further bound states exist at positive energy when N=2.
- **What it solves:** It resolves the threshold-bound-state conjecture: the undeformed relative SU(N) BFSS model has exactly one normalizable zero-energy state for every finite N at least 2. A companion paper then contradicts the second claim. For SU(2), it proves there are infinitely many normalizable positive-energy eigenstates with energies running off to infinity, so the original exclusion of extra bound states at N=2 was wrong.

### 271 — Bloch's law and spontaneous ferromagnetic order
- **Field:** Mathematical physics
- **Problem:** Bloch predicted in 1930 that the magnetization of a ferromagnet drops like T to the 3/2 power as temperature rises from zero. A fully rigorous derivation for the genuine quantum Heisenberg model, plus a proof that such magnets can magnetize on their own with no external field, was outstanding.
- **What it solves:** It proves Bloch's T^(3/2) law with its exact coefficient for three-dimensional quantum Heisenberg ferromagnets at every positive spin value, allowing a broad class of nonnegative symmetric finite-range couplings. It also proves spontaneous magnetization (a nonzero magnetization with zero applied field) for nearest-neighbor models in every dimension at least 3, and computes the first correction to Bloch's law caused by the discrete lattice. This puts the classical low-temperature theory of magnets on full rigorous footing.

### 272 — Entanglement without secret key and the PPT-square conjecture
- **Field:** Mathematical physics
- **Problem:** Two questions about how quantum correlations convert into resources. Is every entangled state useful for distilling a secret cryptographic key? And is the square of every positive-partial-transpose (PPT) channel, the standard class of weak quantum channels, necessarily entanglement breaking, as Christandl's PPT-square conjecture predicted?
- **What it solves:** It builds an explicit entangled state on two ten-dimensional quantum systems from which no secret key can be distilled, under protocols allowing joint local processing and authenticated two-way public discussion, with a powerful eavesdropper holding maximal side information. Separately, it constructs a PPT channel on 21-by-21 matrices whose square is not entanglement breaking, disproving the PPT-square conjecture. Both results separate resource notions that were hoped to coincide.

### 273 — The entropy photon-number inequality
- **Field:** Mathematical physics
- **Problem:** In quantum optics, the entropy photon number measures how noisy a light signal is. When two independent beams mix on a beam splitter (a partially transmitting mirror), the entropy photon-number inequality, conjectured in 2003, predicts the output noise is at least a transmissivity-weighted average of the input noises. It was the last major open case among the quantum versions of Shannon's entropy power inequality.
- **What it solves:** It proves the inequality for beam-splitter mixing of two independent finite-energy bosonic inputs in any finite number of modes (independent light-field channels). Each input may carry arbitrary internal entanglement, so the result is fully quantum. Product thermal (no-correlation-between-modes) inputs achieve equality even when the two inputs have different entropies, settling the equality case too. This unlocks progress on long-standing quantum communication capacity problems that assumed the inequality.

### 274 — Moore's parity conjecture for QAC0
- **Field:** Mathematical physics
- **Problem:** Can constant-depth quantum circuits with unlimited-fan-in Toffoli gates, a class called QAC0, compute the parity (even-or-odd count) of their input bits efficiently? Moore conjectured they cannot, paralleling the classical AC0 parity lower bound, but quantum circuits evaded all known techniques.
- **What it solves:** It resolves Moore's conjecture in the measured-output model: constant-depth circuits with arbitrary one-qubit gates, unbounded-arity Toffoli gates, and polynomially many qubits cannot compute parity with any fixed positive worst-case advantage over guessing. Ancilla qubits start at zero, one output qubit is measured, and everything else may be thrown away. Reductions by Xu and Li transfer the same obstruction to strict majority. This closes a central open problem in quantum circuit complexity.

### 275 — QMA-hardness of continuum Coulomb energy
- **Field:** Mathematical physics
- **Problem:** How hard is it to estimate the ground-state energy of electrons moving in real three-dimensional space around nuclei? Lattice versions of the problem were known to be QMA-hard, the quantum analogue of NP-hard, but the physically realistic continuum case, where electrons live in space rather than on a grid, was open.
- **What it solves:** It proves the continuum problem is QMA-hard: approximating the infimum of the electronic Coulomb energy in three dimensions, minimized over the full space of spin-carrying fermionic continuum states, is as hard as any problem a quantum computer can verify. The reduction is deterministic and polynomial-time even when every nucleus has unit charge at distinct rational positions, the electron count is polynomial, and yes/no instances are separated by an energy gap of at least one. Estimating molecular ground-state energies is intractable even for quantum computers in this minimal setting.

### 276 — The classical capacity of generalized amplitude damping
- **Field:** Mathematical physics
- **Problem:** A generalized amplitude-damping channel models a qubit exchanging energy with a heat bath, the most common noise model in quantum hardware. Its exact classical capacity, the best rate at which classical bits can be sent reliably, was unknown for most noise parameters.
- **What it solves:** It determines the unassisted classical capacity of every qubit generalized amplitude-damping channel, for all damping and thermal parameters at once. The answer is an explicit one-variable optimization, and it is achieved by simple ensembles of two signal states with collective decoding at the receiver. It also proves additivity: the Holevo capacity, minimum output entropy, and regularized classical capacity all behave additively when this channel is combined with any finite-dimensional quantum channel.

### 277 — Threshold repetition for entangled games
- **Field:** Mathematical physics
- **Problem:** When two cooperating but non-communicating players play a one-round game k times in parallel, with shared entanglement, does the probability of winning noticeably more than their optimal fraction decay exponentially in k? Parallel repetition theorems, the engine behind hardness amplification, were unproven for entangled players.
- **What it solves:** It proves exponential threshold repetition for every finite two-player one-round game: if the best entangled winning probability is v below 1, then for any margin delta, the chance of winning at least a fraction v+delta of k independent repetitions decays exponentially in k. Players may use arbitrary joint finite-dimensional entanglement, and the k question pairs may be correlated rather than independent. This supplies a missing tool for complexity theory and proof systems built on entangled games.

### 278 — Failure of Kohn-Sham ensemble representation
- **Field:** Mathematical physics
- **Problem:** Density functional theory works because an interacting electron system's ground-state density can usually be reproduced by an auxiliary system of noninteracting electrons feeling one effective potential, the Kohn-Sham scheme. Whether this ensemble representability always holds, even mathematically, was a foundational open question.
- **What it solves:** It constructs a counterexample: a three-electron Coulomb molecule with two nuclei of equal positive integer charge whose exact ground-state density cannot be represented as a noninteracting ground-state ensemble generated by any single real, spin-independent local potential in the natural function class L^(3/2) plus L^(infinity). So Kohn-Sham ensemble representability fails for that broad and physically standard class of potentials, and the required nuclear charge is identified explicitly, though not as a specific number. The mathematical foundations of ensemble density functional theory are weaker than assumed.

### 279 — Exact quantum factoring over a fixed finite gate set
- **Field:** Mathematical physics
- **Problem:** Shor's algorithm factors integers efficiently on a quantum computer, but only with high probability, and analyses often rely on gate sets that vary with the input. Whether a single fixed finite gate set can factor with certainty was open.
- **What it solves:** It gives a polynomial-time uniform family of quantum circuits that outputs the complete prime factorization of every integer with probability exactly one, a zero-error guarantee. Both the gate count and the qubit count are polynomial in the input length, and one fixed finite gate set suffices. Quantum factoring becomes exact rather than merely probably correct.

### 280 — Strong locality for strongly rational unitary vertex operator algebras
- **Field:** Mathematical physics
- **Problem:** Vertex operator algebras and conformal nets are two major mathematical frameworks for two-dimensional conformal field theory. The strong locality conjecture predicted that every simple unitary strongly rational vertex operator algebra produces a conformal net whose representation theory matches the algebra's.
- **What it solves:** It proves the strongly rational case. Every such algebra generates a completely rational conformal net, its simple modules can be given compatible Hilbert-space inner products (unitarized), and its representation category agrees with the net's finite-index sectors as a braided unitary tensor category. The two frameworks now provably describe the same theory in this central setting.

### 281 — QAOA optimality for the Sherrington-Kirkpatrick model
- **Field:** Mathematical physics
- **Problem:** The quantum approximate optimization algorithm (QAOA) is a leading near-term quantum heuristic for combinatorial optimization. Whether shallow QAOA actually reaches the optimal energy on hard instances like the Gaussian zero-field Sherrington-Kirkpatrick spin glass, where earlier comparisons were limited, was unknown.
- **What it solves:** It proves QAOA approaches the SK ground-state energy per spin in the limit where the system size goes to infinity first and the circuit depth second. For any target accuracy, a fixed finite depth and deterministic angles, chosen without knowing the system size or the disorder, achieve it. The same analysis gives the leading-order optimal expected MaxCut value on random regular graphs as the size grows before the degree. This is a rigorous performance guarantee for QAOA on a flagship hard problem.

### 282 — Scale invariance implies conformal invariance in four-dimensional QFT
- **Field:** Mathematical physics
- **Problem:** Does scale invariance, the absence of any preferred length scale, force full conformal invariance in realistic relativistic quantum field theories? The implication is known in two dimensions but was open in the physically important four-dimensional case.
- **What it solves:** Under stated hypotheses on local nets, field reconstruction, a discrete scaling spectrum bounded below with finite multiplicities, and a physical local scale current, it proves that scale symmetry implies local conformal symmetry for four-dimensional unitary positive-energy theories. The stress-energy tensor gains a traceless improvement that leaves spacetime charges unchanged. The conclusion is about local Ward identities (the infinitesimal symmetry relations), not a global conformal group action, matching what the axioms can support.

### 283 — Polynomial-time unitary synthesis from a Boolean oracle
- **Field:** Mathematical physics
- **Problem:** The Aaronson-Kuperberg unitary synthesis problem asks whether, given oracle access to a description of an n-qubit unitary, one can build a polynomial-size quantum circuit approximating it. The constant-error version, where a fixed approximation quality suffices, was open.
- **What it solves:** It solves the constant-error case: after a suitable Boolean oracle is chosen, a uniform polynomial-size quantum oracle circuit approximates every n-qubit unitary channel within diamond-norm error 1/2 (a standard measure of distance between quantum processes). Gates, qubits, oracle calls, and query lengths are all polynomially bounded. The oracle may depend on the target unitary and have an unrestricted truth table; the paper does not claim the oracle itself has an efficient classical description.

### 284 — The optimal randomized-quantum query exponent
- **Field:** Mathematical physics
- **Problem:** For total Boolean functions, the randomized query complexity R (bits of the input a classical random algorithm must read) and the quantum query complexity Q are polynomially related, and the general bound R = O((1+Q)^4) was known. Whether a smaller exponent, in particular the conjectured cubic power, always works was open.
- **What it solves:** It shows the quartic exponent is best possible: the bound R = O((1+Q)^4) is sharp, every smaller power fails, and the conjectured cubic relation is disproved. The separations hold for worst-case bit-query complexity with error at most 1/3, with unlimited computation between queries. The maximal quantum-versus-classical query speedup is exactly a fourth power.

## Operator algebras

### 285 — Counterexamples to Baum-Connes and Kadison-Kaplansky
- **Field:** Operator algebras
- **Problem:** Two long-standing conjectures about groups through their operator algebras. The coefficient-free reduced Baum-Connes assembly map, a bridge from group topology to K-theory, should be an isomorphism. And every projection (self-adjoint idempotent) in the reduced group C*-algebra of a torsion-free group should be trivial, the Kadison-Kaplansky conjecture.
- **What it solves:** It disproves both. A finitely generated torsion-free group makes the reduced Baum-Connes assembly fail injectivity, witnessed by rational injectivity failure, and a separate example shows surjectivity also fails. Independently, a torsion-free group has a nontrivial projection in its reduced group C*-algebra, refuting Kadison-Kaplansky. Two standard tools that researchers assumed worked for all groups now come with known limits.

### 286 — Arithmetic rigidity of lattice von Neumann algebras
- **Field:** Operator algebras
- **Problem:** How much of a group survives inside its von Neumann algebra? Popa's deformation/rigidity program asks whether the natural relations (bimodules) between group algebras of rigid lattices must come from actual group-level maps.
- **What it solves:** It classifies finite-index bimodules between scalar-twisted group factors of ICC groups (groups where every nonidentity element has an infinite conjugacy class) commensurable with property-(T) lattices over characteristic-zero local fields, against arbitrary ICC group factors. Every such bimodule is a summand of a finite sum of models built from finite-index subgroup isomorphisms and finite-dimensional projective representations. The algebra even remembers the group, the scalar cocycle, and the amplification scale up to stable equivalence, the strongest rigidity of its kind to date.

### 287 — All nonabelian free group factors are isomorphic
- **Field:** Operator algebras
- **Problem:** The free group factor isomorphism problem, the most famous open problem in von Neumann algebra theory, asks whether L(F2), the algebra generated by two free semicircular (random-matrix-limit) operators, is isomorphic to L(F3), and more generally whether the number of free generators is visible in the algebra.
- **What it solves:** It resolves the problem: L(F2) is isomorphic to L(F3). Consequently all interpolated free group factors, including L(F-infinity), are isomorphic to one another, and their common factor has fundamental group equal to all positive real numbers (rescaling the trace gives no new algebras). The number of free generators is invisible to the algebra.

### 288 — Kadison's similarity conjecture
- **Field:** Operator algebras
- **Problem:** Kadison's similarity conjecture from 1955 asks whether every bounded algebra homomorphism from a C*-algebra into operators on a Hilbert space is similar to a *-homomorphism, meaning a change of basis makes it respect the adjoint operation.
- **What it solves:** It proves the conjecture: every bounded complex-linear unital algebra homomorphism from a unital complex C*-algebra into operators on a Hilbert space becomes a *-homomorphism after conjugation by a bounded invertible operator. The proof runs through uniform estimates on derivations. Representations of C*-algebras are therefore automatically well-behaved in a strong sense.

### 289 — The strong Kadison-Kastler conjecture
- **Field:** Operator algebras
- **Problem:** Kadison-Kastler perturbation theory asks: if two unital von Neumann algebras on the same Hilbert space are very close, meaning each element of one lies within a tiny operator-norm distance of the other and vice versa, must they be unitarily conjugate? The strong version further demands the conjugating unitary be arbitrarily close to the identity.
- **What it solves:** It proves the strong conjecture with a universal tolerance: sufficiently close unital von Neumann algebras are conjugate by a unitary arbitrarily close to the identity, where closeness is measured between unit balls. Matching counterexamples show the near-identity conclusion fails for one-sided near inclusions, and that arbitrarily close separable C*-algebras need not be conjugate at all. The theorem holds exactly at the boundary of what is true.

### 290 — Connes' bicentralizer conjecture and relative bicentralizers
- **Field:** Operator algebras
- **Problem:** For a type III-1 factor (the most exotic class in the Murray-von Neumann classification of von Neumann algebras) with a faithful normal state, Connes' bicentralizer problem, open since the 1970s, asks whether operators asymptotically central for the state behave as well as possible inside the continuous core. An affirmative answer was a cornerstone expected for the structure theory of these factors.
- **What it solves:** It proves Connes' bicentralizer conjecture for every type III-1 factor with separable predual and every faithful normal state. It also settles the relative version: for any inclusion N inside M of von Neumann algebras with separable preduals admitting a faithful normal conditional expectation, it builds an amenable expected subalgebra P inside N whose commutant in the core agrees with N's commutant in the core. Decades-old structural questions about non-tracial operator algebras fall together.

### 291 — Toms-Winter and equivariant Jiang-Su stability
- **Field:** Operator algebras
- **Problem:** The Toms-Winter conjecture predicts that three regularity properties of simple nuclear C*-algebras, strict comparison of positive elements, finite nuclear dimension, and absorption of the Jiang-Su algebra, are equivalent. Szabo's conjecture extends Jiang-Su stability to amenable group actions on such algebras. Both anchor the classification program for nuclear C*-algebras.
- **What it solves:** It proves the unital Toms-Winter conjecture in the simple, separable, infinite-dimensional, nuclear, stably finite setting, equating the three properties. It also proves equivariant Jiang-Su stability for actions of every countable discrete amenable group on such algebras, with no restrictions on how the action permutes the traces, resolving Szabo's conjecture in this case. A central pillar of the classification program is now settled.

### 292 — A counterexample to Kirchberg's norm-ultrapower embedding problem
- **Field:** Operator algebras
- **Problem:** Kirchberg asked whether every separable unital exact C*-algebra embeds unitally into the norm ultrapower of the Cuntz algebra O2 (a universal simple nuclear algebra), with a natural generalization asking for an embedding into the norm ultrapower of any fixed nonzero unital nuclear algebra.
- **What it solves:** It constructs an explicit separable unital full group C*-algebra that cannot embed unitally into the norm ultrapower of any fixed nonzero unital nuclear C*-algebra, for any free ultrafilter on the natural numbers. Taking the target to be O2 answers Kirchberg's norm-ultrapower embedding problem negatively. Not every exact algebra fits inside nuclear ultrapowers.

### 293 — A counterexample to the hyperinvariant-subspace problem
- **Field:** Operator algebras
- **Problem:** The hyperinvariant-subspace problem asks whether every operator on an infinite-dimensional Hilbert space, other than scalar multiples of the identity, must leave invariant a nontrivial closed subspace under every operator that commutes with it. It is a harder cousin of the invariant-subspace problem.
- **What it solves:** It constructs a nonzero norm-quasinilpotent operator (one whose spectrum is as degenerate as possible, in a strong norm-theoretic sense) on every infinite-dimensional separable complex Hilbert space with no nonzero proper closed subspace invariant under all commuting operators. The same construction yields operators in the hyperfinite type II-1 factor with no nontrivial invariant projection. The hyperinvariant-subspace problem has a definitive negative answer.

### 294 — A counterexample to Kaplansky's quasitrace conjecture
- **Field:** Operator algebras
- **Problem:** A quasitrace is a dimension-like function on matrices over a C*-algebra that is only required to be additive on commuting elements. Kaplansky conjectured every quasitrace on a C*-algebra is really a trace, meaning fully additive.
- **What it solves:** It disproves the conjecture by constructing a separable unital complex C*-algebra that admits normalized 2-quasitraces, and proving every one of them fails additivity. A consequence lands a second blow: two unital simple stably finite C*-algebras, one being the reduced C*-algebra of the free group F2, can have a minimal tensor product that is properly infinite. Stable finiteness, a nonquantum-cancellation property, need not survive taking tensor products.

### 295 — The Kadison-Ringrose cohomology conjecture
- **Field:** Operator algebras
- **Problem:** Kadison and Ringrose conjectured that the higher bounded Hochschild cohomology of a von Neumann algebra, its cohomology theory for deformations of multiplicative structure with coefficients in the algebra itself, vanishes above degree one. The conjecture stood for about fifty years.
- **What it solves:** It proves that every bounded Hochschild cocycle of degree at least two on a complex von Neumann algebra, with coefficients in the algebra itself, has a bounded primitive, a bounded cochain whose coboundary it is. Equivalently, all higher bounded Hochschild cohomology groups vanish. Von Neumann algebras are cohomologically rigid.

### 296 — The generator problem for finite factors
- **Field:** Operator algebras
- **Problem:** The generator problem, dating to Murray and von Neumann, asks whether every type II-1 factor with separable predual, the operator-algebraic home of continuous dimensions, is generated as a von Neumann algebra by a single operator.
- **What it solves:** It proves yes: every such factor is generated by one operator, equivalently by two self-adjoint operators. The proof gives a stronger relative statement: for every irreducible inclusion P inside M of such factors, the set of unitaries u with M generated by P and u is a dense G-delta set in the trace 2-norm topology. A generic unitary generates the whole factor over any irreducible subfactor.

### 297 — A ZFC counterexample to Naimark's problem
- **Field:** Operator algebras
- **Problem:** Naimark's problem asks whether a C*-algebra with exactly one irreducible representation up to unitary equivalence must be the compact operators on some Hilbert space. The general case resisted solution, and known counterexample routes leaned on extra set-theoretic assumptions.
- **What it solves:** It gives an alternative to Tanaka's ZFC construction of a unital infinite-dimensional simple complex C*-algebra with a faithful tracial state and exactly one nonzero irreducible representation up to unitary equivalence. The counterexample lives in ordinary ZFC set theory, with no additional axioms, and is nonseparable. So Naimark's problem has a definite negative answer in standard mathematics: the compact-operator characterization fails.

### 298 — A counterexample to Voiculescu's free-entropy equality conjecture
- **Field:** Operator algebras
- **Problem:** Voiculescu's free entropy is the noncommutative analogue of differential entropy for operators. Two definitions exist: microstates free entropy, which counts matrix approximations, and nonmicrostates free entropy, built from free Fisher information. Every known finite-value example had them agreeing, and Voiculescu asked whether they always coincide when finite.
- **What it solves:** It constructs a bounded self-adjoint tuple in a tracial von Neumann algebra whose two free entropies are both finite but unequal: microstates free entropy chi is strictly between minus infinity and nonmicrostates free entropy chi-star. The matrix-approximation and free-Fisher-information theories are genuinely different invariants, answering Voiculescu's equality question negatively.

### 299 — The Kirchberg-Rordam character criterion
- **Field:** Operator algebras
- **Problem:** Jiang-Su stability, absorption of a special infinite-dimensional well-behaved algebra, is the key regularity property in the classification of nuclear C*-algebras. Kirchberg and Rordam asked whether it can be detected by a simple algebraic test: the absence of characters (multiplicative linear functionals) on the norm central sequence algebra, an asymptotic object built from sequences almost commuting with everything.
- **What it solves:** It proves the exact criterion: a nonzero unital separable complex C*-algebra is Jiang-Su stable if and only if its norm central sequence algebra has no characters, for every free ultrafilter. It also answers the Dadarlat-Toms question: the infinite minimal tensor power of every such character-free algebra is Jiang-Su stable. Regularity now has a checkable asymptotic test.

### 300 — The Popa-Vaes quadratic strong-operator paving conjecture
- **Field:** Operator algebras
- **Problem:** Paving asks whether an operator can be cut into a grid of blocks, using projections nearly living in a given maximal abelian subalgebra (masa), so that each block becomes nearly diagonal relative to that masa. Popa and Vaes conjectured a quadratic version in the strong-operator topology, with the number of blocks of order epsilon to the -2.
- **What it solves:** It proves the conjecture: every self-adjoint element of a complex von Neumann algebra admits strong-operator paving relative to any masa with O(epsilon^-2) blocks, with the norm bound holding after compression by a projection arbitrarily close to the identity in the strong topology. A companion paper proves the approximation-paving variant. Long-standing operator-algebraic conjectures tied to the Kadison-Singer territory are resolved.

### 301 — Classification by trace cones after Razak-Jacelon stabilization
- **Field:** Operator algebras
- **Problem:** Robert's trace-cone question asks whether tracial data, organized as a topological cone of lower-semicontinuous tracial weights, can classify nuclear C*-algebras. Classifying the non-simple ones, which can have complicated ideal structures, by tracial invariants was out of reach.
- **What it solves:** It classifies separable nuclear complex C*-algebras after tensoring with the Razak-Jacelon algebra and the compact operators, using their full topological cones of extended lower-semicontinuous tracial weights. The classification covers algebras with arbitrary ideal structure and both finite and infinite subquotients, answering Robert's question. Stabilized nuclear algebras are now completely readable from their traces.

### 302 — The Phillips-Toms formula for minimal integer actions
- **Field:** Operator algebras
- **Problem:** Phillips and Toms conjectured that for a minimal homeomorphism (a self-map with no proper closed invariant subset) of a compact space, the radius of comparison of the associated transformation C*-algebra, an ordered-K-theory measure of dimension, equals half the topological mean dimension of the system, a dynamical measure of complexity.
- **What it solves:** It proves the equality for every minimal homeomorphism of an infinite compact metrizable space, including cases where both sides are infinite. As consequences, zero mean dimension is equivalent to the small boundary property, to Jiang-Su stability, and to finite nuclear dimension of the transformation algebra, and in that case the nuclear dimension is at most one. Dynamical complexity and C*-algebraic regularity are now exactly calibrated.

### 303 — From ordinary to strong pure infiniteness
- **Field:** Operator algebras
- **Problem:** Kirchberg and Rordam defined two notions of pure infiniteness for C*-algebras, a strong one and an ordinary one, and asked whether the ordinary notion already upgrades to the strong one. The strong form drives absorption of the Cuntz algebra O-infinity, a central classification tool.
- **What it solves:** It resolves the ordinary-to-strong pure-infiniteness question. For exact algebras, a weaker check suffices: proper infiniteness of one fixed finite amplification of every positive element. Consequently every separable nuclear C*-algebra with this property absorbs O-infinity, with no unitality or simplicity assumptions. Pure infiniteness is now easier to verify and its consequences apply more broadly.

## Topology

### 304 — The Hilbert-Smith conjecture in every dimension
- **Field:** Topology
- **Problem:** The Hilbert-Smith conjecture, one of the oldest problems on transformation groups, asks whether any reasonable abstract group of symmetries of a manifold, a locally compact group acting faithfully and continuously, must automatically be a Lie group, meaning a smooth matrix-like group. The known loophole was wild action by p-adic-style totally disconnected groups.
- **What it solves:** It proves the conjecture in all finite dimensions: every locally compact second-countable Hausdorff group acting faithfully and jointly continuously on a connected finite-dimensional topological manifold is a Lie group. The result covers Hausdorff second-countable manifolds without boundary. Continuous symmetries of manifolds can therefore only be Lie groups, closing a problem that had resisted all dimensions except three.

### 305 — Disk embedding fails in dimension four, and Wall's manifold conjecture fails
- **Field:** Topology
- **Problem:** Two linked questions. Can the disk-embedding technique that builds 4-dimensional topological manifolds always succeed once the algebraic bookkeeping works out? And is every algebraic group that looks like the fundamental group of a closed aspherical 4-manifold actually the fundamental group of one?
- **What it solves:** It shows the unrestricted 4-dimensional disk-embedding conjecture is false. Having framed algebraic dual spheres, the algebraic data the technique checks, does not guarantee disjoint locally flat spanning disks. A locally flat disk is one embedded without wild self-touching. In particular the free group on two generators is not "good" in the Freedman-Quinn sense, so a whole class of manifold constructions is blocked. The paper also builds a finitely presented integral Poincare duality group of dimension four with a finite classifying space. This is an algebraic object sharing the group-level features of a closed aspherical 4-manifold, yet it cannot be realized as the fundamental group of any closed aspherical topological 4-manifold. That disproves Wall's conjecture.

### 306 — Different surgeries on a knot give different manifolds
- **Field:** Topology
- **Problem:** Dehn surgery cuts a tube around a knot out of the 3-sphere and reglues it by a chosen twist pattern, one pattern per surgery slope. A purely cosmetic pair is two different slopes on a nontrivial knot that produce the same manifold. Can that happen?
- **What it solves:** It proves no two distinct surgery slopes on a nontrivial smooth knot in the 3-sphere ever yield orientation-preservingly homeomorphic manifolds, meaning the same manifold with matching orientation. This settles the purely cosmetic surgery conjecture. The result also covers the meridian slope, a case many earlier partial results excluded.

### 307 — The coarse assembly map can fail to be injective
- **Field:** Topology
- **Problem:** The maximal coarse assembly map translates the large-scale geometry of a space into algebraic K-theory, and its injectivity implies Novikov-type conjectures. The rational coarse Novikov conjecture predicted the map is rationally injective, so any kernel class would have finite order. Does that hold for all spaces?
- **What it solves:** It builds a counterexample. The space is a uniformly discrete space of bounded geometry, realized as a coarse disjoint union of finite graphs of uniformly bounded degree, and its maximal coarse assembly map has a kernel class of infinite order. A companion paper shows the same failure for the reduced assembly map, which disproves the rational coarse Novikov conjecture.

### 308 — Smith-Toda complexes exist at every height if the prime may vary
- **Field:** Topology
- **Problem:** Smith-Toda complexes V(n) are finite spectra whose homology isolates exactly the nth layer of the chromatic hierarchy, an organization of stable homotopy theory by prime-powered complexity. Their existence at every height n at a fixed prime like p = 2 is a long-standing open problem beyond small n. Can they be built at least when the prime may depend on the height?
- **What it solves:** Yes. For every n at least 0, it constructs a finite Smith-Toda spectrum at a prime p depending on n, with Brown-Peterson homology BP_*/(p, v_1, ..., v_n) and the standard comodule structure. So Smith-Toda complexes exist at every height once primes may vary with the height. An explicit example realizes V(4) at the prime 1009.

### 309 — Which elements survive at the prime three in the Kervaire invariant problem
- **Field:** Topology
- **Problem:** The Kervaire invariant is a detector for special elements in the stable homotopy groups of spheres, which classify ways one sphere can wrap around another. The odd-primary version asks which named classes survive the mod-three Adams spectral sequence, the standard computational machine for those groups, at the prime three.
- **What it solves:** It resolves the odd-primary Kervaire invariant problem at p = 3. Exactly the standard classes with indices 0, 2, and 3 survive, living in stems 10, 106, and 322. A stem is a homotopy-group degree. Each surviving detection coset contains an element of exact additive order three.

### 310 — Quillen's conjecture on subgroup posets, in rational homology
- **Field:** Topology
- **Problem:** To each finite group G and prime p one associates the poset, a partially ordered set, of its nontrivial elementary abelian p-subgroups, and that poset has a natural topological space attached. Quillen conjectured that if G has no nontrivial normal p-subgroup, this space cannot be contractible, meaning unable to shrink to a point. Can this be proved in homology?
- **What it solves:** It proves the rational-homology form of the conjecture for every finite group and every prime. If the largest normal p-subgroup of G is trivial, the poset has nonzero augmented reduced rational homology, so it is not contractible. This confirms the predicted link between the group's normal p-structure and the topology of its subgroup poset, after tensoring homology with the rationals.

### 311 — Chai's invariant-ideal conjecture, and the Hovey-Strickland conjecture
- **Field:** Topology
- **Problem:** Chai conjectured a description of certain invariant ideals in Lubin-Tate deformation rings. These rings parameterize deformations of formal group laws, algebraic objects that model elliptic curves near bad reduction. Separately, Hovey and Strickland conjectured exactly how the thick tensor ideals of the category of K(n)-local spectra, the height-n layer of chromatic homotopy theory, are arranged.
- **What it solves:** It proves Chai's conjecture for Lubin-Tate deformation rings over finite residue fields, at every prime and every positive height n. Through an implication of Barthel-Heard-Naumann, this also proves the Hovey-Strickland conjecture. The dualizable K(n)-local spectra have exactly n+2 thick tensor ideals, and their Balmer spectrum, a topological space classifying those ideals, is a chain of n+1 points.

### 312 — The Grothendieck homotopy hypothesis for algebraic infinity-groupoids
- **Field:** Topology
- **Problem:** Grothendieck proposed that any reasonable algebraic definition of weak infinity-groupoids should reproduce the homotopy theory of topological spaces. These are structures with morphisms in all higher dimensions, governed by coherence laws, and a coherator is one precise way to package the rules. Does every Grothendieck coherator pass this test?
- **What it solves:** It proves the homotopy hypothesis for the infinity-groupoids attached to every Grothendieck coherator, in the Ara-Henry convention. In plain terms, no matter which coherator you pick, its algebraic objects recover the homotopy theory of spaces. The proof works via elementary expansions of the coherator.

### 313 — Homotopy groups of the K(n)-local sphere are finitely generated
- **Field:** Topology
- **Problem:** The K(n)-local sphere is a basic building block of chromatic homotopy theory. It is the sphere spectrum filtered through height-n periodic phenomena at a prime p. Hovey, and Hovey-Strickland, asked whether each of its homotopy groups is a finitely generated module over the p-adic integers Z_p. Is the degreewise finiteness question true?
- **What it solves:** Yes, completely. Every homotopy group of the K(n)-local sphere is a finitely generated Z_p-module, for every prime, every positive height, and every integer degree. The same finiteness holds after K(n)-localizing any finite p-local spectrum, so the good behavior extends well beyond the sphere itself.

### 314 — Exactly how much chromatic information fixed points lose
- **Field:** Topology
- **Problem:** In equivariant stable homotopy theory, taking G-fixed points of a symmetric spectrum can lose chromatic information, that is, lower the height at which an object lives. The chromatic Smith problem asks for the optimal amount of height lost when passing from H-fixed points to G-fixed points for a subgroup H of a finite p-group G.
- **What it solves:** It determines the loss exactly at every nonnegative height. The loss equals the length of the shortest subnormal chain from H up to G whose quotients are cyclic. Each quotient counts once regardless of its order. Finite spectra show the bound is attained, so the answer is sharp.

### 315 — The Singer conjecture in dimension four
- **Field:** Topology
- **Problem:** The Singer conjecture says that for a closed aspherical manifold, one whose universal cover is contractible, the L2-Betti numbers of the universal cover vanish except possibly in the middle dimension. L2-Betti numbers are analytic Betti numbers defined using square-summable chains. Does the conjecture hold in dimension four, where classical methods run out?
- **What it solves:** It proves the conjecture for every closed connected aspherical topological 4-manifold: all L2-Betti numbers vanish outside degree two. More generally the same vanishing holds for every finite connected aspherical integral Poincare complex of formal dimension four, a broader class of spaces with manifold-like duality. So the conjecture is settled in this wider setting too.

### 316 — Curtis's conjecture on the Hurewicz image of the sphere
- **Field:** Topology
- **Problem:** The Hurewicz map is a natural homomorphism from homotopy to homology. The question is which mod-2 homology classes come from actual stable homotopy classes of spheres under this map. Curtis conjectured that this image is generated by a short explicit list of classes.
- **What it solves:** It proves Curtis's conjecture. The positive-degree mod-2 stable Hurewicz image of the sphere is spanned by the images of the Hopf-invariant-one classes eta, nu, sigma together with the Kervaire-invariant-one classes that exist. So an explicit small set of famous elements accounts for the whole image.

### 317 — Strict higher categories model spaces in every dimension
- **Field:** Topology
- **Problem:** Thomason showed the category of small ordinary categories models the homotopy theory of spaces. Ara and Maltsiniotis conjectured the same for strict n-categories, categorified structures with strictly associative composition, for every dimension n including n = infinity, via so-called Thomason model structures.
- **What it solves:** It resolves the Ara-Maltsiniotis conjecture. For every n at least 1 and for n = omega, small strict globular n-categories admit proper combinatorial Thomason model structures that are Quillen equivalent to simplicial sets, meaning equivalent as homotopy theories. So strict higher categories model the homotopy theory of spaces in every stated dimension.

### 318 — Chromatic splitting: counterexamples and filtrations
- **Field:** Topology
- **Problem:** Chromatic splitting conjectures predict that the p-completed sphere spectrum, after localization at height n, decomposes as a genuine sum of simpler localized pieces. Strong and weak versions of this splitting were expected to hold broadly. Do they?
- **What it solves:** Partly no, partly yes. It disproves strong chromatic splitting at height three for primes at least 5, and disproves weak splitting for the derived p-completed sphere at heights p for p at least 5 and p+1 for p at least 7. Still, for n at least 1 and p greater than n+1, the overlap piece L_{n-1}L_{K(n)}S admits a filtration with 2^n stages whose pieces are exactly the predicted localized-sphere summands, so the splitting survives in filtered form. At height three and prime three, even finite assembly from such pieces fails in the category of E(2)-local modules over the derived completed sphere.

### 319 — The Hahn-Wilson conjecture fails at height two
- **Field:** Topology
- **Problem:** The Hahn-Wilson conjecture predicted that any connective p-complete spectrum of exact fp-type 2, meaning finite projective type seeing chromatic height exactly 2, can be assembled from the Brown-Peterson summand BP<2> by finitely many sums, shifts, cones, and retracts. Is that true?
- **What it solves:** No. For every sufficiently large prime p, it constructs a connective p-complete spectrum of exact fp-type two that cannot be built from completed BP<2> by those finitely many operations. The examples do satisfy the known finite and telescopic localization comparisons, so they are subtle counterexamples rather than objects that break everything else.

### 320 — Homotopy equivalent but not homeomorphic 4-manifolds
- **Field:** Topology
- **Problem:** The Borel conjecture claims rigidity for closed aspherical manifolds: any homotopy equivalence between two of them should come from a homeomorphism, so homotopy type determines the space. Does this hold in dimension four?
- **What it solves:** It constructs closed connected aspherical topological 4-manifolds that are homotopy equivalent but not homeomorphic, with a shared word-hyperbolic fundamental group, a group with negatively curved large-scale geometry. This disproves even the weakest form of the Borel conjecture in dimension four, the mere existence of some homeomorphism, and does so with strong hypotheses on the group.

### 321 — Wall's finite D(2) conjecture is false
- **Field:** Topology
- **Problem:** Wall's D(2) problem asks whether a finite connected 3-dimensional CW complex, a space built from cells, whose universal cover has no integral homology above degree two and whose third cohomology vanishes with every local coefficient system, must be homotopy equivalent to a finite 2-dimensional complex.
- **What it solves:** It builds a finite 3-dimensional complex satisfying both homological conditions but admitting no finite 2-dimensional homotopy model. This disproves Wall's finite D(2) conjecture. The example has infinite fundamental group, so the finite-group case remains a separate question.

### 381 — Exotic four-spheres and the smooth Poincare conjecture
- **Field:** Topology
- **Problem:** The smooth four-dimensional Poincare conjecture asks whether every smooth 4-manifold that is topologically a 4-sphere must also be smoothly the standard one. It was the last open case of the Poincare problem and one of the most famous open questions in geometry.
- **What it solves:** The conjecture is false. Using Khovanov homology, the work detects exotic smooth 4-spheres, ones needing both 1- and 3-handles in every handle decomposition, and a smoothly knotted 2-sphere in the standard 4-sphere whose knot group is infinite cyclic. Nonabelian monopole invariants then produce infinitely many pairwise distinct smooth structures on the 4-sphere, with Yamabe invariants at most -8 times sqrt(2) times pi, one attaining that exact value in no conformal class. That sphere generates a free cyclic piece of the connected-sum monoid of oriented smooth homotopy 4-spheres, and the full monoid is not finitely generated. For topologists this means 4-dimensional smooth topology has infinitely many inequivalent versions of the simplest possible space.

## Functional analysis

### 322 — Sphere isometries extend to linear maps, solving Tingley's problem
- **Field:** Functional analysis
- **Problem:** A Banach space is a complete normed vector space. Tingley asked whether a surjective isometry, a distance-preserving map onto, between the unit spheres of two Banach spaces must extend to a linear isometry of the whole spaces. In other words, does the sphere alone know the whole space?
- **What it solves:** It resolves Tingley's problem positively. Every surjective isometry between unit spheres of nonzero real Banach spaces extends uniquely to a surjective real-linear isometry of the full spaces. No dimension restriction is needed, so the metric geometry of the unit sphere determines the Banach space up to linear isometry.

### 323 — The separable quotient problem is independent of standard set theory
- **Field:** Functional analysis
- **Problem:** The separable quotient problem asks whether every infinite-dimensional Banach space has a quotient space that is infinite-dimensional and separable, meaning it contains a countable dense subset. It resisted ZFC, the standard axioms of set theory. Is it decidable in ZFC?
- **What it solves:** Relative to the consistency of a measurable cardinal, a type of very large infinite cardinal, it proves independence from ZFC. There is a model of set theory in which every real and complex Banach space has a separable infinite-dimensional quotient, while the continuum hypothesis produces counterexamples over both fields. So the problem has no ZFC answer unless that large-cardinal consistency fails.

### 324 — Bi-Lipschitz spaces that are not linearly isomorphic
- **Field:** Functional analysis
- **Problem:** Two spaces are bi-Lipschitz equivalent when their metrics agree up to a bounded multiplicative distortion. The separable Lipschitz-isomorphism problem asked whether bi-Lipschitz equivalent separable Banach spaces must have the same linear structure, that is, must be linearly isomorphic.
- **What it solves:** No. It constructs separable real Banach spaces that are globally bi-Lipschitz equivalent yet not linearly isomorphic, resolving the problem negatively. So even the full metric structure, up to bi-Lipschitz equivalence, does not determine a separable Banach space's linear isomorphism class. A companion paper proves a related tool: bi-Lipschitz absorption of the space c0 without containing a linear copy of c0.

### 325 — The complete Crouzeix conjecture
- **Field:** Functional analysis
- **Problem:** The numerical range W(A) of an operator is the set of values obtained by pairing Ax with a unit vector x. Crouzeix conjectured that evaluating a polynomial at an operator can inflate its norm by at most a factor of 2 relative to the polynomial's maximum on W(A). The complete version asks for this with matrix-valued polynomials and infinite-dimensional operators.
- **What it solves:** It resolves the complete conjecture. For every bounded operator A on a complex Hilbert space and every finite matrix-valued polynomial P, the norm of P[A] is at most 2 times the supremum of the norms of P(z) over z in W(A). The constant 2 is best possible, does not depend on the matrix size, and holds in infinite dimensions. The catalog lists two proofs, one direct and one structural.

### 326 — Cotype-cotype conjecture, with the approximation property
- **Field:** Functional analysis
- **Problem:** Rademacher cotype is a probabilistic measure of how far a space is from Hilbert space, defined through random sums. The cotype-cotype conjecture says that a Banach space with finite Rademacher cotype, whose dual also has finite Rademacher cotype, must be K-convex, equivalently have nontrivial Rademacher type. Does this hold?
- **What it solves:** It resolves the conjecture for real Banach spaces with the approximation property, meaning finite-rank operators can approximate the identity on compact sets. Such a nonzero space is K-convex if and only if it and its dual both have finite Rademacher cotype, with possibly different exponents. Equivalently, the two cotype assumptions together force nontrivial Rademacher type.

### 327 — Markov type characterizes superreflexivity
- **Field:** Functional analysis
- **Problem:** Markov type p is an inequality controlling how random walks in a space spread out. Naor asked whether a Banach space with Markov type p for some p greater than 1 must be superreflexive, meaning it admits an equivalent uniformly convex norm, a renorming under which the unit ball curves uniformly. Does nontrivial Markov type force good geometry?
- **What it solves:** Yes. Every real Banach space with Markov type p for some p greater than 1 admits an equivalent uniformly convex norm. Together with the known converse direction, this makes nontrivial Markov type an exact characterization of superreflexivity.

### 328 — Nonexpansive maps on reflexive spaces have fixed points
- **Field:** Functional analysis
- **Problem:** A nonexpansive map never increases distances. A reflexive Banach space is one where bounded sequences have weakly convergent subsequences. Kirk's problem asks whether every nonexpansive map from a nonempty closed bounded convex subset of a reflexive Banach space into itself must have a fixed point. Earlier positive answers needed the stronger assumption of uniform convexity.
- **What it solves:** It resolves Kirk's reflexive-space fixed-point problem: yes, every such map has a fixed point, in a real reflexive Banach space, using the original norm. No renorming and no uniform convexity assumption is needed.

### 329 — Pietsch's metric-entropy duality conjecture is false
- **Field:** Functional analysis
- **Problem:** Metric entropy measures how many small copies of one body are needed to cover another; these counts are covering numbers. The polar body is the dual body under the natural pairing of vectors. Pietsch conjectured a dimension-free duality: covering numbers of a convex body and of its polar should compare up to universal constants. Do such constants exist?
- **What it solves:** No. It constructs origin-symmetric convex bodies that violate every proposed choice of universal constants in the conjectured comparison, even in the special case where the covering body is a cube. So Pietsch's dimension-free duality cannot hold.

### 330 — Kalton's Lipschitz-free approximation question, answered negatively
- **Field:** Functional analysis
- **Problem:** Every metric space M has a Lipschitz-free Banach space F(M) built from it, in which M sits isometrically and Lipschitz maps out of M become linear maps out of F(M). Kalton asked whether, over a countable uniformly discrete M, the approximation property on F(M) forces the bounded approximation property. The approximation property means finite-rank operators approximate the identity on compact sets, and the bounded version also requires those operators to have uniformly bounded norms.
- **What it solves:** No. It constructs a countable uniformly discrete metric space whose real Lipschitz-free space has the approximation property but not the bounded approximation property. Concretely, finite-rank operators do approximate the identity on every compact set, but their norms cannot share a finite bound.

### 331 — Midpoint convexity that cannot be renormed, with unbounded diamond distortion
- **Field:** Functional analysis
- **Problem:** Asymptotic midpoint uniform convexity is a metric property saying that midpoints of long-separated pairs sit uniformly deep inside. Two questions: does it imply the space admits an equivalent asymptotically uniformly convex norm, and does it bound the distortion of diamond configurations, a test pattern that measures curvature?
- **What it solves:** Both answers are no. It constructs a real reflexive Banach space with an asymptotically midpoint uniformly convex norm but no equivalent asymptotically uniformly convex norm, extending Baudier's separation between the two notions to reflexive spaces. In the same space, countably branching diamond configurations of depth k require distortion at least sqrt(1 + k/12), so midpoint uniform convexity does not force uniformly bounded diamond distortion even under reflexivity.

### 332 — The sequence space l1 has metric Markov cotype two
- **Field:** Functional analysis
- **Problem:** Metric Markov cotype two is a nonlinear geometric property that controls how well a space supports extension theorems for Lipschitz maps. Mendel and Naor asked whether real l1, the space of absolutely summable sequences, has it.
- **What it solves:** It proves real l1 has metric Markov cotype two. As a consequence, every Lipschitz map from an arbitrary subset of a real Hilbert space into l1 extends to the whole space with only a universal multiplicative loss in its Lipschitz constant. That resolves Ball's extension problem for this target space.

## Differential geometry

### 333 — Every closed surface embeds isometrically in 4-space
- **Field:** Differential geometry
- **Problem:** A Riemannian metric on a surface gives a smoothly varying notion of distance. The isometric immersion problem asks whether every such surface can be placed in Euclidean space without stretching, so all measured distances are preserved. Does this hold for every closed surface in Euclidean 4-space?
- **What it solves:** Yes. Every closed smooth Riemannian surface admits a smooth isometric immersion into Euclidean 4-space, resolving the closed-surface form of the four-dimensional isometric-immersion problem. The result covers nonorientable surfaces and metrics of arbitrary Gaussian curvature, so no curvature restriction is needed.

### 334 — A smooth metric on the plane that cannot immerse locally in 3-space
- **Field:** Differential geometry
- **Problem:** The local isometric realization problem asks whether every smooth metric near a point can be realized by a smooth surface in 3-space near the origin, possibly after shrinking the neighborhood. Does such a local embedding always exist in the smooth category?
- **What it solves:** No. It constructs a smooth positive-definite metric on the open square with coordinates between -1 and 1 such that no neighborhood of the origin admits a smooth isometric immersion into 3-space. This answers the unrestricted smooth local realization problem negatively, and shrinking the neighborhood does not help.

### 335 — An integral scalar-curvature bound tied to simplicial volume
- **Field:** Differential geometry
- **Problem:** Scalar curvature is a pointwise measure of how volumes fail to behave Euclideanly. Simplicial volume is a topological complexity measure built from counting singular simplices. Gromov asked how much negative scalar curvature a manifold must carry in terms of its simplicial volume. A related Gromov-Lawson conjecture asked whether manifolds admitting positive scalar curvature must be rationally inessential, meaning the fundamental class maps to zero in the classifying space of the fundamental group after tensoring with the rationals.
- **What it solves:** It proves the inequality: the integral of the n/2 power of the negative part of the scalar curvature is at least a_n times the simplicial volume, for every closed connected oriented smooth n-manifold with n at least 3 and every smooth metric, where a_n is a positive constant depending only on the dimension. It also proves that positive scalar curvature forces rational inessentiality, resolving the Gromov-Lawson conjecture, and concludes that every nonnegative-scalar-curvature metric on a closed aspherical manifold is flat.

### 336 — Positive-width conclusions under spectral scalar curvature
- **Field:** Differential geometry
- **Problem:** Gromov's width conclusions say that positive scalar curvature forces a manifold to collapse macroscopically onto a lower-dimensional complex, with all fibers small. Can such conclusions survive when the curvature hypothesis is weakened to a spectral condition, namely that the operator minus four times the Laplacian plus the scalar curvature is at least 1 as a quadratic form?
- **What it solves:** Yes, in codimension two. Every complete connected smooth n-manifold without boundary, n at least 3, satisfying that spectral inequality admits a continuous map to a simplicial complex of dimension at most n-2 whose fibers all have diameter bounded by a constant depending only on n. It also shows the universal cover of any closed positive-scalar-curvature manifold has continuous macroscopic dimension at most n-2 for every n at least 2.

### 337 — Cartan-Hadamard isoperimetry and sharp fillings in CAT(0) spaces
- **Field:** Differential geometry
- **Problem:** The Cartan-Hadamard isoperimetric problem asks whether, in a complete simply connected manifold with sectional curvature at most kappa for some kappa at most 0, every region of given volume has perimeter at least that of the model-space ball of the same volume. A parallel problem asks for sharp Euclidean-style filling bounds for cycles in CAT(0) spaces, spaces where geodesic triangles are at least as thin as Euclidean ones.
- **What it solves:** It proves the generalized Cartan-Hadamard isoperimetric inequality in every dimension, with the sharp comparison to the equal-volume model ball, and shows that for kappa = 0 the only bounded equality regions of positive volume are Euclidean balls. It also proves sharp Euclidean filling bounds for compactly supported integral n-cycles, n at least 2, in arbitrary proper CAT(0) spaces.

### 338 — Yau's uniformization conjecture
- **Field:** Differential geometry
- **Problem:** A Kahler manifold carries compatible complex, Riemannian, and symplectic structures. Holomorphic bisectional curvature measures curvature of complex 2-planes. Yau's uniformization conjecture asks whether every complete connected noncompact Kahler manifold with strictly positive holomorphic bisectional curvature must be biholomorphic to complex n-space.
- **What it solves:** It proves the conjecture: any such manifold is biholomorphic to C^n, meaning equivalent as a complex manifold. So positive holomorphic bisectional curvature alone forces the manifold to be standard complex space, with no extra assumptions like curvature bounds at infinity.

### 339 — Katok's entropy rigidity conjecture
- **Field:** Differential geometry
- **Problem:** On a closed negatively curved manifold, the geodesic flow tracks all geodesics moving at unit speed and has many invariant measures, each with an entropy measuring its unpredictability. Riemannian volume gives the Liouville measure. Katok conjectured that this measure has the largest possible entropy only in the locally symmetric case, the constant-curvature-like geometry.
- **What it solves:** It proves the conjecture for closed connected Riemannian manifolds of dimension at least three with strictly negative sectional curvature: the normalized Liouville measure maximizes entropy for the geodesic flow if and only if the metric is locally symmetric. Maximal entropy therefore detects the most homogeneous geometry.

### 340 — The nearby Lagrangian conjecture is false
- **Field:** Differential geometry
- **Problem:** The cotangent bundle of a manifold is a natural phase space of twice the dimension. The nearby Lagrangian conjecture asks whether every closed exact Lagrangian submanifold of a cotangent bundle must be Hamiltonian isotopic to the zero section, that is, deformable to the base through the natural dynamics of the space. Partial results showed such submanifolds are at least homotopy equivalent to the base.
- **What it solves:** It disproves the unrestricted conjecture. For some sufficiently large even N, it constructs a closed exact embedded Lagrangian in the cotangent bundle of S^9 times S^(N-1) that is diffeomorphic to the base but not Hamiltonian isotopic to the zero section. So smooth equivalence is genuinely weaker than Hamiltonian equivalence here.

### 341 — Donaldson's hypersymplectic deformation conjecture
- **Field:** Differential geometry
- **Problem:** A closed 2-form on a 4-manifold measures flux through surfaces. A hypersymplectic structure is a positive triple of closed 2-forms, normalized so their pairwise integrals give the identity matrix. Donaldson conjectured such triples can be deformed into hyperkähler triples, the special geometric structures on 4-manifolds attached to three compatible complex structures.
- **What it solves:** It proves the conjecture in a cohomology-preserving form. Every positive normalized triple deforms, through positive closed triples, to a hyperkähler triple while keeping all three cohomology classes fixed. Any positive triple can first be normalized by a constant linear change of variables, so the result covers all positive triples.

### 342 — Donaldson's tamed-to-compatible conjecture
- **Field:** Differential geometry
- **Problem:** An almost complex structure chooses complex lines in each tangent plane. A symplectic form can tame it, meaning positivity on complex lines, or be compatible with it, a stronger condition that also makes the pair define a Riemannian metric. Donaldson asked whether, on a closed 4-manifold, tameness by some symplectic form implies compatibility with some symplectic form.
- **What it solves:** It proves the conjecture: every smooth almost complex structure on a closed 4-manifold that is tamed by a symplectic form admits a compatible symplectic form. The almost complex structure stays fixed, while the cohomology class of the form may change. On 4-manifolds the two notions are therefore effectively equivalent.

### 343 — Sharp conditions for packing symplectic balls in high dimensions
- **Field:** Differential geometry
- **Problem:** Exactly when can finitely many symplectic balls be packed, without overlap, inside a larger symplectic ball? Symplectic geometry has its own notion of size, called capacity, which is stricter than ordinary volume.
- **What it solves:** Proves the Siegel-Yao conjecture in every even dimension 6 and above, for balls of any capacities. The packing exists if and only if two simple conditions hold: the sum of the n-th powers of the small capacities is less than the n-th power of the big capacity, and every pair of small capacities adds up to less than the big one. A volume condition plus a pairwise condition completely settles the problem.

### 344 — The metric Blaschke conjecture
- **Field:** Differential geometry
- **Problem:** The diameter of a space is the largest distance between two points, and the injectivity radius is the scale below which shortest paths from a point are unique. If these two numbers are equal, must the space be one of the most symmetric spaces known?
- **What it solves:** Proves the answer is yes. Every closed connected Riemannian manifold (positive dimension) whose injectivity radius equals its diameter is, after rescaling, a standard compact rank-one symmetric space. These are the model spaces like round spheres and projective spaces. The equality of two crude global measurements forces maximal symmetry.

### 345 — Infinitely many closed geodesics on spheres and three-manifolds
- **Field:** Differential geometry
- **Problem:** Does every smooth way of measuring distance on a sphere produce infinitely many geometrically distinct closed geodesics, meaning loops that locally minimize length?
- **What it solves:** Proves that every smooth Riemannian metric on the n-sphere, for any n at least 2, has infinitely many prime closed geodesics whose images (the actual traced-out curves) are pairwise distinct. The same holds on any closed manifold that is smoothly finitely covered by a sphere, and on every closed three-manifold. No orientability or nondegeneracy assumptions are needed.

### 346 — Sharp bounds on the singular set of stationary integral varifolds
- **Field:** Differential geometry
- **Problem:** A varifold is a generalized surface that may repeat sheets and have singular points. For one that is stationary (a critical point of area, like a minimal surface), how large can its set of singular points be?
- **What it solves:** Proves the singular set of a stationary integral m-varifold in a Euclidean open set has Hausdorff dimension at most m minus 1, a bound that is sharp in every dimension and codimension. On round spheres the work also gives almost-everywhere regularity: the singular set has zero m-dimensional measure, so the varifold is a genuine smooth surface at almost every point.

### 347 — Counterexamples to strong forms of Arnold's fixed-point conjecture
- **Field:** Differential geometry
- **Problem:** Arnold's conjecture predicts that a Hamiltonian diffeomorphism (the time-one map of a classical mechanical evolution) must have at least as many fixed points as the minimum number of critical points any smooth function on the manifold can have. Do the strongest known forms of this lower bound hold?
- **What it solves:** Builds counterexamples to the strong versions. On simply connected closed Kahler manifolds of real dimension 22, a nondegenerate Hamiltonian diffeomorphism can have far fewer fixed points than the stable Morse number predicts, and the shortfall is unbounded. Separately, on the complex quadric threefold it produces a Hamiltonian diffeomorphism with exactly three fixed points, while every smooth function there needs at least four critical points.

### 348 — Nonnegatively curved Einstein four-manifolds and a topological gap
- **Field:** Differential geometry
- **Problem:** Which closed four-dimensional Einstein manifolds (Ricci curvature is a constant times the metric) also have nonnegative sectional curvature? Classifying them is a basic open case in the geography of four-manifolds.
- **What it solves:** Gives the full classification: with a positive Einstein constant and nonnegative sectional curvature, the universal Riemannian cover is, up to scaling, the round 4-sphere, complex projective 2-space with the Fubini-Study metric, or a product of two round 2-spheres of equal size. It also proves a gap theorem: a closed simply connected nonnegatively curved 4-manifold whose trace-free Ricci curvature has small enough L2 norm (below one universal constant) is diffeomorphic to one of these models.

### 349 — The Solomon-Yau least-volume conjecture
- **Field:** Differential geometry
- **Problem:** Apart from the equator, what is the smallest possible volume of a closed minimal hypersurface (a surface that minimizes area to first order) inside a round sphere?
- **What it solves:** Proves the Solomon-Yau conjecture for minimal hypersurfaces of round spheres. For every m at least 2, a closed connected minimal immersion into the unit (m+1)-sphere whose image is not a totally geodesic equator has volume at least that of the smallest minimal Clifford product, counted with covering multiplicity. So the Clifford examples are exactly the runners-up to the equator.

### 350 — Yau's nodal conjecture: surfaces and counterexamples
- **Field:** Differential geometry
- **Problem:** Yau conjectured that the zero set of an eigenfunction of the Laplacian with eigenvalue lambda has (n-1)-dimensional measure bounded by a constant times the square root of lambda. Is this sharp upper bound true for every fixed smooth metric?
- **What it solves:** Proves the sharp C-times-sqrt(lambda) upper bound on every fixed smooth closed surface, which completes Yau's conjecture in dimension two. Then shows the bound fails for fixed smooth metrics in dimensions three and four, even for metrics arbitrarily close to the round metric on the 3-sphere. In dimension five the nodal measure can grow faster than lambda to the power 1/2 plus epsilon for some fixed positive epsilon, so no small power improvement can rescue the bound.

### 351 — Scalar curvature detects four-dimensional Ricci-flow singularities
- **Field:** Differential geometry
- **Problem:** A Ricci flow can develop a singularity in finite time. A long-standing conjecture asks whether the scalar curvature, one particular curvature measurement, must always blow up when that happens.
- **What it solves:** Proves the conjecture in dimension four: a smooth Ricci flow on a closed 4-manifold continues smoothly past any finite time at which scalar curvature stays uniformly bounded. It also constructs a higher-dimensional flow with bounded scalar curvature but unbounded full curvature at its finite maximal time, so the unrestricted conjecture is false.

### 352 — Finite-time singularity of Calabi flow
- **Field:** Differential geometry
- **Problem:** Calabi flow evolves a Kahler metric in the direction of changing scalar curvature, aiming for metrics of constant scalar curvature. Chen conjectured this flow exists smoothly for all time. Is that true?
- **What it solves:** Disproves Chen's conjecture by building a smooth U(10)-invariant Kahler metric on complex projective 10-space whose Calabi flow develops a singularity in finite time. The metric sits in the same Kahler class as the Fubini-Study metric, so the flow breaks down even in a class that contains a constant-scalar-curvature metric.

### 353 — Sharp dimension threshold for affine Bernstein rigidity
- **Field:** Differential geometry
- **Problem:** An affine-maximal graph is a graph that is a critical point of a natural affine-invariant area functional. A Bernstein-type question asks whether a complete convex one must be an elliptic paraboloid.
- **What it solves:** Proves rigidity in dimensions three through nine: every smooth locally uniformly convex affine-maximal graph in that range, complete for its induced Euclidean metric, is an elliptic paraboloid. It then builds a smooth entire non-quadratic example in dimension ten, so the threshold is exactly right. In dimensions three through nine the paraboloid classification also holds for connected open convex affine-maximal hypersurfaces complete for the affine Berwald-Blaschke metric.

### 354 — Isoperimetric regions in the cubic three-torus
- **Field:** Differential geometry
- **Problem:** In the flat three-torus formed by a unit cube with opposite faces glued, what shape encloses a given volume with the least surface area?
- **What it solves:** Determines the whole isoperimetric profile and classifies every minimizer: round balls, circular tubes around the shortest closed geodesics, coordinate slabs, and complements of these. The minimizing type changes only at volumes 4 pi / 81 and 1 / pi, and at each transition exactly the two adjacent types minimize.

### 355 — Unique tangent flows at the first surface singularity
- **Field:** Differential geometry
- **Problem:** When a surface shrinks by mean-curvature flow and first develops a singularity, do all magnifications near the singular point, run backward in time, show the same limiting shape? Uniqueness of tangent flows was open without extra geometric assumptions.
- **What it solves:** Proves uniqueness at the first singular time for smooth compact connected embedded surfaces in 3-dimensional space. At every singular point, all backward tangent flows with that center agree as area measures at every negative time, in the original coordinates. No mean-convexity or assumed tangent model is required.

### 356 — Gigli's characterization of Alexandrov curvature
- **Field:** Differential geometry
- **Problem:** Alexandrov curvature bounded below is a synthetic way to say a possibly singular space has sectional curvature at least kappa. Gigli conjectured it can be detected by the analytic RCD condition together with a distributional sectional curvature bound. Is that so?
- **What it solves:** Proves Gigli's conjecture in every integer dimension n at least 2. Alexandrov curvature at least kappa is exactly characterized by the full-support RCD((n-1)kappa, n) condition, with reference measure the n-dimensional Hausdorff measure, plus distributional sectional curvature at least kappa in the original global test classes. The RCD condition is used in unreduced form.

### 357 — Bi-Lipschitz coordinates at every regular RCD point
- **Field:** Differential geometry
- **Problem:** In a noncollapsed space with synthetic lower Ricci curvature bounds (an RCD(K,n) space), a regular point is one whose every tangent cone is Euclidean. Is such a point actually manifold-like in a quantitative, coordinate sense?
- **What it solves:** Proves that every regular point of a noncollapsed RCD(K,n) space, for real K and integer n at least 2, has an open neighborhood that is bi-Lipschitz equivalent to an open subset of n-dimensional Euclidean space. The distortion constant may depend on the point, and the reference measure is exactly n-dimensional Hausdorff measure.

### 358 — A three-manifold with no conjugate points and no nonpositively curved metric
- **Field:** Differential geometry
- **Problem:** A metric without conjugate points and a metric of nonpositive sectional curvature are two related curvature-existence properties. Does the first imply the second?
- **What it solves:** Constructs a closed connected orientable smooth 3-manifold that admits a metric with no conjugate points but admits no metric of nonpositive sectional curvature. This answers the question in the negative already in dimension three.

### 359 — Negative Kahler curvature without bounded holomorphic coordinates
- **Field:** Differential geometry
- **Problem:** Classically, negatively curved simply connected Riemann surfaces can be uniformized as bounded domains, which rests on having enough bounded holomorphic functions. Does an analogous bounded-domain uniformization hold for complete negatively curved Kahler domains?
- **What it solves:** Constructs a contractible domain in complex 3-space carrying a complete negatively pinched Kahler metric yet having no bounded holomorphic coordinates, so bounded-domain uniformization fails there. A higher-dimensional example has sectional curvature at most -1 and only constant bounded holomorphic functions, though its curvature is not bounded below.

### 360 — Villani's convexity conjecture and regular optimal transport
- **Field:** Differential geometry
- **Problem:** In optimal transport on a manifold, the injectivity domain at a tangent space is the set of directions where the exponential map stays one-to-one. Villani conjectured these domains are convex when the manifold satisfies the weak Ma-Trudinger-Wang (MTW) curvature condition.
- **What it solves:** Proves the conjecture on every closed connected Riemannian manifold of dimension at least two with weak MTW curvature: all tangent injectivity domains are convex. As a consequence, for transport between two measurable probability densities bounded above and away from zero using squared distance cost, the optimal map and its inverse are both Holder continuous.

### 361 — Counterexamples to Yau's harmonic dimension bound
- **Field:** Differential geometry
- **Problem:** On Euclidean space, harmonic functions growing at most like degree k form a space of a specific finite dimension. Yau proposed that complete manifolds with nonnegative Ricci curvature satisfy the same Euclidean count for harmonic functions of integer growth. Is the bound true?
- **What it solves:** Disproves the proposed bound. For every sufficiently large integer k there is a complete smooth metric on 3-dimensional Euclidean space carrying at least (k+2) squared independent harmonic functions of growth at most k, which exceeds the Euclidean count of (k+1) squared. The constructed metric may depend on k.

## Partial differential equations

### 362 — Global smooth solutions for relativistic Vlasov-Maxwell
- **Field:** Partial differential equations
- **Problem:** The relativistic Vlasov-Maxwell system describes a collisionless plasma: charged particles moving at relativistic speeds coupled to their own electromagnetic field. Does the three-dimensional system with one particle species have smooth solutions for all time from large initial data?
- **What it solves:** Proves global existence and uniqueness of smooth solutions. The initial data may be arbitrarily large and smooth, provided the particle density is compactly supported and the electromagnetic fields have finite energy and bounded derivatives of every order. The solution then stays smooth on every finite time interval.

### 363 — Nonunique entropy solutions with exact local conservation for Boltzmann
- **Field:** Partial differential equations
- **Problem:** The Boltzmann equation models a dilute gas of colliding hard spheres. Are physically reasonable weak solutions (entropy solutions) determined uniquely by their initial data?
- **What it solves:** Constructs two distinct global entropy solutions of the three-dimensional periodic hard-sphere Boltzmann equation starting from the same nonnegative initial density, which has bounded velocity support and finite mass, energy, and absolute entropy. Both solutions are strongly continuous in L1 and satisfy exact local conservation of mass, momentum, and kinetic energy. Uniqueness therefore fails even under strong physical constraints.

### 364 — Kinetic limits and fluctuations over the full Boltzmann lifespan
- **Field:** Partial differential equations
- **Problem:** Deriving the Boltzmann equation from Newton's laws for many-particle gases was previously justified only for short times. Can the derivation cover the entire time interval on which the Boltzmann solution stays regular?
- **What it solves:** Derives the nonlinear Boltzmann equation from three-dimensional grand-canonical Newtonian gases over every regular kinetic interval, with uniform Gaussian decay. The particle potentials may be any stable finite-range radial potentials, allowing attractive wells and a singular repulsive core. A companion paper proves finite-dimensional Gaussian fluctuations for hard spheres, centered at the exact microscopic expectation and governed by the linear fluctuating Boltzmann equation.

### 365 — Recovering a metric and a connection from one boundary patch
- **Field:** Partial differential equations
- **Problem:** In inverse boundary problems, measurements on the boundary are used to recover hidden interior structure. Can measurements confined to a single small open patch of the boundary determine both an unknown metric and an unknown connection inside?
- **What it solves:** Proves that zero-frequency measurements on any nonempty open boundary patch determine a smooth metric and a smooth unitary connection on a trivial Hermitian rank-two bundle over a compact connected manifold of dimension at least three, up to diffeomorphism and gauge that are fixed on that patch. Inputs and observations use the same patch. In contrast, it also shows distinct bounded measurable positive scalar conductivities on the 3-ball can produce identical full-boundary data, so smoothness matters.

### 366 — The planar Mumford-Shah regularity conjecture
- **Field:** Partial differential equations
- **Problem:** The Mumford-Shah functional finds an image approximation that is smooth except along a discontinuity set, modeling edges and cracks. Its interior regularity conjecture asks what the discontinuity set of a minimizer must look like inside the domain.
- **What it solves:** Resolves the conjecture for reduced absolute planar minimizers with bounded fidelity data. Locally the closed discontinuity set is one of three things: a C^{1,alpha} arc, a regular crack tip, or three arcs meeting at 120-degree angles. Only finitely many global connected components meet any compact interior region.

### 367 — The critical dimension for the one-phase Bernoulli problem
- **Field:** Partial differential equations
- **Problem:** The one-phase Bernoulli problem is a free-boundary obstacle-type problem. Above what dimension can minimizers develop genuine singular free boundaries, rather than smooth ones?
- **What it solves:** Establishes seven as the first dimension that admits a nonflat, one-homogeneous global minimizer of the one-phase Bernoulli energy. Consequently, minimizing free boundaries are smooth through dimension six, and in higher dimensions the singular set has dimension at most n minus 7.

### 368 — The three-dimensional Ball-Evans approximation problem
- **Field:** Partial differential equations
- **Problem:** Given a homeomorphism between domains whose weak derivatives are p-integrable (a W^{1,p} Sobolev map), can it be approximated strongly in the same norm by smooth diffeomorphisms onto the same target? Ball and Evans posed this in the context of nonlinear elasticity.
- **What it solves:** Resolves the problem in dimension three: every W^{1,p} homeomorphism between arbitrary bounded domains in 3-dimensional space, for any p from 1 up to infinity, is a strong W^{1,p} limit of smooth diffeomorphisms onto the same target. The proof splits into the ranges up to p = 2 and above it.

### 369 — The hot spots conjecture for simply connected planar domains
- **Field:** Partial differential equations
- **Problem:** The hot spots conjecture says that in an insulated homogeneous domain, the eventual hottest and coldest points lie on the boundary. Equivalently, the first nonconstant Neumann eigenfunction of the Laplacian reaches its extrema only at the boundary.
- **What it solves:** Proves a strict form of Burdzy's simply connected planar version. On every smooth bounded simply connected planar domain, each nonzero eigenfunction for the first positive Neumann eigenvalue has no interior critical point, so all global extrema sit on the boundary. The result allows the eigenvalue to have multiplicity greater than one.

### 370 — The subcritical Lane-Emden and Henon-Lane-Emden conjectures
- **Field:** Partial differential equations
- **Problem:** For the coupled elliptic system with power nonlinearities (and polynomial weights, in the Henon version), for which exponents does a positive solution on all of space exist? The conjecture predicted nonexistence exactly in the subcritical range.
- **What it solves:** Resolves both conjectures. For dimension n at least 2, positive exponents p and q, and real weights A and B, the system with -Delta u equal to |x|^A v^p and -Delta v equal to |x|^B u^q has no positive entire solution whenever (n+A)/(p+1) plus (n+B)/(q+1) exceeds n minus 2. Solutions need only be continuous at the origin and classical elsewhere, with no symmetry or growth assumptions. Combined with known radial existence results, this gives the exact existence criterion for n at least 3 and weights above -2.

### 371 — Stable blowup for a defocusing Schrodinger equation
- **Field:** Partial differential equations
- **Problem:** Defocusing nonlinear Schrodinger equations, where the nonlinearity spreads waves apart, are expected in many settings to keep solutions regular. Can solutions still blow up in finite time in a supercritical regime, and can that blowup be stable?
- **What it solves:** For a sufficiently large odd power of the nonlinearity, constructs a nonempty open set of initial data in a Sobolev space H^k on the 12-dimensional torus, with k above 8, whose solutions blow up in finite time. Because the set of such data is open, the blowup survives all small Sobolev perturbations. This shows finite-time blowup is a stable phenomenon in this supercritical defocusing setting.

### 372 — Global uniqueness in smooth isotropic elasticity
- **Field:** Partial differential equations
- **Problem:** In an elasticity inverse problem, one pushes on the boundary of an elastic body and measures the resulting forces, seeking the two Lamé parameters that describe the material. Uniqueness was known only under extra assumptions like analyticity. Does the full boundary data determine the material with no such help?
- **What it solves:** Proves that full static boundary displacement-to-traction data determine both smooth real Lamé parameters on every bounded connected smooth domain in 3-dimensional space, assuming only mu is positive and 3 lambda plus 2 mu is positive on the closure. No analyticity, no proximity to constant coefficients, and no prior knowledge near the boundary is required.

### 373 — Nonattainment in three-marginal Coulomb transport
- **Field:** Partial differential equations
- **Problem:** In multi-marginal optimal transport with the repulsive Coulomb cost, the Monge ansatz hopes the optimal configuration of three particles is given by deterministic maps of one source particle. Does a minimizer of that form exist, even for smooth identical densities?
- **What it solves:** Shows the ansatz fails. An optimal three-particle Coulomb configuration need not be a deterministic function of the first particle, even when all three spatial densities are smooth and identical. The Monge and Kantorovich infima agree, but the Monge infimum is never attained. The same phenomenon holds for every inverse-power Riesz cost in every dimension at least two, with a suitable density in each case.

### 374 — Sharp one-third stability of optimal transport maps
- **Field:** Partial differential equations
- **Problem:** Optimal transport asks how to move one mass distribution onto another at least cost, and the best movement is a map (a Brenier map). How stably does that map change when the target distribution changes a little? Letrouit had conjectured the map changes at a square-root rate in the Wasserstein distance W2 between targets.
- **What it solves:** For a uniform source distribution on a compact convex body in dimension at least two, the L2 distance between two optimal maps is bounded by a constant times W2 to the power 1/3, uniformly over targets in a fixed compact set. The exponent 1/3 is the true limit even for targets made of just three atoms, so the conjectured square-root exponent is disproved. For practitioners this fixes the exact modulus of continuity used when transport maps are estimated or perturbed.

### 375 — De Giorgi's conjecture in dimension eight
- **Field:** Partial differential equations
- **Problem:** De Giorgi's 1978 conjecture asks whether a bounded solution of the Allen-Cahn equation (a model for phase transitions) that increases monotonically in one direction must be one-dimensional, meaning it really depends on just one linear coordinate. The conjecture was open at its critical dimension, eight.
- **What it solves:** The conjecture is proved at its sharp endpoint: every entire twice-differentiable solution on 8-dimensional space, bounded between -1 and 1 and strictly increasing in one direction, is a one-dimensional profile. A stronger companion theorem classifies all stable entire solutions in dimension seven as either constants or flat transition layers, with no energy-growth assumption needed. This settles a famous open problem about the geometry of phase-transition interfaces at exactly the dimension where it could still be true.

### 376 — Universal computation in forced Navier-Stokes flows
- **Field:** Partial differential equations
- **Problem:** Can the equations of an ordinary viscous, incompressible fluid (Navier-Stokes) simulate a computer? The question goes back to whether fluid flows can be Turing-complete, in the spirit of Moore's questions about computation in physical systems.
- **What it solves:** It constructs flows on a fixed flat three-dimensional domain, starting from rest, that perform universal computation when driven by a smooth external force. A terminating compiler translates any Turing machine and input into a finite recipe for the forcing, and a designated tracer particle enters a fixed region exactly when the simulated machine halts. The viscosity is a fixed positive computable constant. The result says fluid mechanics at everyday viscosity can encode arbitrary computation, which bears on what any general theory of Navier-Stokes could ever decide.

### 377 — Interior C-1,alpha regularity for infinity-harmonic functions
- **Field:** Partial differential equations
- **Problem:** Infinity-harmonic functions are the limiting p-harmonic objects arising as p goes to infinity; they model optimal Lipschitz extension and tug-of-war games. Whether their gradients are always Holder continuous in the interior, in three and more dimensions, was a central open regularity question.
- **What it solves:** Uniform interior C-1,alpha regularity is proved for bounded infinity-harmonic functions in every dimension d at least 3, for some positive exponent depending only on dimension. Concretely, the gradient's size and its Holder seminorm on a half-size ball are controlled by the function's oscillation on the full ball. The exponent is not explicit. This gives the first dimension-only gradient smoothness guarantee for these fully nonlinear degenerate equations in higher dimensions.
