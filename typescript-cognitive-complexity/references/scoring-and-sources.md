# Cognitive-complexity scoring and sources

Use this reference to distinguish the Vortex Clippy gate from the TypeScript SonarJS rule. Verify
current target-repository state and current package documentation rather than assuming these
versions apply everywhere.

## Vortex committed behavior

For a Vortex checkout, inspect committed `HEAD` when working-tree changes are out of scope:

```bash
git show HEAD:rust-toolchain.toml
git show HEAD:Cargo.toml
git show HEAD:clippy.toml
git show HEAD:.github/workflows/ci.yml
git grep -n cognitive_complexity HEAD
```

At the behavior traced from Vortex:

- `rust-toolchain.toml` pins Rust and Clippy 1.91.0.
- `Cargo.toml` sets `[workspace.lints.clippy] cognitive_complexity = "deny"`.
- Member crates inherit workspace lints through their `[lints] workspace = true` entries.
- `clippy.toml` does not set `cognitive-complexity-threshold`.
- Clippy 1.91.0 therefore uses its default threshold of `25`.
- `.github/workflows/ci.yml` runs Clippy with all features and with default features, using
  `-D warnings`, and a final aggregation step fails the lint job.
- Local `#[expect(clippy::cognitive_complexity, reason = "...")]` attributes document intentional
  exceptions such as exhaustive integer dispatch and nested type-dispatch macros.

Relevant Vortex paths:

- `rust-toolchain.toml:1`
- `Cargo.toml:341`
- `clippy.toml:1`
- `.github/workflows/ci.yml:225`
- `vortex-compressor/src/builtins/dict/integer.rs:187`
- `encodings/alp/src/alp/decompress.rs:94`
- `vortex-array/src/aggregate_fn/fns/all_non_distinct/decimal.rs:12`

## Clippy 1.91.0 algorithm

Primary implementation:

- [Clippy cognitive_complexity source](https://github.com/rust-lang/rust-clippy/blob/rust-1.91.0/clippy_lints/src/cognitive_complexity.rs#L57-L170)
- [Clippy threshold default](https://github.com/rust-lang/rust-clippy/blob/rust-1.91.0/clippy_config/src/conf.rs#L570-L580)
- [Clippy diagnostic fixture](https://github.com/rust-lang/rust-clippy/blob/rust-1.91.0/tests/ui/cognitive_complexity.stderr)

Calculate a function's score as implemented:

1. Start at `1`.
2. Add `1` for every `if`.
3. Add `1` for a `match` with more than one arm.
4. Add `1` for each guarded match arm.
5. Count explicit `return` expressions, excluding immediately repeated return expressions in the
   expression traversal.
6. For a function returning Rust `Result`, subtract the return count. For other return types,
   subtract integer division `return_count / 2`. Apply the subtraction only when it does not
   exceed the current score.
7. Report only when `score > threshold`.

Additional scope behavior:

- Traverse the function body without including closure bodies in the containing score.
- Score closures independently when Clippy visits them as functions.
- Skip a function whose function span originates from macro expansion.
- Skip functions directly marked `#[test]`; do not assume every helper inside a test module is
  skipped.
- Normalize the body used for async functions before scoring.
- Format the diagnostic as
  `the function has a cognitive complexity of (score/threshold)`.

Do not claim that this implementation penalizes nesting depth. Nested `if` expressions add one
each, the same as sequential `if` expressions. Clippy's own documentation classifies the lint as a
restriction lint and says it should not be treated as a true measurement of human understanding:

- [Clippy's stated limitation](https://github.com/rust-lang/rust-clippy/blob/rust-1.91.0/clippy_lints/src/cognitive_complexity.rs#L15-L40)

## SonarJS TypeScript behavior

Use the maintained official package:

- [Official eslint-plugin-sonarjs installation and configuration](https://github.com/SonarSource/SonarJS/blob/master/packages/analysis/src/jsts/rules/README.md#installation)
- [SonarJS S3776 implementation](https://github.com/SonarSource/SonarJS/blob/master/packages/analysis/src/jsts/rules/S3776/rule.ts)
- [SonarJS S3776 configuration](https://github.com/SonarSource/SonarJS/blob/master/packages/analysis/src/jsts/rules/S3776/config.ts)
- [SonarJS nesting tests](https://github.com/SonarSource/SonarJS/blob/master/packages/analysis/src/jsts/rules/S3776/unit.test.ts#L505-L549)

SonarJS differs materially:

- Its default threshold is `15`.
- Structural control flow contributes `nesting + 1`.
- It handles JavaScript and TypeScript constructs including `if`, loops, `switch`, `catch`,
  conditional expressions, logical-expression sequences, and labeled `break` or `continue`.
- It reports only when `score > threshold`.
- Its diagnostic reports the function's score and allowed threshold; Sonar-integrated output can
  also identify individual contributions and nesting penalties.

The official tests demonstrate five nested `if` statements totaling `15`, while six total `21`.

## Mapping policy

Use these exact labels in conclusions:

- **Equivalent CI gate:** both analyzers report a per-function score and fail CI over a configured
  limit.
- **Equivalent numeric cap:** both configurations use the same limit number, but scores can differ.
- **Exact parity:** both implementations calculate the same score for mapped constructs.

Do not call a SonarJS configuration exact parity with Clippy. Implement and test a custom ESLint
rule when exact parity is a hard requirement.
