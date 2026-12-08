# Normal forms

The linearisation of a sequential component goes through three normal forms
of its equations, each closer to a linear process than the last. This page
defines them and states why each transformation preserves strong
bisimilarity. It assumes the sequential terms and guardedness of [Processes
and linear processes, Defs. 2 and 4](processes.md#def-sequential-term). The
algorithms that compute the normal forms are on [Normal forms
(implementation)](../implementation/normal-forms.md).

## Definitions

A *tail* is a sequence $t = Q_1(g_1) \cdot \cdots \cdot Q_n(g_n)$ of process
instances, $n \ge 0$, where $n = 0$ stands for successful termination; we
write $h \cdot t$ for $h$ when $n = 0$.

<a id="def-pre-gnf"></a>**Definition 1 (pre-Greibach normal form).** An
equation is in *pre-Greibach normal form* (pre-GNF) if its body is a sum,
possibly empty, of summands

```math
\[
\textstyle\sum_{e:E} c \to h \cdot t
\]
```

where the *head* $h$ is a multi-action or a process instance, and $t$ is a
tail. An empty sum is $\delta$.

<a id="def-gnf"></a>**Definition 2 (Greibach normal form).** An equation is
in *Greibach normal form* (GNF) if it is in pre-GNF and the head of every
summand is a multi-action.

<a id="def-regular"></a>**Definition 3 (regular form).** An equation is
*regular* if it is in GNF and every tail has length at most one.

A regular specification whose equations are reachable from one initial
equation is an LPS up to the encoding of its equations in a control state,
which is the subject of [The linear
process](../implementation/linear-process.md).

## Transformations

<a id="thm-pre-gnf"></a>**Theorem 1 (pre-GNF).** Every equation with a
sequential body has a pre-GNF, with fresh equations, such that the
specifications are strongly bisimilar. The pre-GNF is obtained by the laws

```math
\[
\begin{aligned}
c \to (p + q) &= c \to p + c \to q &
c \to p \diamond q &= c \to p + \neg c \to q \\
c \to \textstyle\sum_{d:D} p &= \textstyle\sum_{d:D} c \to p &
(\textstyle\sum_{d:D} p) \cdot q &= \textstyle\sum_{d:D} p \cdot q \\
(p + q) \cdot r &= p \cdot r + q \cdot r &
c \to (c' \to p) &= (c \land c') \to p
\end{aligned}
\]
```

which hold when $d$ does not occur free in $c$ and $q$, and by replacing a
right operand $q$ of $\cdot$ that is not a process instance by $X(v)$ for a
fresh equation $X(v{:}V) = q$, where $v$ contains the free variables of $q$.
The summands $c \to \delta \cdot t = c \to \delta$ are dropped, since
$\delta$ is the unit of $+$.

Proved on paper: the laws are axioms or derived laws of the book, and the
fresh equation is justified by the recursive specification principle.
Formalised in Lean in [FSAlib](#ref-fsalib) as `toPreGNFWith_bisimilar`, for
both choices of the parameters of a fresh equation: every variable in scope,
as in the book, and only those free in $q$ (`toPreGNF_bisimilar_toPreGNF'`).
Its precondition `ProcSpec.Hygienic` is the side condition on $d$, which
hygiene (Phase 5) establishes by renaming bound variables apart.

<a id="thm-gnf"></a>**Theorem 2 (GNF).** A guarded specification in pre-GNF
has a GNF such that the specifications are strongly bisimilar. A summand
$\sum_{e} c \to P(g) \cdot t$ is replaced by the summands

```math
\[
\textstyle\sum_{e, e'} c \land c'[d := g] \to \alpha[d := g] \cdot t'[d := g] \cdot t
\]
```

for every summand $\sum_{e'} c' \to \alpha \cdot t'$ of the GNF of $P(d{:}D)$,
with $e'$ renamed apart from the variables free in $c$, $g$ and $t$. A
specification that is not guarded has no GNF in this sense, and is rejected.

Proved on paper: substitution of an equation into its instance, and
distributivity of $\cdot$ and $\sum$ over $+$ [Use02]. Formalised in
[FSAlib](#ref-fsalib) as `toGNF_bisimilar`, and composed with pre-GNF as
`toGNF_toPreGNF_bisimilar`. The expansion terminates because the graph of
unguarded instances has no cycle ([Processes and linear processes,
Def. 4](processes.md#def-guarded)); FSAlib's `toGNF` is defined by
well-founded recursion on that graph.

<a id="thm-regular"></a>**Theorem 3 (regularisation).** Let a specification
in GNF be such that finitely many sequences of processes occur as tails of
summands reachable from the initial equation. Then it has a regular form such
that the specifications are strongly bisimilar: a tail $Q_1(g_1) \cdot \cdots
\cdot Q_n(g_n)$ with $n \ge 2$ is replaced by $X(g_1, \ldots, g_n)$ for the
fresh equation

```math
\[
X(d_1{:}D_1, \ldots, d_n{:}D_n) = Q_1(d_1) \cdot Q_2(d_2) \cdot \cdots \cdot Q_n(d_n)
\]
```

where $d_i$ are fresh copies of the parameters of $Q_i$. The body of $X$ is
brought into GNF by expanding $Q_1(d_1)$, which gives tails that end in
$Q_2(d_2) \cdot \cdots \cdot Q_n(d_n)$, and those are regularised in turn.

Proved on paper [GPU01]; this is mCRL2's method `regular2`, in which the
arguments of the instances become data, so that one equation is introduced
for every sequence of *processes* rather than of instances. Not formalised in
Lean: [FSAlib](#ref-fsalib) linearises with a stack instead (`toStackLPS`,
the book's Ex. 10.2.7), which also covers the processes of Example 1.

**Example 1.** $P = a \cdot P \cdot b$ is guarded but not regular: its
tails $P \cdot b$, $P \cdot b \cdot b$, … are infinitely many sequences.
Such a process has a linear form only with a stack, which the linearisation
does not construct; it reports the process as not regular once a bound on
the number of fresh equations is reached.

## References

- <a id="ref-fsalib"></a>[FSAlib] A formalisation in Lean 4 of [GM14], at
  commit `6d3bad7`: `FSAlib/Languages/MCRL2/Linear` (pre-GNF, GNF, the stack
  encoding, the parallel composition of linear processes and delta
  elimination), `FSAlib/Languages/MCRL2/Process/Communication.lean` and the
  alphabet laws of [GM14, Table 5.8] in
  `FSAlib/Languages/MCRL2/Axioms/Alphabet.lean`.

- [GPU01] J.F. Groote, A. Ponse and Y.S. Usenko. Linearization in parallel
  pCRL. *Journal of Logic and Algebraic Programming* 48(1–2), 2001.
  [doi:10.1016/S1567-8326(01)00010-8](https://doi.org/10.1016/S1567-8326(01)00010-8)
- [Use02] Y.S. Usenko. *Linearization in μCRL*. PhD thesis, Eindhoven
  University of Technology, 2002.
