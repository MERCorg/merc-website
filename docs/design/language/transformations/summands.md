# Summands

This page defines the transformations of `merc_lps` that rewrite, remove or
merge the summands of a linear process, and the variables that they leave
unused. It writes an LPS as in
[Processes and linear processes, Definition 5](../linearisation/theory/processes.md#def-lps):
summands $\sum_{e_j:E_j} c_j(d, e_j) \to \alpha_j(d, e_j) \cdot P(g_j(d, e_j))$
and initial state $\iota$. Every transformation below gives an LPS that is
strongly bisimilar to its input with the identity on the reachable states.
None of these arguments is formalised in Lean.

## Conditions and unused variables

`rewrite_conditions` rewrites the condition of every summand to normal form
and removes the summands whose condition is then $\mathit{false}$, as the
condition part of mCRL2's `lpsrewr`. A rewriter only changes the form of a
condition, and a summand whose condition is $\mathit{false}$ has no
transitions. A condition that the rewriters do not support, such as one with a
lambda, is left as it is.

`simplify` removes the unused variables of an LPS: from every summand the summation
variables that occur free in neither its condition, nor its multi-action, nor
its next state, as part of mCRL2's `lpssumelm`. Such a variable multiplies the
summand by the values of its sort, all with the same transition, and keeping
it would make the explorer enumerate a sort that may be infinite or have no
constructors. This requires the sort to be non-empty: a summand that sums over
an empty sort has no transitions, while the summand without the variable has
them. It also removes the global variables that occur free nowhere in the LPS.
The process parameters are left to [parameter elimination](parameters.md).

The linearisation applies them in its
[cleanup](../linearisation/implementation/linear-process.md#phase-12-cleanup):
it rewrites the conditions when it is given a rewriter, and otherwise only
removes the summands whose condition is the literal $\mathit{false}$, and it
removes the unused variables when that option is set.

## Duplicate summands

`remove_duplicate_summands` removes every summand that is syntactically equal
to an earlier one, and keeps the first. A summand and its copy have the same
transitions, and the explorer would otherwise compute each of them twice.
Summands that are equal only up to a renaming of their summation variables are
kept; on the examples of the corpus every duplicate is syntactically equal.

## Unreachable summands

A parallel composition gives many summands that require each component to be
in a certain control state. Some of these combinations of control states never
occur together, and such a summand is never enabled.

<a id="def-control-parameter"></a>**Definition 1 (control parameter).** For a
set $K$ of parameters, a *constraint* of a summand is a conjunct $p = v$ of
its condition with $p \in K$ and $v$ closed. The *control parameters* are the
largest set $K$ of parameters with closed initial values such that every
summand that assigns a parameter of $K$ a new value assigns a closed one once
its constraints are substituted. A summand that leaves a parameter unchanged
does not count against it.

**Example 1.** In a summand with condition $s = 0$ and next value $s + 1$, the
next value of $s$ is $0 + 1$ once the constraint is substituted. If every
summand that changes $s$ constrains it in this way, $s$ is a control
parameter, as the control state of a component is.

The analysis computes, from the initial state as a least fixpoint, a set
$V_p$ of values for every control parameter $p$ and a set $V_{p,q}$ of pairs
of values for every two control parameters $p, q$. A summand *may apply* if
every constraint $p = v$ has $v \in V_p$ and every two constraints
$p = v, q = w$ have $(v, w) \in V_{p,q}$, whatever its other conjuncts. A
summand that may apply adds the values it assigns to the control parameters,
and their pairs, to these sets.

Every reachable state projects onto values and pairs in these sets, so a
summand that never may apply is never enabled, and
`remove_unreachable_summands` removes it. The analysis is an
over-approximation: its cost is polynomial in the numbers of control
parameters, values and summands, and it does not find a combination of three
or more control values that is unreachable although every two of them occur
together.

Values are compared after rewriting, since a closed value such as `other(1)`
equals `0` only after rewriting, and a constraint is unmet only when the
rewriter shows that the two values differ. A value that the rewriter cannot
compare, such as an application of a mapping without equations, keeps the
summand.

**Precondition.** No summation variable has the name of a process parameter
(see the [section index](index.md)), since a conjunct on a summation variable
does not constrain the state.

On the dining philosophers example with three philosophers, 470 of the 639
summands of the composition are removed. mCRL2 has no such transformation;
its `lpsstategraph` uses the same control parameters to reset the parameters
that are no longer read. The tests compare the analysis with
`remove_unreachable_summands_explicit`, which explores the combinations of
control values from the initial state, as mCRL2's global control flow graph
does. It finds every unreachable combination, but its cost is the product of
the numbers of values of all control parameters, so it is only a reference.

## Clustering

`cluster_summands` merges the summands with the same action labels into one,
as the binary clustering of `mcrl22lps --cluster --binary`. A group of
$n \ge 2$ summands gets $k = \lceil \log_2 n \rceil$ fresh summation variables
of sort $\mathit{Bool}$, the *selectors*. The $i$-th summand of the group is
the valuation of the selectors that encodes $i$ in binary. Its action
arguments and next values become the leaves of complete `if` trees over the
selectors, and its condition a leaf of a tree of the form
$(s \wedge c_1) \vee (\neg s \wedge c_2)$, which rewrites to
$\mathit{false}$ as soon as a selector rules a branch out. The leaves beyond
$n$ have the condition $\mathit{false}$, so every transition comes from
exactly one valuation. The $j$-th summation variable of a sort $S$ of every
summand of the group becomes one shared variable. Where a merged summand does
not use a shared variable, its condition fixes it to one value, by $\neg x$
for a Boolean and by $x = r$ for a closed value $r$ of its sort otherwise, so
that the variable does not repeat its transitions. A variable of a sort
without a closed value stays free, which only repeats transitions. Every state
has the same transitions as before.

Timed summands, and summands with an expression that the rewriters do not
support, are not merged, since sharing their summation variables would need a
capture-avoiding substitution.

**Precondition.** No summation variable has the name of a process parameter.

Fewer summands do not make exploration faster: the explorer enumerates the
summation variables of all merged summands together. On the onebit example,
both `lps2lts` and the symbolic explorer of merc are more than ten times slower
after clustering. By default, the linearisation applies the same merge to the
operands of every `||` before composing them, where it pays off: `||` then combines the
clusters instead of every pair of summands.
