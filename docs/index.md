# The MERC Project

The goal of the `merc` project is to provide a generic set of libraries and tools for (specification) language-agnostic model checking, written in the [Rust](https://rust-lang.org/) language. The name is an acronym for "[**m**CRL2](https://www.mcrl2.org/web/index.html) **e**xcept **R**eliable & **C**oncurrent", which is just a backronym for its name. Development of the `merc` project takes place on [GitHub](https://github.com/MERCorg/merc).

We aim to demonstrate efficient and correct implementations using (safe) Rust. The main focus is on clean interfaces to allow the libraries to be reused as well. The toolset supports and is tested on all major platforms: Linux, macOS and Windows.

!!! note "Announcement"
    The release `v3.0` of `merc` has been published in November 2026, and is available to download on the Github [releases](https://github.com/MERCorg/merc/releases) page. The corresponding crates have also been published on [crates.io](https://crates.io/users/mlaveaux). This release introduces symbolic exploration and model checking capabilities based on [OxiDD](https://github.com/oxidd/oxidd).

# Overview

Various tools have been implemented so far:

 - `merc-lts` implements various bisimulation algorithms for labelled transition systems in the mCRL2 binary [`.lts`](https://www.mcrl2.org/web/user_manual/tools/lts.html) format and the AUTomaton (or ALDEBARAN) [`.aut`](https://cadp.inria.fr/man/aut.html) format. Using [CADP](https://cadp.inria.fr/) it can also read and write the [`.bcg`](https://cadp.inria.fr/man/bcg.html) format.
 - `merc-rewrite` allows rewriting of Rewrite Engine Competition specifications ([REC](https://doi.org/10.1007/978-3-030-17502-3_6)) using [Sabre](https://arxiv.org/abs/2202.08687) (**S**et **A**utomaton **B**ased **RE**writing).
 - `merc-vpg` can be used to solve (variability) parity games in the [PGSolver](https://github.com/tcsprojects/pgsolver) `.pg` format, and a slightly extended variability parity game `.vpg` format. Furthermore, it can generate variability parity games for model checking modal mu-calculus on LTSs.
 - `merc-lps` can explore linear process specifications using explicit and symbolic exploration techniques using parallelism, it is located in the `tools/mcrl2` workspace. Its `linearise` subcommand linearises an mCRL2 process specification with merc's native [linearisation](language/linearisation/index.md), and the explore subcommands also take a `.mcrl2` file, which they linearise first.
 - `merc-pbes` can solve parameterised boolean equation systems [PBES](https://doi.org/10.1016%2Fj.tcs.2005.06.016) both explicit and symbolically using parallelism, located in the `tools/mcrl2` workspace. Furthermore, it can  identify parameter symmetries to speed up exploration.
 - `merc-ltsgraph` is a GUI tool to visualize LTSs, located in the `tools/gui` workspace.
 - `merc-sym` can explore a symbolic state space given in Sylvan's binary `.ldd` format, or the mCRL2 symbolic binary `.sym` format. It can also compute orderings using `kahypar` using the MINCE algorithm, which also requires the `kahypar` tool to be available.

Various crates are also published on [crates.io](https://crates.io/users/mlaveaux), see the `crates` directory for an overview.

## Slint

The GUI tools are implemented using [Slint](https://slint-ui.com/), a Rust-based GUI toolkit. 

![Made with Slint](images/MadeWithSlint-logo-whitebg.png){ align=right width=120 }

# Links

See the links section of the navigation bar for various useful links related
to the `merc` project.