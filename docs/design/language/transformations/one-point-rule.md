# The one-point rule

This page defines the transformation that eliminates the summation variables
of a summand whose value its condition fixes, by the one-point rule of
[Data enumeration](../../rewriting/data/enumeration.md#the-one-point-rule).
It is `one_point_rule_rewrite` of `merc_lps`, the fifth step of the
preprocessing before exploration (see the [section index](index.md)). It
assumes [Processes and linear processes](../linearisation/theory/processes.md)
and the one-point rule itself, which is not repeated here.

## Definition

A summation variable that a conjunct of the condition fixes takes a single
value in every transition of its summand, so the explorer gains nothing from
enumerating it.

<a id="def-one-point-elimination"></a>**Definition 1 (one-point elimination).**
Let $\sum_{e:E} c(d, e) \to \alpha(d, e) \cdot P(g(d, e))$ be a summand, and
let $c'$ be the normal form of $c$. Apply the one-point rule for $\exists$ to
$\exists e . c'$ to a fixpoint. It yields the variables $e' \subseteq e$ that
remain, the values $e_x$ of the eliminated variables $x$, and the residual
condition $c''$. The *one-point elimination* of the summand is

```math
\[
\textstyle\sum_{e':E'} c''(d, e') \to \mathit{nf}(\alpha(d, e)[\sigma]) \cdot P(\mathit{nf}(g(d, e)[\sigma]))
\qquad \text{with } \sigma = [x := e_x],
\]
```

and the one-point elimination of an LPS replaces every summand with at least
one summation variable by its one-point elimination, and removes the summands
whose residual condition is $\mathit{false}$.

where $\mathit{nf}$ gives the normal form under the rewriter. Only the
condition is searched for equations; the multi-action and the next state
receive the substitution and are rewritten. A value $e_x$ mentions only the
process parameters and the remaining summation variables $e'$, since the
global variables have been instantiated before: for $m = n \wedge n < 3$, the
variable $m$ is bound to $n$, and $n$ remains.

**Example 1.** For the summand
$\sum_{n, m:\mathbb N} n = 5 \wedge m = n \to a(m) \cdot P(n + 1)$, the rule
binds $n$ to $5$, which turns $m = n$ into $m = 5$, and binds $m$ to $5$. The
result is $\mathit{true} \to a(5) \cdot P(6)$ without summation
variables.

## Correctness

Fix a state $v$. For every $w$ with $c(v, w)$ true, the eliminated variables
have the values $e_x(v, w')$, where $w'$ are the values of the remaining
variables $e'$ in $w$, by the identity
$\exists x . (x = e \wedge \varphi) \equiv \varphi[x := e]$ of the one-point
rule. So the transitions of the summand in $v$ are those of its one-point
elimination for the same $w'$, with the same multi-actions and the same next
states, since rewriting does not change the value of a term, and the
result is strongly bisimilar to the input with the identity on states. This
argument is not formalised in Lean.

## Implementation

`one_point_rule_rewrite` applies `simplify_one_point` of `merc_enumerate` to
every summand with summation variables. That function requires the condition
in normal form, which `rewrite_conditions`, the step before it, establishes;
the one-point rule itself only rewrites a condition after substituting a value
in it. It returns the transformed LPS
together with `OnePointEliminations`: for every summand of the input its
eliminated variables with their values, and for every summand of the result
the index it had in the input. A counterexample or a trace found on the
result is related to the input through these, by adding the eliminated
variables to the summand that took the step.

The rewriter does not support binders under a substitution, so this
transformation, and with it the preprocessing before exploration, fails on an
LPS with higher-order data such as lambdas.

The transformation is static. It sees the conjuncts of the condition as
given, so a conjunct that only becomes $x = e$ once the explorer has fixed the
state stays in the condition, and the variable is enumerated. The enumerator
does not apply the rule during the search either; [Data enumeration,
§Gap](../../rewriting/data/enumeration.md#gap-a-one-point-conjunct-exposed-during-the-search)
gives the measurements and the reason.
