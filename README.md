# Universal perfect edge transfer in bipartite quantum walks

Which finite connected simple bipartite graphs with at least one edge have perfect state transfer between every ordered pair of edges?

## Theorem

Exactly the paths have universal perfect edge transfer. More generally, universal transfer forces one time step to permute the edge states in a single orbit.

## Proof

The main Lean files are listed in reading order.

- [UniversalBipartiteWalk](physics/UniversalBipartiteWalk.lean)

## Reproduce

Install the Lean toolchain specified in this repository, then run these commands at the repository root.

~~~sh
lake exe cache get
lake build
lake env leanchecker -v Result
~~~

The default build imports the proof entry points. The umbrella module also prints the axiom dependencies of the named results. [Result.lean](Result.lean)

## Sources

- [Reference 1](https://dspacemainprd01.lib.uwaterloo.ca/server/api/core/bitstreams/4fe72fad-a681-474c-ae1e-8f9749dc0d98/content#page=60)
- [Reference 2](https://arxiv.org/abs/2207.01673)

The proof sources retain their original paths and contents from the [public research archive](https://github.com/4ndrxxs/formal-combinatorics/tree/1024b8d59eca29300691c87cb92c1c1fa51940c6).
