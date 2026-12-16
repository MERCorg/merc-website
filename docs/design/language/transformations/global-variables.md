# Global variables

This page defines when the values of the global variables of a linear process
or a PBES do not matter, which is the precondition for replacing them by
arbitrary values. The transformations are implemented in `merc_equations` for
parameterised equation systems, and `merc_lps` applies them to the single
equation of an LPS. The page assumes
[Processes and linear processes, Definition 5](../linearisation/theory/processes.md#def-lps)
and [PBESs, Definition 1](../../model-checking/pbes/pbes.md#def-pbes).

## Insensitivity

Let $S$ be an LPS or a PBES with global variables $X_g$, and let $v$ be a
valuation that assigns a value of its sort to every variable in $X_g$. We
write $S[v]$ for $S$ in which every free occurrence of a global variable is
replaced by its value under $v$.

<a id="def-insensitive"></a>**Definition 1 (global variable insensitive).** An
LPS $S$ is *global variable insensitive* if $S[v]$ and $S[w]$ are strongly
bisimilar for all valuations $v$ and $w$ of its global variables. A PBES $S$ is
global variable insensitive if the initial instantiations of $S[v]$ and $S[w]$
have the same truth value for all valuations $v$ and $w$.

For an LPS this is property (Refl) of [SKN25]. mCRL2 uses the same name and
definition, for processes and for PBESs [mCRL2].

**Example 1.** Let $g$ be a global variable and consider the LPS with
parameters $b{:}\mathbb B$ and $x{:}\mathbb N$, the summands

```math
\[
b \to a(0) \cdot P(\mathit{false}, 1) \qquad
\neg b \to a(x) \cdot P(\mathit{true}, g)
\]
```

and initial state $P(\mathit{true}, g)$. The value of $x$ is read only when $b$
is false, and $x$ is then $1$, so every valuation gives the behaviour
$a(0) \cdot a(1) \cdot a(0) \cdots$ and the LPS is global variable insensitive.
With the initial state $P(\mathit{false}, g)$ the first action is $a(g)$, and
the LPS is not.

Insensitivity is undecidable: the LPS with the single summand
$f(g) \to a \cdot P$ is insensitive if and only if the Boolean function $f$,
which the data specification defines by arbitrary equations, is constant. merc
therefore does not check it. A user who applies a transformation that requires
it has to ensure that it holds. The linearisation of mCRL2 ensures it for its
output [mCRL2].

## Transformations

| Transformation | Requires insensitivity | The result |
|---|---|---|
| `instantiate_global_variables` | yes | has no global variables, and is equivalent to $S[v]$ for every $v$ |
| `remove_unused_global_variables` | no | is equivalent to $S$ under every $v$ |
| `eliminate_constant_parameters` | no | is equivalent to $S$ under every $v$ |
| `remove_unused_parameters` | no | is equivalent to $S$ under every $v$ |

Two LPSs are equivalent if they are strongly bisimilar, and two PBESs if their
initial instantiations have the same truth value.

`instantiate_global_variables` computes $S[w]$ for the valuation $w$ that maps
every global variable to a representative value of its sort, and fails when a
sort has none. If $S$ is insensitive, then $S[w]$ is equivalent to $S[v]$ for
every $v$ by Definition 1. Without the precondition the result is still the
instance $S[w]$, and says nothing about the other instances.

The other three transformations relate their input and result under the same
valuation, so their result is insensitive if their input is. The
[elimination of constant parameters](parameters.md#constant-parameters) treats
an argument that contains a global variable as varying. The corresponding
algorithm of mCRL2, `constelm`, has an option to choose a value for such a
variable that makes more parameters constant, which requires insensitivity.

These arguments are not formalised in Lean. The tests instantiate a global
variable with both Boolean values in random PBESs that are insensitive by
construction, and compare the solutions.

## References

- [mCRL2] The mCRL2 developers. mCRL2 user manual, Language reference, Data
  specifications, section "Global variables".
  [mcrl2.org](https://www.mcrl2.org/web/user_manual/language_reference/data.html)
- [SKN25] A. Stramaglia, J.J.A. Keiren, T. Neele. Unfolding state variables
  improves model checking performance. Theoretical Computer Science 1038,
  115181, 2025.
  [doi:10.1016/j.tcs.2025.115181](https://doi.org/10.1016/j.tcs.2025.115181)
