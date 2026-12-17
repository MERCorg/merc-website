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

The explorers accept every well-typed LPS, and do not need the caller to
transform it first. An explorer prepares the LPS itself, as a `TransformedLps`:
it completes the data specification and resolves name clashes, which it needs for
a correct result, and then applies a list of transformations one by one, each of
which is an `LpsTransformation`. The usual ones are, in this order:

1. [instantiate the global variables](global-variables.md), which relies on
   insensitivity, which only the user can ensure;
2. apply the [one-point rule](one-point-rule.md);
3. [simplify](summands.md#conditions-and-unused-variables), which removes unused
   variables;
4. order the summation variables of every summand. Variables of enumerated sorts
   with the most elements come first, then those of other finite sorts, then the
   rest, which is the order in which the
   [enumerator](../../rewriting/data/enumeration.md#variable-order) expands them;
5. replace every maximal closed subterm of a summand by a fresh variable, so that
   it is rewritten once rather than in every state.

Constant parameter elimination and unused parameter removal can be added to the
list. The `TransformedLps` records every transformation with what it did, such as
the values of the global variables, the eliminated variables and the removed
parameters, so that a result can be related to the original LPS. An LPS that
still has global variables afterwards is rejected, since these would otherwise
end up in the states as distinct values.

The last step gives summands with free variables, which only have a meaning
together with the substitution $\sigma$ that maps these variables to closed
normal forms. A `TransformedLps` therefore holds the LPS, its complete data
specification and $\sigma$. Its `to_lps` applies $\sigma$, which gives an
ordinary LPS again. mCRL2's `pbesreach.h` does not keep $\sigma$, and its tool
disables the step for that reason.

Nothing can follow the last step, since the other transformations need an LPS
without free variables; the explorer rejects such a list.

The caller can leave out transformations. This matters for equations that do not
terminate on every term: steps 2 and 5 rewrite conditions before their variables
have a value, and closed subterms that the exploration may never reach. The
option `--no-preprocess` of the tool only keeps step 1.

A PBES explorer prepares its input in the same way, as a `TransformedPbes` with a
list of `PbesTransformation`s: it instantiates the global variables, simplifies,
applies the one-point rule to the quantifiers, orders the quantified variables and
replaces the constants. Moving the quantifiers inwards changes the formulas more,
so it is available but not one of the usual ones.

The parameter transformations are not specific to linear processes. They are
implemented once in `merc_equations` for parameterised equation systems, LPSs
and PBESs alike, and `merc_lps` applies them to the single equation
of an LPS.

No transformation is formalised in Lean. Each page states the argument for
bisimilarity. The tests check it for the parameter and summand transformations
by exploring the input and the result with a reference explorer and comparing
them up to strong bisimilarity, with and without the preparation. They also
compare the numbers of states and transitions with those of `lps2lts`.
