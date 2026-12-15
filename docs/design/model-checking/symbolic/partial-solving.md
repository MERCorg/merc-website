```math_preamble

\usepackage{tikz}
\usetikzlibrary{babel}
\usepackage[paperwidth=60cm,paperheight=60cm,margin=5mm]{geometry}
\usepackage{algpseudocode}
% Default \Comment right-justifies with \hfill, which — combined with a wide
% page to fit long comments — leaves a huge blank gap between code and
% comment, and dvisvgm's tightpage crop then bakes that gap into the SVG:
% CSS stretches the whole (mostly blank) image to the page width, shrinking
% the actual pseudocode. Keep comments inline instead. See README.md.
\algrenewcommand{\algorithmiccomment}[1]{$\triangleright$ #1}
\newcommand{\G}{\mathcal G}
\newcommand{\safe}[1]{\mathrm{safe}_{#1}(\G)}
\newcommand{\cpre}{\mathrm{cpre}}
\newcommand{\spre}{\mathrm{spre}}
\newcommand{\Attr}{\mathrm{Attr}}
\newcommand{\SAttr}{\mathrm{SAttr}}
\newcommand{\Mcpre}{\mathrm{Mcpre}}
\newcommand{\MAttr}{\mathrm{MAttr}}
\newcommand{\sMAttr}{\mathrm{sMAttr}}
```
# On-the-fly and partial solving

[`merc_vpg`](https://mercorg.github.io/merc/merc_vpg/index.html)'s symbolic solver is based on the paper [LWW22]:

> Maurice Laveaux, Wieger Wesselink, Tim A.C.
Willemse, *On-The-Fly Solving for Symbolic Parity Games*, TACAS 2022, LNCS
13244, pp. 137-155,
[DOI](https://doi.org/10.1007/978-3-030-99527-0_8)

A game explored on the fly never presents the solver with a complete graph:
states and their successors are generated on demand, so at any point only a
*partial* graph $\G = (G, I)$ is available, where $I \subseteq V$ is the set
of vertices reached but not yet expanded — each may still turn out to have
successors nobody has seen yet. The four partial solvers below are not a
speed-up bolted onto a finished graph; they are how vertices get decided
*during* exploration, from whatever partial graph exists at the moment they
run. A vertex either solver declares won stays won under *every* possible
future expansion of $I$ (that soundness guarantee is Theorem 1 below), so
exploration can stop the moment the vertex the caller actually cares about —
typically the initial vertex — is decided, however small a fragment of the
full game that took.

This page derives the four solvers from the paper's definitions and lemmas
(Definitions 1 to 5, Theorems 1 to 3; the paper's own numbers are cited as
"[LWW22], Lemma 3") and explains how they fit together. It assumes familiarity with
[Zielonka's algorithm](zielonka.md) on symbolic parity games and does not
restate it. Every construction below is given directly in its *safe* form —
folding $I$ into every control-predecessor and attractor computation, per
§4.1 of the paper — since that is the form actually used while exploring;
each pseudocode block marks with "safety" the one place this folding happens.

## The α-safe vertex set

<a id="def-safe-vertex-set-lww22-definition-4"></a>**Definition 1 ($\alpha$-safe vertex set; [LWW22], Definition 4).** For a partial
game $\G = (G, I)$:

```math
$$
\safe\alpha = V \setminus \Attr_{\bar\alpha}(G,\, V_{\bar\alpha} \cap I)
$$
```

i.e. remove the $\bar\alpha$-attractor of $\bar\alpha$'s own incomplete vertices —
exactly the vertices from which $\bar\alpha$ could force play toward an incomplete
vertex she owns, which is where a not-yet-discovered edge could later hand her an
escape.

<a id="thm-safe-vertices-lww22-theorem-1"></a>**Theorem 1 (safe vertices; [LWW22], Theorem 1).** $\safe\alpha$ is the largest
set in which solving is sound against every future extension of $\G$: a vertex
won by $\alpha$ in the subgame on $\safe\alpha$ is won by $\alpha$ in every
extension ([LWW22], Lemma 1), and a dominion that reaches outside it need not be
([LWW22], Lemma 2 and Corollary 1). Proved in the paper. The first half,
[LWW22] Lemma 1, is proved in Lean as
[`IncompleteGame.DominionsSurvive`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Theory/ParityGame/Incomplete.lean),
for the extension order with no new successors of complete vertices: read
literally, [LWW22] Definition 3 only forbids new edges from complete vertices
to old ones, and a complete opponent vertex could then escape a dominion along
an edge to a new vertex. [LWW22] Lemma 2 is proved in Lean as
[`IncompleteGame.UnsafeLost`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Theory/ParityGame/Incomplete.lean):
there is one extension in which the opponent has a dominion containing every
vertex outside $\safe\alpha$. Theorem 1 itself is proved in Lean as
[`IncompleteGame.SafeOptimal`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Theory/ParityGame/Incomplete.lean),
for finite games, with "won" meaning "in a positional dominion". The proof in
[LWW22] has a gap: a safe vertex that $\alpha$ wins in $\G$ need not lie in an
$\alpha$-dominion of $\G \cap \safe\alpha$, since $\alpha$ may win it only by moving
into the unsafe part. The Lean proof instead uses the extension of Lemma 2 for
every vertex of $W_?$.

The implementation ports this with one addition beyond the literal formula:

```math algorithm
\begin{algorithmic}[1]
\Function{SafeVertices}{$\alpha, v, \mathit{incomplete}$}
  \State $\mathit{opponent} \gets \alpha.\Call{Opponent}{}$
  \State $V_{\mathrm{player}} \gets \Call{Players}{v}$ \Comment{$\{v \cap \text{Even-owned},\ v \cap \text{Odd-owned}\}$}
  \State $\mathit{seed} \gets (\mathit{incomplete} \cap V_{\mathrm{player}}[\mathit{opponent}]) \cup \Call{Sinks}{\mathit{incomplete}, v}$
  \State $\mathit{attracted}, \_ \gets \Call{Attractor}{\mathit{opponent}, \mathit{seed}, v, V_{\mathrm{player}}, \emptyset}$
  \Statex \Comment{plain $\Attr$, Definition 4 has no incomplete set of its own here}
  \State \Return $v \setminus \mathit{attracted}$
\EndFunction
\end{algorithmic}
```

The extra `sinks(incomplete, v)` term seeds the opponent's attractor with
every *structural* sink of `incomplete` too, not only the `opponent`-owned
incomplete vertices Definition 1 literally names. An unexplored vertex has no
discovered successors yet regardless of who owns it, so without this term an
`alpha`-owned incomplete vertex with no known outgoing edges could stay
inside the returned safe set — and partial solving, the one solver that runs a
plain Zielonka over this set (below), assumes totality. The extra term is what
keeps the safe subgame actually total whenever `incomplete` is non-empty;
mCRL2's own implementation does the same for the same reason, so this is not a
merc-specific strengthening of Definition 1, just its operational form.

## The safe attractor

Computing $\safe\alpha$ (an extra full attractor fixed point) is only worth
doing when a solver actually needs the *subgame* itself, as partial solving
does. The other three solvers below only ever need attractors, never the
subgame, so §4.1 gives them a *safe* control-predecessor that folds the
incomplete set directly into $\cpre_\alpha$ instead, without ever
materialising $\safe\alpha$.

<a id="def-safe-control-predecessor-and-attractor-lww22-4-1"></a>**Definition 2 (safe control predecessor and attractor; [LWW22], §4.1).** For a
partial game $\G$ with incomplete vertices $I$ and sinks $\mathrm{sinks}(\G)$:

```math
$$
\spre_\alpha(\G, U) = (V_\alpha \cap \mathrm{pre}(\G, U)) \cup \big(V_{\bar\alpha} \setminus (\mathrm{pre}(\G, V\setminus U) \cup \mathrm{sinks}(\G) \cup I)\big)
$$
```

```math
$$
\SAttr_\alpha(\G, U) = \mu Z.\, U \cup \spre_\alpha(\G, Z)
$$
```

<a id="thm-safe-attractor-lww22-lemma-4"></a>**Theorem 2 (safe attractor; [LWW22], Lemma 4).** For every
$X \subseteq \safe\alpha$,
$\SAttr_\alpha(\G, X) = \Attr_\alpha(\G \cap \safe\alpha, X)$.

The step case is [LWW22], Lemma 3: $\spre_\alpha(\G, X)$ agrees with the
ordinary $\cpre_\alpha$ computed inside the safe subgame. Both are proved in
Lean, as
[`IncompleteGame.SafeCpreEq`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Theory/ParityGame/Incomplete.lean)
and
[`IncompleteGame.SafeAttrEq`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Theory/ParityGame/Incomplete.lean). This equality
is what lets every solver below use $\spre_\alpha/\SAttr_\alpha$ freely in
place of $\cpre_\alpha/\Attr_\alpha$ and stay just as sound as if it had
first restricted itself to $\safe\alpha$. In particular, the safe attractor
of an $\alpha$-dominion inside $\safe\alpha$, and the safe $\alpha$-attractor of
the opponent's complete sinks, are $\alpha$-dominions in every extension
([LWW22], Corollaries 2 and 3), proved in Lean as
[`IncompleteGame.SAttrDominion`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Theory/ParityGame/Incomplete.lean)
and
[`IncompleteGame.SinkAttrDominion`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Theory/ParityGame/Incomplete.lean).

The `ControlPredecessors` and `Attractor` routines below implement
$\spre_\alpha/\SAttr_\alpha$ directly, with `incomplete` threaded through as an
ordinary parameter — the one line in each that differs from plain
$\cpre_\alpha/\Attr_\alpha$ is marked:

```math algorithm
\begin{algorithmic}[1]
\Function{ControlPredecessors}{$\alpha, u, \mathit{search\_space}, \mathit{outside}, V_{\mathrm{player}}, \mathit{incomplete}$}
  \State $\mathit{candidates} \gets \Call{Predecessors}{\mathit{search\_space}, u}$
  \State $\mathit{pulled\_in} \gets \mathit{candidates} \cap V_{\mathrm{player}}[\alpha]$
  \State $\mathit{forced} \gets (\mathit{candidates} \cap V_{\mathrm{player}}[\bar\alpha]) \setminus \mathit{incomplete}$
  \Statex \Comment{safety: an unexplored $\bar\alpha$-owned vertex might still gain an escaping edge, so don't count it as forced yet}
  \ForAll{transition relations $r$}
    \State $\mathit{still\_leaving} \gets \Call{PredecessorsGroup}{r, \mathit{forced}, \mathit{outside}}$
    \State $\mathit{forced} \gets \mathit{forced} \setminus \mathit{still\_leaving}$
  \EndFor
  \State \Return $\mathit{pulled\_in} \cup \mathit{forced}$
\EndFunction
\end{algorithmic}
```

```math algorithm
\begin{algorithmic}[1]
\Function{Attractor}{$\alpha, u, v, V_{\mathrm{player}}, \mathit{incomplete}$}
  \State $Z \gets u; \quad \mathit{todo} \gets u; \quad Z_{\mathrm{outside}} \gets v \setminus Z$
  \While{$\mathit{todo} \neq \emptyset$}
    \State $\mathit{todo} \gets \Call{ControlPredecessors}{\alpha, \mathit{todo}, Z_{\mathrm{outside}}, Z_{\mathrm{outside}}, V_{\mathrm{player}}, \mathit{incomplete}} \setminus Z$
    \State $Z \gets Z \cup \mathit{todo}$
    \State $Z_{\mathrm{outside}} \gets Z_{\mathrm{outside}} \setminus \mathit{todo}$
  \EndWhile
  \State \Return $Z$
\EndFunction
\end{algorithmic}
```

With `incomplete = ∅` the marked line vanishes and this is exactly plain
$\cpre_\alpha/\Attr_\alpha$ — `SafeVertices` above calls it that way on purpose,
since Definition 1 wants the ordinary attractor, not the safe one.
`ComputeTotalGraph`'s two attractor calls (one per player, over the
already-resolved `winning` sets) and `MonotoneAttractor`'s inner loop (below)
both go through this same pair with the real `incomplete` set.

This is the frontier attractor. The solver can use the chaining or saturation attractor instead
(see [Zielonka's algorithm, computing the attractor](zielonka.md#computing-the-attractor)); they
compute the same set with the same `incomplete` handling, but with different layers.

## Two things the paper calls "safe"

The paper uses "safe" for two related but distinct constructions, and the
ambiguity is inherited from it, not a documentation accident:

- the **$\alpha$-safe vertex set** $\safe\alpha$ (Definition 1,
  `SafeVertices`) — a *subgame*, a subset of $V$, obtained by one extra
  attractor fixed point;
- the **safe control predecessor/attractor** (§4.1, $\spre_\alpha/\SAttr_\alpha$,
  `ControlPredecessors`/`Attractor` above) — folding $I$ into every step so
  that no subgame ever needs to be materialised.

Theorem 2 is what makes the choice between them purely about what a given
solver already needs, not a soundness trade-off: partial solving below hands a
plain, unrestricted Zielonka an entire subgame to work on, so it needs
$\safe\alpha$ materialised regardless and uses the first form directly; the
three cycle/attractor solvers after it never need anything but attractors, so
they use $\spre_\alpha/\SAttr_\alpha$ and skip the extra fixed point
entirely.

## Partial solving

Port of mCRL2's own partial solver. This is the entry point that actually
drives solving on the fly: it is called again after each round of exploration
shrinks `incomplete`, and returns as soon as the initial vertex is decided — at
which point exploration itself can stop, whatever fraction of the game remains
unexplored. Internally it runs a plain Zielonka restricted to each player's own
safe subgame in turn:

```math algorithm
\begin{algorithmic}[1]
\Function{PartialSolve}{$\mathit{epg}, \mathit{incomplete}, \mathit{partial\_solution}$}
  \State $(\mathit{winning}, \mathit{strategy}) \gets \mathit{partial\_solution}$
  \State $\mathit{total} \gets \Call{ComputeTotalGraph}{\mathit{epg}.\mathit{vertices}, \mathit{epg}.\mathit{sinks}, \mathit{winning}, \mathit{strategy}, \mathit{incomplete}}$
  \If{$\mathit{winning}$ already resolves $\mathit{epg}.\mathit{initial\_vertex}$}
    \State \Return early
  \EndIf
  \State $\mathit{safe\_even} \gets \Call{SafeVertices}{\mathrm{Even}, \mathit{total}, \mathit{incomplete}}$
  \State $\mathit{solution}_0 \gets \Call{Zielonka}{\mathit{safe\_even}}$ \Comment{plain, unrestricted zielonka on the safe subgame}
  \State $\mathit{solution}_0.\mathit{winning}[\mathrm{Even}] \gets \mathit{solution}_0.\mathit{winning}[\mathrm{Even}] \cup \mathit{winning}[\mathrm{Even}]$
  \If{$\mathit{epg}.\mathit{initial\_vertex} \in \mathit{solution}_0.\mathit{winning}[\mathrm{Even}]$}
    \State \Return $\mathit{solution}_0$ with $\mathit{winning}[\mathrm{Odd}]$ carried over unchanged
  \EndIf
  \State $\mathit{safe\_odd} \gets \Call{SafeVertices}{\mathrm{Odd}, \mathit{total}, \mathit{incomplete}}$
  \State $\mathit{solution}_1 \gets \Call{Zielonka}{\mathit{safe\_odd}}$
  \State $\mathit{solution}_1.\mathit{winning}[\mathrm{Odd}] \gets \mathit{solution}_1.\mathit{winning}[\mathrm{Odd}] \cup \mathit{winning}[\mathrm{Odd}]$
  \State $\mathit{solution}_1.\mathit{winning}[\mathrm{Even}] \gets \mathit{solution}_0.\mathit{winning}[\mathrm{Even}]$ \Comment{carry Even's result forward}
  \State \Return $\mathit{solution}_1$
\EndFunction
\end{algorithmic}
```

Zielonka here is called on the two safe subgames directly — no
$\spre_\alpha$ involved, since safety was already spent building the safe
subgame itself, per the previous section; the recursion inside runs exactly
as in [Zielonka's algorithm](zielonka.md), unmodified.

## Solitaire cycles

<a id="def-solitaire-cycle-lww22"></a>**Definition 3 (solitaire cycle; [LWW22]).** A solitaire cycle is a set $U$,
entirely owned by one player $\alpha$, at
$\alpha$'s own priority parity, where every vertex has an edge staying inside
$U$ — so $\alpha$ can simply loop forever inside it, winning it outright with no
attractor reasoning needed at all ([LWW22], Proposition 1:
$C_{sol}^\alpha(\G) \subseteq \safe\alpha$ unconditionally, and the fixed
point uses only plain $\mathrm{pre}$):

```math
$$
C_{sol}^\alpha(\G) = \nu Z.\, (P_\alpha \cap V_\alpha \cap \mathrm{pre}(\G, Z))
$$
```

In pseudocode:

```math algorithm
\begin{algorithmic}[1]
\Function{DetectSolitaireCycles}{$\mathit{epg}, \mathit{incomplete}$}
  \State $\mathit{total} \gets \Call{ComputeTotalGraph}{\ldots}$ \Comment{+ early exit}
  \State $V_{\mathrm{player}} \gets \Call{Players}{\mathit{total}}$
  \State $\mathit{Parity} \gets \Call{Parity}{\mathit{total}}$ \Comment{$P_{\mathrm{Even}}/P_{\mathrm{Odd}}$, sinks excluded}
  \For{$\alpha \in \{\mathrm{Even}, \mathrm{Odd}\}$}
    \State $U \gets \mathit{Parity}[\alpha] \cap V_{\mathrm{player}}[\alpha]$
    \Repeat
      \State $U \gets \Call{Predecessors}{U, U}$ \Comment{plain pre --- [LWW22], Proposition 1: no cpre/spre anywhere in this loop}
    \Until{fixed point}
    \State \Call{AcceptCycle}{$\alpha, U, \mathit{incomplete}$}
  \EndFor
\EndFunction
\end{algorithmic}
```

The cycle search itself never asks who controls anything — a solitaire cycle
is entirely $\alpha$'s own vertices at her own priority, so there is no
adversary move to account for, and plain $\mathrm{pre}$ suffices. Safety
enters exactly once, in `AcceptCycle` (shared with the forced-cycle solver
below), which records $U$ as won — with an overapproximate strategy, later cut
down to real edges when the strategy is applied — and closes it off with a safe
attractor:

```math algorithm
\begin{algorithmic}[1]
\Function{AcceptCycle}{$\alpha, U, \mathit{incomplete}$}
  \State $\mathit{attracted}, \_ \gets \Call{Attractor}{\alpha, U, \mathit{total}, V_{\mathrm{player}}, \mathit{incomplete}}$
  \Statex \Comment{safety: $\SAttr_\alpha$, by [LWW22] Corollary 2, closes $U$ into a won region without ever computing $\safe\alpha$}
  \State $\mathit{winning}[\alpha] \gets \mathit{winning}[\alpha] \cup \mathit{attracted}$
\EndFunction
\end{algorithmic}
```

## Forced cycles

<a id="def-forced-cycle-lww22"></a>**Definition 4 (forced cycle; [LWW22]).** A forced cycle generalises solitaire
cycles to mixed-owner cycles: $U$ may include
$\bar\alpha$-owned vertices too, as long as $\bar\alpha$ has no edge that
escapes $U$ from any of them — her "choice" to leave is illusory, so the whole
cycle is still won by $\alpha$. The direct construction restricts to the safe
subgame explicitly:

```math
$$
C_{for}^\alpha(\G) = \nu Z.\, (P_\alpha \cap \safe\alpha \cap \cpre_\alpha(\G, Z))
$$
```

and [LWW22], Proposition 2 gives a $\spre_\alpha$-based reformulation that never needs
$\safe\alpha$ materialised at all:

```math
$$
C_{s\text{-}for}^\alpha(\G) = \nu Z.\, (P_\alpha \cap \spre_\alpha(\G, Z)) \;=\; C_{for}^\alpha(\G)
$$
```

The solver implements the right-hand side directly — the form that avoids the
subgame — through `ControlPredecessorsWithin`, which is `ControlPredecessors`
with `outside = v \ u`:

```math algorithm
\begin{algorithmic}[1]
\Function{DetectForcedCycles}{$\mathit{epg}, \mathit{incomplete}$}
  \State $\mathit{total} \gets \Call{ComputeTotalGraph}{\ldots}$ \Comment{+ early exit}
  \State $V_{\mathrm{player}} \gets \Call{Players}{\mathit{total}}$
  \State $\mathit{Parity} \gets \Call{Parity}{\mathit{total}}$
  \For{$\alpha \in \{\mathrm{Even}, \mathrm{Odd}\}$}
    \State $U \gets \mathit{Parity}[\alpha]$
    \Repeat
      \State $U \gets U \cap \Call{ControlPredecessorsWithin}{\alpha, U, \mathit{total}, V_{\mathrm{player}}, \mathit{incomplete}}$
      \Statex \Comment{safety folded in here (see \textsc{ControlPredecessors} above) --- computes $C_{s\text{-}for}^\alpha$}
    \Until{fixed point}
    \State \Call{AcceptCycle}{$\alpha, U, \mathit{incomplete}$} \Comment{same helper as \textsc{DetectSolitaireCycles}}
  \EndFor
\EndFunction
\end{algorithmic}
```

By [LWW22], Proposition 2 this reaches the same $U$ that restricting to $\safe\alpha$
and using plain $\cpre_\alpha$ would; it just never pays for $\safe\alpha$ to
get there.

## Fatal attractors {#fatal-attractors}

<a id="def-fatal-attractor"></a>**Definition 5 (fatal attractor).** Fatal attractors (Huth, Kuo, Piterman,
FOSSACS 2013) find, for each priority
$c$, a set of priority-$c$ vertices that $\alpha$ (the player owning priority
$c$) can always force play back into — winning the whole attractor into that
set. The monotone control predecessor restricts candidates to priorities no
more significant than $c$ ($P_{\geq c}$ under the paper's min-parity, $P_{\leq c}$
under merc's max-parity):

```math
$$
\Mcpre_\alpha(\G, Z, U, c) = P_{\geq c} \cap \cpre_\alpha(\G, Z \cup U) \qquad
\MAttr_\alpha(\G, U, c) = \mu Z.\, \Mcpre_\alpha(\G, Z, U, c)
$$
```

```math
$$
F^\alpha(\G, c) = \nu Z.\, (P_{=c} \cap \safe\alpha \cap \MAttr_\alpha(\G \cap \safe\alpha, Z, c))
$$
```

and, again via the safe-attractor mechanism ([LWW22], Proposition 3):

```math
$$
F_s^\alpha(\G, c) = \nu Z.\, (P_{=c} \cap \sMAttr_\alpha(\G, Z, c)) \;=\; F^\alpha(\G, c) \quad \text{(for } c \text{ of } \alpha\text{'s own parity)}
$$
```

The solver implements $F_s^\alpha$: $\Mcpre_\alpha/\MAttr_\alpha$ become
`MonotoneAttractor`, which folds `incomplete` into its inner
`ControlPredecessors` call exactly as `Attractor` does above:

```math algorithm
\begin{algorithmic}[1]
\Function{MonotoneAttractor}{$u, \alpha, c, v, V_{\mathrm{player}}, \mathit{incomplete}$}
  \State $V_c \gets \Call{VerticesWithPriorityAtMost}{v, c}$
  \State $Z \gets \emptyset; \quad \mathit{todo} \gets u; \quad Z_{\mathrm{outside}} \gets v$
  \While{$\mathit{todo} \neq \emptyset$}
    \State $\mathit{search\_target} \gets \mathit{todo} \cup u$
    \State $\mathit{outside} \gets Z_{\mathrm{outside}} \setminus u$
    \State $\mathit{pred}, \_ \gets \Call{ControlPredecessors}{\alpha, \mathit{search\_target}, v, \mathit{outside}, V_{\mathrm{player}}, \mathit{incomplete}}$ \Comment{safety folded in here too}
    \State $\mathit{todo} \gets V_c \cap (\mathit{pred} \setminus Z)$
    \State $Z \gets Z \cup \mathit{todo}$
    \State $Z_{\mathrm{outside}} \gets Z_{\mathrm{outside}} \setminus \mathit{todo}$
  \EndWhile
  \State \Return $Z$
\EndFunction
\end{algorithmic}
```

and loops over priorities in **ascending** order — merc's mirror of the
paper's descending, least-to-most-significant $\mathrm{solB}^-$ loop — running
for each the $X$/$Y$/$Z$ fixed point that finds a fatal attractor at that
priority or concludes there isn't one:

```math algorithm
\begin{algorithmic}[1]
\Function{DetectFatalAttractors}{$\mathit{epg}, \mathit{incomplete}, \mathit{partial\_solution}$}
  \State $\mathit{total} \gets \Call{ComputeTotalGraph}{\ldots}$ \Comment{+ early exit}
  \State $V_{\mathrm{player}} \gets \Call{Players}{\mathit{total}}$
  \For{$(c, \mathit{block}) \in \mathit{game}.\Call{Priorities}{}$} \Comment{ascending under max-parity}
    \State $\alpha \gets \Call{PlayerOfPriority}{c}$
    \State $X \gets \mathit{block}; \quad Y \gets \emptyset$
    \While{$X \neq \emptyset$ and $X \neq Y$}
      \State $Y \gets X$
      \State $Z \gets \Call{MonotoneAttractor}{X, \alpha, c, \mathit{total}, V_{\mathrm{player}}, \mathit{incomplete}}$
      \If{$Z \supseteq X$}
        \State $\mathit{attracted}, \_ \gets \Call{Attractor}{\alpha, Z, \mathit{total}, V_{\mathrm{player}}, \mathit{incomplete}}$ \Comment{safety: $\SAttr_\alpha$ closes the fatal attractor into $\mathit{winning}[\alpha]$}
        \State $\mathit{winning}[\alpha] \gets \mathit{winning}[\alpha] \cup \mathit{attracted}$
        \State \textbf{break}
      \EndIf
      \State $X \gets X \cap Z$
    \EndWhile
  \EndFor
  \State \Return $\mathit{winning}$
\EndFunction
\end{algorithmic}
```

When strategies are computed, a fatal attractor $Z \supseteq X$ contributes two
pieces of a layered strategy (see
[Zielonka's algorithm, strategy representation](zielonka.md#strategy-representation)):
the layers $[X, M_1, M_2, \dots]$ of the monotone attractor, and the layers of the
attractor into $Z$. In the first piece a vertex of $\alpha$ in $M_i$ has an edge into
$X \cup M_{i-1}$, and a vertex of $\bar\alpha$ in $M_i$ has all its edges into
$X \cup M_1 \cup \dots \cup M_{i-1}$. Following the first piece, play therefore returns
to $X$ after finitely many steps through vertices of priority at most $c$, so $c$ is the
highest priority seen infinitely often and $\alpha$ wins.

A vertex can belong to fatal attractors at different priorities. The first one
that claims it decides its moves: the layers after the first of a later piece leave
out every vertex $\alpha$ has already won, as sources and as targets. This takes no
move away from a vertex that is not yet won. Every region claimed earlier was closed
by an attractor within the subgame, so a vertex of $\alpha$ outside it has no edge
into it. Only vertices already won lose moves, and they keep those of the piece that
claimed them. A play that follows the combined strategy can then only move into a
region claimed at the same time or earlier, so it eventually stays in one region and
is won there.

These strategies are not covered by Theorem 3 below, which is about the winning
regions. They are checked by randomized tests that solve the game restricted to the
strategy, both on complete games and with a changing set of unexplored vertices.

<a id="thm-fatal-attractors-are-sound"></a>**Theorem 3 (fatal attractors are sound).** For the original formulation of Huth,
Kuo and Piterman, on a complete game ($I = \emptyset$),
for every order in which the priorities are processed, detecting fatal
attractors maps a sound partial solution (each player's region is closed and won
by that player's strategy) to a sound partial solution that extends it.

Theorem 3 is proved in Lean, without `sorry`, as
`FatalAttractorOriginalSound` in the
[`MercLib/ParityGame`](https://github.com/MERCorg/merc-verified/tree/main/lean/MercLib/Theory/ParityGame) library of merc-verified. The safe, monotone variant above, for partial games
($I \neq \emptyset$), is not formalised.
