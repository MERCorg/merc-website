```math_preamble
\usepackage[paperwidth=40cm,paperheight=25cm,margin=5mm]{geometry}
\usepackage{tikz}
\usetikzlibrary{positioning}
\newcommand{\Ldd}{\mathcal{L}}
\newcommand{\sem}[1]{\llbracket #1 \rrbracket}
\newcommand{\nat}{\mathbb{N}}
\newcommand{\bool}{\mathbb{B}}
\newcommand{\Empty}{\mathbf{0}}
\newcommand{\True}{\mathbf{1}}
\usepackage{stmaryrd}
```
# Decision diagrams

The symbolic algorithms of merc represent sets of states, and transition
relations between them, as *list decision diagrams* (LDDs), and convert them to
*binary decision diagrams* (BDDs) where an algorithm needs Boolean variables, as
[symbolic bisimulation](symbolic-bisimulation.md) does. The symbolic transition
systems are in [`merc_symbolic`](https://mercorg.github.io/merc/merc_symbolic/index.html),
whose algorithms are generic over a decision diagram library, the *backend*:
merc's fork of [oxidd](https://oxidd.net), the default, or
[Sylvan](https://github.com/trolando/sylvan) in builds with the `sylvan` cargo
feature, selected with `--backend` of the symbolic tools. The traits
[`LddBackend`](https://mercorg.github.io/merc/merc_symbolic/trait.LddBackend.html)
and [`BddBackend`](https://mercorg.github.io/merc/merc_symbolic/trait.BddBackend.html)
give the operations that an algorithm may use.
This page defines state vectors and LDDs (Definitions 1 and 2), states their
canonicity (Theorem 1), defines the sparse transition relations of a symbolic
transition system (Definitions 3 and 4), and the encoding into BDDs
(Definition 5). LDDs were introduced by Blom and van de Pol [BvdP08].

## State vectors

<a id="def-state-vector"></a>**Definition 1 (state vector).** A state of a linear process with
process parameters $d_0, \dots, d_{K-1}$ is a *vector*
$\langle x_0, \dots, x_{K-1} \rangle \in \nat^K$, where $x_i$ is the index of the
value of $d_i$ in the list of values that parameter has taken so far. A *set of
states* is a set of vectors of length $K$; position $i$ of a vector is its
*level* $i$.

The indices are assigned as values are discovered, in
[`SymbolicLts`](https://mercorg.github.io/merc/merc_symbolic/struct.SymbolicLts.html)
by the list of parameter values per parameter, so the domain of a level grows
during exploration but each $x_i$ is a natural number. A set of vectors is a
function $f : \nat^K \to \bool$, and decomposing $f$ on its first argument,

```math
\[
f(x_0, x_1, \dots, x_{K-1}) = f_{x_0}(x_1, \dots, x_{K-1}),
\]
```

gives one function of $K - 1$ arguments per value of $x_0$. Repeating this on
every level, and sharing equal functions, gives a quasi-reduced *multi-valued
decision diagram*: a graph of height $K$ in which a node at level $i$ has one
edge per value of $x_i$. An LDD stores the edges of such a node as a list.

## List decision diagrams

<a id="def-ldd"></a>**Definition 2 (list decision diagram).** An *LDD* at level $i$ is one of the
terminals $\Empty$ and $\True$, or a node $(v, d, r)$ with a value $v \in \nat$,
a *down* LDD $d$ at level $i + 1$ and a *right* LDD $r$ at level $i$. It denotes
the set of vectors

```math
\[
\sem{\Empty} = \emptyset, \qquad
\sem{\True} = \{\langle\rangle\}, \qquad
\sem{(v, d, r)} = \{ \langle v \rangle \cdot x \mid x \in \sem{d} \} \cup \sem{r}.
\]
```

An LDD is *well formed* if $d \neq \Empty$ for every node, the values along a
chain of right edges are strictly increasing, and every path from the root to
$\True$ has exactly $K$ down edges. An LDD for a set of states is at level $0$.

The last condition makes LDDs *quasi-reduced*: no level is skipped, so a value
that is absent from the right chain of a node means *not in the set*, never
*any value*. [Saturation](saturation.md#quasi-reducedness) relies on this to
let the domain of a level grow while nodes exist. The nodes do not store their
level; it is the number of down edges from the root.

```math
\begin{tikzpicture}[
  every node/.style={font=\small},
  ldd/.style={draw, minimum width=0.9cm, minimum height=0.7cm},
  term/.style={draw, rounded corners=2pt, minimum width=0.7cm, minimum height=0.7cm},
  down/.style={->, thick},
  right/.style={->, thick, dashed},
  lbl/.style={font=\scriptsize, text=gray}
]
\node[lbl] at (-2.2, 0) {level 0};
\node[lbl] at (-2.2, -1.8) {level 1};

\node[ldd] (a0) at (0, 0) {0};
\node[ldd] (a1) at (2.4, 0) {1};
\node[ldd] (b1) at (0, -1.8) {1};
\node[ldd] (b2) at (2.4, -1.8) {2};
\node[term] (t) at (2.4, -3.6) {$\mathbf{1}$};

\draw[right] (a0) -- (a1);
\draw[down] (a0) -- (b1);
\draw[down] (a1) -- (b2);
\draw[right] (b1) -- (b2);
\draw[down] (b1) -- (t);
\draw[down] (b2) -- (t);
\end{tikzpicture}
```

The LDD of $\{\langle 0, 1 \rangle, \langle 0, 2 \rangle, \langle 1, 2 \rangle\}$:
solid edges are down edges, dashed edges right edges, and edges to $\Empty$ are
omitted. The node $(2, \True, \Empty)$ at level 1 denotes $\{\langle 2 \rangle\}$
and is shared by both values of level 0.

<a id="thm-canonicity"></a>**Theorem 1 (canonicity).** For every set of vectors of length $K$
there is exactly one well-formed LDD at level $0$ that denotes it. With maximal
sharing, two LDDs denote the same set if and only if they are the same node.

*Proof idea.* By induction on $K$ and, within a level, on the number of values
in a right chain: the smallest value $v$ of the set at this level fixes the
first node, its down LDD denotes the suffixes after $v$, which is non-empty, and
its right LDD the vectors whose first value is larger than $v$. Theorem 1 is
proved on paper only (this proof idea); it is not formalised in Lean.

The operations on sets keep LDDs well formed and are memoised in the operation
cache of the manager: union, intersection and difference, projection onto a
subset of the levels, and the relational successors and predecessors of the
next section. Union, for example, merges two right chains in increasing order of
value, and unions the down LDDs of a value that both contain.

## Transition relations

The summands of a linear process are grouped into *transition groups*, see
[`SummandGrouping`](https://mercorg.github.io/merc/merc_symbolic/enum.SummandGrouping.html).
A group reads and writes only some of the process parameters, and its relation
is stored over those positions only.

<a id="def-transition-group"></a>**Definition 3 (transition group).** A *transition group* is
a pair of sets of levels, the *read* levels $R$ and the *write* levels $W$, and
a set of *relation vectors*. For $L = \max(R \cup W) + 1$, a relation vector
$t = t_0 \cdots t_{L-1}$ consists of

```math
\[
t_i =
\begin{cases}
\langle a_i, b_i \rangle & \text{if } i \in R \cap W, \\
\langle a_i \rangle & \text{if } i \in R \setminus W, \\
\langle b_i \rangle & \text{if } i \in W \setminus R, \\
\langle\rangle & \text{otherwise},
\end{cases}
\]
```

where $a_i$ is the value read and $b_i$ the value written at level $i$. The
relation vectors are stored as an LDD, together with a *meta* LDD, a single
vector that records for each level whether it is read, written, both, or
neither, so that the operations can tell $a_i$ from $b_i$.

For example, $R = \{0, 3\}$ and $W = \{1, 3\}$ give relation vectors
$\langle a_0, b_1, a_3, b_3 \rangle$: level 2 is neither read nor written and has
no entry.

<a id="def-relational-successors"></a>**Definition 4 (relational successors).** The successors of
a set of states $X$ under a transition group are

```math
\[
\{ y \mid \exists x \in X, t.\
  (\forall i \in R.\ x_i = a_i(t)) \land
  (\forall i \in W.\ y_i = b_i(t)) \land
  (\forall i \notin W.\ y_i = x_i) \}.
\]
```

A relation vector applies to $x$ if $x$ agrees with its read values, and the
successor is $x$ with the written levels overwritten; every other level,
including those at or beyond $L$, is copied. The relational predecessors are
defined symmetrically. Reachability, by breadth-first iteration or by
[saturation](saturation.md), applies these to the groups of a
[`SymbolicLts`](https://mercorg.github.io/merc/merc_symbolic/struct.SymbolicLts.html),
whose groups may also hold the index of the action label at one position of
their relation vectors.
[`read_sylvan`](https://mercorg.github.io/merc/merc_symbolic/fn.read_sylvan.html)
reads such a system from the binary format of Sylvan, whose relations may
contain [copy nodes](copy-nodes.md), and
[`reachability`](https://mercorg.github.io/merc/merc_symbolic/fn.reachability.html)
computes its reachable states.

## Binary decision diagrams

A BDD represents a function $\bool^n \to \bool$ over ordered Boolean
variables, which is the setting of the classic symbolic algorithms. merc obtains
one from an LDD by bit-blasting the values of every level.

<a id="def-bdd-encoding"></a>**Definition 5 (BDD encoding).** Let $m_i$ be the largest value
at level $i$ in the reachable states and the transition groups, and
$k_i = \max(1, \lceil \log_2 (m_i + 1) \rceil)$. A value $x_i$ is encoded by the
bits $s_{i,0}, \dots, s_{i,k_i - 1}$ of its binary representation, most
significant bit first, and the target value by next-state bits
$s'_{i,0}, \dots, s'_{i,k_i - 1}$. The variable order interleaves them per bit,

```math
\[
s_{0,0} < s'_{0,0} < s_{0,1} < s'_{0,1} < \cdots < s_{K-1,k_{K-1}-1} < s'_{K-1,k_{K-1}-1} < a_0 < \cdots < a_{k_a - 1},
\]
```

followed by the bits $a_j$ of the action label.

[`SymbolicLtsBdd`](https://mercorg.github.io/merc/merc_symbolic/struct.SymbolicLtsBdd.html)
holds the result, with the relation of every transition group over the bits of
the levels it reads and writes, their next-state bits, and the action bits. The bit widths are those of the values that
occur, so the encoding is only valid for the reachable states: an unreachable
state may need a value that does not fit in $k_i$ bits. A BDD manager holds the
variables of one such system only.

## References

| | reference |
|---|---|
| [BvdP08] | S. Blom and J. van de Pol. *Symbolic Reachability for Process Algebras with Recursive Data Types.* ICTAC 2008, LNCS 5160, pp. 81–95. |
