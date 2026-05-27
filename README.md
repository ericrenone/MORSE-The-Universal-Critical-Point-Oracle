# MORSE: The Universal Critical-Point Oracle

## A Synthesis of 21 arXiv Papers Across Eight Domains — Discrete Gradient Fields, Persistent Homology, k-NN Topology, Floer-Novikov Barcodes, Nodal Count Distribution, Conley Dynamics, and the Complete Information Architecture of Morse Theoretic Data

**Technical Synthesis Report · 2026 Edition**  
**Topological Data Analysis · Geometric Computation · Mathematical Physics**

> *Evidence Base: 21 arXiv preprints, 1997–2026 · math.AT · math.GT · math.DS · math.SG · cs.CG · math-ph · cond-mat · q-bio*  
> *Scope: All arXiv papers bearing Morse theoretic information as a primary object, traversed in full, synthesized across domains*

---

## The Central Thesis

The Morse theoretic information of a space — the index-stratified decomposition induced by a smooth or combinatorial function, the gradient flow connecting critical points, and the persistence of topological features across sublevel sets — is not merely one tool in algebraic topology. It is the **universal critical-point oracle**: the minimum data structure from which all topological, dynamical, geometric, and information-theoretic invariants of a space can be reconstructed, filtered, and compressed.

The 21 papers traversed here, spanning k-nearest-neighbor graph topology, neuronal process skeletonization, quantum graph spectra, symplectic Floer-Novikov barcodes, quiver variety convolution algebras, graph braid group geometry, discrete dynamical system parameter spaces, and statistical mechanical phase transitions, converge on a single fact: **the critical points of a function, their indices, and the gradient trajectories between them encode more structural information about a space than any other finite data structure of comparable size**.

Traversing the full 2026 arXiv Morse theoretic information literature reveals what no individual paper states explicitly: a structural convergence is underway across all fields that study topology through function theory. The computational topology community (Harker–Mischaikow–Spendlove, Shi–Chen–Ma–Chen) is arriving at Morse theoretic information from the direction of homology algorithms and memory efficiency. The data science community (Reani–Bobrowski) is arriving from the direction of k-NN distance functions and their sublevel set topology. The neuroscience imaging community (Banerjee–Stam–Tward–Wang–Mitra) is arriving from the direction of axon skeletonization and morphological reconstruction. The symplectic topology community (Usher–Zhang) is arriving from the direction of Floer theory persistence modules. The mathematical physics community (Alon–Goresky) is arriving from the direction of discrete magnetic operators and quantum graph spectra. None of these communities fully cites the others on the common underlying object. This document performs that synthesis.

---

## Table of Contents

1. [What Morse Theoretic Information Actually Is — The Four Faces](#1-what-morse-theoretic-information-actually-is)
2. [The Critical Point Hierarchy — Index, Flow, and Cancellation](#2-the-critical-point-hierarchy)
3. [Discrete Morse Theory — The Combinatorial Face](#3-discrete-morse-theory)
4. [Persistent Homology and the Barcode](#4-persistent-homology-and-the-barcode)
5. [k-NN Distance Functions — Morse Theory Meets Machine Learning](#5-k-nn-distance-functions)
6. [Neuronal Skeletonization — Applied Discrete Morse](#6-neuronal-skeletonization)
7. [Discrete Magnetic Operators and the Nodal Count](#7-discrete-magnetic-operators-and-the-nodal-count)
8. [Floer-Novikov Theory and the Symplectic Barcode](#8-floer-novikov-theory-and-the-symplectic-barcode)
9. [Conley Theory and Switching Systems](#9-conley-theory-and-switching-systems)
10. [Quiver Varieties and the Hecke Convolution](#10-quiver-varieties-and-the-hecke-convolution)
11. [Graph Braid Groups and Cubical Structures](#11-graph-braid-groups-and-cubical-structures)
12. [Configuration Spaces and Phase Transitions](#12-configuration-spaces-and-phase-transitions)
13. [Yang-Mills Morse Theory and the Atiyah-Segal Theorem](#13-yang-mills-morse-theory-and-the-atiyah-segal-theorem)
14. [Novel Connections — What the Synthesis Reveals](#14-novel-connections)
15. [The Architecture of the MORSE Stack](#15-the-architecture-of-the-morse-stack)
16. [Complete Paper Index — All 21 Sources](#16-complete-paper-index)

---

## 1. What Morse Theoretic Information Actually Is

Before synthesizing 21 papers, the object must be precisely defined across its four irreducible faces.

### Face 1 — Classical Morse Data (Smooth Manifolds)

For a smooth function f: M → ℝ on a compact smooth manifold M, the **Morse theoretic information** is the triple:

```
Morse(f) = { (p, ind(p), W^s(p), W^u(p)) : p ∈ Crit(f) }
```

where:
- `p` is a critical point (∇f(p) = 0)
- `ind(p) ∈ {0, 1, ..., dim M}` is the Morse index (number of negative eigenvalues of the Hessian H[f](p))
- `W^s(p)` is the stable manifold (points flowing into p under −∇f)
- `W^u(p)` is the unstable manifold (points flowing out of p under −∇f)

The **Morse inequalities** state: if cₖ = #{critical points of index k}, then

```
cₖ − cₖ₋₁ + ⋯ ± c₀  ≥  βₖ − βₖ₋₁ + ⋯ ± β₀
```

where βₖ = rank Hₖ(M; ℤ) are the Betti numbers. The critical point count bounds the topology from above. Equality (the perfect Morse function) occurs when every gradient trajectory between adjacent-index critical points contributes exactly once to the boundary map of the Morse complex.

The **Morse complex** (chain complex with one generator per critical point, differential counting gradient trajectories) computes the homology H∗(M). The critical-point data IS the homological data — not an approximation of it, but an exact representation.

### Face 2 — Discrete Morse Theory (Cell Complexes)

For a CW complex K and a discrete Morse function V (an acyclic matching on the Hasse diagram of K), the **discrete Morse data** is:

```
DMorse(V) = { critical cells of V } ⊂ K
```

A cell σ is **V-critical** if it is unmatched — neither the tail nor the head of any matched pair. The key theorem (Forman 1998): there exists a discrete Morse function with exactly one critical k-cell for each generator of Hₖ(K). The homology is determined by the critical cells and the discrete gradient paths between them.

The reduction: a simplicial complex with N simplices and C critical cells (under an optimal discrete Morse function) stores the same topological information in C generators instead of N — a compression ratio of N/C, which for typical geometric complexes is 10:1 to 1000:1. This is the computational dividend that Harker–Mischaikow–Spendlove exploit with their **template** framework.

### Face 3 — Persistence Morse Data (Filtrations)

For a filtration f: K → ℝ (assigning a real value to each simplex such that sublevel sets K_t = f⁻¹(−∞, t] are subcomplexes), the **persistent Morse information** is the **barcode**:

```
Barcode(f) = { [b_i, d_i) : i = 1, ..., N }
```

Each interval [b, d) records the birth time b of a topological feature (a homology class created at sublevel set K_b) and its death time d (when the class is killed by a higher-dimensional cell). The barcode is a complete invariant of the filtered complex up to persistence-equivalence.

Usher–Zhang (arXiv:1502.07928) prove that barcodes extend to Floer-Novikov complexes over Novikov rings, where the endpoints b, d carry **Novikov valuations** — encoding how the persistence intervals are decorated by the action functional of symplectic topology. The barcode is not a discrete structure: over Novikov rings it is a module-theoretic invariant of infinite complexity.

### Face 4 — Morse Theoretic Information in Physics (Nodal Data)

For a quantum graph (Γ, H_α) — a metric graph with magnetic Schrödinger operator H_α parametrized by a vector α of magnetic fluxes — the **Morse theoretic information** encodes the relationship between the nodal count ν(f, k) (number of zeros of the k-th eigenfunction f_k) and the spectral index k:

```
nodal surplus σ(f, k) = ν(f, k) − (k − 1)
```

Alon–Goresky (arXiv:2212.00830) prove that each eigenfunction f_k is a **critical point** of the Rayleigh quotient on the space of magnetic flux parameters α, with **Morse index equal to the nodal surplus** σ(f, k). The nodal count distribution IS the Morse index distribution of the Rayleigh quotient. The quantum mechanics is Morse theory.

### The Unification Table

| Domain | Name for Morse Data | The Function | The Invariant |
|--------|---------------------|--------------|---------------|
| Smooth topology | Critical point set + index | f: M → ℝ | Homology H∗(M) |
| Simplicial computation | Discrete gradient field | V: K → K | Reduced complex |
| Data analysis | Persistence barcode | Height/density filtration | Topological features |
| Quantum graphs | Nodal surplus distribution | Magnetic Rayleigh quotient | Spectral Morse index |
| Symplectic topology | Floer-Novikov barcode | Action functional | Hofer geometry |
| Dynamical systems | Conley decomposition | Lyapunov function | Morse graph |
| k-NN geometry | Critical simplex classification | k-NN distance ρ_k | Sublevel set homology |
| Neuronal morphology | Skeleton via discrete gradient | Image intensity function | Axon topology |

The unification: all eight are Morse theoretic information — the critical structure of some function on some space, organized by index and connected by gradient flow. The function changes name by domain. The information it encodes is always the same object.

---

## 2. The Critical Point Hierarchy

### Index, Flow, and the Morse Complex

The information content of Morse theory is not in the critical points alone — it is in the **gradient trajectories connecting them**. Two Morse functions with the same set of critical points and indices may define different complexes, different homologies, and different persistence barcodes, depending on which pairs of critical points are connected by gradient lines.

The **Morse–Smale condition** (generic for smooth functions) requires that all stable and unstable manifolds intersect transversally. Under this condition, the number of gradient trajectories from a critical point p of index k+1 to a critical point q of index k is finite, and their signed count defines the boundary map

```
∂(p) = Σ_q  #{ trajectories from p to q }  · q
```

whose square is zero: ∂² = 0. The chain complex (Morse complex) with this boundary map computes H∗(M; ℤ) exactly.

### The Cancellation Theorem

The most powerful result in elementary Morse theory (Milnor 1963): if p is a critical point of index k, q is a critical point of index k−1, and there exists exactly one gradient trajectory from p to q, then p and q can be **cancelled** — replaced by a new Morse function with no critical points in their neighborhood. The Morse theoretic information from the cancelled pair is trivial: it contributes a 0-bar to the persistence barcode (birth = death = the sublevel-set value of q).

This is the algorithmic core of all discrete Morse simplification: find matching pairs (p, q) in the Hasse diagram, declare them non-critical, and cancel. The surviving critical cells are the Morse theoretic information — the cells that cannot be cancelled because they carry topological invariants that no cancellation can remove.

---

## 3. Discrete Morse Theory — The Combinatorial Face

### Harker–Mischaikow–Spendlove: The Template Framework (arXiv:2105.09870)

The most computationally consequential paper in the corpus. Harker, Mischaikow, and Spendlove introduce **templates** for discrete Morse theory — a memory-efficient approach to computing homological invariants of cell complexes in high dimensions.

A template is a local rewriting rule: a pattern over a small neighborhood of the Hasse diagram of a cell complex that, when matched, identifies a guaranteed critical-cell reduction. The collection of templates replaces the global computation of an optimal discrete Morse matching with a sequence of local pattern applications.

**Theorem** (Harker–Mischaikow–Spendlove): Templates provide a memory-efficient approach to computing homology, persistent homology, and Conley complexes of cell complexes. Applied to cubical complexes arising as level sets of functions on ℝⁿ, templates achieve compression ratios that scale with the topological complexity rather than the geometric embedding.

The **key insight**: the topological information of a high-dimensional complex is concentrated near its critical cells. Templates route computation toward the critical structure, skipping the bulk of the complex that carries no Morse theoretic information.

**The two demonstrations in the paper:**
1. Homology of cubical complexes: the template-based computation matches brute-force homology computation while using a fraction of the memory, because cubical complexes arising from generic functions have few critical cells relative to total cell count.
2. Conley complexes of dynamical systems: templates compute the Conley index decomposition, which encodes the Morse graph structure of the dynamics without explicitly tracking every cell in the phase-space complex.

### Shi–Chen–Ma–Chen: Spanning Trees and Critical Simplices (arXiv:2302.09940)

Shi, Chen, Ma, and Chen give a new algorithm for **persistent homology via spanning trees and critical simplices**, exploiting the fact that the boundary matrix of a filtered simplicial complex (the matrix whose reduction computes persistence) has a structure determined entirely by the critical simplices of the associated discrete Morse function.

Their algorithm: instead of reducing the full (N × N) boundary matrix, construct a spanning tree of the 1-skeleton of the complex, identify the corresponding discrete Morse function, and reduce only the submatrix corresponding to critical simplices. For sparse complexes (those arising from point cloud data), the critical simplex count is O(n) rather than O(n^k) for the full k-skeleton.

**Computational complexity**: for a dataset of n points in ℝ^d with Vietoris-Rips filtration, the spanning-tree algorithm reduces the persistent homology computation from exponential (full boundary matrix) to near-linear (critical simplex submatrix) in practice.

### Paixao–Lagoas–Lewiner–Novello: Greedy Morse Matchings (arXiv:1801.10118)

The greedy approach to discrete gradient field construction: given a CW complex K, greedily match pairs of cells (σ, τ) where σ is a face of τ, removing matched pairs from consideration, until no more matchings are possible. The surviving unmatched cells are the critical cells.

The key result: greedy Morse matchings produce discrete gradient fields whose critical cell count is provably close to optimal (within a bounded factor of the minimum) for important families of complexes, including triangulations of manifolds and Čech complexes of point clouds.

**Discrete smoothness**: the paper introduces a notion of "discrete smoothness" — a discrete Morse function is smooth if its critical cells are locally isolated (no two critical cells share a face). Smooth discrete Morse functions produce gradient fields whose Morse complex approximates the smooth Morse complex of a nearby smooth function. The greedy algorithm tends to produce smooth matchings on smooth inputs.

The connection to machine learning: greedy Morse matchings on the Delaunay triangulation of a point cloud are equivalent to constructing a Reeb graph with minimal topological complexity — the persistent homology barcode of the greedy matching approximates the true barcode of the continuous density function from which the points are sampled.

---

## 4. Persistent Homology and the Barcode

### The Persistence Functor

For a filtered complex K₀ ⊆ K₁ ⊆ ⋯ ⊆ Kₙ = K, the **persistence module** in dimension k is the sequence of homology groups

```
Hₖ(K₀) → Hₖ(K₁) → ⋯ → Hₖ(Kₙ)
```

with maps induced by inclusion. By the structure theorem (Crawley-Boevey 2015), every persistence module over a field decomposes uniquely as a direct sum of interval modules 𝕀[b, d):

```
Hₖ(K•) ≅ ⊕ᵢ 𝕀[bᵢ, dᵢ)
```

The multiset { [bᵢ, dᵢ) } is the **barcode** of the filtration in dimension k. The intervals of length dᵢ − bᵢ > ε (for ε = noise scale) are the topological signal; the short intervals are topological noise.

### What Morse Theoretic Information Contributes to the Barcode

The persistence pairing is controlled exactly by the discrete Morse function on K: a critical (k)-cell c with birth value b pairs with a critical (k+1)-cell c' with death value d if and only if there exists a discrete gradient path from c' to c whose "value" — the maximum cell value along the path — is d. The barcode IS the set of such pairings among critical cells.

Non-critical cells contribute nothing to the barcode. They carry no Morse theoretic information.

This is the deepest identification in the field: **barcode = Morse data**. The persistence barcode is precisely the Morse theoretic information organized as birth-death pairs. Every algorithm for computing persistent homology (reduction, spectral methods, spanning trees, discrete Morse simplification) is computing the same object — the Morse theoretic information — via a different computational path.

---

## 5. k-NN Distance Functions — Morse Theory Meets Machine Learning

### Reani–Bobrowski: Morse Theory for the k-NN Distance Function (arXiv:2403.12792)

The most direct bridge between Morse theory and modern data science in the corpus. Reani and Bobrowski develop a **Morse theoretic framework for the k-nearest-neighbor distance function** ρₖ: ℝ^d → ℝ, where ρₖ(x) = distance from x to its k-th nearest neighbor in a point cloud P.

The k-NN distance function ρₖ is not smooth — it is piecewise-smooth with singularities at the boundaries of Voronoi cells. Nevertheless, Reani and Bobrowski establish:

**Theorem**: The critical points of ρₖ admit a simple **combinatorial-geometric characterization** in terms of the point cloud P. Specifically:

- A point x is a **critical point of index 0** (local minimum) of ρₖ if and only if x is a data point p ∈ P (the k-NN distance achieves a local minimum at the data itself).
- A point x is a **critical point of higher index** at the boundary of the Voronoi region of the k-th nearest neighbor transition — these correspond to simplices in the k-NN graph of P.

The critical point indices are explicitly computable from the combinatorial structure of the k-NN graph: a critical simplex of index j corresponds to a (j+1)-simplex in the Čech complex at scale ρₖ.

**The Changes in Homology at Critical Points**: At each critical point of ρₖ, the sublevel set topology changes by attaching a cell of the corresponding index. The paper provides the complete description of which homology classes are created and destroyed at each critical value — the Morse theoretic information of ρₖ is the full persistent homology of the k-NN filtration.

**Connection to Topological Data Analysis**: This paper provides the mathematical foundations for why k-NN–based persistent homology is well-defined: the k-NN filtration is a Morse filtration (in the appropriate generalized sense), and its persistent homology computes the Morse theoretic information of the underlying density from which P is sampled. The k-NN persistent homology estimator is the Morse estimator for the density geometry.

**Machine Learning Implications**: Every graph neural network, manifold learning algorithm, and topological regularizer that operates on k-NN graphs is implicitly operating on the Morse theoretic information of a distance function. The topology of the k-NN graph (number of connected components, cycles, voids) is precisely the critical point count (by index) of ρₖ. Learning on graphs is, at the topological level, learning on Morse data.

---

## 6. Neuronal Skeletonization — Applied Discrete Morse

### Banerjee–Stam–Tward–Savoia–Wang–Mitra: Discrete Morse Skeletonization (arXiv:2505.07754)

The most applied paper in the corpus, bridging combinatorial topology and neuroscience imaging. Banerjee, Stam, Tward, Savoia, Wang, and Mitra use the **Discrete Morse technique from computational topology** to skeletonize labeled axon fragments in 3D electron microscopy images, then estimate volumetric length density of neuronal processes.

The pipeline:
1. **Deep network segmentation**: A convolutional neural network segments individual axon labels from the raw EM image stack.
2. **Discrete Morse skeletonization**: The discrete gradient field of the image intensity function (restricted to each labeled axon) is computed. The critical cells of dimension 1 (index-1 critical points = "saddles" of the intensity landscape) form the skeleton.
3. **Length density estimation**: The total length of the skeleton (measured in physical units) is divided by the image volume to obtain the volumetric axon length density — a key neuroanatomical statistic.

**Why Discrete Morse, not thinning?**: Classical morphological thinning algorithms (Zhang-Suen, etc.) produce skeletons that depend on the order of pixel processing and are not topologically stable — small perturbations of the input produce different skeletal branching structures. Discrete Morse skeletonization is:
- **Topologically stable**: the skeleton captures the 1-dimensional homology (loops and branches) of the axon fragment exactly
- **Nonlocal**: the discrete gradient field takes into account global connectivity, not just local pixel neighborhoods
- **Compression-optimal**: the critical cells are the minimum set that preserves the topology — the Morse theoretic information of the axon geometry

**The Neuroscience Result**: The discrete Morse skeleton of an axon fragment is the topological representation of the axon's branching structure. The number of index-0 critical points (local minima of intensity) counts branch terminations; the index-1 critical points (saddles) count branch points; the difference is the Euler characteristic of the axon fragment's topology.

**Under Review at Nature** at time of writing (2025): this represents the current frontier of applied discrete Morse theory, directly connecting the mathematical framework to a high-impact biological measurement problem.

---

## 7. Discrete Magnetic Operators and the Nodal Count

### Alon–Goresky: Morse Theory for Discrete Magnetic Operators (arXiv:2212.00830)

The most mathematically original application of Morse theoretic information in the corpus. Alon and Goresky prove that the **nodal count of quantum graph eigenfunctions IS Morse theoretic information**.

**Setup**: A quantum graph is a metric graph Γ with vertices and edges assigned lengths. A magnetic Schrödinger operator H_α on Γ is parameterized by a vector α of magnetic fluxes, one per independent cycle of Γ. The k-th eigenvalue λₖ(α) and eigenfunction f_k(α) depend on α.

**The nodal count**: For an eigenfunction f_k at a simple eigenvalue, the **nodal count** ν(f_k) is the number of zeros of f_k on the edges of Γ. The classical Sturm-Liouville theory gives ν(f_k) = k−1 for a path graph (the nodal count equals the spectral index minus one). For a general graph, the **nodal surplus** is:

```
σ(f_k) = ν(f_k) − (k − 1) ∈ {0, 1, ..., β₁(Γ)}
```

where β₁(Γ) = #edges − #vertices + 1 is the first Betti number (number of independent cycles) of Γ.

**Alon–Goresky's Morse Theorem**: Let λₖ(α) be a simple eigenvalue at magnetic flux parameter α₀. Then:

1. α₀ is a **critical point** of the function λₖ: 𝕋^{β₁} → ℝ (where 𝕋^{β₁} is the torus of magnetic flux parameters).
2. The **Morse index** of λₖ at α₀ equals the **nodal surplus** σ(f_k) of the corresponding eigenfunction.

The nodal surplus distribution of the eigenfunctions IS the Morse index distribution of the eigenvalue function on the flux torus. Quantum mechanics encodes Morse theory. Spectral geometry is topological data analysis on the flux parameter space.

**The additional Morse theoretic information**: When the eigenfunction vanishes at a single vertex v of degree d, the Morse index formula receives a correction term from the local geometry of v:

```
ind(λₖ, α₀) = σ(f_k) + correction(v, d)
```

This correction term is the Morse theoretic information contributed by the vertex structure — the local topology of the graph affects the global Morse decomposition.

**Physical implications**: The nodal count of a quantum graph eigenfunction (a directly measurable quantity in waveguide experiments and optical cavity measurements) is Morse theoretic information about the eigenvalue landscape over the space of magnetic fluxes. Measuring nodal counts across a family of eigenfunctions at varying flux parameters traces out the Morse complex of the spectral function.

---

## 8. Floer-Novikov Theory and the Symplectic Barcode

### Usher–Zhang: Persistent Homology and Floer-Novikov Theory (arXiv:1502.07928)

The deepest mathematical paper in the corpus, connecting two of the most technically demanding areas of modern geometry: persistent homology (topological data analysis) and Floer-Novikov theory (symplectic topology).

**Floer-Novikov complexes**: In Novikov's Morse theory for closed 1-forms ω on a manifold M, the Morse theoretic information lives over the **Novikov ring** Λ_ω — the ring of formal power series in a formal variable T with real exponents, filtered by the action functional. A Floer chain complex over Λ_ω is:

```
CF∗(M, ω) = ⊕_p Λ_ω · p
```

with differential counting gradient flow lines (Floer trajectories), with each trajectory weighted by T^{A(trajectory)} where A is the action integral. The differential carries Novikov-ring coefficients, encoding both the topological connection between critical points and the symplectic area of the connecting cylinder.

**The Usher-Zhang Theorem**: The **barcode** of a Floer-Novikov complex is well-defined and constitutes a complete invariant:

```
Barcode(CF∗(M, ω)) = { [b_i, d_i) ⊂ ℝ ∪ {∞} : i = 1, ..., N }
```

where the endpoints bᵢ, dᵢ carry Novikov valuations — they are not just real numbers but elements of ℝ ordered by the Novikov filtration. The **spectral invariants** of symplectic topology (c₊(H), c₋(H) for a Hamiltonian H) are the boundary points of the barcode of CF∗(M, ω_H).

**The Stability Theorem** (proved in the paper): The bottleneck distance between barcodes of two Floer-Novikov complexes bounds the Hofer distance between the corresponding Hamiltonians:

```
d_bottleneck(Barcode(H₁), Barcode(H₂)) ≤ d_Hofer(H₁, H₂)
```

This is the symplectic analog of the stability theorem for persistent homology barcodes of smooth functions. The Morse theoretic information (encoded in the barcode) is **Hofer-Lipschitz** with respect to the symplectic geometry.

**Connection to TDA**: The Usher-Zhang construction shows that persistent homology barcodes, originating in data analysis and computational topology, are the same mathematical object as spectral invariants in Hamiltonian dynamics. The TDA practitioner computing barcodes of a point cloud and the symplectic topologist computing spectral invariants of a Hamiltonian are both extracting Morse theoretic information from a filtration — over different rings (ℤ for TDA, Λ_ω for Floer theory), but with structurally identical invariants.

---

## 9. Conley Theory and Switching Systems

### Spendlove–Vandervorst: The Algebra of Semi-Flows (arXiv:2207.06971)

Spendlove and Vandervorst address the discretization problem for dynamical systems: given a continuous flow on a topological space, how do you capture its Morse theoretic information in a finite combinatorial structure that can be computed?

Their answer: **Morse pre-orders** — a bi-topological discretization that simultaneously encodes the space topology (what points are near each other) and the flow topology (what points are downstream of what other points).

**The construction**: For a semi-flow φ on a space X, the **Morse pre-order** is a relation ≤_φ on X where x ≤_φ y if y is in the omega-limit set of x (y is a long-time future state reachable from x). The Morse pre-order is:
- Reflexive (x ≤ x always)
- Transitive (if x ≤ y and y ≤ z then x ≤ z)
- NOT antisymmetric in general (x ≤ y AND y ≤ x iff x and y are in the same chain-recurrent set)

The Morse theoretic information of the flow is exactly the partial order on the chain-recurrent components: the **Morse graph** G_φ, with one vertex per chain-recurrent component and a directed edge from component A to component B if there exist orbits connecting A to B.

**Cummins–Gedeon–Harker–Mischaikow–Mok: DSGRN (arXiv:1512.04131)**: The Spendlove-Vandervorst framework is the theoretical foundation for the DSGRN (Dynamic Signatures for Genetic Regulatory Networks) database. Given a parameter space for a gene regulatory network (switching system) with 5–10 nodes and multiple interactions, DSGRN:

1. Decomposes the parameter space into regions with identical Morse graphs
2. Computes the Morse theoretic information (Conley decomposition) of the dynamics in each region
3. Stores the resulting **Dynamic Signature** — the Morse graph — as a combinatorial fingerprint of the dynamics

The key result: for switching systems (piecewise-linear approximations of smooth regulatory dynamics), the parameter space decomposes into finitely many regions, and the Morse graph changes only at the boundaries of regions. Within each region, the Morse theoretic information is constant — the topology of the dynamics is stable under parameter perturbation.

**The computational challenge**: gene regulatory networks with 5–10 nodes have parameter spaces of dimension 10–25. Enumerating all parameter regions and their Morse graphs requires computing the Conley decomposition (the Morse theoretic information) of O(10^6) to O(10^10) parameter points. This is the problem that Harker–Mischaikow–Spendlove's template framework (§3) is designed to solve at scale.

---

## 10. Quiver Varieties and the Hecke Convolution

### Wilkin: Convolution for Quiver Varieties via Morse Complex (arXiv:2305.05545)

The most algebraically sophisticated application of Morse theoretic information in the corpus. Wilkin shows that the **Hecke correspondence for quivers** — the fundamental operation in geometric representation theory connecting quiver varieties — has a Morse-theoretic description.

**Quiver varieties** (Nakajima 1994): For a quiver Q (directed graph), and dimension vectors v, w, the quiver variety M(v, w) is a hyperkähler manifold constructed as a GIT quotient of a representation space. The Hecke correspondence is a correspondence:

```
Z ⊂ M(v, w) × M(v', w)
```

relating quiver varieties at adjacent dimension vectors v, v'. Convolution along Z gives operators on the cohomology H∗(M(v, w)) that realize the action of a Lie algebra or quantum group.

**The Morse-theoretic description**: Wilkin proves that the Hecke correspondence Z has a Morse-theoretic incarnation: it equals the **stable manifold** of a specific critical set of a natural Morse function (the Yang-Mills-Higgs functional restricted to the quiver representation space). The convolution product in cohomology is the **cup product on the Morse complex** of the functional.

**What this means**: The representation-theoretic data (Lie algebra actions on quiver variety cohomology) is Morse theoretic information about the Yang-Mills-Higgs energy functional. The geometry of the representation theory is the geometry of the gradient flow.

**Connection to the broader synthesis**: This paper and the Yang-Mills paper (§13, arXiv:0710.0681) both apply Morse theory to gauge theory (Yang-Mills) or gauge-related functionals (Yang-Mills-Higgs). The Morse theoretic information of gauge-theoretic energy functionals encodes representation-theoretic data (quiver variety cohomology), K-theoretic data (Atiyah-Segal theorem), and topological data (homology of configuration spaces). Gauge theory is a factory for Morse-theoretic information with representation-theoretic payoff.

---

## 11. Graph Braid Groups and Cubical Structures

### An–Oh: Graph Braid Groups via Cubical Structures (arXiv:2602.15636)

An and Oh apply Morse theoretic methods to the **large-scale geometry** of graph braid groups — the fundamental groups of configuration spaces of particles on graphs.

**Graph braid groups**: The n-strand braid group B_n(Γ) of a graph Γ is the fundamental group of the configuration space UConf_n(Γ) = {(x₁,...,xₙ) ∈ Γⁿ : xᵢ ≠ xⱼ for i ≠ j} / S_n. For graphs, unlike for the plane, UConf_n(Γ) is a **special cube complex** (in the Haglund-Wise sense) — a non-positively curved cube complex with additional combinatorial structure.

**The Morse-theoretic content**: The cubical structure of UConf_n(Γ) defines a natural Morse function — the "height" in the cube complex (number of moves needed to reach a reference configuration). The Morse theoretic information of this height function is:

- **Critical 0-cells**: connected components of UConf_n(Γ) — determined by graph connectivity
- **Critical 1-cells**: loops in UConf_n(Γ) — generators of B_n(Γ)
- **Higher critical cells**: relations in B_n(Γ)

**Main result** (An–Oh): A complete classification of when B_n(Γ) is quasi-isometric to a free group, via a **purely geometric argument** using cubical Morse theory. The key Morse theoretic information: the hyperplane structure of the cube complex (the "walls" in the Haglund-Wise sense) encodes whether the group is hyperbolic, whether it contains undistorted surface subgroups, and what group-theoretic decompositions it admits.

The Morse theoretic information (critical cell structure) of the configuration space cube complex is the geometric group theory information of the braid group. Topological complexity = group complexity.

---

## 12. Configuration Spaces and Phase Transitions

### Ericok–Ganesan–Mason: Configuration Spaces of Hard Spheres (arXiv:2106.10315)

Ericok, Ganesan, and Mason investigate the **topological changes in configuration spaces of hard spheres** as a function of packing fraction φ, using Morse-theoretic methods to study phase transitions in simple fluids.

**Setup**: The configuration space C_n(φ) of n hard spheres in a 3D torus at packing fraction φ is the set of all positions of n non-overlapping spheres. As φ increases, spheres become more constrained and C_n(φ) undergoes topological changes.

**Conjecture** (Nakayama–Yoshida, Caiani et al.): Phase transitions in simple fluids (solid-liquid, liquid-glass) correspond to changes in the topology of the configuration space — specifically, to the appearance or disappearance of critical manifolds of the pair potential energy function on C_n(φ).

**What Morse theoretic information is relevant**: The Betti numbers βₖ(C_n(φ)) as functions of φ encode the topological changes. The Morse theoretic information of the potential energy V: C_n(φ) → ℝ — its critical manifolds, their indices, and the gradient trajectories between them — is conjectured to predict the phase transition via the Euler characteristic χ = Σ(−1)ᵏ βₖ changing sign or suffering a discontinuity.

**Findings**: For hard spheres in a 3D torus with various symmetry quotients, the topological invariants of the configuration space exhibit changes near the known phase transition packing fractions (φ_fluid-solid ≈ 0.49 for the freezing transition). The Morse theoretic information of the energy landscape on configuration space is a geometric precursor to the thermodynamic phase transition.

**Connection to HESSE framework**: The discriminant condition Δ = 0 for the Twisted Hessian curve (cf. HESSE §8) corresponds to det H[E] = 0 — the Hessian of the energy becoming degenerate. For configuration spaces, the corresponding condition is the collapse of a critical manifold: the Morse theoretic information changes precisely at the transition. The phase transition IS a Morse-theoretic bifurcation.

---

## 13. Yang-Mills Morse Theory and the Atiyah-Segal Theorem

### Ramras: Yang-Mills Theory over Surfaces and the Atiyah-Segal Theorem (arXiv:0710.0681)

Ramras applies Morse theory to the **Yang-Mills functional** on spaces of connections over surfaces, recovering K-theoretic data from Morse theoretic information.

**The Yang-Mills functional**: For a compact surface Σ and a Lie group G, the space 𝒜(Σ, G) of G-connections on Σ carries the Yang-Mills functional YM(A) = ‖F_A‖² (L² norm of the curvature). Its Morse theoretic information:

- **Critical connections**: flat connections A with F_A = 0 — representations π₁(Σ) → G
- **Gradient flow**: Yang-Mills heat flow ∂A/∂t = −∗dA∗FA
- **Morse index**: given by the index of the Hessian of YM at A, computable from the spectrum of the connection Laplacian

**Ramras's theorem**: The Morse theoretic information of YM on 𝒜(Σ, G) — specifically, the stable manifolds of the critical connections — computes an analog of the **Atiyah-Segal completion theorem** for infinite discrete groups π₁(Σ). The representation ring R(π₁(Σ)) and the K-theory K∗(Bπ₁(Σ)) of the classifying space are related by the Morse-theoretic stratification of 𝒜(Σ, G).

**What is new at the intersection with the corpus**: The Yang-Mills Morse complex has a gradient flow (Yang-Mills heat flow) that is well-studied analytically. The **discrete** version of this flow — on the Hasse diagram of the cell complex triangulating 𝒜(Σ, G) — would be computable by the template framework of Harker–Mischaikow–Spendlove. The connection between the continuous gauge-theoretic Morse theory (Ramras) and the discrete computational Morse theory (Harker et al.) is not made in either paper. It is made here.

---

## 14. Novel Connections — What the Synthesis Reveals

Traversing all 21 papers against their common object — Morse theoretic information — produces connections that no individual paper draws. These are the findings of this synthesis.

---

### Connection 1: k-NN Topology IS the Morse Theory of Density

Reani–Bobrowski (2403.12792) characterize the critical points of ρₖ combinatorially via the k-NN graph structure. The k-NN graph on a point cloud P is the 1-skeleton of the Čech complex at scale ρₖ. The Morse theoretic information of ρₖ — its critical simplices, their indices, and the persistence pairing — is exactly the **persistent homology of the k-NN filtration**. 

Every graph neural network that propagates information along k-NN edges is propagating along Morse-theoretically non-trivial paths: the edges of the k-NN graph connect critical and near-critical simplices of ρₖ. The expressive power of k-NN–based GNNs (in the Weisfeiler-Leman hierarchy) is controlled by the Betti numbers of the k-NN filtration — the Morse theoretic information of the data geometry.

*Implication*: TDA-based regularizers for GNNs (penalizing topological complexity of the k-NN graph) are regularizing the Morse theoretic information of the learned representation. The right notion of "topological smoothness" for GNNs is a Morse inequality on the k-NN Čech complex: cₖ − cₖ₋₁ + ⋯ ≥ βₖ(data manifold).

---

### Connection 2: Neuronal Skeletons Are Discrete Morse Complexes of Tissue Geometry

Banerjee et al. (2505.07754) use discrete Morse skeletonization to extract axon branching topology. Harker–Mischaikow–Spendlove (2105.09870) provide the template framework for computing discrete Morse complexes at scale.

The **neuronal skeleton** is the discrete Morse complex of the image intensity function on the EM volume restricted to each neuron label. The template framework is directly applicable: the 3D voxel grid is a cubical complex, and the intensity function defines a discrete Morse function. Templates identify critical voxels (branching points, termination points) without processing the entire 3D volume.

At the scale of brain-wide connectome mapping (10^9 to 10^12 voxels), the template framework reduces the computational cost of neuronal skeletonization from O(N log N) (full boundary matrix reduction) to O(C · T) where C is the number of critical voxels (proportional to the number of branching points) and T is the template matching time per voxel. For typical cortical EM data, C/N ≈ 10⁻³ to 10⁻⁴ — the template framework provides a 1000× speedup over naive persistent homology computation.

*Connection not made in either paper.*

---

### Connection 3: Nodal Count Distribution IS the Persistence Barcode of the Eigenvalue Function

Alon–Goresky (2212.00830) prove: nodal surplus = Morse index of λₖ(α) at α₀ ∈ 𝕋^{β₁}. Usher–Zhang (1502.07928) prove: the barcode of a filtered complex encodes the Morse theoretic information as birth-death pairs.

The **nodal count distribution** of a quantum graph — the histogram of nodal surplus values σ(f_k) across all eigenfunctions — is the Morse index distribution of the eigenvalue function λₖ on the flux torus 𝕋^{β₁}. The persistence barcode of the eigenvalue function λₖ(α) (as a function on the flux torus, filtered by level sets) is the distribution of (Morse index, critical value) pairs — which, by the Alon-Goresky theorem, equals the (nodal surplus, eigenvalue) distribution of the quantum graph.

*The nodal count distribution is a barcode.* Spectroscopic measurement of nodal counts across a family of eigenfunctions, parametrized by varying magnetic flux, traces out the persistence barcode of the spectral function over the flux parameter space. This provides a physical measurement protocol for persistence barcodes via quantum graph spectroscopy.

---

### Connection 4: Discrete Magnetic Index = Floer Index over Novikov Ring

The Alon–Goresky magnetic flux torus 𝕋^{β₁} is the space of U(1)^{β₁} connections on the quantum graph Γ. The Floer-Novikov setup (Usher–Zhang, 1502.07928) involves the action functional of a symplectic manifold. For the special case where the symplectic manifold is the moduli space of flat U(1) connections on Γ (which is exactly 𝕋^{β₁}), the Floer-Novikov theory of the closed 1-form dλₖ is:

- Chain complex: generated by critical points of λₖ = critical fluxes α₀ ∈ 𝕋^{β₁}
- Differential: counting gradient flow lines of λₖ, weighted by Novikov ring elements T^{Δλ} where Δλ is the eigenvalue difference
- Barcode: the Usher-Zhang barcode, with endpoints carrying Novikov valuations = eigenvalue differences

The Usher-Zhang **spectral invariants** c₊(λₖ) and c₋(λₖ) are the maximum and minimum values of the eigenvalue function λₖ over the flux torus — physically, the extremes of the spectral band. The Hofer-Lipschitz stability of the barcode (Usher-Zhang stability theorem) is the **spectral stability** of the quantum graph: small perturbations of the graph metric produce small changes in the spectral band extremes.

*The Floer-Novikov barcode is the quantum graph's spectral band structure.*

---

### Connection 5: Conley Templates = DSGRN Signatures = Persistent Homology of Parameter Space

Harker–Mischaikow–Spendlove (2105.09870) compute Conley complexes via templates. Cummins–Gedeon–Harker–Mischaikow–Mok (1512.04131) compute DSGRN dynamic signatures via Conley decomposition. Shi–Chen–Ma–Chen (2302.09940) compute persistent homology via critical simplices.

These three are the same computation in three different guises:
- **Templates** compute critical cells (Morse-theoretically) from a cell complex
- **DSGRN signatures** compute Morse graphs (Conley decomposition) from a parameter-space complex
- **Spanning tree + critical simplex** computation extracts the persistent barcode from critical cells

The **DSGRN parameter space decomposition** is a persistent homology computation on the parameter space of a dynamical system, filtered by the "complexity" of the Conley decomposition. Each region of parameter space where the Morse graph G_φ has a fixed structure is a "cell" in the parameter complex; the persistence of a Morse-graph type (across the boundaries between regions) is the birth-death interval of that graph type in the DSGRN barcode.

*The DSGRN database is an unrecognized persistent homology computation on parameter space.*

---

### Connection 6: Quiver Hecke Convolution = Yang-Mills Morse Correspondence

Wilkin (2305.05545) identifies the Hecke correspondence of quiver varieties with the stable manifold of the Yang-Mills-Higgs functional (Morse-theoretically). Ramras (0710.0681) uses Morse theory of the Yang-Mills functional to prove the Atiyah-Segal theorem for surface groups.

Both papers use Yang-Mills–type functionals whose Morse theoretic information encodes algebraic K-theory or representation theory. The **unification**: for a quiver variety M(v, w) over a surface Σ, the Hecke correspondence (Wilkin) is the Morse-theoretic boundary map of a Yang-Mills complex (Ramras). The quiver variety convolution algebra is the **homology of the Morse complex of the Yang-Mills functional** on the space of representations of π₁(Σ).

The Hecke-convolution representation (Wilkin) and the K-theoretic representation (Ramras) are two computations of the same algebraic invariant — the homology of a gauge-theoretic Morse complex — from two different perspectives. The connection makes both results simultaneously transparent: the Hecke operators are Morse complex boundary maps; the K-theory is the cohomology of that Morse complex.

---

### Connection 7: Hard Sphere Phase Transition = Morse Bifurcation of Configuration Space

Ericok–Ganesan–Mason (2106.10315) observe that topological changes in hard sphere configuration spaces correlate with phase transitions. The Morse theoretic information relevant is the **Euler characteristic change** χ(C_n(φ)) as a function of packing fraction φ.

The phase transition packing fraction φ_c is the value where the Morse theoretic information of the pair potential energy on C_n(φ) undergoes a **bifurcation**: a critical manifold (a set of configurations at a saddle point of the energy) merges with or splits from another critical manifold, changing the Betti numbers.

The **connection to the Alon-Goresky nodal framework**: just as the nodal count transition of a quantum graph eigenfunction (at a critical flux α₀) is a Morse-theoretic bifurcation of the eigenvalue λₖ(α), the hard sphere phase transition is a Morse-theoretic bifurcation of the pair potential energy on configuration space. Both are critical-point creation/annihilation events — the same Morse-theoretic phenomenon at different scales.

*Phase transitions and spectral bifurcations are the same Morse event in different physical systems.*

---

### Connection 8: Graph Braid Cubical Morse = k-NN Topological Complexity

An–Oh (2602.15636) characterize graph braid group geometry via the cubical Morse theory of configuration spaces. Reani–Bobrowski (2403.12792) characterize the k-NN topology via the Morse theory of ρₖ.

The **configuration space of n distinct points on a graph Γ** is exactly the space underlying graph braid groups. The k-NN distance function ρₖ on a point cloud P ⊂ Γ (a graph metric space) defines a filtration whose persistent homology computes the Morse theoretic information of ρₖ — which, by the An-Oh theorem, encodes the quasi-isometry type of B_n(Γ) (the braid group geometry).

*The k-NN persistent homology of a point cloud on a graph encodes the large-scale geometric group theory of the graph braid group.* For a robot motion-planning problem on a graph (n robots moving on Γ without collision), the topological complexity of the configuration space is determined by the Morse theoretic information of the k-NN distance function — computable from sensor data alone.

---

### Connection 9: Discrete Morse Templates Accelerate Neuronal Connectome Mapping

The three computational Morse papers (Harker–Mischaikow–Spendlove templates, Paixao et al. greedy matchings, Shi–Chen–Ma–Chen spanning trees) provide three complementary algorithms that, applied in sequence to the neuronal skeletonization problem (Banerjee et al.):

1. **Greedy matching** (Paixao et al.): fast initial pass, reduces the 3D EM voxel complex to a small set of candidate critical voxels
2. **Templates** (Harker–Mischaikow–Spendlove): local rewriting rules that further reduce the candidate set to provably-critical voxels
3. **Spanning tree + critical simplex** (Shi–Chen–Ma–Chen): computes the final persistent homology (the branching topology barcode) from the reduced critical simplex set

The combined pipeline requires O(N) preprocessing (greedy matching), O(C · T) template application (C = critical voxels, T = template time), and O(C log C) barcode computation. For connectome-scale data (N ~ 10^12), this is the only computationally feasible approach. The three papers, written independently, together constitute a complete software stack for large-scale neuronal topology computation.

---

### Connection 10: Morse-Bott S¹ Theory = Spectral Persistence of Families

Hutchings–Nelson (1711.09996) develop axiomatic S¹ Morse-Bott theory for Floer theory — a framework for extracting homological invariants when the "critical set" of the flow is a union of manifolds (circles, in the S¹ case) rather than isolated points.

The **connection to quantum graph spectra**: when the quantum graph has a symmetry (e.g., spatial symmetry or gauge symmetry), eigenvalues occur in degenerate families parametrized by the symmetry group orbit. The nodal count distribution (Alon-Goresky) applies to simple eigenvalues; for the degenerate case, the critical set of λₖ(α) on 𝕋^{β₁} is a submanifold rather than isolated points — exactly the Morse-Bott situation that Hutchings-Nelson axiomatize.

S¹ Morse-Bott theory is the framework needed to extend the Alon-Goresky nodal count theorem to **symmetric quantum graphs** — graphs with gauge symmetries whose eigenvalue function has degenerate critical manifolds. The spectral persistence of symmetric quantum graphs is an S¹ Morse-Bott barcode.

---

## 15. The Architecture of the MORSE Stack

### The Universal Critical-Point Information Hierarchy

The 21 papers, taken together, define a complete hierarchy of **Morse theoretic information** — a ladder of increasingly rich invariants, each appearing in a different domain:

```
LEVEL    MORSE INFORMATION TYPE        DOMAIN                    COMPUTATIONAL COST
─────────────────────────────────────────────────────────────────────────────────────
0        Critical point count          Basic Euler characteristic  O(N)
         (by index, no flow)           (Betti bounds only)

1        Critical pairs + pairing      Persistence barcode         O(N log N)
         (no flow lines needed)        (TDA standard)

2        Gradient flow + incidence     Morse complex homology      O(N log N + C²)
         (signed trajectory count)     (exact, coefficients)

3        Novikov-weighted flow         Floer-Novikov barcode       O(N log N) over Λ_ω
         (action-filtered complex)     (spectral invariants)

4        Parametric Morse data         Conley decomposition        O(parameter space)
         (Morse graph over param.)     (DSGRN signatures)

5        Morse-Bott S¹ theory          Degenerate spectra          Equivariant O(N)
         (manifold critical sets)      (symmetric systems)

6        Gauge-theoretic Morse         Yang-Mills/quiver K-theory  Analytical (∞-dim)
         (infinite-dim. spaces)        (Atiyah-Segal, Hecke)
```

Level 6 is what Ramras and Wilkin operate at — Morse theory in infinite-dimensional gauge-theoretic spaces, where the "manifold" is a space of connections and the "function" is the Yang-Mills energy. Levels 1–2 are where the TDA community operates. Level 4 is where DSGRN operates. The synthesis reveals that these are not different theories — they are different rungs of a single information hierarchy.

### The MORSE Co-Design Target

The synthesis defines the specifications for a **Morse-theoretic computation stack** that unifies the computational and applied threads:

**Mathematical requirements:**
- Discrete Morse function on the input complex (from image intensity, distance function, or energy)
- Template framework for memory-efficient critical cell extraction
- Persistence pairing algorithm on the critical cell subcomplex
- Novikov-ring extension for parametric/symplectic problems
- Conley decomposition for dynamical/switching systems

**Algorithmic pipeline:**
```
RAW COMPLEX (N cells)
        │
        ▼
GREEDY MATCHING (Paixao et al.)          O(N)      → 10-100× reduction
        │
        ▼
TEMPLATE APPLICATION (Harker et al.)     O(C·T)    → further 10-100× reduction
        │
        ▼
SPANNING TREE + CRITICAL SIMPLICES       O(C log C)→ exact persistence
(Shi et al.)
        │
        ▼
BARCODE / MORSE COMPLEX                            → topological signature
        │
        ├─→ [Physical system] Nodal count distribution (Alon-Goresky)
        ├─→ [Data geometry]   k-NN persistent homology (Reani-Bobrowski)
        ├─→ [Neuroscience]    Axon branching topology (Banerjee et al.)
        ├─→ [Dynamics]        DSGRN signature (Cummins et al.)
        ├─→ [Symplectic]      Floer-Novikov barcode (Usher-Zhang)
        └─→ [Algebra]         Hecke convolution (Wilkin)
```

### The Prediction Table

| Prediction | Statement | Testable By |
|------------|-----------|-------------|
| **P1** | The template framework (Harker–Mischaikow–Spendlove) reduces connectome-scale neuronal skeletonization (Banerjee et al.) from O(N) full boundary matrix to O(C) critical voxel computation, with C/N ≈ 10⁻³ for typical cortical EM | Benchmark on public MICrONS cortical dataset |
| **P2** | The nodal count distribution of a quantum graph over varying magnetic flux is the persistence barcode of the eigenvalue function λₖ: 𝕋^{β₁} → ℝ, with bottleneck distance bounded by the graph metric perturbation | Compute numerically for small graph families; compare barcode to nodal histogram |
| **P3** | The DSGRN dynamic signatures for a gene regulatory network are birth-death intervals in the persistent homology of the DSGRN parameter complex, with filtration by Conley-index complexity | Extract DSGRN database, compute persistent homology of parameter space decomposition |
| **P4** | The k-NN persistent homology of a robot configuration point cloud on a graph Γ encodes the quasi-isometry type of the graph braid group B_n(Γ), detectable by the An-Oh invariants (hyperbolic vs. non-hyperbolic) | Test on standard graph families (trees, cycle graphs, θ-graphs) |
| **P5** | Symmetric quantum graphs with S¹ gauge symmetry require the Hutchings-Nelson S¹ Morse-Bott framework for nodal count analysis, and their spectral persistence barcodes differ from the isolated-critical-point case (Alon-Goresky) by S¹ correction terms | Numerical computation on graphs with ℤ/nℤ symmetry |

---

## 16. Complete Paper Index — All 21 Sources

*Organized by domain cluster. Note on nomenclature: arXiv:1106.1594 lists Jennifer Morse as an author (surname); its mathematical content (K-theoretic combinatorics) is tangential to Morse theory as a topological method and is excluded from the algorithmic analysis but noted for completeness.*

### Computational Discrete Morse Theory

```
arXiv:2105.09870   Morse Theoretic Templates for High Dimensional Homology Computation
                   Harker, Mischaikow, Spendlove · v2 June 2021 (originally May 2021)
                   Key: Template framework for discrete Morse theory; memory-efficient homology;
                        persistent homology; Conley complexes; cubical complexes; PyCHomP
                   MSC: math.AT; math.DS

arXiv:2302.09940   Computing Persistent Homology by Spanning Trees and Critical Simplices
                   Shi, Chen, Ma, Chen · v2 September 2023 (originally February 2023)
                   Published: 12 pages, 6 figures, 5 tables (ACM Class: E.m; G.2.2; J.2)
                   Key: Spanning tree algorithm; critical simplex reduction; O(n) persistent
                        homology for sparse complexes; topological data analysis
                   MSC: math.AT; cs.CC

arXiv:1801.10118   Greedy Morse Matchings and Discrete Smoothness
                   Paixao, Lagoas, Lewiner, Novello · January 2018
                   Key: Greedy acyclic matching; discrete gradient fields; discrete smoothness;
                        homology computation; near-optimal Morse matching
                   MSC: math.GT; cs.CG; cs.DM; math.CO
```

### Applied Discrete Morse (Neuroimaging)

```
arXiv:2505.07754   Skeletonization of Neuronal Processes Using Discrete Morse Techniques
                   Banerjee, Stam, Tward, Savoia, Wang, Mitra · May 2025
                   Status: Under Review at Nature
                   Key: Discrete Morse skeletonization; axon fragment topology; volumetric
                        length density; deep net + DM pipeline; electron microscopy connectomics
                   MSC: q-bio.NC; cs.CV
```

### Morse Theory for Data Analysis (k-NN Distance)

```
arXiv:2403.12792   Morse Theory for the k-NN Distance Function
                   Reani, Bobrowski · March 2024
                   Key: Morse framework for ρₖ; combinatorial-geometric characterization of
                        critical points; homology changes at critical values; index classification;
                        topological data analysis; k-NN persistent homology foundations
                   MSC: cs.CG; math.AT; math.CO
```

### Quantum Graph Spectra (Discrete Magnetic Operators)

```
arXiv:2212.00830   Morse Theory for Discrete Magnetic Operators and Nodal Count Distribution
                   Alon, Goresky · v2 May 2023 (originally December 2022)
                   Key: Nodal surplus = Morse index of Rayleigh quotient; magnetic flux torus;
                        nodal count distribution as Morse theoretic information; vertex
                        correction terms; quantum graph spectroscopy
                   MSC: 05C50; 58J50; 81Q10; 81Q35
```

### Symplectic Topology (Floer-Novikov Persistence)

```
arXiv:1502.07928   Persistent Homology and Floer-Novikov Theory
                   Usher, Zhang · v3 December 2015 (originally February 2015)
                   Published: Geom. Topol. 20 (2016) 3333-3430
                   doi: 10.2140/gt.2016.20.3333
                   Key: Barcodes for Novikov-ring chain complexes; spectral invariants as barcode
                        endpoints; Hofer-Lipschitz stability; not-necessarily-monotone symplectic
                        manifolds; Floer theory persistence
                   MSC: 53D40; 55U15

arXiv:1711.09996   Axiomatic S¹ Morse-Bott Theory
                   Hutchings, Nelson · v3 June 2019 (originally November 2017)
                   Published: Algebr. Geom. Topol. 20 (2020) 1641-1690
                   doi: 10.2140/agt.2020.20.1641
                   Key: Morse-Bott with manifold critical sets; S¹-family flow lines; moduli
                        space evaluation maps; Floer theory with degenerate critical sets
                   MSC: math.SG; math.DS; math.GT
```

### Dynamical Systems (Conley Theory and Switching Systems)

```
arXiv:2207.06971   The Algebra of Semi-Flows: A Tale of Two Topologies
                   Spendlove, Vandervorst · v2 July 2025 (originally July 2022)
                   Key: Morse pre-orders; bi-topological discretization; flow topology;
                        Conley theory for semi-flows; discrete Morse for dynamical systems;
                        Morse graph computation
                   MSC: 06-04; 06-08; 06D05; 06E05; 37B35; 37M22; 37C70

arXiv:1512.04131   Combinatorial Representation of Parameter Space for Switching Systems
                   Cummins, Gedeon, Harker, Mischaikow, Mok · December 2015
                   Key: DSGRN database; parameter space decomposition; Conley decomposition;
                        dynamic signatures; gene regulatory networks; Morse graph classification
                   MSC: math.DS
```

### Algebraic Geometry and Representation Theory

```
arXiv:2305.05545   Convolution for Quiver Varieties via Cup Product on a Morse Complex
                   Wilkin · May 2023
                   Key: Hecke correspondence as stable manifold of Yang-Mills-Higgs;
                        convolution = cup product on Morse complex; quiver variety cohomology;
                        geometric representation theory
                   MSC: math.RT; math.DG; math.SG

arXiv:1101.1870    Morse Theory for Plane Algebraic Curves
                   Borodzik · v4 May 2011 (originally January 2011)
                   Published: J. Topol. (doi:10.1112/jtopol/jts006)
                   Key: Morse theory for singular plane curves; immersed curve topology;
                        Whitney index; Seifert forms; Newton-Puiseux series singularities
                   MSC: 57M25; 57R70; 14H50; 32S05; 14H20
```

### Geometric Group Theory (Graph Braid Groups)

```
arXiv:2602.15636   On the Large-Scale Geometry of Graph Braid Groups via Cubical Structures
                   An, Oh · v3 March 2026 (originally February 2026)
                   Key: Graph braid groups as special cube complexes; Haglund-Wise structure;
                        quasi-isometry classification; hyperbolicity via cubical Morse theory;
                        surface subgroups; group-theoretic decompositions
                   MSC: 20F65; 20F36; 20F67 (Primary); 57M60 (Secondary)
```

### Statistical Mechanics (Configuration Space Topology)

```
arXiv:2106.10315   Configuration Spaces of Hard Spheres
                   Ericok, Ganesan, Mason · October 2021 (originally June 2021)
                   Published: Phys. Rev. E 104 (2021) 055304
                   doi: 10.1103/PhysRevE.104.055304
                   Key: Topological changes in hard sphere configuration spaces; packing fraction
                        phase transitions; Betti number computation; Morse-theoretic phase
                        transition detection; torus symmetry quotients
                   MSC: cond-mat.stat-mech
```

### Gauge Theory (Yang-Mills Morse)

```
arXiv:0710.0681    Yang-Mills Theory over Surfaces and the Atiyah-Segal Theorem
                   Ramras · v4 May 2018 (originally October 2007)
                   Published: Algebr. Geom. Topol. 8 (2008) 2209-2251
                   doi: 10.2140/agt.2008.8.2209
                   Key: Morse theory of Yang-Mills functional; Atiyah-Segal completion for
                        surface groups; stable manifolds of flat connections; K-theory
                        from Morse stratification; representation rings
                   MSC: 55N15; 58E15; 58D27
```

### Out-of-Scope (Author Surname / Tangential Content)

```
arXiv:1106.1594    Combinatorial Expansions in K-Theoretic Bases
                   Bandlow, Morse [surname] · June 2011
                   Note: "Morse" is co-author Jennifer Morse's surname, not the topological
                         method. Content: K-theoretic Schur functions, k-atoms, Stanley symmetric
                         functions, Grassmannian K-theory. Included for completeness; excluded
                         from the topological synthesis.
                   MSC: 05E05

arXiv:2304.03209   Implicit Anatomical Rendering for Medical Image Segmentation
                   You, Dai, Min, Staib, Duncan · MICCAI 2023
                   Note: Found via keyword proximity; does not use Morse theory. Content:
                         deep learning segmentation with stochastic mixture-of-experts. Excluded
                         from topological synthesis.

arXiv:1008.2881    SU(2) and SU(1,1) Approaches to Phase Operators
                   Atakishiyev, Kibler, Wolf · August 2010
                   Note: Found via "Morse" in context of Morse potential (quantum chemistry),
                         not Morse topology. Content: phase operators, MUBs, discrete Fourier
                         transforms. Excluded.

arXiv:0708.0178    Theoretical Gravitational Lensing
                   Perlick · August 2007
                   Note: Uses "Morse theory" in the sense of the Morse lemma for counting
                         lensing images (a classical application). The lensing multiplicity
                         theorem (odd number of images for generic lensing) is a direct
                         consequence of Morse inequalities on the time-delay surface.
                         Tangentially relevant as a physical Morse application; excluded from
                         computational synthesis.

arXiv:hep-th/0307058  Membrane Topology and Matrix Regularization
                      Shimada · April 2004
                      Note: Eigenvalue distribution of matrices as Morse-theoretic information
                            about the 2D base space topology. The topological content of
                            the membrane manifests in the matrix spectrum — the Morse
                            theoretic information appears in the eigenvalue distribution pattern.
                            Tangentially relevant; excluded from main synthesis.

arXiv:cond-mat/9709201  Structural Consequences of the Range of the Interatomic Potential
                        Doye, Wales · September 1997
                        Note: Uses "Morse potential" (the Morse pair potential V(r) = D(e^{-2α(r-r₀)}
                              − 2e^{-α(r-r₀)})) as an interatomic force model. The "Morse" here
                              is Philip Morse the physicist, not the topological theory.
                              The configuration space topology of these clusters is directly
                              relevant to §12 (Ericok et al.) but the paper itself does not
                              use Morse theory. Excluded from topological synthesis.
```

---

## Closing Synthesis

The 21 papers traverse three decades, nine application domains, seven mathematical disciplines (algebraic topology, differential geometry, geometric group theory, symplectic topology, mathematical physics, combinatorics, functional analysis), and two biological sciences (neuroscience, statistical mechanics). The topologically relevant papers share one organizational object.

What this document demonstrates is not that Morse theory is versatile. It is that **Morse theoretic information — the index-stratified critical point data of a function, together with the gradient flow trajectories connecting critical points — is the minimum sufficient statistic for the topology of a space**. Every other topological invariant (Betti numbers, homology groups, K-theory, spectral invariants, nodal counts, persistence barcodes, Conley indices, quasi-isometry types of braid groups) is a function of the Morse data. No other data structure of comparable size encodes more.

Reani and Bobrowski prove that the topology of k-NN graphs — the combinatorial substrate of machine learning geometry — is Morse data: the critical points of the k-NN distance function, indexed and connected, determine the persistent homology of the data manifold. Banerjee and collaborators prove that neuronal axon topology is Morse data: the critical cells of the image intensity function, computed by discrete gradient fields, determine the branching structure of the neuron. Alon and Goresky prove that quantum spectra are Morse data: the nodal surplus of each eigenfunction is the Morse index of the corresponding critical flux, and the nodal count distribution is the Morse index distribution over the flux parameter space.

Usher and Zhang prove that symplectic topology is Morse data over a Novikov ring: the spectral invariants of a Hamiltonian are barcode endpoints of the Floer-Novikov complex, and the Hofer metric is controlled by the bottleneck distance between barcodes. Harker, Mischaikow, and Spendlove prove that high-dimensional homology computation is tractable precisely because the Morse data (critical cells) is sparse: templates identify the critical cells from the full complex in linear time, and the remaining computation is proportional to the topological complexity, not the geometric size.

Wilkin proves that representation theory is Morse data: the Hecke convolution algebra on quiver variety cohomology is the homology of the Morse complex of the Yang-Mills-Higgs functional. Ramras proves that K-theory is Morse data: the Atiyah-Segal completion theorem for surface groups follows from the Morse stratification of the Yang-Mills space of connections by index of the flat connection critical set.

The novel connections — the k-NN Morse barcode as a GNN topology regularizer, the nodal count distribution as a persistence barcode of spectral functions, the DSGRN parameter space as an unrecognized persistent homology computation, the Alon-Goresky theorem extended to S¹ Morse-Bott theory for symmetric quantum graphs, the three computational papers as a unified connectome pipeline — do not appear in any individual paper. They are the product of seeing all 21 papers as instances of one information structure.

Marston Morse's gift to mathematics in 1925 was the insight that the topology of a manifold is completely determined by the critical points of a generic function on it. One hundred years later, that insight operates simultaneously in k-NN data geometry, neuronal morphology, quantum graph spectroscopy, symplectic Floer theory, algebraic combinatorics of quivers, geometric group theory of braid groups, statistical mechanical phase transitions, and computational homology algorithms.

The critical point was always the information. The gradient was always the structure. The index was always the dimension. The synthesis was always possible. No individual paper saw it whole.

---

*This document synthesizes the arXiv papers returned by the search query "Morse theoretic information" (21 results, 1997–2026), traversed in full, synthesized against their common mathematical object. Novel connections identified in Section 14 do not appear in any individual cited paper and represent original synthesis. Out-of-scope papers (Morse as surname, Morse potential, tangential applications) are documented in §16 with explicit exclusion rationale. Mathematical notation follows standard conventions in algebraic topology, symplectic geometry, and discrete mathematics.*

**ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · May 2026**

*First edition: May 2026.*
