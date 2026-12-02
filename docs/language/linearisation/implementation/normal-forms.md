```math_preamble
\usepackage[paperwidth=60cm,paperheight=60cm,margin=5mm]{geometry}
\usepackage{algpseudocode}
\algrenewcommand{\algorithmiccomment}[1]{$\triangleright$ #1}
```
# Normal forms (implementation)

Phases 6 to 8 of the [linearisation](../index.md#architecture) compute the
normal forms of [Normal forms](../theory/normal-forms.md) for one sequential
component, in the crate `merc_linearisation`. Their input is the hygienic
table of [Preprocessing, Phase 5](preprocessing.md#phase-5-hygiene).

## Phase 6: pre-Greibach normal form

Every body is normalised by structural recursion into a list of summands
$\sum_e c \to h \cdot t$, applying the laws of [Normal forms,
Thm. 1](../theory/normal-forms.md#thm-pre-gnf) from the inside out:

| term | summands |
|---|---|
| $\alpha$ | $\mathit{true} \to \alpha$ |
| $P(g)$ | $\mathit{true} \to P(g)$ |
| $\delta$ | none |
| $p + q$ | those of $p$, followed by those of $q$ |
| $c \to p$ | those of $p$, with $c$ conjoined to their conditions |
| $c \to p \diamond q$ | those of $c \to p$, followed by those of $\neg c \to q$ |
| $\sum_{d:D} p$ | those of $p$, with $d$ prepended to their summation variables |
| $p \cdot q$ | those of $p$, with $X(v)$ appended to their tails |
| $p \cdot q$, $q$ conditional | those of $p \cdot q_i$ with $c_i$ conjoined, for every branch $q_i$ of $q$ under $c_i$ |

In the last row $X(v)$ is $q$ itself when $q$ is a process instance, and
otherwise an instance of a fresh equation $X(v{:}V) = q$. Its parameters $v$
are the variables in scope that occur free in $q$, in the order of the scope,
as FSAlib's `toPreGNF'`. The book takes all variables in scope, as FSAlib's
`toPreGNF`, and FSAlib proves the two equivalent. Equal pairs of a right
operand and its parameters share one fresh equation. A summand whose
condition is false is kept, as in FSAlib, so that the head instances, and
with them guardedness, do not depend on how far conditions are simplified.
Phase 7 drops it.

The second row of $p \cdot q$ applies when $q$ is $c \to q_1 \diamond q_2$
or $c \to q_1$ and conditions are distributed. The branches of $q$ are found
recursively: those of $q_1$ under $c$, and those of $q_2$, or $\delta$ for
$c \to q_1$, under $\neg c$. This is sound since $c$ does not change while $p$
runs (see [Options](options.md#optimisations)).

Afterwards every instance $P(g)$ in a tail whose equation is $P(d) = Q(e)$,
with the single summand $\mathit{true} \to Q(e)$, is replaced by
$Q(e[d := g])$, following such equations until one that is not of this form,
or until a cycle, which is not guarded and is kept for Phase 7 to report. The
start of the component is forwarded in the same way.

**Post.** Every equation is in pre-GNF. The fresh equations are normalised
in turn.

## Phase 7: Greibach normal form

The GNF of an equation replaces every summand whose head is an instance by
the composition of [Normal forms, Thm. 2](../theory/normal-forms.md#thm-gnf)
with the summands of the GNF of the instantiated equation. The GNF of every
equation is computed once, by a depth-first search over the graph of head
instances, which also detects that the specification is not guarded.

```math algorithm
\begin{algorithmic}[1]
\Function{Gnf}{$P$}
  \If{$P$ is done} \Return its summands \EndIf
  \If{$P$ is in progress} \textbf{fail} unguarded, with the cycle on the stack from $P$ \EndIf
  \State mark $P$ in progress and push it
  \State $S \gets [\,]$
  \For{every summand $\sum_e c \to h \cdot t$ of $P$}
    \If{$h$ is a multi-action}
      \State append the summand to $S$, unless $c$ is false
    \Else \Comment{$h = Q(g)$}
      \For{every summand $\sum_{e'} c' \to \alpha \cdot t'$ in \Call{Gnf}{$Q$}}
        \State rename the variables $e'$ that occur in $P$'s scope or free in the summand apart
        \State append $\sum_{e, e'} c \land c'[d_Q := g] \to \alpha[d_Q := g] \cdot t'[d_Q := g] \cdot t$ to $S$, unless its condition is false
      \EndFor
    \EndIf
  \EndFor
  \State pop $P$, mark it done with $S$, and \Return $S$
\EndFunction
\end{algorithmic}
```

The renaming is needed although the table is hygienic: the fresh equations of
Phase 6 have parameters named after summation variables of their context,
so a summation variable of $Q$ may share its name with a variable in the
scope of $P$. FSAlib's `composeSummand` renames every summation variable of
the inner summand to a fresh name that avoids the variables in scope and
those free in the outer summand (`renameSumVars`). The implementation renames
only those that clash with one of these variables, which avoids the same
captures.

**Post.** Every equation is in GNF, or the result is the error that names a
cycle of unguarded instances. The cycles are those of FSAlib's
`PreGNF.Spec.HeadCall`, also through summands whose condition is false, so a
specification is accepted exactly when it is `PreGNF.Spec.Guarded`, which
FSAlib derives from the guardedness of the input, `ProcSpec.Guarded`.
Guardedness is syntactic, as in the book and `mcrl22lps`:
$P = (\mathit{false} \to P) + a \cdot P$ is not guarded.

## Phase 8: regularisation

The equations that are reachable from a start $X(e)$ are visited in
breadth-first order. The start is the initial equation of the component,
forwarded by Phase 6: when the component is a process instance $P(e)$, it is
the equation of $P$ with the values $e$, the initial equation is not reached,
and the linear process starts in the control state of $P$, as in
`mcrl22lps`. A tail of length one stays, the empty tail is
termination, and a longer tail is replaced by an instance of the equation of
its sequence of processes:

```math algorithm
\begin{algorithmic}[1]
\Function{Sequence}{$Q_1 \ldots Q_n$, $\sim$}
  \If{an equation $X$ exists for $Q_1 \ldots Q_n$ and $\sim$} \Return $X$ \EndIf
  \If{the bound on fresh equations is reached} \textbf{fail} not regular \EndIf
  \State $d_i \gets$ copies of the parameters of $Q_i$, for $1 \le i \le n$, one fresh copy for every class of $\sim$
  \State $X(d_1, \ldots, d_n) \gets$ the summands $\sum_e c \to \alpha \cdot t \cdot Q_2(d_2) \cdots Q_n(d_n)$ for every summand $\sum_e c \to \alpha \cdot t$ of $Q_1(d_1)$
  \State \Return $X$
\EndFunction
\end{algorithmic}
```

A tail $Q_1(g_1) \cdots Q_n(g_n)$ becomes $X$ applied to one argument of
every class of $\sim$, the equivalence of the positions of $g_1, \ldots, g_n$
whose arguments are syntactically equal. Positions in one class get the same
copy, which is sound since their arguments are equal at this tail, and a tail
of the same processes with other equal arguments gets another equation.
Without parameter sharing every position is a class of its own. The summands
of $X$ are already in GNF, since those of $Q_1$ are, and their tails are
regularised when $X$ is visited. The fresh copies are named after the
process they belong to.

**Post.** Every equation is regular, the equations are numbered in the order
in which they were reached, and the first is that of the start, whose values
are the initial values of its parameters.

## Design decisions

- **Fresh parameters.** The free variables of a right operand, rather than
  all variables in scope, keep the fresh equations small and let equal right
  operands in different scopes share an equation. Leaving out the global
  variables keeps them global in the result.
- **Memoisation.** Computing the GNF of every equation once makes Phase 7
  linear in the size of its output; the book's procedure substitutes an
  equation again for every head that instantiates it.
- **`regular2` over `regular`.** mCRL2's default method `regular` creates an
  equation for every sequence of process *instances*, keeping arguments that
  are not variables in the equation. It needs fewer parameters, but it does
  not terminate on `proc P(n: Nat) = a . P(n + 1) + b; init P(0);` at mCRL2
  commit `730e4f7168`, where `regular2` gives a linear process at once.
  `regular2` creates one equation for every sequence of *processes*, so the
  number of fresh equations does not depend on the data. The test suite
  therefore compares with `mcrl22lps --lin-method=regular2`.
