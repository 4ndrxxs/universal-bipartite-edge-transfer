# Universal perfect edge transfer in bipartite quantum walks

A finite connected simple bipartite graph with at least one edge has perfect state transfer between every ordered pair of standard edge states **if and only if it is a path**. More generally, for finite bipartite incidence data with parallel edges allowed and isolated vertices omitted, universal transfer forces each degree to be at most two. One time step then permutes the edge states in a single orbit, including the one-edge case. This answers Qiuting Chen’s question about a nonpermutation transition matrix with universal transfer. [Chen, *Bipartite Quantum Walks and the Hamiltonian*, printed p. 44](https://dspacemainprd01.lib.uwaterloo.ca/server/api/core/bitstreams/4fe72fad-a681-474c-ae1e-8f9749dc0d98/content#page=60) · [`BipartiteEdgeWalk.universal_iff_path` and `universal_forces_transitive_permutation`](physics/UniversalBipartiteWalk.lean)

## The walk and the graph

Let $E$ be a nonempty finite edge set, with surjective endpoint maps $x:E\to X$ and $y:E\to Y$ onto the finite vertex classes. For $s=x,y$ put $B_s(e)=\{f\in E\mid s(f)=s(e)\}$. The local reflection acts on $v\in\mathbb C^E$ by

$$
(R_s v)(e)=\frac{2}{|B_s(e)|}\sum_{f\in B_s(e)}v(f)-v(e),\qquad U=R_xR_y.
$$

Write $\delta_a$ for the coordinate vector of edge $a$. Universal transfer means that for each ordered pair $(a,b)$ there exist $k\geq 0$ integral and $z\in\mathbb C$ with $|z|=1$ such that $U^k\delta_a=z\delta_b$. The time may depend on the pair. For the path equivalence, Lean assumes that $e\mapsto(x(e),y(e))$ is injective and that the incidence graph on $X\sqcup Y$ is connected. Its conclusion is a graph isomorphism with mathlib’s `SimpleGraph.pathGraph n` for some number of vertices $n$. [`reflect`, `walk`, `UniversalPST` and `incidenceGraph`](physics/UniversalBipartiteWalk.lean)

## Why universal transfer forces a path

1. **Bound the edge count.** Each reflection preserves the sum of coordinates, so any transfer has phase $z=1$. Let $A$ take the incident-edge sums at all vertices. For $c\in\ker A$, the functional $\ell_c(v)=\sum_e c(e)v(e)$ changes sign under either reflection, since the mean term pairs with a zero sum on each block. Thus $\ell_c$ is invariant under $U$. A transfer from $a$ to $b$ forces $c(a)=c(b)$. Under universal transfer $c$ is constant, and its sum on any nonempty block forces that constant to vanish. Hence $A$ is injective. Its image satisfies one nontrivial relation, since the totals on $X$ and $Y$ agree. Therefore $|E|\le |X|+|Y|-1$. [`circulation_equal` and `edge_count_lt`](physics/UniversalBipartiteWalk.lean)
2. **Bound the number of leaves.** Label a state by the side that will reflect next. Let $C$ apply that reflection without changing the label, and let $D$ reflect and switch the label. Two half steps starting on side $Y$ act by $U$. Each leaf marks a distinct labelled edge state fixed by $C$. Under universal transfer the $Y$-labelled edge states lie on one periodic $D$-orbit. Positive return follows by transferring to another edge and back, with the one-edge walk returning in one full step. A leaf on side $X$ reaches that orbit in one half step. The identity $CDC=D^{-1}$ reverses the orbit. If $w$ and $D^jw$ are both fixed by $C$ on an orbit of least period $p$, then $D^jw=D^{-j}w$. Thus $2j\equiv0\pmod p$, which allows at most two marks. [`at_most_two_marks` and `leaf_bound`](physics/UniversalBipartiteWalk.lean)
3. **Determine the graph.** Set $n=|X|+|Y|$ and $m=|E|$. The edge bound gives $\sum_v(\deg v-2)=2m-2n\le-2$. All degrees are positive. At most two leaves can contribute $-1$ each, so any vertex of degree at least three would raise this sum to at least $-1$. Consequently each reflection fixes singleton blocks and swaps the two coordinates of blocks of size two. Their product is a permutation, and universal transfer puts every edge in one orbit. In a connected simple graph the edge count now gives $m=n-1$, hence a tree. Any longest path spans this tree, since an extra neighbor would either extend the path at an endpoint or give an interior vertex a third neighbor. [`degree_at_most_two`, `universal_forces_permutation` and `finite_tree_of_degree_le_two_is_path`](physics/UniversalBipartiteWalk.lean)

For the converse, the reflections on a path are involutions $A,B$ of the edge set. Choose a leaf edge $a$ fixed by one of them. Each involution conjugates $AB$ to $(AB)^{-1}$. The $AB$-orbit of $a$ is therefore stable under the involution fixing $a$, and hence under both. Consecutive edges are exchanged by one of the two involutions, so the orbit contains the entire path. Powers of $U$ give all the required transfers. [`product_orbit_closed` and `universal_iff_path`](physics/UniversalBipartiteWalk.lean)

## Relation to earlier work

Chen, Godsil, Sobchuk and Zhan already computed the single cycle on a path (Theorem 12), the two edge orbits on an even cycle (Theorem 15), and the equivalence between a permutation transition matrix and vertex degrees one or two for connected bipartite graphs (Lemma 17). The implication proved here is that **universal transfer itself forces the degree bound**. A related public Lean proof settles reverse transfer for a specified pair in their seven-edge example. Chen also asks about the existence of a *single* transferred pair in a graph of minimum degree three, a different quantifier from universal transfer. [Chen et al., *Hamiltonians of Bipartite Walks*](https://www.combinatorics.org/ojs/index.php/eljc/article/download/v31i4p10/pdf/) · [Seven-edge Lean proof](https://github.com/the-omega-institute/trureturing/blob/71f9db7aca3e1ca02d91f0a0a7ed9f09b89a1ded/D5/S3/Quantum/Walks/BipartiteWalkReverseStateTransfer.lean#L49-L57) · [Chen’s thesis, p. 44](https://dspacemainprd01.lib.uwaterloo.ca/server/api/core/bitstreams/4fe72fad-a681-474c-ae1e-8f9749dc0d98/content#page=60)

A public GitHub search on 28 November 2026 located this same classification proof in the project’s earlier archive. [Archived Lean source](https://github.com/4ndrxxs/formal-combinatorics/blob/1024b8d59eca29300691c87cb92c1c1fa51940c6/physics/UniversalBipartiteWalk.lean)

## English manuscript

The manuscript proves the path classification for connected graphs with universal edge transfer. The existence question for transfer between a single pair at minimum degree three has a separate answer. [Single-pair result](https://github.com/4ndrxxs/bipartite-edge-transfer-minimum-degree)

[Read the manuscript (PDF)](paper/main.pdf) · [LaTeX source](paper/edge-transfer.tex)

## Check the proof

From the repository root, with Lean and mathlib pinned to v4.36.0, run

~~~sh
lake exe cache get
lake build
lake env leanchecker -v UniversalBipartiteWalk
~~~

The default build prints the axioms of the path equivalence and the transitive-permutation theorem. The final command replays the module containing both proofs. [Build entry point](Result.lean)
