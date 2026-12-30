# Third-Party Notices and Attribution

This package (`rhai`) is an independent, clean-room implementation of the Rhai embedded
scripting language written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero external
dependencies, zero host I/O, native LLVM and freestanding `wasm32-unknown-unknown` compatible).

## Upstream Reference Studied

- **Project:** `rhai` (`rhaiscript/rhai`)
- **Repository:** <https://github.com/rhaiscript/rhai>
- **Commit studied:** `a3b569f33a9e7f6da7f52cb32c05d98f2fd1f2e6`
- **Original License:** Dual-licensed under MIT OR Apache-2.0
- **Original Authors:** Jonathan Turner, Lukáš Hozda, Stephen Chung (`schungx`), `jhwgh1968`, and the Rhai contributors

The Rhai lexical grammar (nested block comments, raw strings `#"..."#`, interpolated backtick
template strings `` `${...}` ``, number bases and `_` separators), exact operator precedence
table (including right-associative `**`, null coalescing `??`, and bit-shift/boolean rules),
statement and expression semantics (`switch` ranges/guards, loop expressions with `break val`,
`try`/`catch`/`throw`, `fn` arity overloading, UFCS, `this` writeback, closures with shared
mutable captures), sandbox resource-limit design (`Limits`), built-in standard library method
signatures, and test scenarios were studied from `rhaiscript/rhai` and re-implemented
idiomatically in pure Blood using an arena-indexed AST, adaptive `Small`/`SecureMap` object
maps, and cell-indexed closures.

## License

This Blood implementation is licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)),
which is compatible with the upstream `MIT OR Apache-2.0` licensing.
