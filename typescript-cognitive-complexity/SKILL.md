---
name: typescript-cognitive-complexity
description: Trace cognitive-complexity behavior from repository source and CI, explain exact scoring and thresholds with primary references, and reproduce the quality gate in JavaScript or TypeScript with ESLint, SonarJS, or a custom rule. Use when investigating cognitive-load diagnostics, nested-function complexity, Clippy cognitive_complexity failures, porting a Rust complexity policy to TypeScript, adding a complexity CI gate, or comparing Clippy and SonarJS scores.
---

# TypeScript Cognitive Complexity

Trace the implemented metric before recommending or changing tooling. Keep the metric, threshold,
lint severity, and CI enforcement as separate facts.

Read [references/scoring-and-sources.md](references/scoring-and-sources.md) whenever the request
mentions Vortex, Clippy, exact score parity, SonarJS, or nested-control-flow scoring.

## Workflow

### 1. Establish the requested outcome

- For an explanation, audit, or diagnosis, inspect and report without modifying files.
- For a build or configuration request, implement the smallest complete change and validate it.
- When told to ignore working-tree changes, inspect committed content with `git show HEAD:<path>`
  and `git grep ... HEAD`; do not derive facts from the diff or uncommitted files.
- Separate confirmed source behavior from any cross-language mapping that requires a design choice.

### 2. Trace the existing gate

Search with `rg` or committed-tree equivalents for:

```text
cognitive
complexity
clippy
eslint
sonar
```

Resolve all of the following before answering:

1. Analyzer and pinned version or toolchain.
2. Rule name and lint severity.
3. Configured threshold, or the analyzer's version-specific default when no override exists.
4. Package or workspace inheritance required for the rule to apply.
5. Exact CI command and how its exit status fails the job.
6. Local suppressions, their reasons, and whether tests or generated code are excluded.
7. The implementation that calculates and formats the score.

Do not describe a metric as nesting-sensitive unless its implementation adds a nesting penalty.
Do not infer the threshold from examples or from the rule name.

### 3. Choose the TypeScript target deliberately

Use these branches:

- **Same developer and CI experience:** configure
  `eslint-plugin-sonarjs` and `sonarjs/cognitive-complexity`.
- **Nesting-sensitive complexity:** use SonarJS's algorithm and documented default threshold unless
  the repository already defines a policy.
- **Copy Vortex's numeric cap:** configure SonarJS with `25`, but state that this copies only the
  cap, not Clippy's score.
- **Exact Clippy score parity:** implement a custom ESLint rule. First document mappings for Rust
  `match`, guarded arms, closures, explicit returns, `Result`, macro expansion, and `#[test]`.
  TypeScript has no automatic one-to-one mapping for all of these constructs.

Never present SonarJS and Clippy scores as numerically comparable.

### 4. Configure an existing TypeScript repository

Inspect the package manager, lockfile, ESLint major version, TypeScript parser, flat versus legacy
config, package scripts, and CI workflow. Preserve the established conventions.

Verify current installation and configuration syntax against the official
`eslint-plugin-sonarjs` package or SonarJS repository before editing because supported Node and
ESLint versions can change.

For an existing ESLint 9 flat config that already parses TypeScript, add only the focused rule:

```js
import sonarjs from "eslint-plugin-sonarjs";

export default [
  // Existing TypeScript configuration.
  {
    files: ["**/*.{ts,tsx}"],
    plugins: { sonarjs },
    rules: {
      "sonarjs/cognitive-complexity": ["error", 15],
    },
  },
];
```

Use `15` for SonarJS's standard threshold. Replace it with `25` only when explicitly copying
Vortex's numeric cap or when the target repository chooses that policy.

Install dependencies with the repository's package manager and update its existing lockfile. Do
not switch package managers or replace the entire ESLint configuration to add one rule.

### 5. Enforce the rule in CI

Prefer the repository's existing lint script and workflow. When none exists, use the minimal gate:

```json
{
  "scripts": {
    "lint": "eslint . --max-warnings=0"
  }
}
```

Run the package manager's immutable install command followed by its lint script. Keep the
complexity rule at error severity; use `--max-warnings=0` only when the repository wants all
warnings treated as failures.

### 6. Handle exceptions locally

Refactor ordinary over-limit functions before suppressing the rule. Allow a narrow exception for
generated dispatch, exhaustive type expansion, or intentionally centralized control flow only
when the repository accepts it. Require a reason:

```ts
// eslint-disable-next-line sonarjs/cognitive-complexity -- generated exhaustive dispatcher
function dispatchGeneratedCases() {
  // ...
}
```

Avoid file-wide or global disablement for a single function.

### 7. Validate

Run the narrowest relevant checks:

1. Print or inspect the resolved ESLint configuration for a representative `.ts` file.
2. Run ESLint on the changed configuration and representative source files.
3. Exercise one below-threshold and one above-threshold nested function when introducing the gate.
4. Confirm that the diagnostic includes the actual score and threshold and that CI receives a
   nonzero exit code for a violation.
5. Run the target repository's normal lint command.
6. Finish with the repository's diff or formatting check when files changed.

For an exact custom rule, add rule tests for every construct in the documented mapping and for the
boundary condition `score == threshold` versus `score > threshold`.

## Reporting

Lead with the effective analyzer, score algorithm, threshold, and CI result. Cite repository files
with paths and line numbers and upstream behavior with versioned primary-source links. Explicitly
state whether the TypeScript setup reproduces:

- the CI experience,
- the numeric cap, or
- the exact scoring algorithm.

List checks run and any checks that could not run.
