# Transformations of linear processes

A *transformation* maps a [linear process
specification](../linearisation/theory/processes.md#def-lps) to one whose
transition system is strongly bisimilar to it, and changes only its form:
fewer summation variables, parameters or summands, or conditions that are
cheaper to evaluate. The transformations are part of `merc_lps`. The
linearisation applies some of them in its
[cleanup](../linearisation/implementation/linear-process.md#phase-12-cleanup),
and the explorers apply others before they explore an LPS. This section
assumes the definitions of
[Processes and linear processes](../linearisation/theory/processes.md).

The pages of this section, in reading order:

- [The one-point rule](one-point-rule.md): eliminating the summation variables
  that a condition fixes to a single value.
- [Global variables](global-variables.md): when the values of the global
  variables do not matter, and replacing them by a value.
- [Parameters](parameters.md): eliminating constant parameters and removing
  the parameters that the behaviour does not depend on.
- [Summands](summands.md): rewriting conditions, removing duplicate and
  unreachable summands, and clustering.

## Architecture

A transformation takes and returns a `LinearProcessSpecification`. One that
removes or replaces variables, parameters or summands also returns what it
removed or replaced, so that a state or a trace of the result can be related
to the input. The result is again an ordinary LPS, which can be written to a
file or transformed further, so the caller can apply the transformations in any
order.

A transformation does not check which transformations came before it. Where
it needs the LPS in a certain shape, it says so as a precondition, which the
code checks in debug builds. Every transformation needs a well-typed LPS with
normalised sorts. The first two preconditions of the table are not checked:

| Transformation | Requires first |
|---|---|
| instantiating global variables | [insensitivity](global-variables.md#def-insensitive) to their values |
| constant parameter elimination | data expressions that the rewriter supports |
| one-point rule | global variables instantiated, conditions in normal form, first-order data |
| unreachable summand removal | name clashes resolved |
| clustering | name clashes resolved |

*Resolving name clashes* renames every summation variable that has the name of
a process parameter. The fresh names occur nowhere in the LPS, so it can be
applied at any point. *Instantiating global variables* replaces every global
variable by one closed value of its sort, which gives a bisimilar LPS when the
input is [global variable insensitive](global-variables.md#def-insensitive).

The table lists the functions that a caller can apply.

## Preparation by the explorers

The explorers accept every well-typed LPS without global variables; they reject
one that has them, since instantiating them relies on insensitivity, which only
the user can ensure. An explorer does not need the caller to transform the LPS
first. It prepares the LPS itself, as a `TransformedLps`, with the
transformations that only make the exploration faster:

1. apply the [one-point rule](one-point-rule.md);
2. [simplify](summands.md#conditions-and-unused-variables), which removes unused
   variables;
3. order the summation variables of every summand. Variables of enumerated sorts
   with the most elements come first, then those of other finite sorts, then the
   rest, which is the order in which the
   [enumerator](../../rewriting/data/enumeration.md#variable-order) expands them;
4. replace every maximal closed subterm of a summand by a fresh variable, so that
   it is rewritten once rather than in every state.

The last step gives summands with free variables, which only have a meaning
together with the substitution $\sigma$ that maps these variables to closed
normal forms. A `TransformedLps` therefore holds the LPS, its complete data
specification and $\sigma$. Its `to_lps` applies $\sigma$, which gives an
ordinary LPS again. mCRL2's `pbesreach.h` does not keep $\sigma$, and its tool
disables the step for that reason.

The preparation can be switched off. The explorer then only completes the data
specification and resolves name clashes, which it needs for a correct result.
This matters for equations that do not terminate on every term: steps 1 and 4
rewrite conditions before their variables have a value, and closed subterms that
the exploration may never reach.

A PBES explorer prepares its input in the same way, as a `TransformedPbes`: it
simplifies, applies the one-point rule to the quantifiers, orders the quantified
variables and replaces the constants. Moving the quantifiers inwards changes the
formulas more, and is left to the caller.

The parameter transformations are not specific to linear processes. They are
implemented once in `merc_equations` for parameterised equation systems, LPSs
and PBESs alike, and `merc_lps` applies them to the single equation
of an LPS.

No transformation is formalised in Lean. Each page states the argument for
bisimilarity. The tests check it for the parameter and summand transformations
by exploring the input and the result with a reference explorer and comparing
them up to strong bisimilarity, with and without the preparation. They also
compare the numbers of states and transitions with those of `lps2lts`.
