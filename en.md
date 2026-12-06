# Sublimation Omega Language Wiki (English)

**English** | [中文](zh)

Sublimation Omega is a language where guarantees live in source and are checked by the compiler. Programs compile to JavaScript, and propositions, preconditions and postconditions can be checked at compile time.

> This page and the whole English wiki were written against the current compiler on **2026-12-07**. Old `docs/` may be stale; where they disagree, this wiki follows measured compiler behavior.

## Reading order

1. [Getting started](en-getting-started): install Rust / Node and run your first program.
2. [Basics](en-language-basics): values, `var`, `do`, operators.
3. [Functions](en-language-functions): bodies, generics, lambdas, trailing lambdas.
4. [Types](en-language-types): primitives, structs, unions, generics.
5. [Pattern matching](en-language-pattern-matching): `when`, `is`, guards, exhaustiveness.
6. [Contracts](en-language-contracts) and [Proofs](en-language-proofs): pre/postconditions, `∵ ∴`, strategies.
7. [Modules](en-language-modules) and [IO](en-language-effects): directory modules, `mount`, `do` / `<-`.
8. [Standard library](en-guides-standard-library), [Common errors](en-guides-errors), [Current limitations](en-guides-limitations).

## Pages

| Page | Content |
|---|---|
| [Getting started](en-getting-started) | install, `check` / `emit` / `build`, run |
| [Basics](en-language-basics) | comments, values, variables, strings, operators, `do` |
| [Functions](en-language-functions) | declarations, generics, lambdas, receivers |
| [Types](en-language-types) | `Nat` / `Int` / `Rat`, structs, unions, tuples |
| [Pattern matching](en-language-pattern-matching) | `when`, `is`, guards, type arms, exhaustiveness |
| [Traits and extensions](en-language-traits) | traits, witnesses, generic constraints, inheritance |
| [Contracts](en-language-contracts) | pre/postconditions, `$` / `$n`, struct constraints |
| [Proof statements](en-language-proofs) | `axiom`, `∵ ∴`, strategies, `@theorem` |
| [Modules](en-language-modules) | directory modules, `.settings`, `.subs` |
| [IO and do](en-language-effects) | `IO[T]`, `do`, `<-`, files / stdin |
| [Standard library](en-guides-standard-library) | `List` / `Option` / `Result` / `Set` / `Map` / `Math` / `String` |
| [Common errors](en-guides-errors) | measured error codes, messages and fixes |
| [Current limitations](en-guides-limitations) | measured unsupported constructs and workarounds |
| [Command-line tools](en-tools-cli) | `subl-frontend` / `subl-backend-js` |
| [Examples](en-tools-examples) | `examples/` tour and how to run |

## Smallest program

```subl
fun main(): IO[Null] = print("hello")
```

```powershell
cargo run -q -p subl-frontend -- emit examples/hello.subl -o hello.sir
cargo run -q -p subl-backend-js -- build hello.sir -o dist
node dist/main.mjs
```

Expected output:

```text
hello
```

## Why this wiki is trustworthy

- Every language feature has at least one example that was actually run.
- Examples were verified with the frontend, the JS backend, and `node` — not inferred by reading source alone.
- Features that failed or are uncertain are not presented as supported; they live in [Current limitations](en-guides-limitations).
- Each page ends with its probe directory and verification command. Probes live under `target/wiki-verify/` (git-ignored).

Reference entry points:

- Repository [README](https://github.com/inline-function/SublimationOmega/blob/master/README.md)
- [examples/](https://github.com/inline-function/SublimationOmega/tree/master/examples)
- [tests/conformance/](https://github.com/inline-function/SublimationOmega/tree/master/tests/conformance)
