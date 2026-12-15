# Parameters

This page defines the two transformations that remove process parameters
from a linear process: the elimination of constant parameters, as mCRL2's
`lpsconstelm`, and the removal of unused parameters, as `lpsparelm`. Both are
implemented in `merc_equations` for parameterised equation systems, and
`merc_lps` applies them to the single equation of an LPS; the same functions
transform PBESs, and PRESs are planned. The page writes an LPS as in
[Processes and linear processes, Definition 5](../linearisation/theory/processes.md#def-lps):
summands $\sum_{e_j:E_j} c_j(d, e_j) \to \alpha_j(d, e_j) \cdot P(g_j(d, e_j))$
and initial state $\iota$.

## Constant parameters

<a id="def-constant-parameter"></a>**Definition 1 (constant parameter).** A
set $K$ of parameters with closed values $v_k$ for $k \in K$ is *constant* if
$\iota_k = v_k$ for every $k \in K$, and for every summand $j$ whose condition
$c_j[K := v]$ is not $\mathit{false}$, the next value $g_{j,k}[K := v]$ of
every $k \in K$ is $d_k$ or $v_k$.

Under a constant set $K$, every reachable state assigns $v_k$ to $k$: the
initial state does, and a summand that can take a step from such a state keeps
the value. So replacing every $d_k$ by $v_k$ and rewriting the result to
normal form, removing $k$ from the parameters
and the initial state, and removing the summands whose condition becomes
$\mathit{false}$ gives an LPS that is strongly bisimilar to the input, with
the projection of the reachable states as the relation. This argument is not
formalised in Lean.

`eliminate_constant_parameters` computes a constant set as a least fixpoint
from the initial state. Every parameter starts *unreached*. A closed initial
value makes it *constant* with that value, and any other initial value makes
it *varying*, which it then stays. A summand whose condition is not
$\mathit{false}$ under the current constants assigns a next value to every
parameter; a value that is not closed or differs from the constant makes the
parameter varying. At the fixpoint the constant parameters form a
constant set.

Values are compared after rewriting, and two values are equal only when the
rewriter shows it, so a parameter may be kept although it is constant, but is
never removed when it is not. An expression that the rewriters do not
support, such as a lambda, cannot be rewritten after the substitution: a
parameter that occurs in one is kept, and a condition of that form counts as
true.

The linearisation also eliminates constant parameters, in
[Phase 9](../linearisation/implementation/linear-process.md#phase-9-assembly),
but for one parallel component at a time. This transformation sees the whole
LPS, so it also finds a parameter that is constant only because of what the
other components communicate to it.

A summation variable with the name and sort of a parameter shadows it, so the
substitution $[K := v]$ is not applied in the scope of that variable, and
this transformation needs no renaming beforehand.

## Unused parameters

<a id="def-used-parameter"></a>**Definition 2 (used parameter).** The *used*
parameters are the least set $U$ such that a parameter is in $U$ if it occurs
free in a condition, a multi-action or a time of a summand, or in the next
value $g_{j,k}$ of a parameter $k \in U$.

A parameter outside $U$ is read only to compute the next values of other
parameters outside $U$, so it influences neither which summands are enabled
nor what they do. Removing every parameter outside $U$, with its initial value
and its next values, gives an LPS that is strongly bisimilar to the input,
with the projection onto $U$ as the relation. This argument is not formalised
in Lean.

**Example 1.** In $\mathit{true} \to a \cdot P(b = \neg b)$ the parameter $b$
occurs only in its own next value, so it is unused, and the summand becomes
$\mathit{true} \to a \cdot P$.

A summation variable with the name and sort of a parameter is treated as an
occurrence of that parameter. That only keeps a parameter, so this
transformation has no precondition.

## Testing

The tests apply both transformations, with the removal of unused summation
and global variables, in random orders to random LPSs over Boolean parameters,
and compare the result with the input up to strong bisimilarity by exploring
both. For PBESs over Boolean parameters, random tests check that both
transformations, alone and in either order, keep the solution, which the test
computes by instantiating the PBES into a Boolean equation system and solving
its nested fixpoints. A regression test covers a parameter that is reached
through an equation without parameters. The tests also compare with mCRL2:
the removal removes the parameters that `pbesparelm` removes, the elimination
at least those that `pbesconstelm` removes without `--compute-conditions`, and
both keep the solution of `pbessolve`.
