# Tools

The command-line and GUI tools of merc. The tools in the `tools/mcrl2`
workspace link the mCRL2 toolset; the others are built from the root
workspace of the merc repository, except the GUI tools, which have the
`tools/gui` workspace.

- `merc-lts` reduces, compares and combines labelled transition systems
  modulo bisimulation, in the mCRL2
  [`.lts`](https://www.mcrl2.org/web/user_manual/tools/lts.html) format and
  the Aldebaran [`.aut`](https://cadp.inria.fr/man/aut.html) format, and in
  the [`.bcg`](https://cadp.inria.fr/man/bcg.html) format when
  [CADP](https://cadp.inria.fr/) is installed.
- `merc-rewrite` rewrites specifications of the Rewrite Engine Competition
  ([REC](https://doi.org/10.1007/978-3-030-17502-3_6)) with Sabre, the set
  automaton based rewriter of
  [Set automaton](../design/rewriting/rewriters/set-automaton.md).
- `merc-vpg` solves parity games in the
  [PGSolver](https://github.com/tcsprojects/pgsolver) `.pg` format and
  variability parity games in the `.vpg` format, and generates variability
  parity games for model checking the modal μ-calculus on an LTS.
- `merc-sym` explores a symbolic state space in Sylvan's `.ldd` format or
  mCRL2's `.sym` format, and computes variable orderings, see
  [Reordering](reordering.md).
- `merc-lps-native` explores a linear process specification in mCRL2's
  `.lps` format explicitly or symbolically, with merc's own data rewriting.
- `merc-lps`, in the `tools/mcrl2` workspace, explores a linear process
  specification explicitly or symbolically, in parallel.
- `merc-pbes`, in the `tools/mcrl2` workspace, solves parameterised Boolean
  equation systems explicitly or symbolically, in parallel, and detects
  symmetries of their parameters, see
  [PBES](../design/model-checking/pbes/pbes.md).
- `merc-ltsgraph`, in the `tools/gui` workspace, visualises an LTS.

The GUI tools are built with [Slint](https://slint-ui.com/).

[Reordering](reordering.md) describes how to compute a variable
ordering for `.lps` and `.pbes` files with MINCE.

The model-based testing tool [`merc-mbt`](https://github.com/MERCorg/merc-mbt)
lives in its own repository. The protocol between it and an adapter for the
system under test is described in
[Model-based testing](../design/mbt/protocol.md).
