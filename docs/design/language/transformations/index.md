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
to the input. A `TransformedLps` holds an LPS together with the
complete data specification from which a rewriter is built, and records the
transformations applied to it in order, each as an `AppliedTransformation`
with that information.

A transformation does not check which transformations came before it. Where
it needs the LPS in a certain shape, it says so as a precondition, which the
code checks in debug builds. The first two preconditions of the table are not
checked:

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

Before the explorers explore an LPS, `preprocess` applies the transformations
that the exploration tools of the mCRL2 toolset apply, in this order:

1. instantiate the global variables;
2. order the summation variables of every summand, those of enumerated sorts
   with the most elements first, then those of other finite sorts, then the
   rest, which is the order in which the
   [enumerator](../../rewriting/data/enumeration.md#variable-order) expands them;
3. resolve name clashes;
4. rewrite the condition of every summand to normal form;
5. apply the [one-point rule](one-point-rule.md);
6. replace every maximal closed subterm of a summand by a fresh variable bound
   to its normal form, so that it is rewritten once rather than in every state.

The parameter transformations are not specific to linear processes. They are
implemented once in `merc_equations` for parameterised equation systems, LPSs
and PBESs alike, and `merc_lps` applies them to the single equation
of an LPS.

No transformation is formalised in Lean. Each page states the argument for
bisimilarity. The tests check it for the parameter and summand transformations
by exploring the input and the result with a reference explorer and comparing
them up to strong bisimilarity, and for the preprocessing by comparing the
numbers of states and transitions with those of `lps2lts` on the input.
