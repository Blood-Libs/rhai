# `rhai` — Rhai Embedded Scripting Language for Blood

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/rhai/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/rhai/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/rhai@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/rhai/](https://blood-libs.github.io/rhai/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 2.350 ms | 2.580 ms | **Blood 1.10× faster** |
| WASM32 `Oz` gz | 182.0 KiB | 347.4 KiB | -48% |
| Native ELF / RSS | 797.5 KiB / 4052 KiB | 2553.9 KiB / 4840 KiB | -69% ELF |
| LLVM Tests | 26/26 passed (1.26s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` implementation of the [Rhai](https://rhai.rs) embedded scripting language:
byte-slice lexer, Pratt + recursive-descent parser, reusable arena-indexed AST, sandboxed
anti-DoS evaluator, adaptive `Small`/`SecureMap` object maps, host function registration, and
80+ built-in standard library functions and methods.

- **Zero capabilities (`caps: []`)** — pure deterministic computation, `print`/`debug` captured in memory
- **Zero `unsafe`** — 100% memory-safe Blood, zero FFI/C
- **Zero external dependencies** — only Blood `std`
- **Portable** — works identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`

## Installation

```sh
blood pkg add github:Blood-Libs/rhai@v0.1.0
```

## Quick Start

### Evaluate a Script

```blood
let eng: rhai.Engine = rhai.Engine.new()
let val: rhai.Dynamic = eng.eval("
    fn fib(n) {
        if n <= 1 { return n; }
        fib(n - 1) + fib(n - 2)
    }
    fib(12)
")?
// val == rhai.Dynamic.Int(144)
```

### Share Variables & Constants with `Scope` and Reuse Compiled `Ast`

```blood
let eng: rhai.Engine = rhai.Engine.new()
let ast: rhai.Ast = eng.compile("
    let discounted = price * (1.0 - rate);
    `Total for ${user}: ${round(discounted)}`
")?

let scope: rhai.Scope = rhai.Scope.new()
scope.push_str("user", "Ada")
scope.push_float("price", 200.0)
scope.push_constant("rate", rhai.Dynamic.Float(0.15))

let out: rhai.Dynamic = eng.eval_ast_with_scope(mut scope, ast)?
// out == rhai.Dynamic.String("Total for Ada: 170.0")
// scope.get_value("discounted") == .Some(rhai.Dynamic.Float(170.0))
```

### Register Native Blood Host Functions (`Engine.register_fn`)

```blood
priv fn host_add(args: [rhai.Dynamic]) -> Result<rhai.Dynamic, rhai.EvalError> {
    match (args[0], args[1]) {
        (.Int(a), .Int(b)) => .Ok(rhai.Dynamic.Int(a + b)),
        _ => .Err(rhai.EvalError.with_kind(rhai.RhaiErrorKind.TypeMismatch, "expected (int, int)")),
    }
}

let eng: rhai.Engine = rhai.Engine.new()
eng.register_fn("host_add", 2u64, host_add)
let v: rhai.Dynamic = eng.eval("40.host_add(2)")? // UFCS & direct calls both work -> 42
```

### Anti-DoS Sandbox (`Limits`)

```blood
let eng: rhai.Engine = rhai.Engine.with_limits(rhai.Limits {
    max_operations: 5000u64,
    max_call_levels: 32u64,
    max_string_size: 4096u64,
    max_array_size: 256u64,
    max_map_size: 128u64,
    max_expr_depth: 32u64,
    max_function_expr_depth: 24u64,
})
// Infinite loops, recursion bombs, and container explosions fail cleanly
// and cannot be swallowed by `try { ... } catch { ... }`.
```

## Architecture

| File | Responsibility |
|---|---|
| `error.blood` | `RhaiErrorKind`, `RhaiError { kind, message, line, col, byte_offset }`, `EvalError` |
| `ast.blood` | Arena-indexed `Ast`, `Expr`, `Stmt`, `FnDef`, `SwitchArm`, `Span`, `Ast.merge_functions` |
| `dynamic.blood` | `Dynamic`, adaptive `RhaiMap` (`Small` → `std.SecureMap` at `>= 16` keys), `Scope`, RFC 8259 JSON bridge |
| `lexer.blood` | Zero-copy `[u8]` scanner with nested `/* */`, raw strings `#"..."#`, interpolated `` `${...}` ``, number bases |
| `parser.blood` | Recursive-descent + Pratt precedence-climbing parser with `max_expr_depths` & `compile_expression` |
| `eval.blood` | Sandboxed evaluator, `Limits`, lexical scoping, shared-cell closure captures, UFCS & `this` writeback |
| `stdlib.blood` | 80+ built-in methods & free functions (Strings, Arrays + HOFs, Maps, Blobs, Ranges, Math, JSON, `print`/`debug`) |
| `engine.blood` | Public `Engine` API (`compile`, `eval*`, `call_fn`, `register_fn`, `Limits`, captured `output`) |

## Parity & Coverage vs `rhaiscript/rhai`

| Area | Status | Notes |
|---|---|---|
| Core types (`()`, `bool`, `i64`, `f64`, `char`, `string`, `blob`, `array`, `map`, `range`, `Fn`) | Implemented | `RhaiMap` auto-promotes to SipHash `std.SecureMap` at `>= 16` entries |
| Comments (`//`, nested `/* /* */ */`, `#!`) | Implemented | Exact `line`/`col`/`byte_offset` diagnostics |
| Strings (`"..."`, `""`, escapes, `#"..."#`, interpolated `` `${...}` ``) | Implemented | Supports nested blocks & nested templates inside `${...}` |
| Numbers (`dec`, `0x`, `0o`, `0b`, `_`, floats, `e` notation, `i64::MIN`) | Implemented | Checked overflow/underflow/div-by-zero |
| Exact Rhai operator precedence & right-assoc `**` | Implemented | Including `??`, `??=`, `in`, `!in`, `..`, `..=`, negative shifts, `?.`, `?[` |
| Control flow (`if`, `switch` w/ ranges & guards, `while`, `do-while`/`until`, `loop`, `for`) | Implemented | All control-flow constructs work as value-returning expressions (`break val`) |
| Error handling (`try`, `catch`, `catch (err)`, `throw`, bare re-`throw`) | Implemented | Sandbox limits are uncatchable |
| Functions (`fn`, `private fn`, arity overloading, UFCS, `this` writeback, `call_fn`) | Implemented | Recursive scripts (Fibonacci, Quicksort) tested |
| Closures (`\|x, y\| ...`, mutable captures, `is_shared`, `.call`, `.curry`, `Fn(...)`) | Implemented | Shared-cell heap in `EvalRuntime` (zero RC) |
| Sandbox limits (`max_operations`, `max_call_levels`, `max_*_size`, `max_expr_depths`) | Implemented | Recursive container size checks stop exponential bombs |
| Standard library (Strings, Arrays + HOFs, Maps, Blobs, Ranges, Math, JSON, `print`/`debug`) | Implemented | 80+ built-in functions/methods; `print`/`debug` buffered purely |
| Host extensibility (`Scope`, `Engine.register_fn`, `register_variadic_fn`) | Implemented | Exact arity + variadic dispatch with `EvalError` propagation |
| Modules (`import`/`export`, `::` namespaces), custom syntax, bytecode VM (`grain`), `Decimal` | Phase 2 | Out of `v0.1.0` core scope; `Ast.merge_functions` covers function reuse |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `rhai` 1.28.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`4287880502721924852`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 67-rhai Benchmark Workload (Rhai Embedded Scripting Compilation & Evaluation Suite)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 2.350 ms/call | 2.580 ms/call | **Blood 1.10× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 4052 KiB | 4840 KiB | -16% |
| **Native ELF binary** (stripped release) | 797.5 KiB | 2553.9 KiB | -69% |
| **Release build time** (cold) | 5.0s | 29.4s | 5.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 5.647 ms/call | 4.794 ms/call | Rust 1.18× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 706.8 KiB / **237.6 KiB** | 1967.8 KiB / 486.8 KiB | -51% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 446.3 KiB / **182.0 KiB** | 1008.9 KiB / 347.4 KiB | -48% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=26 executed=26 passed=26 failed=0 skipped=0 refused=0` (1.26s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.10× faster natively** (`2.350 ms` vs `2.580 ms`) and Rust leads **1.18×** in WASM32 (-48% `Oz` gz), with `0 unsafe`, `caps: []`, -69% native ELF, and -16% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Independent clean-room Blood port studying [`rhaiscript/rhai`](https://github.com/rhaiscript/rhai)
at commit `a3b569f33a9e7f6da7f52cb32c05d98f2fd1f2e6` (MIT OR Apache-2.0).
Licensed under the **Apache License, Version 2.0** — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
