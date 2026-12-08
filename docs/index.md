# The MERC Project

The goal of the `merc` project is to provide a generic set of libraries and tools for (specification) language-agnostic model checking, written in the [Rust](https://rust-lang.org/) language. The name is an acronym for "[**m**CRL2](https://www.mcrl2.org/web/index.html) **e**xcept **R**eliable & **C**oncurrent", which is just a backronym for its name. Development of the `merc` project takes place on [GitHub](https://github.com/MERCorg/merc).

We aim to demonstrate efficient and correct implementations using (safe) Rust. The main focus is on clean interfaces to allow the libraries to be reused as well. The toolset supports and is tested on all major platforms: Linux, macOS and Windows.

!!! note "Announcement"
    The release `v3.0` of `merc` has been published in November 2026, and is available to download on the Github [releases](https://github.com/MERCorg/merc/releases) page. The corresponding crates have also been published on [crates.io](https://crates.io/users/mlaveaux). This release introduces symbolic exploration and model checking capabilities based on [OxiDD](https://github.com/oxidd/oxidd).

# Overview

The documentation is organised by reader:

- [Tools](tools/index.md): the command-line and GUI tools, their options and protocols.
- [Design](design/index.md): the definitions merc is built on, the theorems it relies on with their proof status, and the architecture of the crates that implement them.
- [Contributing](contributing/general.md): conventions, testing and documentation for a pull request.
- [Maintainer](maintainer/publishing.md): versioning, releases and publishing.

Various crates are also published on [crates.io](https://crates.io/users/mlaveaux), see the `crates` directory for an overview.

## Slint

The GUI tools are implemented using [Slint](https://slint-ui.com/), a Rust-based GUI toolkit. 

![Made with Slint](images/MadeWithSlint-logo-whitebg.png){ align=right width=120 }

# Links

See the links section of the navigation bar for various useful links related
to the `merc` project.