# Data expressions

Lowered data expressions are the maximally shared term representation consumed
by rewriting, enumeration, state-space exploration and equation-system solvers.
This page defines the structure of lowered data expressions (Definition 1),
their term encoding (Definition 2), scoped iterative traversals and memoised
folds over maximally shared term graphs (Definition 3), and how higher-level
lowered intermediate representations such as PBES and PRES expressions layer on
top of them (Definition 4). The data layer is implemented in
[`merc_data`](https://mercorg.github.io/merc/merc_data/index.html), with typed
term generation in
[`merc_macros`](https://mercorg.github.io/merc/merc_macros/index.html), shared
traversal and Boolean primitives in
[`merc_utilities`](https://mercorg.github.io/merc/merc_utilities/index.html),
bottom-up term reconstruction in
[`merc_aterm`](https://mercorg.github.io/merc/merc_aterm/index.html), and
layered PBES expressions in
[`merc_pbes`](https://mercorg.github.io/merc/merc_pbes/index.html). It assumes
[Terms, Definitions 1 and 2](../terms/aterms.md#def-term),
[Specification type checking](../../language/specification/index.md),
[PBESs, Definition 1](../../model-checking/pbes/pbes.md#def-pbes) and
[PRESs, Definition 1](../../model-checking/pbes/pres.md#def-pres).

## Data expressions and term encoding

<a id="def-data-expression"></a>**Definition 1 (data expression).** Over a
language of *sort expressions* $S$, a lowered *data expression* $e$ has one of
six shapes:

1. a sorted *variable* $x{:}S$;
2. a sorted *function symbol* $f{:}S$;
3. an *application* $h(e_1, \ldots, e_n)$ for $n \ge 1$, where the head $h$ is
   any data expression and $e_1, \ldots, e_n$ are its arguments;
4. a *machine number* $w \in [0, 2^{64} - 1]$;
5. a *binder* $B\,(x_1{:}S_1, \ldots, x_k{:}S_k) \ldotp e$ with
   $B \in \{\lambda, \forall, \exists, \mathrm{SetComp}, \mathrm{BagComp}\}$,
   binding $x_1, \ldots, x_k$ in $e$;
6. a *where clause*
   $e\ \mathbf{whr}\ x_1 := e_1, \ldots, x_k := e_k\ \mathbf{end}$, binding
   $x_1, \ldots, x_k$ in the body $e$ while the right-hand sides
   $e_1, \ldots, e_k$ lie outside the scope of those bindings.

Allowing an arbitrary data expression in the head position of an application
represents higher-order applications. Sort expressions form a companion
language of basic sorts, function sorts $S_1 \times \cdots \times S_n \to S$,
container sorts $\mathrm{List}(S)$, $\mathrm{Set}(S)$, $\mathrm{Bag}(S)$,
$\mathrm{FSet}(S)$ and $\mathrm{FBag}(S)$, and structured sorts. A data
specification also contains two declaration forms that are not themselves sort
or data expressions: *sort aliases* $D = S$ and conditional *data equations*
$\vec{x} \ldotp c \to l = r$, where an unconditional equation uses the Boolean
literal $\mathit{true}$ as $c$.

<a id="def-term-encoding"></a>**Definition 2 (term encoding).** A *term
encoding* of a lowered expression language $\mathcal{L}$ over first-order terms
([Terms, Definition 1](../terms/aterms.md#def-term)) is a pair
$(P_{\mathcal{L}}, \kappa_{\mathcal{L}})$ where $P_{\mathcal{L}}$ is a *shape
predicate* deciding membership in $\mathcal{L}$ from a term's head symbol, and
$\kappa_{\mathcal{L}}$ is a *classification map* mapping every term accepted by
$P_{\mathcal{L}}$ to its top-level construct and its direct subterms.

To remain compatible with the binary term format of the mCRL2 toolset
([Lowering, Binary-aterm compatibility](lowering.md#binary-aterm-compatibility)),
merc encodes the six shapes of Definition 1 using the following head symbols:

| Shape | First-order term encoding |
|---|---|
| Variable $x{:}S$ | $\mathtt{DataVarId}(x, S)$ |
| Function symbol $f{:}S$ | $\mathtt{OpId}(f, S)$ or $\mathtt{OpIdNoIndex}(f, S)$ |
| Application $h(e_1, \ldots, e_n)$ | $\mathtt{DataAppl}(h, e_1, \ldots, e_n)$ of arity $n + 1$ |
| Machine number $w$ | integer term holding $w$ |
| Binder $B\,\vec{x} \ldotp e$ | $\mathtt{Binder}(B, [\vec{x}], e)$ with nullary $B$ |
| Where clause $e\ \mathbf{whr}\ \vec{x} := \vec{e}\ \mathbf{end}$ | $\mathtt{Whr}(e, [\mathtt{DataVarIdInit}(x_i, e_i)])$ |

Sort expressions, sort aliases and equations follow the same pattern in the
same pool, using $\mathtt{SortId}/1$, $\mathtt{SortArrow}/2$,
$\mathtt{SortCons}/2$, $\mathtt{SortStruct}/1$, $\mathtt{SortRef}/2$ and
$\mathtt{DataEqn}/4$.

## Scoped DAG traversal and bottom-up folds

Under maximal sharing ([Terms, Definition 2](../terms/aterms.md#def-maximal-sharing)),
expressions form a directed acyclic graph rather than a tree. Deeply nested
terms can overflow the native call stack under recursion, and a naive tree walk
can take time exponential in the number of distinct subterms.

<a id="def-dag-traversal"></a>**Definition 3 (scoped DAG traversal).** Let
$\mathcal{L}$ be a language with term encoding
$(P_{\mathcal{L}}, \kappa_{\mathcal{L}})$ (Definition 2).

1. A *top-down scoped traversal* keeps an explicit worklist of pairs $(t, c)$
   of a term $t \in \mathcal{L}$ and a context $c$. At each popped pair it
   classifies $t$ via $\kappa_{\mathcal{L}}(t)$ and invokes a callback that
   stops early with a result, prunes the children of $t$, or descends into the
   children of $t$ with a new context $c'$. Children are pushed in reverse so
   they are visited left to right. For data expressions (Definition 1),
   variables, function symbols and machine numbers have no children; an
   application descends into its arguments $e_1, \ldots, e_n$ with $c'$; a
   binder descends into its body with $c'$; and a where clause descends into
   the declaration values $e_1, \ldots, e_k$ with the outer context $c$ and
   into its body $e$ with $c'$. Binding declarations of variables are not
   visited as variable occurrences. When the callback records each visited pair
   $(t, c)$ and prunes repeats, every reachable subterm is visited at most once
   per context.
2. A *memoised bottom-up fold* visits the operands of a node before folding the
   node itself, using an explicit stack and a cache indexed by term identity.
   Each distinct reachable subterm is folded once, and reusing the cache across
   calls shares folded results across distinct roots.

**Example 1.** Consider the maximally shared term
$f(\lambda x \ldotp g(x, y),\, g(x, y))$. The shared subterm $g(x, y)$ occurs
both in the scope where $x$ is bound ($c_1$) and in the outer scope ($c_0$).
Pruning by subterm alone would miss the free occurrence of $x$ in the second
argument of $f$; pruning by $(t, c)$ visits $(g(x, y), c_1)$ and
$(g(x, y), c_0)$ once each and reports $\{x, y\}$ as free. In the where clause
$g(x, y)\ \mathbf{whr}\ x := h(x)\ \mathbf{end}$, the declaration value $h(x)$
receives $c_0$ while the body $g(x, y)$ receives $c_1$, so $x$ is free in
$h(x)$ and bound in $g(x, y)$.

## Layering other intermediate representations

<a id="def-layered-ir"></a>**Definition 4 (layered expression language).** Let
$\mathcal{B}$ be a base language with term encoding
$(P_{\mathcal{B}}, \kappa_{\mathcal{B}})$ (Definition 2). A *layered expression
language* $\mathcal{L}$ over $\mathcal{B}$ shares the same maximally shared
term pool and adds head symbols disjoint from those of $\mathcal{B}$ whose
operands lie in $\mathcal{L}$ or $\mathcal{B}$. Its shape predicate is

```math
\[
P_{\mathcal{L}}(t) \iff P_{\mathcal{L} \setminus \mathcal{B}}(t) \lor P_{\mathcal{B}}(t).
\]
```

Its classification map $\kappa_{\mathcal{L}}$ recognises the symbols of
$\mathcal{L} \setminus \mathcal{B}$ and maps every term of $\mathcal{B}$ to an
embedded leaf. A top-down traversal over $\mathcal{L}$ (Definition 3) treats
embedded leaves as having no $\mathcal{L}$-children and delegates them, with
the current context $c$, to a traversal over $\mathcal{B}$.

PBES and PRES formulas instantiate Definition 4 over data expressions
(Definition 1). A PBES formula extends data expressions with its connectives
$\neg$, $\land$, $\lor$, $\Rightarrow$, quantifiers $\forall$, $\exists$, and
propositional variable instantiations $X(\vec{e})$, embedding Boolean data
expressions directly; the Boolean constants $\mathit{true}$ and
$\mathit{false}$ are the Boolean data literals themselves rather than separate
symbols. A PRES formula extends data expressions in the same way with its
quantitative operators $-$, $\land$, $\lor$, $\Rightarrow$, $+$, left and right
constant multiplication, $\inf$, $\sup$, $\sum$, instantiations and the
auxiliary solver operators, embedding real-valued data expressions. Because
both layers live in the same term pool, embedding a data expression requires no
copying or wrapper translation, and a single scoped context passes from
equation parameters and outer quantifiers into embedded data binders and where
clauses.

## Implementation

### Deriving typed terms

Typed term wrappers implement Definition 2 on top of `ATerm` and `ATermRef`
using `merc_macros`, extending [Terms, Typed terms](../terms/aterms.md#typed-terms).
In a module marked
[`merc_derive_terms`](https://mercorg.github.io/merc/merc_macros/attr.merc_derive_terms.html),
each single-field struct marked
[`merc_term`](https://mercorg.github.io/merc/merc_macros/attr.merc_term.html)
with its shape predicate $P_{\mathcal{L}}$ expands to owned `T` and borrowed
`TRef<'a>` carrying:

- `Term`, `Markable`, `Deref<Target = ATerm>`, `Borrow`, and `From` conversions
  with `ATerm` and `ATermRef` checking $P_{\mathcal{L}}$ via `debug_assert!`;
- a checked `try_from_term` constructor on `T` for binary I/O and untrusted
  boundaries, and `Transmutable` on `TRef<'static>` for `Protected` containers;
- copies of `impl` blocks not marked
  [`merc_ignore`](https://mercorg.github.io/merc/merc_macros/attr.merc_ignore.html)
  with `Self` replaced by `TRef<'a>` and elided output lifetimes `'_` rewritten
  to `'a`, tying borrowed subterms to the root term so explicit stacks hold
  them without protecting them.

Opaque wrappers around `ATerm` and single-word `ATermRef` handles, paired with
a borrowed classification enum, were chosen over a Rust `enum` with boxed
children, which would break maximal sharing, make equality and hashing
recursive, and preclude zero-copy reading of mCRL2 binary streams.

Each crate caches its fixed head `Symbol` values in a thread-local table whose
fixed entries use `ManuallyDrop` to avoid touching a torn-down pool at thread
exit ([Terms, Terms in thread-local storage](../terms/aterms.md#terms-in-thread-local-storage)).
In `merc_data`, the table lives in a `RefCell` because the per-arity
application symbols grow on demand, so `DataExpressionRef::kind` selects the
constructor while borrowing the table and converts after releasing the borrow
to avoid re-entering it in debug assertions.

### Data expressions and sorts

`merc_data` realises Definitions 1 and 2 with the following public types:

| Concept (Definition 1) | Owned type | Borrowed counterpart / tags |
|---|---|---|
| Data expression | [`DataExpression`](https://mercorg.github.io/merc/merc_data/struct.DataExpression.html) | `DataExpressionRef`, classified by [`DataExpressionKind`](https://mercorg.github.io/merc/merc_data/enum.DataExpressionKind.html) |
| Variable | `DataVariable` | `DataVariableRef` |
| Function symbol | `DataFunctionSymbol` | `DataFunctionSymbolRef` |
| Application | `DataApplication` | `DataApplicationRef` |
| Machine number | `MachineNumber` | `MachineNumberRef` |
| Binder | `DataAbstraction` | `DataAbstractionRef`, tagged by `BinderType` |
| Where clause and binding | `DataWhereClause`, `DataWhrDecl` | `DataWhereClauseRef`, `DataWhrDeclRef` |
| Sort expression | [`SortExpression`](https://mercorg.github.io/merc/merc_data/struct.SortExpression.html), `BasicSort`, `SortArrow`, `SortCons` | `SortExpressionRef`, `BasicSortRef`, `SortArrowRef`, `SortConsRef`, tagged by `ContainerSortKind` |
| Declarations | `SortAlias`, `DataEquation` | owned only in the public API |

`Mcrl2DataSpecification` groups the five lowered sections (sorts, aliases,
constructors, mappings and equations) and serialises them through
`ATermStreamable`.

Calling `DataExpressionRef::kind` computes $\kappa_{\mathcal{L}}$ once and
returns a `DataExpressionKind` borrowing the narrowed wrapper with the root
lifetime `'a`. `DataExpressionRef::bool_kind` provides a secondary
classification into
[`BoolKind`](https://mercorg.github.io/merc/merc_data/enum.BoolKind.html) for
mCRL2's `Bool` connectives on ordinary `DataExpression` terms without
introducing another wrapper type. `DataExpression` implements
[`Boolean`](https://mercorg.github.io/merc/merc_utilities/trait.Boolean.html)
and `DataExpressionRef` implements
[`BinaryChain`](https://mercorg.github.io/merc/merc_utilities/trait.BinaryChain.html)
and `BooleanChain` from `merc_utilities`, giving constant-folding constructors
and iterative flattening of nested conjunction and disjunction chains.

### Visitors, folds and reconstruction

`merc_utilities` provides the shared control types for Definition 3:
[`Step`](https://mercorg.github.io/merc/merc_utilities/enum.Step.html)
(`Replace`, `Into`, `Prune`) and
[`Visit`](https://mercorg.github.io/merc/merc_utilities/type.Visit.html).
Read-only traversals instantiate the replacement parameter with `Infallible`,
making `Step::Replace` uninhabited at compile time rather than duplicating the
control enum. The context parameter requires `Copy` so descending does not
clone heap structures at every node. Visitors that accumulate nested bindings
store those scopes in a parent-indexed vector on the visitor itself and thread
only a `Copy` scope index, as `free_variables` does.

In `merc_data`,
[`DataExpressionVisitor`](https://mercorg.github.io/merc/merc_data/trait.DataExpressionVisitor.html)
and its closure wrappers `visit_data_expr` and `try_visit_data_expr` implement
the top-down scoped traversal of Definition 3 over an explicit stack. For an
application, `DataExpressionVisitor` descends into the arguments and not into
the head, matching first-order data expressions. `is_closed`,
`collect_variables`, `mark_occurrences` and `free_variables` build on this
visitor and prune visited subterms, or $(t, c)$ pairs in `free_variables`, to
remain linear in the term graph.

Read-only visitors exclude replacement because maximally shared terms must be
rebuilt bottom-up from transformed subterms. At the untyped term level,
[`TermBuilder`](https://mercorg.github.io/merc/merc_aterm/struct.TermBuilder.html)
and `apply` / `apply_with` (with `ApplyContext`) in `merc_aterm` perform
iterative bottom-up construction and memoised subterm replacement without using
the call stack.

### PBES, PRES and other layered representations

`merc_pbes` implements Definition 4 for PBESs:

- [`PbesExpression`](https://mercorg.github.io/merc/merc_pbes/struct.PbesExpression.html)
  wraps `ATerm` with predicate `is_pbes_expression`, accepting the PBES
  operators together with every `DataExpression`; `PropositionalVariable` and
  `PropositionalVariableInstantiation` wrap declarations and instantiations in
  the same `merc_derive_terms` module.
- `PbesExpressionRef::kind` returns
  [`PbesKind`](https://mercorg.github.io/merc/merc_pbes/enum.PbesKind.html),
  matching PBES connectives, quantifiers and instantiations, mapping the `Bool`
  data literals to `True` and `False`, and classifying every other data
  expression as `Data`.
- [`PbesExpressionVisitor`](https://mercorg.github.io/merc/merc_pbes/trait.PbesExpressionVisitor.html)
  and its closure wrappers `visit_pbes_expr` and `try_visit_pbes_expr`
  implement the top-down traversal of Definition 3 over PBES operators,
  treating constants, instantiations and embedded data expressions as leaves.
  `Pbes::check_well_typed` composes `try_visit_pbes_expr` with a
  `DataExpressionVisitor` that shares one parent-indexed scope table and `Copy`
  scope index across equation parameters, PBES quantifiers, data binders and
  where clauses.
- [`fold_pbes_expr`](https://mercorg.github.io/merc/merc_pbes/fn.fold_pbes_expr.html)
  and [`PbesFold`](https://mercorg.github.io/merc/merc_pbes/enum.PbesFold.html)
  implement the memoised bottom-up fold of Definition 3 over a caller-supplied
  `HashMap` that can be reused across equations, as in
  [Standard recursive form](../../model-checking/pbes/srf_transformation.md).
- `PbesExpression` and `PbesExpressionRef` implement `Boolean`, `BinaryChain`
  and `BooleanChain`, exposing `split_and` and `split_or` via
  `unique_chain_operands` so shared subchains are expanded once.

[`merc_pres`](https://mercorg.github.io/merc/merc_pres/index.html) currently
provides only the checked syntax tree `PresSpecification`, sharing
`EquationSystem` with `merc_pbes`
([Specification type checking](../../language/specification/index.md#equation-systems)),
without a lowered term representation. Lowering PRESs to mCRL2's binary format
applies Definition 4 in the same way as `merc_pbes`: a derived wrapper
extending `DataExpression` with the PRES connectives, quantifiers and solver
operators over real-valued data expressions, a borrowed kind enum exposing
embedded data as leaves, an explicit-stack visitor delegating data leaves and
instantiation arguments to `DataExpressionVisitor` with a shared scope index,
and a memoised bottom-up fold.

Other crates use `merc_derive_terms` for non-recursive term records embedding
data expressions and sorts, such as `MCRL2TimedMultiAction`, `MCRL2Action` and
`MCRL2ActionLabel` in
[`merc_lts`](https://mercorg.github.io/merc/merc_lts/index.html).
