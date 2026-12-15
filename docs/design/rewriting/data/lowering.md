# Lowering

Lowering is the last phase of [type checking](../../language/typechecking/index.md), implemented in
[`merc_lowering`](https://github.com/MERCorg/merc/tree/main/crates/language/lowering). It walks the typing produced by
[sort inference](../../language/typechecking/sort-inference.md) and emits maximally shared terms
([Terms, Definition 2](../terms/aterms.md#def-maximal-sharing)), of type
[`DataExpression`](https://mercorg.github.io/merc/merc_data/)
([Data expressions](data-expressions.md)),
materializing the implicit coercions as explicit function applications: numeric
up-casts become the Appendix-B constructor chains, and finite-to-unbounded
container widenings become the corresponding set/bag constructors. Number
literals are lowered to their exact Appendix-B constructor chains via
arbitrary-precision binary encoding, and all binders (`lambda`,
`forall`/`exists`, set/bag comprehensions, `where`) are lowered too. The phase assembles the full
`Mcrl2DataSpecification`,
the conditional rewrite system ([Conditional rewriting, Definition 1](../rewriters/conditional-rewriting.md#def-conditional-rewrite-system)) of the specification's data
equations, by
`lower_data_specification`.
This page defines which ground instances of the polymorphic operations lowering
generates (Definition 1).

## Materializing ground content at lowering time {#materializing-ground-content-at-lowering-time}

For a polymorphic container/function-update operation, lowering recovers the
concrete operation from the operator name together with the sort that
inference assigned the occurrence — see [the polymorphic
signature](../../language/typechecking/system-specification.md#definitions) for why
inference itself never resolves these to a concrete overload. Container,
function-update and comparison operations stay schemes for as long as type
checking runs, and a rewriter has no representation for a scheme: lowering
needs concrete constructors, mappings and equations for exactly the container,
function-update and comparison instantiations the specification actually uses.
<a id="def-ground-instances"></a>**Definition 1 (ground instances).** The *ground instances* of a specification
are the least set of instances of the templates
([Type variables and polymorphic schemes, Definition 2](../../language/typechecking/polymorphism.md#def-instance)) that contains

- the container template for every container sort that occurs in the
  specification, written or inferred, and the templates that it needs, such as
  `FSet(S)` for `Set(S)`;
- the function-update template for the arity of every function sort that
  occurs;
- the comparison template for every sort.

Lowering builds them, once, as follows:

- **A syntactic pass** computes the least set of Definition 1 by a worklist over the sorts written in
the specification (a `Set(S)` pulls in `FSet(S)`; a
  function sort pulls in the function-update operators for its arity), and
  independently, uniformly, over *every* sort for the comparison operators.
  For each sort it discovers, it clones the matching template's declarations
  and equations and **substitutes** the concrete sort for the template's bound
  type variable — a syntactic substitution walk over the template's own AST,
  not a fresh parse and not a fresh resolution pass: the substituted sort node
  is already resolved, copied from the user's own resolved sort tree.
- **A second pass over already-typed equations** catches what the syntactic
  scan cannot see. The element sort of a `List`/`Set`/`Bag` enumeration
  literal (`[1, 2, 3]`, `{1, 2}`) or a bare numeral is never written down
  anywhere in the source, so there is no sort-expression node for the
  syntactic pass to find — and that pass runs before type checking anyway,
  so the inferred sort doesn't exist yet to be scanned. This pass doesn't
  redo any inference to recover it: type checking already recorded each
  node's resolved sort on the typed equation, so this pass just reads those
  recorded sorts and replays the same worklist against them, diffed against
  what the syntactic pass already covered.
- **Each generated equation is then specialized from its template's
  already-proven typing by substitution instead of re-running inference.** This is [Type variables and polymorphic schemes, Theorem 1](../../language/typechecking/polymorphism.md#thm-checking-a-template-once),
applied where the specialisation is needed. Two instances of the same template
(`Bag(Nat)`, `Bag(D)`) never collide, because neither is inferred: there is
nothing to tie or disambiguate.
- **One unconditional, inference-free structural safety net remains**, run
  once over the generated content
  merged with `system` (so a generated equation referencing a basic-sort
  operator by name resolves correctly). Nothing else ever checks this
  content's own names and sort references — substitution, not inference,
  produced it — so this stays a raw, syntactic walk: every sort reference is declared and resolves to a real sort declaration; no `var`
  block declares a variable twice; the free variables of a condition and
  right-hand side occur in the left-hand side; and no constructor targets a
  function sort (the one 15.1.7 signature rule this generated content does
  *not* legitimately break — a hit here is always a bug in a `spec/*.mcrl2`
  template, not a false positive). It deliberately does **not** re-check
  constructor/mapping disjointness or duplicate-constant-different-sort: `[]:
  List(D)` and `[]: List(E)` are meant to both exist once both sorts occur,
  an exemption the signature never needs, because these declarations are never
resolved into it. Should never
  fail for a well-formed template — a failure here is a bug in the generator,
  not in anything the user wrote, so it panics rather than returning an error through lowering.

## Completing a loaded specification {#completing-a-loaded-specification}

A linear process read from a `.lps` file carries only the user-defined part of
its data specification: the declared sorts, aliases, constructors, mappings and
equations. The system-defined part is generated when the file is loaded, for the
sorts that the process uses, as the mCRL2 toolset does.

<a id="def-context-sorts"></a>**Definition 2 (context sorts).** The *context sorts* of a
linear process are the sorts that occur in it: in its parameters, variables,
action labels and expressions, and in the declarations and equations of its data
specification.

[`complete_data_specification`](https://mercorg.github.io/merc/merc_lps/transformations/fn.complete_data_specification.html)
completes a linear process $P$ in three steps.

1. Every sort of $P$ is brought into normal form
   ([Sort and name resolution, Def. 4](../../language/typechecking/name-resolution.md#def-sort-normal-form)).
   A file stores the user-defined declarations and equations as they were
   written, so these can still name an alias.
2. Only the sort declarations of $P$ are type checked: its basic sorts and its
   structured aliases. The context sorts of $P$ count as occurring in this
   specification, so its ground instances (Definition 1) are those of every
   context sort, together with the constructors, recognisers, projections and
   equations of every structured sort. A context sort that names a
   system-internal sort of a number encoding, such as `@word`, is left out: the
   operations of that sort are generated with the basic sorts when the file uses
   its encoding, and are taken from the file otherwise.
3. The result is lowered, and its constructors, mappings and equations are
   added to those of the file, each element once. The user-defined part is
   not type checked again: the tool that wrote the file checked it.

The type checker provides this through
[`DataSpecification::with_context_sorts`](https://mercorg.github.io/merc/merc_typecheck/struct.DataSpecification.html#method.with_context_sorts),
which type checks a data specification as usual and generates the ground
instances of the given sorts as well. A user-defined element that is also
generated, or that occurs twice in the file, is reported with a warning, since
a well-formed file does not store system-defined content in its user-defined
part. Unlike the mCRL2 toolset, the result declares no comparison operators
`==`, `!=`, `if`, `<`, `<=`, `>` and `>=` for each sort, only their equations,
because a rewriter needs only the equations.

## Binary-aterm compatibility

The output schema is fixed by **binary-aterm compatibility**. merc must load
mCRL2's already type-checked binary specifications, and because the aterm
pool is maximally shared, a symbol the checker constructs must be
byte-for-byte identical to the same symbol read from a binary file, so that
the two share one pooled term. Already-typed binary input therefore bypasses
the checker entirely: both routes converge on the same
`Mcrl2DataSpecification`, and downstream code is oblivious to the
provenance.

The function symbols that lowering constructs itself, rather than reading
them from a declaration, are the constructors of number literals, the
coercions, and the constructors of container literals. Each is declared in one
of the system-defined specification files
([The system-defined specification, Definition 1](../../language/typechecking/system-specification.md#def-system-defined-specification)),
and a test of `merc_lowering` checks every one of them, name and sort, against
those declarations, so that the two cannot drift apart.

## Known divergences from the mCRL2 toolset

merc's lowering matches the mCRL2 toolset's own C++ type checker term-for-term
for the overwhelming majority of specifications. This is checked mechanically
by a conformance test that type checks and lowers the same specification with
both checkers and asserts structural
(address) equality of the resulting aterms in the shared, maximally-shared
aterm pool. Three cases are known to diverge, each in exactly one
`user_defined_*` section; the round-trip test for each such specification is
narrowed to the sections that do conform, rather than being dropped, so
everything else about the case stays guarded.

### Structured sorts

merc's [desugaring](../../language/typechecking/desugaring.md) turns `sort D = struct …;` into an abstract
sort `D` plus its constructor/recogniser/projection declarations, so `D` lands
in the *sorts* section. The toolset instead keeps the declaration as an
alias `D = SortStruct(…)` and leaves its sorts section empty. Every symbol
the struct declares, and any equation using it, do conform — only the sorts
section differs.

```mcrl2
sort D = struct c1(pr1: Nat, pr2: Bool)?is_c1 | c2?is_c2;
map f: D -> Bool;
var d: D;
eqn f(d) = is_c1(d);
```

The recursive case (`sort Tree = struct leaf | node(left: Tree, right:
Tree);`) is checked the same way, since the recursion is what makes the
constructor and equation terms worth checking separately.

### Canonical sort representatives

[Normalization](../../language/typechecking/name-resolution.md#aliases) erases alias names, and not
only in the alias section
(`sort B = A;` becomes `B = Nat` once `A = Nat`) — every *use* of the alias is
expanded too, so a mapping declared as `C -> Bool` lowers with `List(Nat)`
where the toolset keeps the name `C`:

```mcrl2
sort A = Nat; B = A; C = List(B);
sort D;
cons d: D;
map f: C -> Bool; g: D -> Bool;
var x: D;
eqn g(x) = true;
```

Only the sections that never mention an alias round-trip: the abstract sort
`D` and its own constructor and equation. The alias *declaration* itself is
fine when there is no indirection to expand.

### Expected-sort propagation

Consider a `where` binding with no expected sort:

```mcrl2
map f: Nat -> Nat;
var x: Nat;
eqn f(x) = y + y whr y = x + 1 end;
```

Both checkers pick the exact overload `+: Nat # Pos -> Pos` for `x + 1`, binding
`y: Pos`. The body `y + y` then has expected sort `Nat`: the mCRL2 toolset *pushes
that expectation down* into the choice of `+`, picking `+: Nat # Nat -> Nat` and
wrapping *both* operands in `Pos2Nat`. merc instead types the body at its own
minimal sort, `Pos`, and widens the result once at the end. Both readings are
well-sorted — only the mCRL2 toolset's is what the binary aterm form holds, so
it is the one lowering must match.

The minimal reproduction drops the `where` entirely:

```mcrl2
map f: Nat -> Nat;
var x: Nat;
eqn f(x) = x + 1;
```

With `x: Nat` and the equation's expected sort `Nat`, the mCRL2 toolset resolves
`+` at its result sort — `+: Nat # Nat -> Nat`, retyping the literal `1` at
`Nat` — while merc's ranked search prefers the overload needing no widening at
all, `+: Nat # Pos -> Pos`, and widens the result to `Nat` afterwards. Only the
equations section can see the difference; sorts, aliases, constructors and
mappings are untouched.
