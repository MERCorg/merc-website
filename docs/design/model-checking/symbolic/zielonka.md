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
assigns each complete deadlock in $D \setminus I$ to the opponent of its owner, extends both
players' winning sets and strategies with their (safe) attractors, and passes the remainder to the
recursion. A deadlock of $\bar\alpha$ gets no strategy move: any play that reaches it ends and is
won by $\alpha$.

```math algorithm
\begin{algorithmic}[1]
\Function{ComputeTotalGraph}{$V, D, I, W_0, W_1, \sigma_0, \sigma_1$}
  \State $W_0 \gets W_0 \cup ((D \setminus I) \cap V_1)$
  \State $W_1 \gets W_1 \cup ((D \setminus I) \cap V_0)$
  \State $(W_0, L_0) \gets \SAttr_0(W_0, V, I)$
  \State $(W_1, L_1) \gets \SAttr_1(W_1, V, I)$
  \State \Return $(V \setminus (W_0 \cup W_1),\; W_0,\; W_1,\; \sigma_0 \cdot [L_0],\; \sigma_1 \cdot [L_1])$
\EndFunction
\end{algorithmic}
```

When $I = \emptyset$, the remainder $V \setminus (W_0 \cup W_1)$ is total: a remaining vertex whose
successors all lie in $W_0 \cup W_1$ belongs to one of the two attractors. The recursion checks
totality of its input in debug builds.

## The recursive algorithm

For a total parity game $\G = (V, V_0, V_1, E, \mathrm{priority})$, Zielonka's algorithm peels off,
in each recursive call, the attractor of the highest priority present, recurses on what remains, and
then decides — depending on whether the opponent won anything at all in the remainder — whether one
more attractor and one more recursive call are needed to correctly attribute that remainder. Each
call also assembles the winning strategies $(\sigma_0, \sigma_1)$ as lists of pieces (defined in
[Strategy representation](#strategy-representation)):

```math algorithm
\begin{algorithmic}[1]
\Function{Zielonka}{$\G$}
  \If{$V = \emptyset$}
    \State \Return $(\emptyset, \emptyset, [\,], [\,])$
  \EndIf
  \State $d \gets \max\{\mathrm{priority}(v) \mid v \in V\}$ \Comment{highest priority present (max-parity)}
  \State $\alpha \gets \Call{PlayerOfPriority}{d}$
  \State $U \gets \{v \in V \mid \mathrm{priority}(v) = d\}$
  \State $(A, L_A) \gets \Attr_\alpha(\G, U)$
  \State $(W_0', W_1', \sigma_0', \sigma_1') \gets \Call{Zielonka}{\G \setminus A}$
  \If{$W_{\bar\alpha}' = \emptyset$}
    \State $W_\alpha \gets A \cup W_\alpha'; \quad W_{\bar\alpha} \gets \emptyset$
    \State $\sigma_\alpha \gets [L_A] \cdot \sigma_\alpha' \cdot [[V,\, U \cap V_\alpha]]; \quad \sigma_{\bar\alpha} \gets [\,]$
  \Else
    \State $(B, L_B) \gets \Attr_{\bar\alpha}(\G, W_{\bar\alpha}')$
    \State $(W_0'', W_1'', \sigma_0'', \sigma_1'') \gets \Call{Zielonka}{\G \setminus B}$
    \State $W_\alpha \gets W_\alpha''; \quad W_{\bar\alpha} \gets W_{\bar\alpha}'' \cup B$
    \State $\sigma_\alpha \gets \sigma_\alpha''; \quad \sigma_{\bar\alpha} \gets \sigma_{\bar\alpha}'' \cdot \sigma_{\bar\alpha}' \cdot [L_B]$
  \EndIf
  \State \Return $(W_0, W_1, \sigma_0, \sigma_1)$
\EndFunction
\end{algorithmic}
```

In the first branch, $\alpha$ wins all of $V$: every vertex of $\alpha$ in $U$ may take any edge
staying in $V$, recorded as the two-layer piece $[V, U \cap V_\alpha]$. In the second branch,
$\sigma_\alpha'$ is discarded because it only wins inside $V \setminus A$, and $\sigma_{\bar\alpha}$
combines the strategies on the three disjoint regions $W_{\bar\alpha}''$, $W_{\bar\alpha}'$, and
$B \setminus W_{\bar\alpha}'$. On-the-fly partial solving ([Partial solving](partial-solving.md))
runs this recursion on the safe subgame $\mathrm{safe}_\alpha(\G)$, which is total, so Zielonka
itself always receives $I = \emptyset$.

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
and in `merc-pbes solve-symbolic` by `--strategy`. All three take a set $I$ of opponent
vertices that are never forced, the unexplored vertices of
[partial solving](partial-solving.md); with $I \neq \emptyset$ they compute the safe attractor
$\SAttr_\alpha$ of [Partial solving, Definition 2](partial-solving.md#def-safe-control-predecessor-and-attractor-lww22-4-1)
instead of $\Attr_\alpha$. All three use the control predecessor of the Totality paragraph
above, so on a game with deadlocks of $\bar\alpha$ they differ from Definition 1 in the same way.
Below, $\mathrm{pre}(A, B) = \{a \in A \mid \exists (a, b) \in E.\ b \in B\}$, and
$\mathrm{pre}_g(A, B)$ restricts to transition group $g$.

- The *frontier* attractor, the default, computes $\mathrm{cpre}_\alpha$ only among the
  predecessors of the vertices added in the previous iteration, recording one layer per iteration.
- The *chaining* attractor goes through the transition groups one by one within an iteration:
  the vertices of $\alpha$ that one group pulls in immediately join the frontier for the next
  group and form a layer of their own. The forced vertices of $\bar\alpha$ are added after all
  groups as one layer.
- The *saturation* attractor alternates two steps until nothing is forced. First it adds at once
  every vertex of $\alpha$ that reaches $Z$ through vertices of $\alpha$ outside $Z$, the least
  fixed point $\mu X.\ Z \cup (C \cap \mathrm{pre}(X))$ with $C = V \cap V_\alpha$ (which has the
  same least fixed point as $(V \setminus Z) \cap V_\alpha$ and keeps the constraint invariant for
  caching). Then it forces the vertices of $\bar\alpha$ that have an edge into the vertices added
  since the previous check and no edge out of $Z$.

The least fixed point is computed by constrained saturation [[Zhao2009]](#references): like
`Saturate` in [Symbolic reachability](reachability.md), it saturates the children of a node,
then fires the transition groups whose top position is the node's position until nothing changes,
saturating the children again after every change. The difference is that it walks the constraint
$C$ along with the set, and only adds predecessors that lie in the constraint below the same
prefix. That is sound because a group changes no position before its top. Results are cached on
the pair (node, constraint).

```math algorithm
\begin{algorithmic}[1]
\Function{AttractorFrontier}{$\alpha, U, V, I$}
  \State $Z \gets U; \quad F \gets U; \quad L \gets [U]$
  \While{$F \neq \emptyset$}
    \State $P \gets \mathrm{pre}(V \setminus Z, F)$
    \State $P_\alpha \gets P \cap V_\alpha$
    \State $P_{\mathrm{forced}} \gets (P \cap V_{\bar\alpha}) \setminus (I \cup \mathrm{pre}(P, V \setminus Z))$
    \State $F \gets P_\alpha \cup P_{\mathrm{forced}}$
    \If{$F \neq \emptyset$}
      \State $L \gets L \cdot [F]; \quad Z \gets Z \cup F$
    \EndIf
  \EndWhile
  \State \Return $(Z, L)$
\EndFunction
\Statex
\Function{AttractorChaining}{$\alpha, U, V, I$}
  \State $Z \gets U; \quad F \gets U; \quad L \gets [U]$
  \While{$F \neq \emptyset$}
    \State $C \gets F$
    \For{every transition group $g$}
      \State $M \gets \mathrm{pre}_g((V \setminus Z) \cap V_\alpha, C)$
      \If{$M \neq \emptyset$}
        \State $L \gets L \cdot [M]; \quad C \gets C \cup M; \quad Z \gets Z \cup M$
      \EndIf
    \EndFor
    \State $P \gets \mathrm{pre}((V \setminus Z) \cap V_{\bar\alpha}, C) \setminus I$
    \State $P_{\mathrm{forced}} \gets P \setminus \mathrm{pre}(P, V \setminus Z)$
    \If{$P_{\mathrm{forced}} \neq \emptyset$}
      \State $L \gets L \cdot [P_{\mathrm{forced}}]; \quad C \gets C \cup P_{\mathrm{forced}}; \quad Z \gets Z \cup P_{\mathrm{forced}}$
    \EndIf
    \State $F \gets C \setminus F$
  \EndWhile
  \State \Return $(Z, L)$
\EndFunction
\end{algorithmic}
```

```math algorithm
\begin{algorithmic}[1]
\Function{AttractorSaturation}{$\alpha, U, V, I$}
  \State $Z \gets U; \quad \mathit{added} \gets U; \quad L \gets [U]; \quad C \gets V \cap V_\alpha$
  \Loop
    \State $S \gets \mu X.\ Z \cup (C \cap \mathrm{pre}(X))$ \Comment{constrained saturation}
    \State $L \gets L \cdot \Call{ChainLayers}{S \setminus Z, \mathit{added}}$ \Comment{only with strategies}
    \State $\mathit{added} \gets \mathit{added} \cup (S \setminus Z); \quad Z \gets S$
    \State $P \gets \mathrm{pre}((V \setminus Z) \cap V_{\bar\alpha}, \mathit{added}) \setminus I$
    \State $F \gets P \setminus \mathrm{pre}(P, V \setminus Z)$
    \If{$F = \emptyset$}
      \State \Return $(Z, L)$
    \EndIf
    \State $L \gets L \cdot [F]; \quad Z \gets Z \cup F; \quad \mathit{added} \gets F$
  \EndLoop
\EndFunction
\Statex
\Function{ChainLayers}{$P, F$} \Comment{every vertex of $P$ reaches $F$ within $P$}
  \State $R \gets P; \quad L \gets [\,]$
  \While{$R \neq \emptyset$}
    \State $N \gets \emptyset$
    \For{every transition group $g$}
      \State $M \gets \mathrm{pre}_g(R, F)$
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

A symbolic strategy is *non-deterministic*: for each vertex $v \in V_p$, a strategy $\sigma_p$
of player $p$ allows a set of moves, and every play from the winning region $W_p$ that takes only
allowed moves of $p$ is won by $p$. Consequently, every positional refinement of $\sigma_p$ that
keeps one allowed successor per vertex is winning too.

A strategy is not stored as an edge relation. An edge relation over the doubled, interleaved state
vector `[from₀, to₀, from₁, to₁, …]` is a cartesian product of sources and targets, and
interleaving the two loses much of the sharing in the LDD, so it is expensive to build at every
attractor step.

<a id="def-layered-strategy"></a>**Definition 2 (piece and layered strategy).** A *piece* for
player $p$ is a sequence of vertex sets $L = [L_0, L_1, \dots, L_k]$ with $k \ge 0$. Its *source
set* is $(L_1 \cup \dots \cup L_k) \cap V_p$ (empty when $k = 0$, in which case the piece is
dropped), and the moves it allows are

```math
$$
\mathrm{moves}_p(L) = \bigcup_{0 \le j < i \le k} \bigl((L_i \cap V_p) \times L_j\bigr) \cap E.
$$
```

Layer $L_0$ is the seed or target of the piece: it contributes to destinations $L_j$ only and never
to sources, because vertices in $L_0$ were not pulled in by this piece and have no earlier layer
to move into. Only vertices owned by $p$ have their moves restricted by $\sigma_p$, which is why
sources intersect with $V_p$; opponent vertices keep all their game edges and may still appear as
targets in $L_j$.

A *layered strategy*
([`LayeredStrategy`](https://mercorg.github.io/merc/merc_vpg/struct.LayeredStrategy.html)) for
player $p$ is a list of pieces $\sigma_p = [L^{(1)}, \dots, L^{(m)}]$, allowing the union
$\bigcup_r \mathrm{moves}_p(L^{(r)})$. Each attractor, subgame win, or partial-solving step
produces one piece of its own:

- an attractor $\Attr_\alpha(\G, U)$ or $\SAttr_\alpha(U, V, I)$ produces $[L_0, L_1, \dots, L_k]$
  with $L_0 = U$, where the layers are pairwise disjoint and their union is the attractor;
- a full subgame win in `Zielonka` produces the two-layer piece $[V, U \cap V_\alpha]$, allowing
  every vertex of $\alpha$ with the highest priority $d$ to take any edge staying in $V$;
- solitaire and forced cycle detection in [Partial solving](partial-solving.md) produces the
  two-layer piece $[U, U]$, keeping every vertex of $\alpha$ in $U$ inside $U$;
- a fatal attractor in [Partial solving](partial-solving.md#fatal-attractors) produces the layers
  of its monotone attractor, whose layers after $L_0$ are pairwise disjoint and may overlap $L_0$,
  followed by the layers of its ordinary attractor, with any vertices already in $W_\alpha$
  removed from the source layers $L_1, \dots, L_k$.

### Correctness of layered strategies

Allowing every edge that stays inside $W_p$ is not enough: in an attractor $A = \Attr_p(\G, U)$,
player $p$ could otherwise stay in $A \setminus U$ forever and see only losing priorities. The
layer order within each piece keeps the attractor rank, and the pieces together partition the
vertices of $p$ that need a move.

Write $q = \bar p$ for the opponent of $p$. A strategy $\sigma_p$ returned for winning set $W_p$
maintains three invariants:

- **(L1) Closure and progress.** For every piece $[L_0, \dots, L_k]$ in $\sigma_p$, every layer
  $L_j$ lies in $W_p$, and for every $i \ge 1$ every vertex $v \in L_i \cap V_p$ has an edge into
  $L_0 \cup \dots \cup L_{i-1}$.
- **(L2) Disjoint sources.** The source layers $L_i \cap V_p$ ($i \ge 1$) across all pieces of
  $\sigma_p$ are pairwise disjoint — both within each piece and across pieces — and their union is
  $W_p \cap V_p$. Every vertex owned by $p$ in $W_p$ therefore occurs in exactly one source layer
  of exactly one piece. Only the target layer $L_0$ may overlap source layers of the same piece,
  because $L_0$ is never a source: attractor pieces keep $L_1, \dots, L_k$ disjoint from $L_0$ so
  play terminates in $L_0$, whereas cycle pieces ($[U, U]$, $[V, U \cap V_\alpha]$, and monotone
  attractors) overlap $L_0$ intentionally so play loops back into a winning $L_0$.
- **(L3) Winning.** Every play starting in $W_p$ that is consistent with $\sigma_p$ is won by $p$.

Disjointness (L2) matters because a vertex that belonged to the sources of two pieces would take
the union of both move sets, which could break the rank-decreasing argument of an attractor piece
and introduce a losing cycle.

**Attractors.** In `AttractorFrontier`, `AttractorChaining`, and `AttractorSaturation`, the layers
$L_0 = U, L_1, \dots, L_k$ are pairwise disjoint by construction because every step pulls vertices
from $V \setminus Z$ and immediately adds them to $Z$. Every layer represents single-step game
edges: in `AttractorFrontier` each vertex of $p$ in $L_i$ ($i \ge 1$) has an edge into $L_{i-1}$,
while in `AttractorChaining` and `ChainLayers` (which splits each multi-step saturation round back
into one-step layers) it has an edge into the set $Z$ before $L_i$ was added, which is
$L_0 \cup \dots \cup L_{i-1}$. Every vertex of $q$ placed in $L_i$ is complete (outside $I$) and
has no edge into $V \setminus Z$, so all its edges in $V$ also go into
$L_0 \cup \dots \cup L_{i-1}$. Every step from $L_i$ ($i \ge 1$) therefore strictly decreases the
layer index, regardless of which player owns the vertex. No consistent play stays in
$A \setminus U$ forever, and every play from $A$ reaches $U$ in finitely many steps.

**Zielonka.** We show (L1)–(L3) for `Zielonka` on a total subgame $\G$ by induction on $|V|$. By
(L1) of the recursive calls, every target layer lies in the subgame's winning region, so a subgame
strategy never leaves its subgame.

- *Case $W_{\bar\alpha}' = \emptyset$.* The strategy $\sigma_\alpha$ combines $[L_A]$,
  $\sigma_\alpha'$, and $[V, U \cap V_\alpha]$. Their sources lie in $A \setminus U$,
  $V \setminus A$, and $U \cap V_\alpha$, which partition $V \cap V_\alpha$, establishing (L2).
  Because $V$ is total, every vertex in $U \cap V_\alpha$ has a successor in $V$, establishing
  (L1). For (L3), consider a consistent play in $V$. If it visits $A$ infinitely often, it visits
  $U$ infinitely often because the attractor piece $L_A$ strictly decreases the layer index; since
  $U$ has the highest priority $d$ in $V$ and $d$ belongs to $\alpha$, player $\alpha$ wins.
  Otherwise the play eventually stays in $V \setminus A$, where it follows $\sigma_\alpha'$ and
  wins by induction.
- *Case $W_{\bar\alpha}' \neq \emptyset$.* The strategy $\sigma_\alpha = \sigma_\alpha''$ wins on
  $W_\alpha'' \subseteq V \setminus B$ by induction, and $V \setminus B$ is a $\bar\alpha$-trap in
  $V$ (no edge of $\bar\alpha$ leaves $V \setminus B$ into $B$). The strategy $\sigma_{\bar\alpha}$
  combines $\sigma_{\bar\alpha}''$, $\sigma_{\bar\alpha}'$, and $[L_B]$, whose sources lie in
  $W_{\bar\alpha}''$, $W_{\bar\alpha}'$, and $B \setminus W_{\bar\alpha}'$ — pairwise disjoint and
  covering $W_{\bar\alpha} \cap V_{\bar\alpha}$. The set $V \setminus A$ is an $\alpha$-trap in
  $V$, and $W_{\bar\alpha}'$ is an $\alpha$-trap in $V \setminus A$, so $W_{\bar\alpha}'$ is an
  $\alpha$-trap in $V$. A play consistent with $\sigma_{\bar\alpha}$ starting in $W_{\bar\alpha}''$
  either stays in $W_{\bar\alpha}''$ and wins by induction, or enters $B$. Once in $B$, the piece
  $L_B$ forces it into $W_{\bar\alpha}'$ in finitely many steps, where it stays forever and follows
  $\sigma_{\bar\alpha}'$, winning by induction.

**Sinks, total graph, and partial-solving stages.** A complete deadlock of $q$ is added to $W_p$
with no piece: a play that ends there is immediately won by $p$, and since the vertex belongs to
$q$, (L2) still covers all of $W_p \cap V_p$. On-the-fly solving grows the winning set in stages
$W_p^0 \subseteq W_p^1 \subseteq \dots$, where stage $j$ adds pieces whose sources lie in
$D^j = W_p^j \setminus W_p^{j-1}$ and whose targets lie in $W_p^j$. Every stage preserves two
properties:

1. every vertex of $q$ in $D^j$ is complete and has all its successors in the full game in $W_p^j$;
2. every play consistent with the pieces of stage $j$ that stays in $D^j$ forever is won by $p$.

Because a consistent play never leaves $W_p^j$ and the stage index never increases, the play
eventually remains in a single stage $D^j$ and is won by $p$ by (2), since the parity condition
ignores finite prefixes. Property (1) holds because every partial solver works on safe sets or
excludes $I$ when forcing $q$, and `ComputeTotalGraph` removes every vertex of $q$ with an edge
into $W_q$. Property (2) holds for attractor stages (no play stays in $D^j$), for `Zielonka` on
$\mathrm{safe}_p(\G)$ by the induction above, for solitaire and forced cycles $[U, U]$ (every
vertex in $U$ has parity $p$ and stays in $U$), and for fatal attractors (the monotone attractor
piece forces every play in its layers back to priority $d$ without visiting any higher priority,
and removing previously won vertices from its source layers preserves (L2)).

These strategy arguments are not proved in Lean. The tests check (L2) directly with
[`LayeredStrategy::has_disjoint_sources`](https://mercorg.github.io/merc/merc_vpg/struct.LayeredStrategy.html#method.has_disjoint_sources),
and check (L1) and (L3) by solving the game restricted to the strategy.

### Evaluating a strategy with a binary layer tree

Verifying a strategy needs the game restricted to it, and that restriction is not built as a
relation either. Every predecessor and successor query of the restricted game takes, for vertices
of $p$, only the edges the pieces allow, and for vertices of $q$, all edges of the game.

[`SymbolicParityGame::apply_strategy`](https://mercorg.github.io/merc/merc_vpg/struct.SymbolicParityGame.html#method.apply_strategy)
prepares each piece $[L_0, \dots, L_k]$ as a balanced binary tree over its layer indices
$[0, k + 1)$. The tree node over the subrange $[a, b)$ stores two LDD sets:

```math
$$
T_{[a, b)} = \bigcup_{r = a}^{b - 1} L_r, \qquad
S_{[a, b)} = \Bigl(\bigcup_{\substack{r = a \\ r \ge 1}}^{b - 1} L_r\Bigr) \cap V_p.
$$
```

For every pair of layer indices $0 \le j < i \le k$, there is exactly one inner node — the lowest
common ancestor of leaves $j$ and $i$ — whose left child contains $j$ and whose right child
contains $i$. The allowed moves of the piece are therefore the disjoint-index union over the inner
nodes of $S_{\text{right}} \times T_{\text{left}}$ restricted to $E$.

**Example 1 (four-layer piece).** Take a piece $[L_0, L_1, L_2, L_3]$. Its allowed moves are the
strict lower triangle of index pairs $0 \le j < i \le 3$. Splitting $[0, 4)$ recursively tiles
that triangle with three non-overlapping rectangles, one per inner node:

```text
          target j
           0   1   2   3
src i    ┌───────────────┐
  0      │ .   .   .   . │
  1      │ A   .   .   . │   A = left  [0,2):  (L₁ ∩ V_p)        × L₀
  2      │ R   R   .   . │   R = root  [0,4): ((L₂ ∪ L₃) ∩ V_p)  × (L₀ ∪ L₁)
  3      │ R   R   B   . │   B = right [2,4):  (L₃ ∩ V_p)        × L₂
         └───────────────┘
```

Now trace a predecessor query $\mathrm{pre}(u, v)$ with $u = V$ and frontier $v = L_0$ (column 0):

- At the root $R$ ($[0, 4)$), $v \cap (L_0 \cup L_1) = L_0 \neq \emptyset$, so one relational call
  from $u \cap (L_2 \cup L_3) \cap V_p$ into $L_0$ computes all moves $2 \to 0$ and $3 \to 0$ at
  once.
- In the left child $A$ ($[0, 2)$), one call computes $1 \to 0$.
- In the right child $B$ ($[2, 4)$), every move stays inside $\{2, 3\}$, so
  $v \cap T_{[2, 4)} = L_0 \cap (L_2 \cup L_3) = \emptyset$: the entire right subtree is pruned
  and never recursed into.

Symmetrically, a query with $u = L_3$ (row 3, such as `successors(L_3)`) hits only $R$ and $B$
and prunes the entire left subtree $A$ because $u \cap S_{[0, 2)} = \emptyset$. Neither $u$ nor
$v$ is ever split into individual vertices.

```math algorithm
\begin{algorithmic}[1]
\Function{Visit}{$n, u, v, g$} \Comment{restricted predecessors in $u$ of $v$ for group $g$}
  \If{$n$ is a leaf}
    \State \Return $\emptyset$
  \EndIf
  \If{$u \cap n.S = \emptyset \lor v \cap n.T = \emptyset$}
    \State \Return $\emptyset$ \Comment{prune the entire subtree}
  \EndIf
  \State $R \gets \emptyset$
  \State $u' \gets u \cap n.\mathrm{right}.S; \quad v' \gets v \cap n.\mathrm{left}.T$
  \If{$u' \neq \emptyset \land v' \neq \emptyset$}
    \State $R \gets \mathrm{pre}_g(u', v')$
  \EndIf
  \State \Return $R \cup \Call{Visit}{n.\mathrm{left}, u, v, g} \cup \Call{Visit}{n.\mathrm{right}, u, v, g}$
\EndFunction
\end{algorithmic}
```

Successor queries use the same traversal without $v$ (taking $v' = n.\mathrm{left}.T$). A flat
list can only index one side of the triangle:

- Indexing by source $i$, $(L_i \cap V_p) \times (L_0 \cup \dots \cup L_{i-1})$, cannot prune on
  $v$: when $v = L_0$, $L_0$ lies in every prefix, forcing $k$ relational calls per query and
  $O(k^2)$ over a chain of $k$ layers.
- Indexing by target $j$, $((L_{j+1} \cup \dots \cup L_k) \cap V_p) \times L_j$, still checks
  $v \cap L_j \neq \emptyset$ for all $k$ indices ($O(k)$ LDD intersections per query, again
  $O(k^2)$ on a chain) and cannot prune on $u$ in `successors(u)` or small-$u$ queries because
  $L_k$ lies in every suffix.

Tiling the lower triangle with the binary tree avoids both bottlenecks:

- **Symmetric $O(\log k)$ pruning on $u$ and $v$.** Any single column $v = L_j$ or single row
  $u = L_i$ crosses at most $\log_2 k$ rectangles, and `Visit` prunes every untouched subtree with
  one empty-intersection check. When the smaller of $u$ and $v$ meets $m$ of the $k$ layers of a
  piece, `Visit` visits at most $O(m \log k)$ tree nodes (testing only the root of each untouched
  piece); when it meets all of them, `Visit` visits all $2k - 1$ nodes. In the attractor, $u$ is
  almost every vertex, so only the frontier $v$ prunes — which reduces a $k$-layer chain from
  $O(k^2)$ to $O(k \log k)$.
- **Coarser LDD operands on broad queries.** When $u$ and $v$ span many layers, the upper inner
  nodes fire once for the whole upper half of layers moving into the whole lower half rather than
  fragmenting the relation into $k$ thin per-layer slices.

On chains in which vertex $i$ only moves to $i - 1$ (random owners, six priorities, encoded with
radix 3 in two groups, oxidd with one thread, frontier attractor), the `solve_with_strategy`
benchmark of `benchmarks_vpg` measured verification at 8.6 ms for 500 vertices and 49.6 ms for
2000 vertices. When every query walked all layers of every piece, it took 114 ms and 1.97 s,
quadratic in the length of the chain. On random games with 1000 to 5000 vertices, whose pieces
have few layers, the tree was 5 to 12% faster.

## References

- [Zhao2009] Y. Zhao, G. Ciardo, *Symbolic CTL model checking of asynchronous systems using
  constrained saturation*, ATVA 2009.
