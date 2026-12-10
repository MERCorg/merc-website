# Design

This part of the documentation gives the definitions that merc is built on,
the theorems it relies on with their proof status, and the architecture of
the crates that implement them. It complements the
[rustdoc](https://mercorg.github.io/merc/) of the crates, which documents
each item, and the [Lean formalisation](https://github.com/MERCorg/merc-verified),
which proves a part of the theorems.

It has three areas, in the order in which a specification passes through
merc.

- Language: parsing an mCRL2 specification, type checking its data and its
  processes, formulas and equation systems, linearising a process into a
  linear process, and transforming linear processes. Its pages start at
  [Type checking](language/typechecking/index.md),
  [Linearisation](language/linearisation/index.md) and
  [Transformations](language/transformations/index.md).
- Rewriting: the term representation, the rewriters that evaluate data
  expressions, and the data types and enumeration built on them, with a
  [comparison of the rewriters](rewriting/benchmarks.md).
- Model checking: explicit and symbolic exploration of state spaces,
  equation systems and their solution with evidence, parity games, and
  symmetry reduction.

[Model-based testing](mbt/protocol.md) stands apart from these areas: it
describes the protocol between the model-based testing tool `merc-mbt` and
an adapter for the system under test, and the
[messages](mbt/messages.md) of that protocol.

The crates of the merc repository are grouped in the same way:

| Directory | Crates |
|---|---|
| `crates/core` | terms (`merc_aterm`), collections, I/O, numbers, the shared mutex, the unsafe primitives, and utilities shared by the tools |
| `crates/language` | syntax, type checking, lowering to terms, processes, linearisation, LPSs, PBESs, PRESs, formulas, and the transformations shared by equation systems |
| `crates/rewriter` | data, the Sabre and compiling rewriters, and enumeration |
| `crates/transition_systems` | exploration, LTSs, reduction, partition refinement, symbolic algorithms, and (variability) parity games |
