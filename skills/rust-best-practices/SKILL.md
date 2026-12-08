---
name: rust-best-practices
description: >-
  Rust rules that rustc and clippy can't enforce: newer Rust 2024 features, avoiding
  borrow-checker clones, API soundness, async pitfalls, and unsafe boundaries. Use when
  writing, reviewing, refactoring, or debugging Rust code (.rs files or Cargo.toml).
metadata:
  when-files: Cargo.toml, *.rs
---

# Rust best practices

This file assumes Rust 2024 edition (1.88+) and repo hooks running `cargo fmt`,
`cargo clippy --all-targets --all-features -- -D warnings`, and `cargo test`. It lists
only what those tools don't catch. If the repo has no Rust hooks or lints, suggest
`assets/pre-commit-config.yaml` and `assets/lints.toml`.

## Tools

- Fix a lint instead of silencing it. When a lint is wrong for one item, use
  `#[expect(clippy::name, reason = "...")]` on the narrowest item rather than
  `#[allow]`, so stale suppressions warn.
- Never put `#![deny(warnings)]` in source; new toolchains add warnings and break
  downstream builds. Pass `-D warnings` in CI and hooks instead.

## Newer than your training data

- `let` chains in `if` and `while` (`if let Some(x) = a && x > 0 && let Ok(y) = b`) are
  stable in Rust 2024 (1.88+). Don't write nested `if let` pyramids.
- `std::sync::LazyLock` and `OnceLock` replace `lazy_static` and `once_cell` for most
  code.
- `std::fs::File::lock`, `try_lock`, `lock_shared`, and `unlock` are in std (1.89+).
  Don't add `fs2`/`fs4` just for basic file locks.
- `AsyncFn`, `AsyncFnMut`, and `AsyncFnOnce` closures are stable (1.85+). Prefer them
  over `Fn(...) -> Fut where Fut: Future<...>`.
- Trait object upcasting (`&dyn Sub` to `&dyn Super`) works natively (1.86+). Don't add
  `as_super` helper methods.
- `Vec::extract_if` and `HashMap::extract_if` (1.87-1.88) filter and remove in one pass
  without intermediate clones.

## Ownership and borrowing

- Don't `.clone()` just to satisfy the borrow checker; silent copies diverge on later
  mutation. Shorten borrows with blocks, move out of `&mut` with `std::mem::take`,
  `replace`, or `Option::take`, or split structs so disjoint fields can be borrowed
  separately (the compiler tracks disjoint fields within a function, not across
  `&mut self` methods).
- If a function stores or consumes an argument, take `T` by value rather than `&T` plus
  an internal `.clone()`.
- Keep `Rc`, `Arc`, `Box`, and `RefCell` out of public signatures. Take `&T`, `&mut T`,
  or `T`; for shared handles, wrap `Arc<Inner>` in a cheaply `Clone` struct.
- Prefer owned data (`String`, `PathBuf`, `Vec<T>`) in structs unless zero-copy
  borrowing is measured or required; a lifetime on a struct infects every caller.

## Types and APIs

- **Application vs. library code:** Keep application code direct (`String`/`&str`,
  concrete types, `anyhow`/`eyre`, no speculative traits or `impl Into<String>`). Apply
  the stricter API rules below to library crates.
- Don't put derivable trait bounds on struct definitions (`struct Good<T>`, not
  `struct Bad<T: Clone>`). Put bounds on the `impl` blocks that need them.
- Don't define a trait with one implementation just to organize code or fake OOP.
- Hand-written `Ord` must have matching hand-written `PartialEq`, `PartialOrd`, and
  `Hash` over the same fields; mixing derived `PartialEq` with custom `Ord` silently
  corrupts `BTreeMap`, `sort`, and `dedup`.
- Avoid `bool` flags in public or shared signatures; use a two-variant enum or separate
  methods.
- **Library errors:** Implement `Error + Send + Sync + 'static` (with `source()` for
  wrapped causes). Never expose `String`, `Box<dyn Error>`, or `anyhow::Error` in a
  library's public API, and avoid one crate-wide mega-enum that exposes impossible
  variants.
- **Visibility and evolution:** Keep fields private when types uphold invariants; widen
  to `pub(crate)` before `pub`; mark public enums and public-field structs
  `#[non_exhaustive]` unless the set is closed; make Cargo features additive with bare
  names (`serde`, `std`, never `no-std`).
- **Fallible teardown:** `Drop` must never panic, fail, or block. Provide
  `close(self) -> Result<()>` when teardown can fail and do best-effort cleanup in
  `Drop`.

## Concurrency and async

- Pin `Send` (and `Sync` where required) on public types and futures with a `const`
  assertion so refactors can't silently break callers.
- Never hold a `std::sync::Mutex` across `.await` or while calling user closures. Treat
  lock poisoning as fatal (`.lock().expect("...")`); don't silently recover corrupted
  state with `into_inner`.
- Move blocking I/O or long CPU work off async worker threads (`spawn_blocking`).
- Library code shouldn't spawn hidden threads or assume a specific async runtime unless
  it's explicitly tied to one.

## Unsafe

- Reach for `unsafe` only for FFI, benchmarked bottlenecks, or abstractions safe Rust
  cannot express. Every `unsafe` block needs a `// SAFETY:` comment stating why the
  invariants hold; every `unsafe fn` needs a `# Safety` doc section. Mark functions
  `unsafe` only for UB preconditions, never just because they are dangerous.
- Isolate `unsafe` in the smallest module that enforces its invariant (the module is the
  soundness boundary) and test it under Miri. Never use `transmute` to dodge lifetimes
  or `unsafe impl Send` to silence the compiler.

## Tests

- Test public APIs in `tests/` and private internals in `#[cfg(test)] mod tests`.
- Test observable behavior and invariants (round-trips, ordering, error paths), not
  restated constants or mocked internals.
