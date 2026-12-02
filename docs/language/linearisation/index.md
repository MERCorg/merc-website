# Overview

The `merc_linearisation` crate translates a type-checked mCRL2 process
specification into a *linear process specification* (LPS): a single process
with a vector of data parameters whose body is a choice between *summands* of
the form $\sum_{e:E} c(d,e) \to \alpha(d,e) \cdot P(g(d,e))$. Every tool that
explores or analyses a process works on this form. The translation preserves
strong bisimilarity, with successful termination made explicit as an action.
It follows the definitions of *Modeling and Analysis of Communicating Systems*
(Groote and Mousavi, MIT Press 2014), cited below as "the book", and mCRL2's
linearisation method `regular2` [GPU01, Use02].

The tool `merc-lps`, in the `tools/mcrl2` workspace, runs the linearisation:

```bash
merc-lps linearise abp.mcrl2 abp.lps
merc-lps explore-explicit abp.mcrl2 --output abp.aut
```

The first writes the LPS in mCRL2's binary `.lps` format, which the mCRL2
toolset reads. The explore subcommands linearise a `.mcrl2` file first. The
flags of `linearise` that `mcrl22lps` also has keep its names: `-o`
(`--no-rewrite`), `--no-constelm`, `-m` (`--no-sumelm`) and `-D` (`--delta`). `--naive` gives the
[naive linearisation](implementation/options.md), and `--rewriter` chooses
the rewriter that decides the conditions.

Transformations that only change the form of an LPS are not part of the
linearisation but transformations of `merc_lps`, which `merc-lps transform`
applies to any LPS in the given order:

```bash
merc-lps transform abp.lps abp-clean.lps --apply rewrite-conditions,remove-unused-summation-variables
```

The linearisation applies the ones of its cleanup, Phase 12 below, itself.
Two transformations remove process parameters:

- `eliminate-constant-parameters` removes the parameters that keep their
  initial value in every reachable state, as `lpsconstelm` does, and replaces
  them by that value. Unlike the elimination of Phase 9, which looks at one
  parallel component at a time, it also finds a parameter that is only
  constant because of what the other components communicate. It requires
  `resolve-name-clashes` to be applied before it.
- `remove-unused-parameters` removes the parameters that no condition, action
  or time depends on, also not through the next values of other parameters,
  as `lpsparelm` does.

```bash
merc-lps transform abp.lps abp-small.lps --apply resolve-name-clashes,eliminate-constant-parameters,remove-unused-parameters
```

Three transformations change the summands:

- `remove-duplicate-summands` removes every summand that is syntactically
  equal to an earlier one.
- `remove-unreachable-summands` removes the summands that are never enabled
  because they need values of control parameters that cannot occur together.
  A control parameter is one whose next values are closed once the
  conjuncts `p == c` of their summand are substituted, such as the control
  state of a component. The analysis is static and pairwise: it computes the
  values that every control parameter may have and the pairs of values that
  every two may have together, from the initial state. A summand may apply
  unless one of its conjuncts `p == c` on control parameters is false for
  all of these, whatever its other conjuncts; this over-approximates the
  reachable states, so the summands that never may apply can go. The values
  are compared by the rewriter, since a closed value such as `other(1)`
  equals `0` only after rewriting. A composition creates many such summands:
  on the dining3 example 470 of the 639. It requires `resolve-name-clashes`
  to be applied before it. mCRL2 has no such transformation; `lpsstategraph`
  uses the same control flow parameters to reset dead parameters.
- `cluster-summands` merges the summands with the same action labels into one,
  as `mcrl22lps --cluster --binary` does: the summands are told apart by fresh
  summation variables of sort `Bool`, and their conditions, arguments and next
  values become `if` expressions over these. It requires
  `resolve-name-clashes` to be applied before it. Fewer summands do not make
  exploration faster: the explorer enumerates the summation variables of all
  merged summands together, and on the onebit example both `lps2lts` and the
  symbolic `merc-lps explore` are more than ten times slower after clustering.

The pages of this section are split into the theory and its implementation.

**Theory.**

- [Processes and linear processes](theory/processes.md): the supported
  fragment of process specifications, linear process specifications, and the
  correctness criterion.
- [Normal forms](theory/normal-forms.md): pre-Greibach normal form, Greibach
  normal form and regular form, and why each step preserves bisimilarity.

**Implementation.**

- [Preprocessing](implementation/preprocessing.md): Phases 1 to 5, from the
  specification to sequential components with hygienic variable names.
- [Normal forms](implementation/normal-forms.md): Phases 6 to 8, the
  algorithms that compute the normal forms of the theory.
- [The linear process](implementation/linear-process.md): Phases 9 to 12,
  the control state, the operators above the components, and the resulting
  LPS.
- [Options and the naive linearisation](implementation/options.md): the
  optimisations, why each keeps the behaviour, and the naive linearisation
  that disables them all.

## Architecture {#architecture}

The linearisation is a pipeline of phases, each with a well-defined input and
output type, run by `Lineariser::linearise`. The caller gives the lineariser
a rewriter for the data specification, which decides the conditions of the
summands. The phases, in the order the code runs them, are:

1. **Reachable equations.** The equations reachable from the initial process,
   with the initial process as an equation without parameters.
2. **Duplicate equations** (optional). Equations equal up to renaming are
   merged.
3. **Fragment check.** Operators that are not supported yet are rejected.
4. **Classification.** The equations are split into sequential and parallel
   ones, and the parallel equations are inlined into a term over the
   sequential *components*.

   Phases 5 to 9 run once for every component.
5. **Hygiene.** Parameters and summation variables are renamed apart.
6. **Pre-Greibach normal form.** Every equation becomes a sum of summands
   whose first step is a multi-action or a process instance.
7. **Greibach normal form.** Process instances at the head of a summand are
   expanded, which also checks guardedness.
8. **Regularisation.** Sequences of process instances in the tail of a
   summand become instances of fresh equations, and only the equations
   reachable from the initial process instance are kept.
9. **Assembly.** The regular equations become one linear process with a
   control state, with successful termination made explicit.
10. **Operators.** `||`, `comm`, `allow`, `block`, `hide` and `rename` are
    applied to the linear processes of their operands.
11. **Specification.** The linear process, the data specification and the
    action labels form the LPS.
12. **Cleanup.** Transformations of the LPS that `merc-lps` also offers on
    their own: the conditions are rewritten, and summands with a false
    condition, unused summation variables and unused global variables are
    removed.

Every phase has a precondition and a postcondition, which the code checks in
debug builds; the pages of the implementation list them. The fresh names that
Phases 5 to 9 introduce are chosen by one naming policy, which names a copy
of a variable after the process it comes from (`n_P` for the parameter `n`
of `P`), so that the LPS can be related to the specification.

The input is the `Mcrl2ProcessSpecification` that `lower_process_specification`
produces from a `ProcessSpecification` of
[`merc_process`](https://mercorg.github.io/merc/merc_process/index.html): every
action and process instance names the overload that the type checker resolved,
and every data expression is a term of
[`merc_data`](https://mercorg.github.io/merc/merc_data/index.html) at the sort
that its context expects. The output is a `LinearProcessSpecification` of
`merc_lps`, which can be written in mCRL2's binary `.lps` format.

## References

- [GM14] J.F. Groote and M.R. Mousavi. *Modeling and Analysis of Communicating
  Systems*. MIT Press, 2014.
  [doi:10.7551/mitpress/9946.001.0001](https://doi.org/10.7551/mitpress/9946.001.0001)
- [GPU01] J.F. Groote, A. Ponse and Y.S. Usenko. Linearization in parallel
  pCRL. *Journal of Logic and Algebraic Programming* 48(1–2), 2001.
  [doi:10.1016/S1567-8326(01)00010-8](https://doi.org/10.1016/S1567-8326(01)00010-8)
- [Use02] Y.S. Usenko. *Linearization in μCRL*. PhD thesis, Eindhoven
  University of Technology, 2002.
