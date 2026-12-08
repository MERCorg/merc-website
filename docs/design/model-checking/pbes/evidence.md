```math_preamble
\usepackage[paperwidth=60cm,paperheight=60cm,margin=5mm]{geometry}
\usepackage{algpseudocode}
\algrenewcommand{\algorithmiccomment}[1]{$\triangleright$ #1}
\newcommand{\PBES}{\mathcal{E}}
\newcommand{\G}{\mathcal{G}}
\newcommand{\TRUE}{\mathit{true}}
\newcommand{\FALSE}{\mathit{false}}
\newcommand{\Zpos}{\mathit{Zpos}}
\newcommand{\Zneg}{\mathit{Zneg}}
\newcommand{\core}{\mathrm{core}}
\newcommand{\Rel}{\mathit{R}}
\newcommand{\Ret}{\mathit{ret}}
```
# Evidence generation

A PBES with the [counter-example encoding](counter_examples.md) records in
its $\Zpos$ and $\Zneg$ instantiations the transitions that a witness or a
counter-example depends on. This page defines how merc extracts that evidence:
the PBES is instantiated into a parity game and solved twice, following the
two-phase method of [SKLW25]. The first phase solves the PBES without the
encoding and yields a winning strategy. The second phase explores the PBES
with the winner's evidence variables, restricted to the dependencies that
strategy relies on, and reads the evidence off a proof graph of its solution.
The method is implemented in the
[`merc_evidence`](https://mercorg.github.io/merc/merc_evidence/index.html)
crate, the counterpart of mCRL2's `pbessolve --file`. It assumes
[PBESs, Definitions 1 to 3](pbes.md#def-pbes), the
[counter-example encoding, Definition 1](counter_examples.md#def-counter-example-encoding),
and [Parity games, Definitions 1 to 7](../parity-games/parity_games.md#def-parity-game).

## Definitions

Throughout, $\PBES$ is a normalised PBES with the counter-example encoding, and
a *closed* instantiation $X(v)$ is one whose arguments $v$ are data values in
normal form.

<a id="def-evidence-kind"></a>**Definition 1 (evidence kind).** The *evidence
kind* of player Even is $+$ and that of player Odd is $-$. For a kind
$\kappa \in \{+, -\}$, $\PBES_\kappa$ is obtained from $\PBES$ by replacing
every instantiation of a counter-example variable of the other kind by its
solution, $\TRUE$ for $\Zpos$ and $\FALSE$ for $\Zneg$, removing the equations
of those variables, and simplifying the constants away. The *core*
$\core(\PBES)$ is obtained in the same way with every counter-example variable
replaced.

$\PBES_+$ and $\PBES_-$ are $\mathit{true}(\PBES)$ and $\mathit{false}(\PBES)$
of [SKLW25], and $\core(\PBES)$ is their $\core(\PBES)$ ([SKLW25],
Definitions 7 and 8), except that [SKLW25] keep the equations of the replaced
variables, which no right-hand side refers to any more. Because these equations
are constant, $\core(\PBES)$, $\PBES_+$ and $\PBES_-$ have the same solution
as $\PBES$ ([SKLW25], Lemmas 1 and 2), proved in Lean as
[`CorePreserves`](https://github.com/MERCorg/merc-verified/blob/main/MercLib/Theory/Pbes/Evidence.lean) and
[`TruePreserves`](https://github.com/MERCorg/merc-verified/blob/main/MercLib/Theory/Pbes/Evidence.lean) for the instantiations other than the counter-example
instantiations. The core lacks the dependencies that
only record evidence, so it has fewer vertices. $\PBES_+$ is what a witness is
read from, and $\PBES_-$ a counter-example.

<a id="def-instantiated-game"></a>**Definition 2 (instantiated game).** The
*instantiated game* $\G(\PBES)$ has a vertex for every closed instantiation
that is reachable from the initial state, for every nested subformula that
needs one, and two sinks $\top$ and $\bot$. For the equation
$\sigma X(d) = \varphi$, the vertex $X(v)$ has the right-hand side
$\psi = \varphi[d := v]$ with its data rewritten to normal form and its
quantifiers eliminated, so that $\psi$ is built from $\land$, $\lor$, the
constants and closed instantiations. Then

- the successors of $X(v)$ are the operands of the top-level chain of $\land$
  or $\lor$ of $\psi$, or $\psi$ itself if it is neither; a constant is the
  sink of its value, and a nested chain of the other operator is a
  *subformula vertex* with its operands as successors;
- a vertex is owned by Odd if its formula is a conjunction or $\FALSE$, and by
  Even otherwise;
- $X(v)$ has the priority of the alternation depth of its equation, such that
  the first equation has the highest priority, a $\nu$ equation an even one and
  a $\mu$ equation an odd one; subformula vertices and $\top$ have priority 0,
  and $\bot$ has priority 1;
- $\top$ and $\bot$ have a self-loop.

$X(v)$ holds in $\PBES$ iff Even wins from the vertex $X(v)$. A quantifier
$\exists e \ldotp \varphi$ is eliminated by enumerating the values of $e$ that
satisfy the data conjuncts of $\varphi$, its *guard*, and taking the
disjunction of the other conjuncts over them; $\forall$ is dual, with the
negated data disjuncts as guard. This terminates when every quantified variable
is constrained by the guard to finitely many values or has a finite sort.

<a id="def-relied-on-successors"></a>**Definition 3 (relied-on successors).**
Let player $i$ win the initial vertex with strategy $\sigma_i$. The
*relied-on successors* of a vertex $u$ are

```math
\[
\Rel(u) =
\begin{cases}
\{\sigma_i(u)\} & \text{if } u \in V_i \text{ and } \sigma_i \text{ is defined at } u, \\
\mathit{succ}(u) & \text{otherwise.}
\end{cases}
\]
```

The *proof graph* of $i$ is the set of vertices reachable from the initial
vertex along $\Rel$: the winner follows $\sigma_i$ and the opponent takes any
edge. Its instantiation vertices, with an edge from $X(v)$ to every
instantiation reachable along $\Rel$ through subformula vertices only, form a
proof graph of $\PBES$ in the sense of ([SKLW25], Definition 4) when $i$ is
Even, and a refutation graph when $i$ is Odd. When $\sigma_i$ is computed by
Zielonka's algorithm, as in mCRL2, [SKLW25] call it a minimal proof graph,
after [WW18].

<a id="def-retained-dependencies"></a>**Definition 4 (retained dependencies).**
Let player $i$ win $\G(\core(\PBES))$ with strategy $\sigma_i$. The *retained
dependencies* $\Ret(X(v))$ of an instantiation are the instantiation vertices
reachable from $X(v)$ along $\Rel$ through subformula vertices only, and
$\Ret(X(v)) = \emptyset$ if $X(v)$ is not a vertex of the core. The *guided
right-hand side* of $X(v)$ in $\PBES_\kappa$, with $\kappa$ the evidence kind of
$i$, replaces every closed instantiation $Y(w)$ of $\psi$ that is neither in
$\Ret(X(v))$ nor a counter-example instantiation of kind $\kappa$ by the
constant that makes $i$ lose it, $\FALSE$ for Even and $\TRUE$ for Odd, and
simplifies the result. The *guided game* $\G^\sigma(\PBES_\kappa)$ is
$\G(\PBES_\kappa)$ with every right-hand side replaced by its guided
right-hand side before its successors are determined.

The guided right-hand side keeps exactly the dependencies that the winner uses
in the core, together with the evidence of the winner, which the core does not
contain. For Even it is the right-hand side of $X(v)$ in
$\mathit{combine}(\mathit{true}(\PBES), \mathit{PG}(\core(\PBES)))$
([SKLW25], Definition 9), which substitutes
$\lambda e \ldotp \bigwedge_{v \in V_X} (d_X \approx v \Rightarrow e \in
E_{X(v),Y} \land Y(e))$ for every $Y$ other than a counter-example variable,
evaluated at $d_X = v$ and simplified. merc computes it on the fly for each
explored $X(v)$, as mCRL2's `rewrite_star_substitution` does, instead of
constructing the combined PBES. The two differ only at an $X(v)$ outside the
proof graph of the core, where the empty conjunction replaces every dependency
by $\TRUE$ and merc replaces it by the losing constant. The replacement by
$\TRUE$ is why Theorem 2 of [SKLW25] fails as stated (Theorem 2 below). The
second phase does not reach such an $X(v)$: it starts
at the initial vertex, which is in the proof graph, and $\Ret(X(v))$ is part of
the proof graph for every $X(v)$ in it. For Odd it is the dual,
$\mathit{combine}(\mathit{false}(\PBES), \mathit{NG}(\core(\PBES)))$.

**Example 1.** Consider a state $s$ with two transitions, $a$ to $s_1$ and $b$
to $s_2$, and the formula $\langle \TRUE \rangle \TRUE$. Up to the names of the
counter-example variables, the encoding yields

```math
\[
\nu X = \bigl((Y \lor \Zneg_a) \land \Zpos_a\bigr) \lor \bigl((W \lor \Zneg_b) \land \Zpos_b\bigr),
\qquad \nu Y = \TRUE, \qquad \nu W = \TRUE.
\]
```

The core is $\nu X = Y \lor W$, which Even wins, say with $\sigma_0(X) = Y$, so
$\Ret(X) = \{Y\}$. In $\PBES_+$ the right-hand side of $X$ is
$(Y \land \Zpos_a) \lor (W \land \Zpos_b)$, and its guided right-hand side is
$Y \land \Zpos_a$, since $W$ is replaced by $\FALSE$. The proof graph of the
guided game contains $\Zpos_a$ only: the witness is the single transition
$s \xrightarrow{a} s_1$, and the vertex $W$ is never explored. ([SKLW25],
Example 9) carries out the same construction for a PBES with data.

## Algorithm

```math algorithm
\begin{algorithmic}[1]
\Function{SolveWithEvidence}{$\PBES$}
  \State $\G \gets \G(\core(\PBES))$
  \State $(W_0, W_1, \sigma_0, \sigma_1) \gets \Call{Zielonka}{\G}$
  \State $i \gets$ the player with the initial vertex of $\G$ in $W_i$
  \State $\kappa \gets$ the evidence kind of $i$
  \Statex \Comment{explore with the guided right-hand sides of Definition 4, computed from $\G$ and $\sigma_i$}
  \State $\G' \gets \G^{\sigma_i}(\PBES_\kappa)$
  \If{an instantiation of $\G'$ other than a counter-example instantiation is not a vertex of $\G$}
    \State \textbf{error} \Comment{the phases rewrite to different normal forms}
  \EndIf
  \State $(W'_0, W'_1, \sigma'_0, \sigma'_1) \gets \Call{Zielonka}{\G'}$
  \If{the initial vertex of $\G'$ is not in $W'_i$}
    \State \textbf{error} \Comment{contradicts Theorem 1}
  \EndIf
  \State $P \gets$ the proof graph of $i$ in $\G'$ for $\sigma'_i$, in breadth-first order
  \State \Return $(i, [\,u \in P \mid u \text{ is an instantiation of a counter-example variable of kind } \kappa\,])$
\EndFunction
\end{algorithmic}
```

The returned instantiations are $\Zpos_j(d, f, d')$ or $\Zneg_j(d, f, d')$,
each the source state, the action arguments and the target state of a
transition of summand $j$. The *evidence LTS* is the part of these transitions
that is reachable from the initial state of the process. Splitting the
arguments into $d$, $f$ and $d'$ requires the number of process parameters,
which the instantiation does not record; a wrong number is detected when the
source and target states it implies differ in the sort of a parameter. The
encoding of [SKLW25] passes only $d$ and $d'$ to $Z^+_\alpha$ and
$Z^-_\alpha$; the action arguments $f$ are those that mCRL2's `lps2pbes`
adds, so that a transition of the evidence LTS carries the arguments of its
action.

The Lean definition
[`solveWithEvidence`](https://github.com/MERCorg/merc-verified/blob/main/MercLib/Algorithms/Pbes/Evidence.lean)
is this algorithm over an abstract solver that returns a proof graph or a
refutation graph of the instantiation (see Theorem 1).

## Theorems

<a id="thm-guided-winner"></a>**Theorem 1 (the guided game has the same
winner).** The winner $i$ of the initial vertex of $\G(\core(\PBES))$ also wins
the initial vertex of $\G^{\sigma_i}(\PBES_\kappa)$, and the counter-example
instantiations of kind $\kappa$ in its proof graph form evidence for the
solution of $\PBES$. Proved on paper for the combined PBES of Definition 4
([SKLW25], Proposition 1 and Theorem 2). Proved in Lean for the instantiated
PBES with an abstract solver in place of $\G$ and the proof graph induced by a
strategy, whose connection to proof graphs is not formalised:
[`SolveWithEvidenceSucceeds`](https://github.com/MERCorg/merc-verified/blob/main/MercLib/Algorithms/Pbes/Evidence.lean)
states that the two phases agree, and
[`SolveWithEvidenceCorrect`](https://github.com/MERCorg/merc-verified/blob/main/MercLib/Algorithms/Pbes/Evidence.lean)
that the returned graph is a proof graph of $\PBES$ if the initial
instantiation holds and a refutation graph otherwise. They rest on merc's form
of Proposition 1 and Theorem 2 of [SKLW25],
[`GuidedExtends`](https://github.com/MERCorg/merc-verified/blob/main/MercLib/Theory/Pbes/Evidence.lean) and
[`GuidedSound`](https://github.com/MERCorg/merc-verified/blob/main/MercLib/Theory/Pbes/Evidence.lean), and on
[`Consistent`](https://github.com/MERCorg/merc-verified/blob/main/MercLib/Theory/Pbes/Evidence.lean): no instantiation is in
both a proof graph and a refutation graph. merc checks the first part at
runtime.

*Proof idea.* Every proof graph of the core extends, with the evidence
instantiations of kind $\kappa$, to a proof graph of the combined PBES
([SKLW25], Proposition 1), so the winner is preserved. Conversely, the combined
right-hand side implies the right-hand side in $\PBES_\kappa$ ([SKLW25],
Lemma 4), so every proof graph of the combined PBES is one of $\PBES_\kappa$
and hence of $\PBES$ ([SKLW25], Theorem 2).

<a id="thm-combine-restriction"></a>**Theorem 2 (Theorem 2 of [SKLW25] needs a
restriction).** There is a PBES $\PBES$ with a proof graph $G$ of
$\core(\PBES)$ and a proof graph of $\mathit{combine}(\mathit{true}(\PBES), G)$
that is not a proof graph of $\PBES$. Every proof graph of
$\mathit{combine}(\mathit{true}(\PBES), G)$ whose vertices other than
counter-example instantiations are vertices of $G$ is a proof graph of $\PBES$.
Proved in Lean as
[`CombineUnsound`](https://github.com/MERCorg/merc-verified/blob/main/MercLib/Theory/Pbes/Evidence.lean) and
[`CombineSound`](https://github.com/MERCorg/merc-verified/blob/main/MercLib/Theory/Pbes/Evidence.lean).

For $\mu X = X$, the empty graph is a proof graph of the core, and the graph
with the single vertex $X$ and no edges is a proof graph of
$\mathit{combine}(\mathit{true}(\PBES), \emptyset)$, since the empty conjunction
replaces $X$ by $\TRUE$ in the right-hand side of $X$; it is not a proof graph
of $\PBES$. The restriction holds for the proof graphs that the second phase
computes from the initial vertex, so the method of [SKLW25] is not affected.
With merc's guided right-hand side, the losing constant replaces the
dependencies outside $G$, and Theorem 2 of [SKLW25] holds for every graph $G$.
Proposition 1 of [SKLW25] is proved in Lean as
[`CombineExtends`](https://github.com/MERCorg/merc-verified/blob/main/MercLib/Theory/Pbes/Evidence.lean), with an
extension that keeps only the edges of $G$ between instantiations other than
counter-example instantiations: an edge of $G$ that leaves a $\Zpos$ vertex,
together with the edges to every $\Zpos$ that the extension of [SKLW25] adds,
can close a cycle that violates the parity condition.

## Implementation

| definition | realised by |
|---|---|
| Definition 1 | `remove_counter_example_info` in `merc_pbes`, with the kind to keep or none for the core |
| Definition 2 | [`PbesExplorer`](https://mercorg.github.io/merc/merc_evidence/struct.PbesExplorer.html), driven by the state-space exploration of `merc_explore` |
| Definitions 3 and 4 | [`EvidenceGuide`](https://mercorg.github.io/merc/merc_evidence/struct.EvidenceGuide.html), the solved core |
| the algorithm | [`solve_with_evidence`](https://mercorg.github.io/merc/merc_evidence/fn.solve_with_evidence.html), with Zielonka's algorithm of `merc_vpg` |

`solve_with_evidence` takes the explorer as a function argument, so the
algorithm does not depend on how the game is explored. The explorer encodes
every vertex as a state vector of interned values, and labels each vertex of
the resulting parity game with its instantiation, a subformula marker or the
sink. The design decisions are as follows.

- **Phases are matched by instantiation terms.** The core and the guided
  PBES are different PBESs with different state vectors, so the vertex of an
  instantiation in the core is found through its label. Terms are maximally
  shared, so the label is a pointer. Both phases must therefore rewrite to the
  same normal forms, with the same rewriter over the same data specification;
  mCRL2 shares a single rewriter between its two passes for the same reason.
  The check in the algorithm reports a violation instead of returning evidence
  for the wrong game.
- **The guided right-hand side is computed before the successors.**
  Subformula vertices are identified by their formula and shared between
  instantiations, whereas $\Ret$ differs per instantiation. Replacing
  dependencies while walking the successors would therefore change the
  successors of a shared vertex for all of its predecessors.
- **The guide is applied after quantifier elimination.** mCRL2 substitutes
  the constants inside the rewriter, interleaved with quantifier enumeration.
  merc applies the guide to the closed, quantifier-free right-hand side, so
  every instantiation can be looked up in the core. The guide keeps an
  instantiation with free variables unchanged, which is sound but enlarges the
  second phase; it only arises for an explorer that applies the guide before
  eliminating the quantifiers.
- **Quantifiers are simplified first.** As mCRL2's `pbesinst_lazy`, the
  explorer first applies `simplify_quantifiers_pbes`, which removes quantified
  variables that do not occur in the body and moves the operands that do not
  use them out of the quantifier. A quantified variable that the guard does not
  constrain and whose sort is not finite is then reported as an error instead of
  enumerating without end. Unlike mCRL2, global variables are not instantiated,
  and the one-point rule and the ordering of quantified variables are not
  applied.
- **Self-loops are kept.** mCRL2's structure graph simplifies $\nu X = X$ to a
  vertex decorated $\TRUE$, for which `rewrite_star_substitution` has a special
  case. The explorer keeps the edge from $X$ to itself, so $X \in \Ret(X)$ and
  no special case is needed.

The evidence variables are named after the multi-action of their summand, so
summands with syntactically equal multi-actions share one, and the summand
index in the name is that of the last of them. The names cannot be split into
the action names reliably, since an action name may contain the separator. The
evidence LTS is therefore labelled through a function that prints the
multi-action of a summand index, which comes from the linear process.

mCRL2 can also run the second phase on the PBES before parameter elimination
(`--original-pbes`), and write the evidence as a linear process. merc implements
neither; its evidence is the evidence LTS.

## References

| | reference |
|---|---|
| [SKLW25] | A. Stramaglia, J.J.A. Keiren, M. Laveaux and T.A.C. Willemse. *Efficient Evidence Generation for Modal µ-Calculus Model Checking.* TACAS 2025, LNCS 15696, pp. 191–210. [doi:10.1007/978-3-031-90643-5_10](https://doi.org/10.1007/978-3-031-90643-5_10). Extended version with full proofs: [arXiv:2501.15938](https://arxiv.org/abs/2501.15938) |
| [WW18] | W. Wesselink and T.A.C. Willemse. *Evidence Extraction from Parameterised Boolean Equation Systems.* ARQNL@IJCAR 2018, CEUR Workshop Proceedings 2095, pp. 86–100. [ceur-ws.org/Vol-2095/paper6.pdf](https://ceur-ws.org/Vol-2095/paper6.pdf) |
