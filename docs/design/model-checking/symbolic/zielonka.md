```math_preamble
\usepackage[paperwidth=60cm,paperheight=60cm,margin=5mm]{geometry}
\usepackage{algpseudocode}
% Default \Comment right-justifies with \hfill.
\algrenewcommand{\algorithmiccomment}[1]{$\triangleright$ #1}
\newcommand{\G}{\mathcal G}
\newcommand{\Attr}{\mathrm{Attr}}
\newcommand{\SAttr}{\mathrm{SAttr}}
```
# Zielonka's algorithm

The symbolic solver of [`merc_vpg`](https://mercorg.github.io/merc/merc_vpg/index.html)
is Zielonka's recursive algorithm over LDDs. This page defines the attractor
(Definition 1), gives the algorithm, and states its correctness (Theorems 1 and 2),
which is proved in Lean. It then describes the three algorithms that compute the
attractor on LDDs, and how a winning strategy is represented and verified without
building an edge relation. See [Partial solving](partial-solving.md) for how the
same attractor computation is run *during* exploration, before the graph is fully
known, to decide vertices on the fly.

## Priority direction: max-parity vs min-parity

merc's priorities are a **max-parity** encoding: the outermost fixpoint block gets the *largest*
priority, a priority `p` belongs to Even exactly when `p` is even, and the solver picks the highest
priority present. mCRL2's symbolic solver is **min-parity**: the outermost block gets rank 0, and
it picks the smallest rank instead, with `alpha = m % 2`.

## Attractors

<a id="def-attractor"></a>**Definition 1 (attractor).** For a parity game $\G = (V, V_0, V_1, E,
\mathrm{priority})$ with players $\alpha$ and $\bar\alpha$, the *control
predecessor* of $U \subseteq V$ is

```math
$$
\mathrm{cpre}_\alpha(\G, U) = \{v \in V_\alpha \mid \exists (v, w) \in E.\ w \in U\} \cup \{v \in V_{\bar\alpha} \mid \forall (v, w) \in E.\ w \in U\}
$$
```

and the *attractor* $\Attr_\alpha(\G, U)$ is the least fixed point
$\mu Z.\ U \cup \mathrm{cpre}_\alpha(\G, Z)$: the vertices from which
$\alpha$ can force play into $U$.

<a id="thm-attractor"></a>**Theorem 1 (attractor).** $U \subseteq \Attr_\alpha(\G, U)$, the complement
$V \setminus \Attr_\alpha(\G, U)$ is again a (total) subgame, no vertex of
$\alpha$ in the complement has an edge into the attractor, and $\alpha$ has a
positional strategy that forces every play from the attractor into $U$.
This is proved in Lean as
[`Game.AttractorCorrect`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Theory/ParityGame/Attractor.lean),
for the stage-wise attractor `Game.attr`. The least fixed point can be computed by
iterating $Z \gets Z \cup \mathrm{cpre}_\alpha(\G, Z)$ from $U$ until nothing
changes, and
[`Game.AttrSymCorrect`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Algorithms/ParityGame/ZielonkaSymbolic.lean)
proves that this iteration yields `Game.attr`. `merc_vpg` implements that iteration as
[`attractor_naive`](https://mercorg.github.io/merc/merc_vpg/struct.SymbolicParityGame.html#method.attractor_naive),
which the tests use as a reference. The solver uses one of the algorithms of
[Computing the attractor](#computing-the-attractor) below; none of those is proved in Lean.

**Totality.** Definition 1, Theorems 1 and 2 and their Lean statements assume a
*total* game: every vertex has a successor (`Game.total`), and the recursion
only visits subgames that are total again (`Game.IsSubgame`). In a total
subgame, a vertex of $\bar\alpha$ whose successors all lie in $Z$ has at least
one successor in $Z$. `merc_vpg` uses this: it computes the second set of
$\mathrm{cpre}_\alpha$ as the vertices of $\bar\alpha$ with an edge into $Z$
and no edge into $V \setminus Z$. Without totality the two differ on the
deadlocks of $\bar\alpha$, which Definition 1 includes and `merc_vpg` excludes.

A game explored from a PBES can have deadlocks.
[`compute_total_graph`](https://mercorg.github.io/merc/merc_vpg/struct.SymbolicParityGame.html#method.compute_total_graph)
assigns each deadlock to the opponent of its owner, removes the attractors of
both players' winning sets, and passes the remainder to the recursion. The
remainder is total: a remaining vertex with all its successors in the two
winning sets would be in one of the two attractors. The recursion checks
totality of its input in debug builds.

## The recursive algorithm

For a parity game $\G = (V, V_0, V_1, E, \mathrm{priority})$, Zielonka's algorithm peels off, in
each recursive call, the attractor of the highest priority present, recurses on what remains, and
then decides — depending on whether the opponent won anything at all in the remainder — whether one
more attractor and one more recursive call are needed to correctly attribute that remainder:

```math algorithm
\begin{algorithmic}[1]
\Function{Zielonka}{$\G$}
  \If{$V = \emptyset$}
    \State \Return $(\emptyset, \emptyset)$
  \EndIf
  \State $d \gets \max\{\mathrm{priority}(v) \mid v \in V\}$ \Comment{highest priority present (max-parity, see above)}
  \State $\alpha \gets \Call{PlayerOfPriority}{d}$
  \State $U \gets \{v \in V \mid \mathrm{priority}(v) = d\}$
  \State $A \gets \Attr_\alpha(\G, U)$ \Comment{safety: on-the-fly, $\Attr_\alpha$ here is $\SAttr_\alpha$, folding in the incomplete set --- see partial-solving.md}
  \State $(W_0', W_1') \gets \Call{Zielonka}{\G \setminus A}$
  \If{$W_{\bar\alpha}' = \emptyset$}
    \State $W_\alpha \gets V \setminus W_{\bar\alpha}'$ \Comment{$= A \cup W_\alpha'$, nothing more to attribute to $\bar\alpha$}
    \State $W_{\bar\alpha} \gets \emptyset$
  \Else
    \State $B \gets \Attr_{\bar\alpha}(\G, W_{\bar\alpha}')$ \Comment{safety: same substitution as above}
    \State $(W_0'', W_1'') \gets \Call{Zielonka}{\G \setminus B}$
    \State $W_\alpha \gets W_\alpha''$
    \State $W_{\bar\alpha} \gets W_{\bar\alpha}'' \cup B$
  \EndIf
  \State \Return $(W_0, W_1)$
\EndFunction
\end{algorithmic}
```

The two marked lines are the only places the recursion ever asks "who controls reaching this set" —
everywhere else it only removes vertices and recurses. That is also why on-the-fly partial solving
(next page) needs to touch nothing but those two computations: substituting the safe attractor
$\SAttr_\alpha$ for $\Attr_\alpha$ there is enough to keep the whole recursion sound against a graph
that is still being explored.

<a id="thm-correctness-of-zielonka-s-algorithm"></a>**Theorem 2 (correctness of Zielonka's algorithm).** For every finite parity
game, the winning regions that Zielonka's algorithm returns partition the
vertices, and each player's positional strategy wins from every vertex of that
player's region. In particular, parity games are positionally determined.
This is proved in Lean as
[`Game.ZielonkaCorrect`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Algorithms/ParityGame/Zielonka.lean),
for the algorithm with strategies, and as
[`Game.ZielonkaSymCorrect`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Algorithms/ParityGame/ZielonkaSymbolic.lean)
for the algorithm above, executable on finite vertex sets, which returns the
same regions. Sets of vertices are modelled as finite sets; the LDDs of
`merc_vpg` are not verified against them.

## Computing the attractor

[`SymbolicParityGame::attractor`](https://mercorg.github.io/merc/merc_vpg/struct.SymbolicParityGame.html#method.attractor)
computes the attractor in one of three orders, chosen by
[`AttractorAlgorithm`](https://mercorg.github.io/merc/merc_vpg/enum.AttractorAlgorithm.html),
and in `merc-pbes solve-symbolic` by `--attractor`. All three take a set $I$ of opponent
vertices that are never forced, the unexplored vertices of
[partial solving](partial-solving.md); with $I \neq \emptyset$ they compute the safe attractor
$\SAttr_\alpha$ of [Partial solving, Definition 2](partial-solving.md#def-safe-control-predecessor-and-attractor-lww22-4-1)
instead of $\Attr_\alpha$. All three use the control predecessor of the Totality paragraph
above, so on a game with deadlocks of $\bar\alpha$ they differ from Definition 1 in the same way.

- The *frontier* attractor, the default, computes $\mathrm{cpre}_\alpha$ only among the
  predecessors of the vertices added in the previous iteration.
- The *chaining* attractor goes through the transition groups one by one within an iteration:
  the vertices of $\alpha$ that one group pulls in are already in the frontier of the next group.
  The forced vertices of $\bar\alpha$ are added after all groups.
- The *saturation* attractor alternates two steps until nothing is forced. First it adds at once
  every vertex of $\alpha$ that reaches $Z$ through vertices of $\alpha$ outside $Z$, the least
  fixed point $\mu X.\ Z \cup (C \cap \mathrm{pre}(X))$ with $C = (V \setminus Z) \cap V_\alpha$.
  Then it forces the vertices of $\bar\alpha$ that have an edge into the vertices added since the
  previous check and no edge out of $Z$.

The least fixed point is computed by constrained saturation [[Zhao2009]](#references): like
`Saturate` in [Symbolic reachability](reachability.md), it saturates the children of a node,
then fires the transition groups whose top position is the node's position until nothing changes,
saturating the children again after every change. The difference is that it walks the constraint
$C$ along with the set, and only adds predecessors that lie in the constraint below the same
prefix. That is sound because a group changes no position before its top. Results are cached on
the pair (node, constraint).

```math algorithm
\begin{algorithmic}[1]
\Function{AttractorSaturation}{$\alpha, U, V, I$}
  \State $Z \gets U; \quad \mathit{added} \gets U; \quad \mathit{layers} \gets [U]$
  \Loop
    \State $C \gets (V \setminus Z) \cap V_\alpha$
    \State $S \gets \mu X.\ Z \cup (C \cap \mathrm{pre}(X))$ \Comment{constrained saturation}
    \State $\mathit{layers} \gets \mathit{layers} \cdot \Call{ChainLayers}{S \setminus Z, \mathit{added}}$ \Comment{only with strategies}
    \State $\mathit{added} \gets \mathit{added} \cup (S \setminus Z); \quad Z \gets S$
    \State $F \gets \{v \in (V \setminus Z) \cap V_{\bar\alpha} \setminus I \mid v \in \mathrm{pre}(\mathit{added}),\ v \notin \mathrm{pre}(V \setminus Z)\}$
    \If{$F = \emptyset$}
      \State \Return $(Z, \mathit{layers})$
    \EndIf
    \State $\mathit{layers} \gets \mathit{layers} \cdot [F]; \quad Z \gets Z \cup F; \quad \mathit{added} \gets F$
  \EndLoop
\EndFunction
\Statex
\Function{ChainLayers}{$P, F$} \Comment{every vertex of $P$ reaches $F$ within $P$}
  \State $R \gets P; \quad L \gets [\,]$
  \While{$R \neq \emptyset$}
    \State $N \gets \emptyset$
    \For{every transition group $g$}
      \State $M \gets \{v \in R \mid v \in \mathrm{pre}_g(F)\}$
      \If{$M \neq \emptyset$}
        \State $L \gets L \cdot [M]; \quad R \gets R \setminus M; \quad F \gets F \cup M; \quad N \gets N \cup M$
      \EndIf
    \EndFor
    \State $F \gets N$
  \EndWhile
  \State \Return $L$
\EndFunction
\end{algorithmic}
```

**Why all three compute the attractor.** Each only adds vertices of the attractor: a vertex of
$\alpha$ with an edge into $Z$, or a vertex of $\bar\alpha$ outside $I$ that has an edge into $Z$
and none out of it. In a total game the latter has all its successors in $Z$. It remains to show
that $Z$ is closed under $\mathrm{cpre}_\alpha$ at the end.

- For the frontier and chaining attractors, a vertex of $\alpha$ with an edge into $Z$ has an
  edge into a vertex $w$ of $Z$, and is found in the iteration in which $w$ is in the frontier.
  A vertex of $\bar\alpha$ outside $I$ whose successors all lie in $Z$ has at least one
  successor, by totality. It is found in the iteration in which its last successor to enter $Z$
  is in the frontier, because then all its successors are in $Z$.
- For the saturation attractor, the loop only returns after a saturation step, so no vertex of
  $\alpha$ outside $Z$ has an edge into $Z$. A vertex that enters $Z$ is in $\mathit{added}$ at
  exactly one check: the first one after it entered, whether a saturation step or a forced step
  added it. Take a vertex of $\bar\alpha$ outside $I$ whose successors all lie in $Z$, and let
  $w$ be its successor that entered $Z$ last. At the check at which $w$ is in $\mathit{added}$,
  all successors are in $Z$, so the vertex is forced there.

`ChainLayers` ends because every vertex of $P$ reaches $F$ along edges within $P$: before the
forced step, $Z$ was closed under the predecessors of $\alpha$, so the vertices of $\alpha$ that
saturation adds reach $Z$ only through the vertices added in the previous check.

These arguments are not proved in Lean. The tests compare all three algorithms, and their layers,
with `attractor_naive` on random games, including games whose transition groups start below the
first position, and on games restricted to a strategy. Saturation fires the transition groups of
the game itself, so on a game restricted to a strategy (see
[Strategy representation](#strategy-representation)) `attractor` uses chaining instead.

## Strategy representation

A strategy is not stored as an edge relation. An edge relation over the doubled, interleaved state
vector `[from₀, to₀, from₁, to₁, …]` is a cartesian product of sources and targets, and
interleaving the two loses much of the sharing in the LDD, so it is expensive to build at every
attractor step.

Instead, a
[`LayeredStrategy`](https://mercorg.github.io/merc/merc_vpg/struct.LayeredStrategy.html) is a
list of *pieces*: sequences of vertex sets $[L_0, L_1, \dots, L_k]$ in which a vertex of the player
in $L_i$, $i \geq 1$, may move along any edge into $L_0 \cup \dots \cup L_{i-1}$. A vertex in
several layers of a piece takes the edges of each. A piece is a set of moves, not one positional
strategy: every positional strategy that only takes its moves is meant to win. The solver
produces these kinds of piece:

- the layers of every attractor $\Attr_\alpha(\G, U)$: $L_0 = U$, the layers are pairwise
  disjoint, and their union is the attractor. A vertex of $\alpha$ in $L_i$ has an edge into
  $L_0 \cup \dots \cup L_{i-1}$ (for the frontier attractor, into $L_{i-1}$), and a vertex of
  $\bar\alpha$ in $L_i$ has all its edges into those layers. So every play that only takes the
  moves of the piece reaches $U$, as in Theorem 1. The frontier attractor makes one layer per
  iteration. The chaining attractor makes one layer per step that adds vertices. The saturation
  attractor splits what each saturation step adds with `ChainLayers` above, and makes one layer
  of each forced step;
- $[V, U \cap V_\alpha]$ when $\alpha$ wins the whole subgame $V$: a vertex of $\alpha$ with the
  highest priority may take any edge into $V$. It has one because $V$ is total, and every such
  move wins by the argument of Theorem 2;
- $[U, U]$ for the cycles found by
  [solitaire and forced cycle detection](partial-solving.md), in which every vertex of $\alpha$
  has an edge staying in $U$;
- the layers of the monotone attractor of a
  [fatal attractor](partial-solving.md#fatal-attractors), whose layers after the first may
  overlap the first.

The sources of the pieces of one player, the vertices of the player in a layer after the first,
are pairwise disjoint. This matters because a vertex in two pieces gets the moves of both, and
the argument that play reaches $L_0$ only works within one piece. In Zielonka's recursion the
disjointness holds because the recursion partitions the vertices. In the
[partial solvers](partial-solving.md) it holds for other reasons:

- each solver works on the subgame without the vertices won before;
- the layers after the first of an attractor lie outside its first layer;
- the monotone layers are pairwise disjoint and overlap only the first layer, which is never a
  source;
- for fatal attractors, the vertices already won are left out of the later pieces.

The tests check the disjointness, and they check each strategy by solving the game restricted to
it.

Verifying a strategy needs the game restricted to it, and that restriction is not built as a
relation either. Every predecessor and successor computation of the restricted game takes, for
the vertices of the player, only the edges the pieces allow.
[`SymbolicParityGame::apply_strategy`](https://mercorg.github.io/merc/merc_vpg/struct.SymbolicParityGame.html#method.apply_strategy)
prepares each piece for this as a balanced binary tree over its layers. The node over the layers
$[a, b)$ stores $T = L_a \cup \dots \cup L_{b-1}$ and $S = T \cap V_\alpha$, where $L_0$ counts for
$T$ only. For a pair of layer indices $j < i$ there is exactly one inner node, their lowest common
ancestor, with $i$ in its right child and $j$ in its left child. The moves of the piece are
therefore the union over the inner nodes of $S_{\text{right}} \times T_{\text{left}}$.

A query for the predecessors in $u$ of $v$, or the successors of $u$, descends only into the
nodes whose $S$ meets $u$ and whose $T$ meets $v$. It takes at most one relational step per
visited inner node and transition group, and it tests the root of every piece. When the smaller
of $u$ and $v$ meets $m$ of the $k$ layers of a piece, the query visits $O(m \log k)$ of its nodes.
When it meets all of them, the query visits all $2k - 1$. In the attractor, $u$ is almost every
vertex, so only $v$, the frontier, prunes. That is enough on deep attractors, where the frontier
meets one layer at a time. On chains in which vertex $i$ only moves to $i - 1$ (random owners, six
priorities, encoded with radix 3 in two groups, oxidd with one thread, frontier attractor), the
`solve_with_strategy` benchmark of `benchmarks_vpg` measured verification at 8.6 ms for 500
vertices and 49.6 ms for 2000 vertices. When every query walked all layers of every piece, it took
114 ms and 1.97 s, quadratic in the length of the chain. On random games with 1000 to 5000
vertices, whose pieces have few layers, the tree was 5 to 12% faster.

## References

- [Zhao2009] Y. Zhao, G. Ciardo, *Symbolic CTL model checking of asynchronous systems using
  constrained saturation*, ATVA 2009.
