```math_preamble
\usepackage[paperwidth=40cm,paperheight=40cm,margin=5mm]{geometry}
\usepackage{tikz}
\usetikzlibrary{automata,positioning,arrows.meta}
\usepackage{algpseudocode}
\algrenewcommand{\algorithmiccomment}[1]{$\triangleright$ #1}
\newcommand{\Lts}{\mathcal{L}}
\newcommand{\Act}{\mathit{Act}}
\newcommand{\init}{\mathsf{init}}
\newcommand{\bisim}{\mathrel{\underline{\leftrightarrow}}}
\newcommand{\refine}{\mathsf{refine}}
\newcommand{\sig}{\sigma}
\newcommand{\pow}[1]{\mathcal{P}(#1)}
\newcommand{\enc}{\mathsf{enc}}
```
# Symbolic bisimulation

`merc-sym reduce strong-bisim-sigref` minimises a symbolic transition system
modulo strong bisimulation without enumerating its states, by *signature-based
partition refinement* on BDDs, after van Dijk and van de Pol [vDvdP16]. It is
[`sigref_symbolic`](https://mercorg.github.io/merc/merc_symbolic/fn.sigref_symbolic.html)
in [`merc_symbolic`](https://mercorg.github.io/merc/merc_symbolic/index.html),
followed by
[`quotient_symbolic`](https://mercorg.github.io/merc/merc_symbolic/fn.quotient_symbolic.html).
This page defines bisimulation, partitions and signatures (Definitions 1 to 5),
states that the fixed point of refinement is bisimilarity (Theorem 1), defines
the split signatures that merc can refine with instead (Definition 6,
Theorem 2), and gives the symbolic algorithm. It assumes the BDD encoding of
[Decision diagrams, Definition 5](decision-diagrams.md#def-bdd-encoding).

## Bisimulation and partitions

<a id="def-lts"></a>**Definition 1 (labelled transition system).** A *labelled transition
system* (LTS) is a tuple $\Lts = (S, \init, \to)$ of a set of states $S$, an
initial state $\init \in S$ and a transition relation
${\to} \subseteq S \times \Act \times S$ over a set of action labels $\Act$. We
write $s \xrightarrow{a} t$ for $(s, a, t) \in {\to}$.

<a id="def-bisimulation"></a>**Definition 2 (bisimulation).** A relation
$R \subseteq S \times S$ is a *strong bisimulation* if for all $s \mathrel{R} t$
and every $a \in \Act$,

- if $s \xrightarrow{a} s'$ then $t \xrightarrow{a} t'$ for some $t'$ with $s' \mathrel{R} t'$, and
- if $t \xrightarrow{a} t'$ then $s \xrightarrow{a} s'$ for some $s'$ with $s' \mathrel{R} t'$.

States $s$ and $t$ are *bisimilar*, $s \bisim t$, if $s \mathrel{R} t$ for some
bisimulation $R$.

<a id="def-partition"></a>**Definition 3 (partition).** A *partition* of $S$ is a set
$\pi \subseteq \pow{S}$ of non-empty, pairwise disjoint *blocks* whose union is
$S$; $[s]_\pi$ is the block of $s$. A partition $\pi$ *refines* $\pi'$,
$\pi \sqsubseteq \pi'$, if every block of $\pi$ is contained in a block of
$\pi'$.

<a id="def-signature"></a>**Definition 4 (signature, refinement).** A *signature* assigns to
a partition $\pi$ and a state $s$ a value $\sig(\pi, s)$. Refining $\pi$ by
$\sig$ splits every block by the signature of its states:

```math
\[
\refine(\sig, \pi) = \{ \{ t \in S \mid \sig(\pi, t) = \sig(\pi, s) \} \mid s \in S \}.
\]
```

A partition is *stable* for $\sig$ if $\refine(\sig, \pi) = \pi$, that is, if
states in one block have the same signature.

<a id="def-strong-signature"></a>**Definition 5 (strong signature).** The signature for strong
bisimulation is the set of pairs of a label and a block that a state can reach:

```math
\[
\sig_{\bisim}(\pi, s) = \{ (a, [s']_\pi) \mid s \xrightarrow{a} s' \}.
\]
```

Starting from $\pi_0 = \{S\}$, the iteration $\pi_{k+1} = \refine(\sig_{\bisim}, \pi_k)$
only ever splits blocks, so on a finite LTS it reaches a stable partition after
at most $|S|$ steps; that partition is the largest fixed point
$\nu Z.\, \refine(\sig_{\bisim}, Z)$ with respect to $\sqsubseteq$.

<a id="thm-signature-fixed-point"></a>**Theorem 1 (signature fixed point).** Two states are in
the same block of a partition that is stable for $\sig_{\bisim}$ only if they
are bisimilar, and bisimilar states are in the same block of the largest
stable partition. Hence the blocks of $\nu Z.\, \refine(\sig_{\bisim}, Z)$ are
exactly the classes of $\bisim$.

Theorem 1 is proved in Lean, without `sorry`. The partition is a function
`State → Block`, and the fixed point is the relation "some stable partition
puts $s$ and $t$ in one block":

| theorem | Lean |
|---|---|
| Theorem 1, stable partitions | [`IsStable.bisimilarity`](https://github.com/MERCorg/merc-verified/blob/main/lean/Challenges/Signatures.lean), for [`StrongSignature`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Theory/Signatures/Signature.lean) |
| Theorem 1, fixed point | [`StrongFixPoint.bisimilarity` and `strongFixPoint`](https://github.com/MERCorg/merc-verified/blob/main/lean/Challenges/Signatures.lean), for [`StrongFixPoint`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Theory/Signatures/Signature.lean) |

These are statements about signatures, not about the symbolic algorithm below,
which is not formalised. The explicit refinement algorithm of `merc_reduction`
is verified separately in [`MercLib/Sigref`](https://github.com/MERCorg/merc-verified/tree/main/lean/MercLib/Theory/Sigref).

### Example

```math
\begin{tikzpicture}[
  every node/.style={font=\small},
  state/.style={circle, draw, minimum size=0.8cm, inner sep=0pt},
  tr/.style={-{Stealth}, thick},
  lbl/.style={font=\scriptsize}
]
\node[state] (t0) at (0, 0) {$t_0$};
\node[state] (t1) at (0, -1.8) {$t_1$};
\node[state] (t2) at (0, -3.6) {$t_2$};
\draw[tr] (t0) -- node[left, lbl] {$a$} (t1);
\draw[tr] (t1) -- node[left, lbl] {$b$} (t2);

\node[state] (u0) at (4, 0) {$u_0$};
\node[state] (u1) at (3, -1.8) {$u_1$};
\node[state] (u2) at (5, -1.8) {$u_2$};
\node[state] (u3) at (3, -3.6) {$u_3$};
\draw[tr] (u0) -- node[left, lbl] {$a$} (u1);
\draw[tr] (u0) -- node[right, lbl] {$a$} (u2);
\draw[tr] (u1) -- node[left, lbl] {$b$} (u3);
\end{tikzpicture}
```

In this LTS, $t_0$ and $u_0$ are not bisimilar: after its $a$-step, $u_0$ can be
in $u_2$, which cannot do $b$. Refinement finds this in three rounds:

| round | partition | signatures that differ within a block |
|---|---|---|
| $\pi_0$ | $\{t_0, t_1, t_2, u_0, u_1, u_2, u_3\}$ | $\{(a, B)\}$ for $t_0, u_0$; $\{(b, B)\}$ for $t_1, u_1$; $\emptyset$ for the rest |
| $\pi_1$ | $\{t_0, u_0\}, \{t_1, u_1\}, \{t_2, u_2, u_3\}$ | $\sig(u_0) = \{(a, \{t_1, u_1\}), (a, \{t_2, u_2, u_3\})\} \neq \sig(t_0)$ |
| $\pi_2$ | $\{t_0\}, \{u_0\}, \{t_1, u_1\}, \{t_2, u_2, u_3\}$ | none: stable |

## Split signatures

A symbolic transition system consists of transition groups
([Decision diagrams, Definition 3](decision-diagrams.md#def-transition-group)),
and computing one signature over all of them at once builds a large
intermediate BDD. merc can instead refine with the signature of one class of
groups at a time.

<a id="def-split-signature"></a>**Definition 6 (split signature).** Let the transition relation
be partitioned into classes ${\to_1}, \dots, {\to_c}$ whose sets of action
labels $\Act_1, \dots, \Act_c$ are pairwise disjoint. The *split signature* of
class $j$ is

```math
\[
\sig_j(\pi, s) = \{ (a, [s']_\pi) \mid s \xrightarrow{a}_j s' \}.
\]
```

Split refinement applies $\refine(\sig_1, \cdot), \dots, \refine(\sig_c, \cdot)$
in turn, and stops after a sweep over all $c$ classes that splits no block.

<a id="thm-split-signatures"></a>**Theorem 2 (split signatures).** If the label sets of the
classes are pairwise disjoint, then a partition is stable for $\sig_{\bisim}$ if
and only if it is stable for every $\sig_j$. Consequently split refinement from
$\{S\}$ terminates with the classes of $\bisim$.

*Proof idea.* By disjointness, $\sig_{\bisim}(\pi, s)$ is the disjoint union of
the $\sig_j(\pi, s)$, and a pair $(a, B)$ with $a \in \Act_j$ can only come from
$\sig_j$; so two states have equal strong signatures if and only if they have
equal split signatures for every $j$. Every $\refine(\sig_j, \cdot)$ separates
only states with different $\sig_j$, which are not bisimilar, so the partition
stays coarser than $\bisim$; when a full sweep splits nothing it is stable for
every $\sig_j$, hence for $\sig_{\bisim}$, and Theorem 1 applies.

Theorem 2 is proved on paper only (this proof idea). Lean proves the special case
of one class per label, `SplitFixPoint_eq_StrongFixPoint`, for
[`SplitSignature`](https://github.com/MERCorg/merc-verified/blob/main/lean/MercLib/Theory/Signatures/Signature.lean),
but as a private lemma of the generated proofs, not as a human-vetted statement.
The disjointness is needed: two groups with a common label $a$ in different
classes would compare the $a$-steps of one group with those of the other
separately, while a bisimulation may match an $a$-step of one group by an
$a$-step of the other. merc therefore merges groups that share a label into one
class, transitively.

## The symbolic algorithm

The states, transitions and partition are BDDs over the variables of
[Decision diagrams, Definition 5](decision-diagrams.md#def-bdd-encoding),
extended with $n_b = \lceil \log_2 |S| \rceil$ (at least one) *block bits*
$b_0, \dots, b_{n_b - 1}$ after the action bits. $\enc(k)$ is the cube of block
number $k$, least significant bit first, so that the small block numbers that
are common share the nodes of their zero high bits.

- The partition is a BDD $P(s', b)$, over the next-state bits, which holds
  exactly for a state and its block number.
- Transition group $g$ is a BDD $T_g(s, a, s')$.
- The signature of class $j$ is

```math
\[
\sig_j(s, a, b) = \bigvee_{g \in \text{class } j} \exists s'.\ T_g(s, a, s') \land P(s', b),
\]
```

renamed from $s$ to $s'$ so that it is over the same state bits as $P$.

```math
\begin{tikzpicture}[
  every node/.style={font=\small},
  lay/.style={draw, minimum width=6.4cm, minimum height=0.6cm, align=center},
  lbl/.style={font=\scriptsize, text=gray, anchor=west}
]
\node[lay] (s) at (0, 0) {$s_{0,0}\ s'_{0,0}\ s_{0,1}\ s'_{0,1}\ \cdots\ s_{K-1,k-1}\ s'_{K-1,k-1}$};
\node[lay] (a) at (0, -0.9) {$a_0\ \cdots\ a_{k_a - 1}$};
\node[lay] (b) at (0, -1.8) {$b_0\ \cdots\ b_{n_b - 1}$};
\node[lbl] at (3.4, 0) {state and next-state bits: $P$ and $\sigma_j$ branch here};
\node[lbl] at (3.4, -0.9) {action bits: only in $\sigma_j$};
\node[lbl] at (3.4, -1.8) {block bits: the old block in $P$, target blocks in $\sigma_j$};
\draw[->, thick] (-3.6, 0.3) -- node[left, font=\scriptsize] {order} (-3.6, -2.1);
\end{tikzpicture}
```

Because every state bit comes before every action and block bit, a path through
the state bits of $\sig_j$ and $P$ ends in the signature and the old block of
the states on that path. Refinement walks $\sig_j$ and $P$ together over the
next-state bits and, at the end of each path, assigns a block number:

```math algorithm
\begin{algorithmic}[1]
\Function{Refine}{$\sigma, P$}
  \If{$P = \mathit{false}$}
    \State \Return $\mathit{false}$ \Comment{no states on this path}
  \EndIf
  \If{$(\sigma, P) \in \mathit{cache}$}
    \State \Return $\mathit{cache}[(\sigma, P)]$
  \EndIf
  \State $x \gets$ the topmost variable of $\sigma$ and $P$
  \If{$x$ is a next-state bit}
    \State $r \gets \mathit{node}(x,\ \Call{Refine}{\sigma|_{x=1}, P|_{x=1}},\ \Call{Refine}{\sigma|_{x=0}, P|_{x=0}})$
  \Else \Comment{$\sigma$ is the signature, $P = \enc(k)$ the old block}
    \If{$k \notin \mathit{claimed}$}
      \State $\mathit{claimed} \gets \mathit{claimed} \cup \{k\}$, $r \gets P$ \Comment{keep the old number}
    \Else
      \State $r \gets \enc(\mathit{next})$, $\mathit{next} \gets \mathit{next} + 1$ \Comment{a split}
    \EndIf
  \EndIf
  \State $\mathit{cache}[(\sigma, P)] \gets r$
  \State \Return $r$
\EndFunction
\end{algorithmic}
```

The cache is keyed on the pair, so all states with the same signature and the
same old block get the same new block; the first signature to reach an old block
keeps its number, and every further one is a split and gets a fresh number.
Since block numbers are never reused, $\mathit{next}$ is the number of blocks
allocated so far, and a round that does not increase it splits nothing. The
cache and $\mathit{claimed}$ are cleared every round; $\mathit{next}$ is not.

```math algorithm
\begin{algorithmic}[1]
\Function{Sigref}{$S, T_1, \dots, T_m$}
  \State $P \gets (S \land \enc(0))[s := s']$, $\mathit{next} \gets 1$
  \State $C_1, \dots, C_c \gets$ the classes of groups that share labels \Comment{$c = 1$ without split signatures}
  \State $j \gets 1$, $\mathit{changed} \gets \mathit{false}$
  \Loop
    \State $n \gets \mathit{next}$
    \State $\sigma \gets \bigvee_{g \in C_j} (\exists s'.\ T_g \land P)[s := s']$
    \State $P \gets \Call{Refine}{\sigma, P}$
    \If{$c = 1$}
      \If{$\mathit{next} = n$}
        \State \Return $P$
      \EndIf
    \Else
      \State $\mathit{changed} \gets \mathit{changed} \lor \mathit{next} \neq n$, $j \gets j + 1$
      \If{$j > c$}
        \If{$\lnot \mathit{changed}$}
          \State \Return $P$ \Comment{a full sweep split nothing}
        \EndIf
        \State $j \gets 1$, $\mathit{changed} \gets \mathit{false}$
      \EndIf
    \EndIf
  \EndLoop
\EndFunction
\end{algorithmic}
```

A group relates only the levels it writes. The existential quantification in
$\sig_j$ is therefore over the next-state bits of the levels that group $g$
writes only: at a level it does not write, the successor keeps the value of the
state, so the unquantified next-state bit already stands for the state's own
value, and the renaming of $s$ to $s'$ puts the whole signature over the
next-state bits.

### Options

| flag of `merc-sym reduce` | effect |
|---|---|
| `--split-signature` | refine with the classes of Definition 6, one class per round, instead of with all groups at once |
| `--extend-relation` | extend every group with $x = x'$ for the levels it does not write, so that every group is over all state bits |
| `--merge-transitions` | merge the (extended) groups into a single relation before refining |
| `--visualize` | serve the initial partition, every signature and every partition to oxidd-vis |

`merc-sym reduce strong-bisim` instead runs
[`refine_bisimulation`](https://mercorg.github.io/merc/merc_symbolic/fn.refine_bisimulation.html),
a relational refinement that checks stability as a formula over pairs of states
and adds one block bit per split; its randomised test is disabled because it
aborts in OxiDD's variable reordering.

## References

| | reference |
|---|---|
| [vDvdP16] | T. van Dijk and J. van de Pol. *Multi-core Symbolic Bisimulation Minimisation.* TACAS 2016, LNCS 9636, pp. 332–348. [DOI](https://doi.org/10.1007/978-3-662-49674-9_19) |
