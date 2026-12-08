```math_preamble
\newcommand{\at}{\mathit{at}}
```
# Options and the naive linearisation

The linearisation of the crate `merc_linearisation` has a number of
optimisations, each a flag of `LineariseOptions`. Every optimisation changes
the form of the result but not its behaviour: with or without it, the linear
processes are strongly bisimilar. `LineariseOptions::naive()` disables them
all, which gives the textbook linearisation from the same phases. This page
lists the optimisations, why each keeps the behaviour, and why it is worth
having. It assumes the phases of [the architecture](../index.md#architecture).

## The naive linearisation

The naive linearisation is the same pipeline with every optimisation
disabled, rather than a separate implementation. This keeps one algorithm to
maintain, and makes every optimisation testable on its own: every example and
every ported test of mCRL2 is linearised both ways, the two must accept and
reject the same specifications, and their state spaces must be strongly
bisimilar. A difference points at the optimisation, since the naive pipeline
follows the book step by step.

The examples of the test suite are compared with a *reduced* naive
linearisation, which keeps the optimisations without which they cannot be
compared. Without inline filters, rewriting and forwarding instances,
`comm` over the nine components of `allow` enumerates every combination of
their summands, and does not finish within ten minutes. Without resetting
parameters, the stale values of `dining3` give 26,213 states instead of 93,
more than the bound of the comparison. Without distributing conditions, the
receivers of `onebit` keep the frame they read in parameters of their own,
which gives more than the 100,000 states of its bound; it has 81,920. Every optimisation is still compared
on its own on the smaller cases.

## Optimisations

| optimisation | phase | when disabled |
|---|---|---|
| remove duplicate equations | 2 | equations equal up to renaming are kept apart |
| minimal fresh parameters | 6 | a fresh equation has every variable in scope as a parameter |
| share fresh equations | 6 | every right operand of $\cdot$ gets its own fresh equation |
| distribute conditions | 6 | a conditional right operand of $\cdot$ becomes one fresh equation |
| forward instances | 6 | an equation $P(d) = Q(e)$ becomes a control state with a copy of the summands of $Q$ |
| memoise GNF | 7 | the GNF of an equation is computed again for every head that instantiates it |
| simplify conditions | 6, 7, 9, 12 | conditions are built as written, and no summand is dropped |
| share parameters | 9 | every equation has parameters of its own |
| reset parameters | 9 | parameters that the next equation does not use keep their value |
| eliminate constant parameters | 9 | parameters that never change stay parameters (`mcrl22lps --no-constelm`) |
| inline filters | 10 | `allow` and `block` are applied after the operator below them |
| alphabet reduction | 10 | only the operator directly below an `allow` or `block` is filtered |
| eliminate sums | 10 | the summation variables that `comm` fixes stay (`mcrl22lps -m`) |
| rewrite conditions | 10, 12 | conditions are not rewritten (`mcrl22lps -o`) |
| remove unused summation variables | 12 | every summation variable stays |

**Remove duplicate equations.** Merged equations have the same bodies up to
the renaming of the processes they call, so the specifications are strongly
bisimilar by the recursive specification principle. Duplicates are common
after inlining and in generated specifications, and every one of them would
otherwise become control states and summands of its own.

**Minimal fresh parameters.** A fresh equation $X(v) = q$ is only
instantiated with the values of $v$ in the context of $q$, and variables that
do not occur in $q$ do not influence its behaviour. Fewer parameters mean
fewer data values to copy and, with sharing, that the same right operand in
different scopes gets one equation.

**Share fresh equations.** Two equal right operands with equal parameters
define the same process, so one equation serves both. This keeps the number
of control states proportional to the number of distinct right operands.

**Memoise GNF.** The GNF of an equation does not depend on where it is
instantiated, since the instantiation substitutes its arguments afterwards,
so computing it once gives the same summands. Without memoisation the GNF of
an equation is computed again for every equation above it in the graph of
head instances: for the chain $P_1 = P_2 + a_1$, …, $P_{n-1} = P_n + a_{n-1}$,
$P_n = a_n$ that is quadratic in $n$, where the memoised computation is
linear in the size of its output.

**Simplify conditions.** The simplifier folds $\mathit{true}$ and
$\mathit{false}$ in conjunctions and negations, without a rewriter, so the
value of every condition is unchanged. A summand whose condition is
$\mathit{false}$ has no transitions, so dropping it keeps the behaviour. It
removes the guards $\at(i) \land \mathit{true}$ that every summand would
otherwise carry, and the summands of branches that cannot be taken.

**Distribute conditions.** In $p \cdot (c \to q \diamond r)$ the condition
$c$ does not change while $p$ runs, since data is not changed by actions and
$p$ binds no variable of $c$, so it equals $c \to p \cdot q + \neg c \to p
\cdot r$, and $p \cdot (c \to q)$ equals $c \to p \cdot q + \neg c \to p
\cdot \delta$. Phase 6 applies this recursively, as `mcrl22lps` does. The
branches are then right operands of their own, and those that are process
instances need no fresh equation. Otherwise the conditional is one fresh
equation, a control state with its own copy of the summands of $q$ and $r$,
and the values that $p$ reads stay parameters of the linear process until
the next step. In mCRL2's `onebit` the receiver
$\sum_{f,b_1,b_2} r_4(\mathit{frame}(f,b_1,b_2)) \cdot (c \to S(\ldots)
\diamond S(\ldots))$ gives 34 summands and 26 parameters without it, and 16
and 18 with it, as `mcrl22lps -n` gives.

**Forward instances.** An instance $P(g)$ of an equation $P(d) = Q(e)$
behaves as $Q(e[d := g])$, by the equation of $P$. Phase 6 replaces every
instance in a tail by the instance it forwards to, following chains of such
equations, and so does the start of a component. A component that is a
process instance $P(e)$ then starts in the control state of $P$ with the
values $e$, and an equation such as `S = RM(bit0)` in mCRL2's `par` is not
reached. A cycle of such equations is not guarded, and is left to Phase 7 to
report. The instances at the heads of summands are not replaced, so
guardedness does not change. Otherwise $P$ is a control state of its own,
with a copy of the summands of $Q$ instantiated at $e$, and so is the initial
equation of every component. In a parallel composition these copies multiply: every pair of
summands of two components becomes a summand, and with a copy in each of
the nine components of mCRL2's `allow` example the linear process has almost
eight times as many summands: 161,622 instead of 20,878.

**Share parameters.** Two equations never run at the same time, since the
control state is always that of one of them, and a step to an equation
assigns all its parameters, so they can store parameters of the same sort in
one parameter of the linear process: the one with the same name if there is
one, and otherwise any of that sort that the equation does not use yet. The
linear process then has about as many parameters as the largest equation,
rather than their total. In the same way, the equation of a sequence
$Q_1(g_1) \cdots Q_n(g_n)$ has one parameter for every class of equal
arguments, so a value that the tail passes to several processes, such as the
$p$ of a philosopher in mCRL2's `dining3`, stays in one parameter. A value
that is passed on unchanged then stays in the same parameter, which constant
elimination can see: `dining3` has 9 parameters and 639 summands, as
`mcrl22lps -n` gives, and had 27 and 3,215 when parameters were only shared
by name.

**Reset parameters.** A parameter that the next equation does not use is not
read before it is assigned again, so its value does not influence the
behaviour. Setting it to a fixed value identifies states that differ only in
such stale values, which can make the state space much smaller. The fixed
value is the initial value of the parameter when that is closed, so that a
parameter that is constant stays constant, and otherwise a representative of
its sort. In
$P(n{:}\mathbb{N}) = n < 2 \to a \cdot P(n + 1) + c \cdot Q$, $Q = d \cdot
P(0)$ with initial state $P(0)$, the equation $Q$ is reached with $n = 0$,
$1$ and $2$: without reset these are three states, with reset one.

**Eliminate constant parameters.** A parameter that has the same value in
every reachable state can be replaced by that value without changing any
transition. The constants are found as a greatest fixpoint: a parameter is a
candidate when its initial value is closed, and stays one when every summand
whose condition is not false, once the candidates are replaced, leaves it
unchanged or assigns it its initial value. Values are compared after
rewriting, so a parameter may be kept although it is constant, but is never
removed when it is not. The elimination runs on the linear process of every
component, before Phase 10, which is where it pays off: in mCRL2's `allow`
example, `P(0) || … || P(5)` gives `comm` conditions such as $0 = n + 1$,
which only become false once $n$ is replaced by its value. With it the linear
process has 28 summands, as `mcrl22lps -n` gives; without it 20,878, as
`mcrl22lps -n --no-constelm` gives.

**Inline filters.** A filter keeps or removes a summand by the names of
its multi-action alone, so removing a summand before it is built or after
gives the same summands. The number of pairs that a parallel composition
builds is the product of the numbers of summands of its operands, and most
of them are removed by the `allow` above it in a typical specification, so
not building them saves time and memory.

**Rewrite conditions.** A rewriter for the data specification rewrites
every condition to a term with the same value, so the summands keep their
transitions, and a summand whose condition rewrites to $\mathit{false}$ has
none. The rewriter is given to the `Lineariser` by the caller, which chooses
the rewrite engine and builds it once; disabling the option leaves it
unused, as the option `-o` of `mcrl22lps` does. Rewriting is what lets
$\parallel$ and $\Gamma_C$ drop the pairs and communications whose
arguments can never be equal, which otherwise remain as summands that
`lps2lts` has to evaluate in every state.

**Alphabet reduction.** An `allow` or `block` is passed down as the set of
multi-actions that can still become an allowed one above, and every operator
below leaves out the summands outside its set while it builds them. Below
$\tau_I$ the set is not passed on, since any number of hidden actions may
disappear, and below $\Gamma_C$ a `block` is not passed on, since a blocked
name may communicate into one that is not blocked. A set is passed on only
while it has at most 10,000 multisets. Every step is an instance of one of
the alphabet laws below, for $V$ a set of multisets of names, $H$ a set of
names, and $\Downarrow V$ the multisets contained in one of $V$.

<a id="thm-alphabet-laws"></a>**Theorem 1 (alphabet laws).** Modulo strong
bisimilarity, for well-formed $C$:

- (VL2) $\nabla_V(x \parallel y) = \nabla_V(x \parallel \nabla_{V'}(y))$ if
  $\Downarrow V \subseteq V'$, and (DL2)
  $\partial_H(x \parallel y) = \partial_H(x) \parallel \partial_H(y)$;
- (VC1) $\nabla_V(\Gamma_C(x)) = \nabla_V(\Gamma_C(\nabla_{V'}(x)))$ if $V'$
  allows every multi-action $\omega$ for which $V$ allows $\gamma_C(\omega)$;
- (VR) $\nabla_V(\rho_R(x)) = \rho_R(\nabla_{V'}(x))$ for
  $V' = \{m \mid R(m) \in V\}$, and (DR)
  $\partial_H(\rho_R(x)) = \rho_R(\partial_{H'}(x))$ for
  $H' = \{a \mid R(a) \in H\}$.

These are laws of [GM14, Table 5.8], with the side conditions that FSAlib
corrects. Proved in Lean in [FSAlib](../theory/normal-forms.md#ref-fsalib)
as `vl2`, `dl2`, `vc1`, `vr` and `dr` for semantic processes, which lift to
process expressions with data since the filters only depend on the names of
the multi-actions.

The set below an operand of $\parallel$ is $\Downarrow V$ by VL2, and the
reduction keeps the outer filter. Below $\Gamma_C$ a result of a
communication may come from its left-hand side or be an action of its own,
which gives the set $V'$ of VC1. Below $\rho_R$ the set is the preimage of
VR, of the set that the operator above passes down. For $\Downarrow V$ that
preimage contains every $m$ with $R(m)$ contained in a multiset of $V$, so a
name of that multiset need not have a preimage in $m$.

**Example 1.** In $\nabla_{\{a|b\}}(\rho_{\{a \to b\}}(a) \parallel a)$ the
left operand of $\parallel$ gets $\Downarrow \{a|b\}$, and the action $a$
below $\rho_{\{a \to b\}}$ is kept: it becomes the $b$ of $b|a$, whose $a$
comes from the other operand. The preimage of the multiset $a|b$ alone is
empty, since no name is renamed to $a$, which is why the reduction takes the
preimage of $\Downarrow \{a|b\}$ rather than the downward closure of the
preimage of $\{a|b\}$.

The reduction matters for a parallel composition of many components below
`comm` and `allow`. Without it, only the outermost operator is filtered, and
every $\parallel$ below builds every combination of the summands of its
operands. On mCRL2's `commprot` example it takes the linearisation from
425 seconds to one. On `leader`, which has ten components, the linearisation
did not finish within a minute without it. The set $\Downarrow V$ is
represented by the multisets of $V$ and checked by containment, because
enumerating its elements would be exponential in the size of a multi-action.

**Eliminate sums.** A communication of $a(d)$ and $b(e)$ has the condition
$d = e$, and for summation variables $d$ and $e$ the sum
$\sum_{d,e} (d = e \wedge c) \to \alpha \cdot X(g)$ equals
$\sum_{d} c[e := d] \to \alpha[e := d] \cdot X(g[e := d])$, since $d$ is the only value of $e$
for which the condition holds. After every `comm`, the one-point rule of
[Data enumeration](../../../rewriting/data/enumeration.md#the-one-point-rule)
finds these conjuncts in the condition, which is in normal form, and the
values are substituted into the action and the next state without rewriting
them, as the `sumelm` of `mcrl22lps` does. The operators above then combine
fewer summation variables, and an explorer enumerates fewer. It needs
rewriting, which gives the conditions in normal form.

**Remove unused summation variables.** A summation variable that does not
occur in its summand only multiplies a summand by the values of its sort, all
with the same transition. Removing it keeps the transitions, and avoids
enumerating a sort that may be infinite or have no constructors.

## Other options

`max_regular` bounds the number of fresh equations of
[regularisation](normal-forms.md#phase-8-regularisation) before a process is
reported as not regular. `keep_deadlock_summand` adds the summand
$\mathit{true} \to \delta$ that `mcrl22lps` adds. `control_state` selects the
encoding of the control state, of which there is one so far.

## References

- [GM14] J.F. Groote and M.R. Mousavi. *Modeling and Analysis of Communicating
  Systems*. MIT Press, 2014.
  [doi:10.7551/mitpress/9946.001.0001](https://doi.org/10.7551/mitpress/9946.001.0001)
