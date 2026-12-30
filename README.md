# `rhai` — Rhai Embedded Scripting Language for Blood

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

## Credits & License

Independent clean-room Blood port studying [`rhaiscript/rhai`](https://github.com/rhaiscript/rhai)
at commit `a3b569f33a9e7f6da7f52cb32c05d98f2fd1f2e6` (MIT OR Apache-2.0).
Licensed under the **Apache License, Version 2.0** — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
