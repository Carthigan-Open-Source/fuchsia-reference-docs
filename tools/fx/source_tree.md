# Source tree fx subcommands

Command | Description
------- | -----------
[cipd](cmd/cipd.md) | run the cipd command line tool
[doctor](cmd/doctor.md) | DEPRECATED! run various checks to determine the health of a Fuchsia checkout
[jiri](cmd/jiri.md) | multi-purpose tool for multi-repo development.
[clang-tidy](cmd/clang-tidy.md) | runs clang-tidy on specified files
[format-code](cmd/format-code.md) | runs source formatters on modified files
[gen-cargo](cmd/gen-cargo.md) | generate symlinks to Rust Cargo.toml output files
[lint](cmd/lint.md) | runs source linters on modified files
[make-integration-patch](cmd/make-integration-patch.md) | Creates an integration CL to test other CLs in the global integration commit queue.
[pending-commits](cmd/pending-commits.md) | view commits not yet published to global integration
[rustfmt](cmd/rustfmt.md) | format Rust code
[set-petal](cmd/set-petal.md) | configure jiri to manage a specific petal
[update-rustc-crate-map](cmd/update-rustc-crate-map.md) | record mapping from Rust package name to crate name and crate type
[update-rustc-third-party](cmd/update-rustc-third-party.md) | updates rustc\_library and rustc\_binary third\_party dependencies
