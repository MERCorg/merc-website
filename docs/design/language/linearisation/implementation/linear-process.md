```math_preamble
\usepackage[paperwidth=60cm,paperheight=60cm,margin=5mm]{geometry}
\usepackage{algpseudocode}
\algrenewcommand{\algorithmiccomment}[1]{$\triangleright$ #1}
\newcommand{\Terminate}{\mathit{Terminate}}
\newcommand{\at}{\mathit{at}}
```
# The linear process

Phases 9 to 12 of the [linearisation](../index.md#architecture) turn the
regular equations of every component into one linear process, apply the
operators above the components, and build the linear process specification,
in the crate `merc_linearisation`. This page assumes the regular form of
[Normal forms, Def. 3](../theory/normal-forms.md#def-regular) and the linear
processes of [Processes and linear processes, Def. 5](../theory/processes.md#def-lps).

## Phase 9: assembly

Let $X_0, \ldots, X_{k-1}$ be the regular equations of a component, with
$X_0$ initial, and $X_i(d_i{:}D_i)$ their parameters.

**Control state.** The equation the process is in is held in *control
parameters*, with a condition $\at(i)$ that holds in exactly the states of
$X_i$ and values $\mathit{goto}(i)$ that make $\at(i)$ hold. The only
encoding so far is a counter $s{:}\mathit{Pos}$ with $\at(i) = (s \approx
i + 1)$, named after the process of the component, `s_P`.

**Parameters.** The parameters of the linear process are the control
parameters followed by the parameters of the equations. A parameter of $X_i$
is stored in an existing parameter with the same name and sort, when no
other parameter of $X_i$ is stored there; otherwise it gets a fresh one,
named after $X_i$. Equations that never run at the same time thus share
parameters.

**Summands.** A summand $\sum_e c \to \alpha \cdot X_j(g)$ of $X_i$ becomes

```math
\[
\textstyle\sum_{e} \at(i) \land c \to \alpha \cdot P(\mathit{goto}(j),\; d_j := g,\; d := r)
\]
```

where $d$ are the parameters that $X_j$ does not use and $r$ are fixed
values: the initial value of a parameter when that is closed, and otherwise a
*representative* value of its sort. The summation variables $e$ are
renamed apart from the parameters.

**Termination.** A summand $\sum_e c \to \alpha$ after which the process
terminates moves to an extra control state $k$, which has the single summand
$\at(k) \to \Terminate \cdot P(\mathit{goto}(k + 1))$, and state $k+1$ has no
summands. This realises the termination encoding of [Processes and linear
processes, Def. 6](../theory/processes.md#def-termination-encoding), and is
what `mcrl22lps` does at mCRL2 commit `730e4f7168`, also for a process
without parallel composition.

**Initial state.** The initial state is $\mathit{goto}(0)$ with the
parameters of the first equation at their initial values from Phase 8, and
every other parameter at its representative value. A sort without a representative value,
such as a sort without constructors, gets a fresh global variable `dc_n`
instead, which stands for an arbitrary value.

**Constant parameters.** With the option *eliminate constant parameters*,
every parameter that keeps its initial value in every reachable state is then
replaced by that value and removed, see
[Options](options.md#optimisations). This happens per component, so that
Phase 10 combines summands whose conditions mention the values of the
components rather than their parameters.

**Post.** The initial state and every next state give a value to every
parameter; the summation variables of a summand are distinct and differ from
the parameters; every multi-action is sorted, by names, then sorts, then
arguments, so that equal multi-actions are equal terms and the output is
deterministic.

## Phase 10: operators

The parallel term of [Preprocessing, Phase 4](preprocessing.md#phase-4-classification)
is evaluated bottom-up: a component is replaced by its linear process, and an
operator is applied to the linear processes of its operands. The unary
operators are a map or a filter on the summands, which is sound because they
act on the multi-action of a summand only, and a linear process does exactly
one multi-action per transition.

| operator | effect on a summand with multi-action $\alpha$ |
|---|---|
| $\tau_I$ | the actions with a name in $I$ are removed from $\alpha$ |
| $\rho_R$ | every name $a$ in $\alpha$ is replaced by $R(a)$, and $\alpha$ is sorted again |
| $\nabla_V$ | kept iff $\alpha = \tau$, $\alpha = \Terminate$, or the multiset of names of $\alpha$ is in $V$ |
| $\partial_B$ | kept iff no name of $\alpha$ is in $B$ |

$\Terminate$ passes every operator unchanged: the type checker rejects it in
the sets of $\tau_I$, $\partial_B$ and $\rho_R$, since it cannot be declared,
and $\nabla_V$ always keeps it. This is the termination encoding of
`mcrl22lps`, in which successful termination is not an action of the
specification and so cannot be hidden, blocked or disallowed.

**Parallel composition.** For linear processes $P(d{:}D)$ and $Q(f{:}F)$,
$P \parallel Q$ has the parameters $d$ followed by $f$, and three kinds of
summands:

- every summand $\sum_e c \to \alpha \cdot P(g)$ of $P$, as $\sum_e c \to
  \alpha \cdot (P \parallel Q)(g, f)$: $P$ steps and $Q$ does not;
- symmetrically, every summand of $Q$;
- for every pair of a summand $\sum_e c \to \alpha \cdot P(g)$ of $P$ and
  $\sum_{e'} c' \to \beta \cdot Q(g')$ of $Q$, the summand $\sum_{e, e'} c
  \land c' \to \alpha \mid \beta \cdot (P \parallel Q)(g, g')$: both step at
  once, with the multiset union of their multi-actions.

Before this, the parameters and summation variables of $P$ that have the
name of a free variable of $Q$ are renamed to fresh ones, and then those of
$Q$ that have the name of any variable that occurs in $P$, bound or free, so
that the conditions and next states of both sides keep their meaning when
they are combined. The second renaming happens for every composition of a
process with itself, as in $P(0) \parallel P(1)$. Afterwards no variable
that one side binds occurs in the other, which is FSAlib's
`LPE.ParCompatible`, the precondition of its proof `parPlain_tickBisimilar`
of these three kinds of summands.

A summand with the multi-action $\Terminate$ does not take part in the first
two kinds, and pairs only with another $\Terminate$ summand, which gives
$\Terminate$. So the composition terminates exactly when both operands
terminate together, as Def. 6 of
[Processes and linear processes](../theory/processes.md#def-termination-encoding)
requires.

**Communication.** $\Gamma_C$ maps a summand $\sum_e c \to \alpha \cdot
P(g)$ to one summand for every way in which the communications of $C$ apply
to $\alpha$, since the arguments of $\alpha$ are open terms whose equality
depends on the state. A way is a choice of disjoint groups of positions of
$\alpha$, each with the names of the left-hand side of a communication, and
it gives the summand

```math
\[
\textstyle\sum_e c \land \mathit{eq} \land \lnot\mathit{more} \to \beta \cdot P(g)
\]
```

where $\beta$ has the result of each group and the actions in no group,
$\mathit{eq}$ says that the arguments within each group are equal, and
$\mathit{more}$ says that a communication applies to the actions in no
group. The conditions of different ways may overlap, but where they do, the
ways give the same multi-action, because a communication is applied as often
as possible; so the result has the transitions of $\Gamma_C$ applied to the
summand. This assumes that no name occurs in two left-hand sides of $C$ and
that no result occurs in the left-hand side of another communication, so
that results do not communicate again. Type checking guarantees both. This
is FSAlib's `Comm.Independent`, except that a result may occur in its own
left-hand side, as in $a \mid a \to a$, which `mcrl22lps` accepts.

```math algorithm
\begin{algorithmic}[1]
\Function{Choose}{$R$, $\beta$, $A$, $\phi$}
  \Comment{$R$: positions left, $\beta$: results so far, $A$: positions in no group}
  \If{$R = []$}
    \For{every group $G \subseteq A$ with the names of a left-hand side}
      \State $\phi \gets \phi \land \lnot \mathit{eq}(G)$
    \EndFor
    \State \textbf{yield} $(\beta \mid \alpha_A, \phi)$
  \Else
    \State $i, R' \gets$ the first position of $R$, and the rest
    \State \Call{Choose}{$R'$, $\beta$, $A \cup \{i\}$, $\phi$} \Comment{$\alpha_i$ communicates with none}
    \For{every $a_1 \mid \cdots \mid a_n \to b$ in $C$ with $a_k$ the name of $\alpha_i$}
      \For{every $G \subseteq R'$ with the names $a_1, \ldots, a_n$ without $a_k$}
        \State \Call{Choose}{$R' \setminus G$, $\beta \mid b(e_i)$, $A$, $\phi \land \mathit{eq}(\{i\} \cup G)$}
      \EndFor
    \EndFor
  \EndIf
\EndFunction
\end{algorithmic}
```

Here $e_i$ are the arguments of $\alpha_i$, and $\mathit{eq}(G)$ is the
conjunction of the equalities between the arguments of the actions at $G$,
which is false when their sorts differ. A group starts at its first
position, so every way is chosen once; equal actions at different positions
can still give the same result twice, which is removed.

**Rewriting.** The condition of a pair of $\parallel$, and every
condition that $\Gamma_C$ builds while it chooses groups, is rewritten at
once, and a choice whose condition is false is not extended. This decides
the equality of arguments such as $n + 1 = n + 2$ or $0 = n + 1$ for $n{:}\mathbb{N}$;
a condition over the parameters of different components, such as $n_1 =
n_2$, stays open, since the linearisation does not know which values the
parameters take.

**Filters above an operator.** An `allow` or `block` directly above
$\parallel$ or $\Gamma_C$ is applied while that operator builds its
summands: a pair whose multi-action the filter removes is not built, and
$\Gamma_C$ does not choose an action for $\beta$ whose name the filter
removes from every multi-action. This is mCRL2's inline allow. A filter keeps its names sorted, and so are
the names of a multi-action, so a `block` is checked in one walk over both,
as is the containment in a multiset below $\parallel$. An `allow` looks the
multiset of names up in its sorted set. With alphabet
reduction the filter is also passed further down, through $\Gamma_C$,
$\rho_R$ and the operands of $\parallel$, see
[Options](options.md#optimisations).

**Post.** The linear process is well formed, as after Phase 9.

## Phase 11: specification

The linear process specification has the data specification and the action
labels of the input, with $\Terminate$ added when the process can terminate,
and as global variables those of the input and the don't-care variables of
Phase 9. A single summand $\mathit{true} \to \delta$ is added on request,
as `mcrl22lps` adds one. The full data specification is stored, so that the
`.lps` file is self-contained.

## Phase 12: cleanup

The cleanup consists of transformations of linear process specifications in
`merc_lps`, which only change the form of the result, and which `merc-lps`
also applies to any LPS. The condition of every summand is rewritten to
normal form by the rewriter that the caller gives, which decides conditions
such as $0 = 6$ or $n + 1 = n + 2$ that the syntactic simplification cannot.
Summands whose condition is false are removed, and so are summation
variables that occur neither in the condition, nor in the multi-action, nor
in the next state of their summand, and global variables that no longer
occur.

**Post.** No two of the parameters, the global variables, the summation
variables of a summand and the function symbols share a name, and the
specification is well typed.

## Design decisions

- **Explicit termination.** A linear process has no successful termination,
  so termination is encoded as an action. The encoding of `mcrl22lps` is
  used, rather than two Boolean flags per component, so that the state spaces
  of both linearisations can be compared up to strong bisimilarity; the name
  `Terminate` is reserved instead of being silently confused with a declared
  action of that name, as in `mcrl22lps`.
- **Operators after linearisation.** Applying the operators to linear
  processes needs no case for every operator in the normal forms, and lets
  an `allow` above a parallel composition filter the summands while they are
  combined.
- **Communication by groups.** `mcrl22lps` computes $\Gamma_C$ with the
  algorithm of van Weerdenburg, *Calculation of Communication with Open
  Terms*. merc enumerates the groups of the left-hand sides instead, which
  follows the definition of $\Gamma_C$ directly and is simpler to state;
  multi-actions are small, so the enumeration is cheap. The state spaces of
  both are compared in the tests, and the guarded multi-actions with those of
  FSAlib's `commExpr`, for every valuation of their variables over a small
  domain.
- **The condition of no communication.** $\mathit{more}$ is the disjunction
  over the *groups* among the remaining actions, as in FSAlib, where
  `mcrl22lps` takes it over the *pairs* of actions that occur in a group. For
  communications of two actions these coincide. For $a \mid b \mid c \to d$
  on $a(1) \mid b(1) \mid c(2)$, the pair $a(1), b(1)$ makes the toolset's
  condition false, although the group as a whole cannot communicate, so
  `mcrl22lps` (at `730e4f7168`) loses the step $a(1) \mid b(1) \mid c(2)$;
  merc keeps it.
- **A counter as the control state.** `mcrl22lps` uses a parameter of sort
  `Nat`; merc uses `Pos`. The sort does not affect the state space up to
  isomorphism, which is what the tests compare.
