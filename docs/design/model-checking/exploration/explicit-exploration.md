```math_preamble
\usepackage[paperwidth=40cm,paperheight=40cm,margin=5mm]{geometry}
\usepackage{algpseudocode}
\usepackage{amsmath}
\usepackage{amssymb}
\algrenewcommand{\algorithmiccomment}[1]{$\triangleright$ #1}
\newcommand{\PBES}{\mathcal{E}}
\newcommand{\sel}{\mathit{sel}}
\newcommand{\info}{\mathit{info}}
\newcommand{\rw}{\mathit{rw}}
\newcommand{\TRUE}{\mathit{true}}
\newcommand{\FALSE}{\mathit{false}}
```
# Explicit exploration

The crate [`merc_explore`](https://mercorg.github.io/merc/merc_explore/index.html)
contains one explicit-state exploration loop that is shared by every
state-space generator of merc: the explicit explorer of linear process
specifications (`merc-lps explore-explicit`) and both parity-game explorers of
PBESs (`merc-pbes explore-explicit`, with and without `--srf`). This page
defines the abstraction that the loop explores, gives the loop in pseudocode,
and describes how an LPS and a PBES are presented as instances of it. The PBES
instance without SRF conversion is treated in most detail, since it explores
a structure graph whose vertices are not all propositional variable
instantiations. The page assumes [PBESs, Definitions 1 and 3](../pbes/pbes.md#def-pbes),
[Standard recursive form, Definition 1](../pbes/srf_transformation.md#def-standard-recursive-form)
and [Parity games, Definition 1](../parity-games/parity_games.md#def-parity-game).

## Generators

States are finite vectors over a set of values $\mathbb V$. For a state $s$ we
write $|s|$ for its length and $s[p]$ for its value at position $p$, counted
from $0$.

<a id="def-generator"></a>**Definition 1 (generator).** A *generator* is a tuple
$G = (s_0, \Sigma, \sel, \info)$ of an initial state $s_0$, a finite list of
*summands* $\Sigma = \sigma_1, \ldots, \sigma_k$, a *selection* $\sel$ and a
*state description* $\info$. Every summand maps a state $s$ to a finite set
$\sigma_j(s)$ of pairs $(a, t)$ of a label $a$ and a next state $t$. The
selection maps a state $s$ to the set $\sel(s) \subseteq \{1, \ldots, k\}$ of
summands that may fire in $s$, and $\info(s)$ is the metadata reported for
$s$. The *transition relation* of $G$ is

```math
\[
s \xrightarrow{a} t \iff \exists j \in \sel(s) \ldotp (a, t) \in \sigma_j(s),
\]
```

and the state space of $G$ is the set of states reachable from $s_0$, with
these transitions and every state $s$ annotated by $\info(s)$.

The selection is part of the definition rather than an optimisation, because
the PBES generators below use it to dispatch on the shape of the state.
Restricting it to fewer summands does not change the state space as long as
every omitted summand produces no transitions from $s$.

<a id="def-state-effect"></a>**Definition 2 (state effect).** A summand
$\sigma_j$ has the *positional effect* $W_j$ if every $(a, t) \in \sigma_j(s)$
satisfies $|t| = |s|$ and $t[p] = s[p]$ for all $p \notin W_j$. A summand
without a positional effect is *opaque*. A set $R_j$ of positions is a *read
set* of $\sigma_j$ if $\sigma_j(s)$ is determined by the values of $s$ at
$R_j$, together with the values of $s$ outside $W_j$ when $\sigma_j$ has a
positional effect.

Read sets and positional effects are what enumeration caching and symbolic
exploration require: a cached result keyed on $s$ restricted to $R_j$ is
replayed onto a later state by overwriting the positions in $W_j$, and a
symbolic transition relation is defined on $R_j \cup W_j$ only. An opaque
summand can still be explored explicitly, but symbolic exploration rejects it.

## Algorithm

The loop maintains a *discovered set* $D$, which assigns to every state it
contains a unique index in $\{0, \ldots, |D| - 1\}$ in insertion order, and a
working list $Q$ of states that are discovered but not yet expanded. Two
callbacks receive the result: $\textsc{OnState}(i, x)$ for every state with
index $i$ and description $x$, and $\textsc{OnTransition}(i, a, i')$ for every
transition.

```math algorithm
\begin{algorithmic}[1]
\Function{Explore}{$s_0, \Sigma, \sel, \info$}
  \State $D \gets \{s_0 \mapsto 0\}$; $Q \gets [s_0]$
  \While{$Q \neq []$}
    \State $s \gets$ pop the last (DFS) or first (BFS) element of $Q$
    \State $\Call{OnState}{D(s), \info(s)}$
    \For{$j \in \sel(s)$}
      \For{$(a, t) \in \sigma_j(s)$}
        \If{$t \notin D$}
          \State $D \gets D \cup \{t \mapsto |D|\}$; append $t$ to $Q$
        \EndIf
        \State $\Call{OnTransition}{D(s), a, D(t)}$
      \EndFor
    \EndFor
  \EndWhile
  \State \Return $D(s_0)$
\EndFunction
\end{algorithmic}
```

Every reachable state is inserted into $D$ once and pushed onto $Q$ once, so
each state is expanded exactly once and $\textsc{OnState}$ is called once per
state. The indices are dense, so a caller can use them directly as the vertex
or state numbers of the transition system or parity game it builds.

The parallel variant runs the same body on every worker of a thread pool. The
discovered set is shared and concurrent, so the indices stay dense, in the
order in which the workers discover the states. Each worker owns a LIFO deque
of states and steals from a randomly chosen peer when its own deque is empty.
A shared counter holds the number of states that are discovered but not yet
expanded; a worker that expands a state with $m$ new successors adds $m - 1$
to it, and the workers terminate when it reaches $0$ and no deque has work.
Each worker accumulates its callbacks in its own local result, which the
caller merges afterwards.

## Linear process specifications

An LPS with parameters $d = (d_1, \ldots, d_n)$ has summands of the shape
$\sum_{e_j} c_j(d, e_j) \to a_j(d, e_j) \cdot P(g_j(d, e_j))$. Its generator
has the states $(v_1, \ldots, v_n)$ of parameter values, the initial state of
the LPS as $s_0$, and one summand per LPS summand:

```math
\[
\sigma_j(v) = \{\, (a_j(v, w), g_j(v, w)) \mid c_j(v, w) \text{ holds} \,\},
\]
```

where the values $w$ of the summation variables are found by enumeration
(see [Enumeration](../../rewriting/data/enumeration.md)), and the label and
next state are rewritten to normal form. The selection returns every summand,
or with `--control-flow` only the summands whose guard on the control-flow
parameters holds in $v$. The description $\info$ is trivial. Every summand
has the positional effect $W_j = \{p \mid g_j \text{ assigns } d_p \text{ a
term other than } d_p\}$, and its read set consists of the parameters that
occur in $c_j$, $a_j$ or a non-identity assignment of $g_j$.

## PBESs in standard recursive form

With `--srf`, the PBES is first transformed into SRF and its parameter lists
are unified, so that every equation $\sigma_i X_i(d{:}D)$ has the same
parameters $d = (d_1, \ldots, d_n)$. A state is the vector $(i, v_1, \ldots,
v_n)$ that represents the instantiation $X_i(v)$, and every SRF summand
$(e_j, f_{ij}, X_{g_{ij}}(h_{ij}(d, e_j)))$ of equation $i$ is a summand of the
generator:

```math
\[
\sigma_{ij}(i, v) = \{\, (g_{ij}, h_{ij}(v, w)) \mid f_{ij}(v, w) \text{ holds} \,\},
\]
```

where the label of every transition is omitted, since a PBES has no actions.
The selection returns the summands of equation $s[0]$ only, and $\info(i, v)$
is the owner and priority of $X_i$: Odd for a conjunctive equation and Even for
a disjunctive one, with the priority of
[Definition 3](#def-equation-priority). This generator has the same shape as
an LPS generator with the equation index as an additional control-flow
parameter, so every summand has a positional effect and enumeration caching
(`--caching`) and symbolic exploration apply unchanged.

## PBESs without SRF conversion

Without `--srf`, the PBES is explored directly into a structure graph, in
which a vertex is either an instantiation or a closed subformula of an
instantiated right-hand side. As for SRF, the parameter lists of the equations
$\sigma_i X_i(d{:}D) = \varphi_i$ are first unified. We write $\rw(\psi)$ for
the normal form of a closed predicate formula $\psi$ under the PBES rewriter
with quantifier enumeration, which evaluates the data expressions and expands
every quantifier over a finite domain into a finite conjunction or
disjunction. We assume that $\rw(\psi)$ is built from instantiations with
closed arguments, $\TRUE$, $\FALSE$, $\land$ and $\lor$ only; the explorer
reports an error otherwise.

<a id="def-equation-priority"></a>**Definition 3 (equation priority).**
Partition the equations into maximal blocks of consecutive equations with the
same fixpoint symbol, numbered $0, \ldots, B$ from the first. Equation $i$ in
block $b$ has the priority $B - b$, or $B - b + 1$ if the first equation is a
$\mu$-equation and $B$ is even, or a $\nu$-equation and $B$ is odd. Every
$\nu$-equation thus has an even and every $\mu$-equation an odd priority, and
no equation has a higher priority than an earlier one.

For a formula $\psi$ whose top-level connective is $\otimes \in \{\land,
\lor\}$, the *operands* $\mathit{ops}(\psi)$ are the maximal subformulas of
$\psi$ that are not themselves $\otimes$-formulas, obtained by flattening
nested $\otimes$. For any other $\psi$, $\mathit{ops}(\psi) = \{\psi\}$.

<a id="def-structure-graph"></a>**Definition 4 (structure graph).** The
vertices are the instantiations $X_i(v)$, the *subformula vertices*
$\langle \psi \rangle$ for closed formulas $\psi$ with top-level connective
$\land$ or $\lor$, and the two sinks $\top$ and $\bot$. A formula $\chi$ in
normal form *targets* the vertex

```math
\[
\mathit{target}(\chi) =
\begin{cases}
X_i(v) & \text{if } \chi = X_i(v), \\
\langle \chi \rangle & \text{if } \chi = \chi_1 \land \chi_2 \text{ or } \chi = \chi_1 \lor \chi_2, \\
\top & \text{if } \chi = \TRUE, \\
\bot & \text{if } \chi = \FALSE.
\end{cases}
\]
```

The successors, owners and priorities of the vertices are:

| vertex | successors | owner | priority |
|---|---|---|---|
| $X_i(v)$ with $\psi = \rw(\varphi_i[d := v])$ | $\{\mathit{target}(\chi) \mid \chi \in \mathit{ops}(\psi)\}$ | Odd if $\psi$ is a conjunction or $\FALSE$, Even otherwise | the priority of equation $i$ |
| $\langle \psi \rangle$ | $\{\mathit{target}(\chi) \mid \chi \in \mathit{ops}(\psi)\}$ | Odd if $\psi$ is a conjunction, Even otherwise | $0$ |
| $\top$ | $\{\top\}$ | Even | $0$ |
| $\bot$ | $\{\bot\}$ | Odd | $1$ |

The parity game explored is the subgraph reachable from
$\mathit{target}(\rw(X_{\mathit{init}}(e)))$, where $X_{\mathit{init}}(e)$ is
the initial state of the PBES; the explorer requires this to be an
instantiation.

**Example 1.** Consider $\nu X(n{:}\mathbb N) = (X(n) \lor Y(n)) \land
\forall m{:}\mathbb N \ldotp m < 2 \Rightarrow Y(m)$, and an equation for $Y$.
For $X(5)$, the rewriter yields $\psi = (X(5) \lor Y(5)) \land Y(0) \land
Y(1)$. Flattening the top-level conjunction gives the operands $X(5) \lor
Y(5)$, $Y(0)$ and $Y(1)$, so $X(5)$ is owned by Odd and has the successors
$\langle X(5) \lor Y(5) \rangle$, $Y(0)$ and $Y(1)$. The subformula vertex is
owned by Even and has the successors $X(5)$ and $Y(5)$.

Flattening is what keeps the number of subformula vertices small: a chain of
one connective, such as the conjunction that a universal quantifier expands
into, becomes edges of a single vertex, and a subformula vertex is created only
where a connective is nested inside the other one. A subformula vertex is
identified by its formula alone, because $\psi$ is closed: the substitution
$[d := v]$ has already removed every parameter. The same nested formula
reached from different instantiations is therefore one vertex, as in the
structure graph of mCRL2's `pbessolve`.

The generator that realises Definition 4 tags position $0$ of a state with
its kind, using bits that no equation index occupies:

| vertex | state |
|---|---|
| $X_i(v_1, \ldots, v_n)$ | $(i, v_1, \ldots, v_n)$ |
| $\langle \psi \rangle$, conjunction or disjunction | $(\land, k)$ or $(\lor, k)$, with $k$ the index of $\psi$ in a table of subformulas |
| $\top$, $\bot$ | $(\top)$, $(\bot)$ |

There are $N + 3$ summands: one per equation, one per sink and one shared by
all subformula vertices. The selection reads the tag of $s[0]$ and returns
exactly one summand, so it acts as a dispatch on the vertex kind. For an
instantiation it also performs the expensive step, the rewrite of the
right-hand side, and keeps $\psi$ for the summand and for $\info$, which needs
$\psi$ to determine the owner.

```math algorithm
\begin{algorithmic}[1]
\Function{Select}{$s$}
  \If{$s = (\top)$ or $s = (\bot)$} \Return the sink summand of $s$ \EndIf
  \If{$s = (\otimes, k)$} \State $\psi \gets$ the formula with index $k$; \Return the subformula summand \EndIf
  \State $(i, v) \gets s$; $\psi \gets \rw(\varphi_i[d := v])$
  \State \Return the summand of equation $i$
\EndFunction
\Statex
\Function{Enumerate}{$s$}
  \If{$s = (\top)$ or $s = (\bot)$} \Return $\{s\}$ \EndIf
  \State $T \gets \emptyset$
  \For{$\chi \in \mathit{ops}(\psi)$}
    \If{$\chi = X_j(w)$} \State $T \gets T \cup \{(j, w)\}$
    \ElsIf{$\chi$ is a conjunction or disjunction}
      \State $k \gets$ the index of $\chi$ in the subformula table, inserting it if absent
      \State $T \gets T \cup \{(\otimes_\chi, k)\}$ \Comment{$\otimes_\chi$ is the top-level connective of $\chi$}
    \ElsIf{$\chi = \TRUE$} \State $T \gets T \cup \{(\top)\}$
    \ElsIf{$\chi = \FALSE$} \State $T \gets T \cup \{(\bot)\}$
    \Else \State \textbf{error}
    \EndIf
  \EndFor
  \State \Return $T$
\EndFunction
\end{algorithmic}
```

The states of this generator differ in length, so the summands are opaque in
the sense of Definition 2. The exception is an equation whose right-hand side
is a single instantiation, since rewriting cannot change that shape. As a
consequence, symbolic exploration requires `--srf`, and enumeration caching is
not offered: the sink and subformula summands read their entire state, so two
states never share a cache key, and for an equation summand the rewrite in the
selection is performed on every state regardless of the cache.

<a id="thm-structure-graph"></a>**Theorem 1 (structure graph).** If the
reachable part of the structure graph is finite, $X_{\mathit{init}}(e)$ holds
in the PBES if and only if Even wins the initial vertex of the explored game.
The status of this theorem is open in merc: it is neither formalised in Lean
nor proved on paper for this construction.

*Proof idea.* Every subformula vertex has as successors strict subformulas of
its own formula, so the subformula vertices form an acyclic subgraph and every
cycle passes through an instantiation or a sink. Since every priority is at
least $0$, the subformula vertices with priority $0$ never determine the
greatest priority on a cycle that contains an instantiation, and the game
restricted to instantiations coincides with the parity game of the Boolean
equation system obtained by instantiating the PBES, in which the owners of
$\land$ and $\lor$ are Odd and Even. The sinks are won by Even ($\top$, even
priority) and Odd ($\bot$, odd priority), matching $\TRUE$ and $\FALSE$.

## Implementation

| definition | realised by |
|---|---|
| generator (Definition 1) | the traits [`LPS`](https://mercorg.github.io/merc/merc_explore/trait.LPS.html) and [`Summand`](https://mercorg.github.io/merc/merc_explore/trait.Summand.html) |
| state effect and read set (Definition 2) | [`StateEffect`](https://mercorg.github.io/merc/merc_explore/enum.StateEffect.html) and `Summand::read_positions` |
| exploration loop | [`explore`](https://mercorg.github.io/merc/merc_explore/fn.explore.html) and [`explore_parallel`](https://mercorg.github.io/merc/merc_explore/fn.explore_parallel.html) |
| PBES in SRF | `PbesSrfLps` in [`merc_pbes`](https://mercorg.github.io/merc/merc_pbes/index.html) |
| structure graph (Definition 4) | `PbesLps` in `merc_pbes` |

The selection of Definition 1 is `LPS::prepare`, which also loads the
parameter values of the state into a per-thread context. A summand holds no
mutable state: everything that changes during enumeration, such as the
caches of the rewriter, the substitution and scratch buffers, lives in the
context created by `LPS::create_context`, one per worker. This lets all workers
share one generator. The native LPS generator also shares the rewriter itself,
so that its set automaton is built once. `LPS::state_info` is called after `prepare` with the same context,
so a generator that computes the description as a side effect of the
selection, as the structure-graph explorer does, reads it from there.

All three mCRL2-based generators store data values as indices into a shared
concurrent table of maximally shared terms, so a state is a vector of machine
words and the discovered set hashes and compares states without inspecting
terms. Wrappers that change the generator without changing the loop are
themselves implementations of `LPS`: `CacheLPS` adds enumeration caching,
`PermutedLps` reorders positions, and `QuotientLps` maps every next state to
the representative of its orbit under a symmetry group.

The PBES explorers turn the callbacks into a parity game: $\textsc{OnState}$
adds a vertex with the owner and priority of $\info(s)$, and
$\textsc{OnTransition}$ adds an edge. Since the state indices are dense, they
are used as vertex indices without renumbering.
