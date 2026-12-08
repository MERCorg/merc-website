# Performance

How to measure the performance of a change, and where the results go.

## Benchmarks

Micro-benchmarks can be executed using `cargo bench`. Additionally, we can also
install `cargo-criterion` and run `cargo criterion` instead to keep track of
more information such as changes over time. Measured results are given on the page whose claim they
support, and comparisons that several pages cite are on a benchmark page in
the section that they measure, such as
[Rewriting benchmarks](../design/rewriting/benchmarks.md).

## Profiling

Tools built using the `release` compilation profile automatically contain all
the debugging information required for profiling with external tools,  such as
`Intel VTune` or `perf`.

Another useful technique for profiling is to generate a so-called `flamegraph`,
which essentially takes the output of `perf` and produces a callgraph of time
spent over time. These can be generated using the
[flamegraph-rs](https://github.com/flamegraph-rs/flamegraph) tool, which can be
acquired using `cargo install flamegraph`. Note that it relies on either `perf`
or `dtrace` and as such is only supported on Linux and MacOS.

Finally, in performance critical situations it can be useful to view the
generated assembly, which can be achieved with the `cargo asm --rust --simplify
-p <package> [--lib] <path-to-function>` that can be obtained by `cargo install
cargo-show-asm`.
