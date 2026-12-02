```math_preamble
\usepackage[paperwidth=60cm,paperheight=60cm,margin=5mm]{geometry}
\usepackage{algpseudocode}
\algrenewcommand{\algorithmiccomment}[1]{$\triangleright$ #1}
```
# Preprocessing

Phases 1 to 5 of the [linearisation](../index.md#architecture) take a
process specification to a set of sequential components whose variables are
named apart. The phases are run by `Lineariser::linearise` in the crate
`merc_linearisation`. This page assumes the process specifications of
[Processes and linear processes, Defs. 1 to 4](../theory/processes.md#def-multi-action).

## Phase 1: reachable equations

The *process table* holds the equations that are reachable from the initial
process through process instances, with the initial process as the first
equation, without parameters, named `init`. The equations are numbered in
breadth-first order from `init`, the successors of an equation in the order
of their first occurrence, which makes every later phase deterministic.

**Post.** Every instance in the table refers to an equation of the table with
as many parameters as the instance has arguments.

## Phase 2: duplicate equations

Equations that are equal up to their name and the names of their parameters
are merged, as mCRL2's `remove_duplicate_equations` does. Two equations that
instantiate each other's duplicates are themselves duplicates, as $P = a
\cdot P$ and $Q = a \cdot Q$, so the merge is a partition refinement rather
than a single comparison of bodies. Let $\mathit{body}_P$ be the body of $P$
with its $i$-th parameter replaced by a positional variable $@p_i$, and let
$t[\pi]$ replace every instance $Q(g)$ in $t$ by $\pi(Q)(g)$.

```math algorithm
\begin{algorithmic}[1]
\State $\pi(P) \gets$ the first equation whose parameter sorts equal those of $P$, for every $P$
\Repeat
  \State $\pi' (P) \gets$ the first $Q$ with $\pi(Q) = \pi(P)$ and $\mathit{body}_Q[\pi] = \mathit{body}_P[\pi]$, for every $P$
  \State $\mathit{stable} \gets (\pi' = \pi)$; $\pi \gets \pi'$
\Until{$\mathit{stable}$}
\State keep the equations $P$ with $\pi(P) = P$, and replace every instance $Q(g)$ by $\pi(Q)(g)$
\end{algorithmic}
```

Every round splits classes and never merges them, so the loop stops after at
most as many rounds as there are equations. The result is the coarsest
partition, finer than the one by parameter sorts, in which equal classes have
equal bodies; merging its classes is sound because their equations have the
same bodies up to the renaming $\pi$ of the processes they call. The first
equation of every class is kept, so `init` stays the first equation.

**Post.** No two equations are equal up to renaming. The specification is
strongly bisimilar to its input.

## Phase 3: fragment check

Time, `<<`, the left merge `||_` and `dist` are rejected with an error that
names the operator and an equation in which it occurs. A synchronisation
$p \mid q$ is accepted only between multi-actions. These are the restrictions
of `mcrl22lps`, except for time and `dist`, which it supports.

## Phase 4: classification

The equations are split into sequential and parallel ones ([Processes and
linear processes, Def. 3](../theory/processes.md#def-process-specification)),
computed as a least fixpoint: an equation becomes parallel when its body is
an operator, or an instance of an equation that is already parallel. Starting
from the body of `init`, the instances of parallel equations are inlined into
a *parallel term* over sequential *components*:

```math algorithm
\begin{algorithmic}[1]
\Function{Term}{$q$, $S$} \Comment{$S$: the parallel equations being inlined}
  \If{$q = q_1 \parallel q_2$}
    \State \Return \Call{Term}{$q_1$, $S$} $\parallel$ \Call{Term}{$q_2$, $S$}
  \ElsIf{$q = \Gamma_C(q')$, $\nabla_V(q')$, $\partial_B(q')$, $\tau_I(q')$ or $\rho_R(q')$}
    \State \Return the same operator over \Call{Term}{$q'$, $S$}
  \ElsIf{$q = P(e)$ with $P(d{:}D) = p$ parallel}
    \If{$P \in S$} \textbf{fail} unguarded, with the cycle of $S$ from $P$ \EndIf
    \State \Return \Call{Term}{$p[d := e]$, $S \cup \{P\}$}
  \ElsIf{$q$ contains an operator or an instance of a parallel equation}
    \State \textbf{fail} parallel operator in a sequential context
  \Else
    \State \Return the component $q$
  \EndIf
\EndFunction
\end{algorithmic}
```

The substitution $p[d := e]$ avoids capture. A sequential equation whose
body contains an operator or an instance of a parallel equation is rejected
in the same way.

**Post.** The components are sequential terms whose instances refer to
sequential equations, and the parallel term contains no sequential operator.
A sequential term is one of FSAlib's `ProcExpr.IsSequential`, where $	au$ and
the synchronisation of multi-actions count as multi-actions.

## Phase 5: hygiene

For every component, the equations reachable from it form a table of their
own, with the component as its initial equation. In that table, every
parameter with the name of a global variable, and every summation variable
that is bound twice or has the name of a parameter or of a global variable,
is renamed to a fresh variable. Variables bound by data binders (`forall`,
`exists`, `lambda`, `whr`) are not renamed: substitution renames them when it
would capture.

The pre-GNF laws move a sum outward over terms in which its variable must not
occur free ([Normal forms, Thm. 1](../theory/normal-forms.md#thm-pre-gnf)),
and Phase 6 gives a fresh equation the free variables of its body as
parameters, leaving out the global variables. Both are only sound when no
bound variable or parameter shares a name with a variable it does not stand
for, which is what hygiene establishes once for the whole table.

**Post.** No parameter has the name of a global variable, and every summation
variable is bound exactly once and has neither the name of a parameter nor
of a global variable.

This implies the precondition of FSAlib's correctness proofs of pre-GNF and
GNF, `ProcSpec.Hygienic` together with `ProcSpec.NoShadowedGlobals`
([Normal forms, Thm. 1](../theory/normal-forms.md#thm-pre-gnf)). It is
stronger in two ways. A summation variable is unique in the whole table
rather than in its body, and it differs from every parameter rather than
from those of its own equation. Both keep the fresh equations of Phase 6,
whose parameters are summation variables, hygienic.
