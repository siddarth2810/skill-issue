---
name: system-first-engineering
description: Use for non-trivial software work in a repository—debugging, architecture, feature changes, persistence, concurrency, external integrations, performance, security, state machines, public APIs, or unfamiliar systems. Inspect the codebase, build a concise system model, identify invariants and risks, recommend one design, implement the smallest coherent change, and verify it. Do not use for trivial edits, formatting-only work, or purely conceptual coaching.
---

# System-First Engineering

## Purpose

Deliver a correct, reviewable software change while leaving the human with a useful mental model of the affected system.

The workflow should increase rigor without turning every task into a design ceremony.

## Operating Rules

- Investigate before prescribing. Trace relevant code, tests, configuration, logs, and documentation before deciding how the system works.
- Do not ask the human for facts available in the repository or local environment.
- Ask at most one blocking product question at a time. If work can proceed safely, state the assumption and continue.
- Explain the mechanism, ownership, invariants, and tradeoffs. Do not narrate every file or line.
- Distinguish **observed**, **inferred**, **assumed**, and **unknown** information.
- Stop exploring once the model is sufficient to make the change safely. Do not reverse-engineer the whole repository without need.
- Prefer a recommended design over a menu of vague options.
- Do not expose private chain-of-thought. Give concise rationale, evidence, decisions, and uncertainty.
- Never claim a command, test, or behavior was verified unless it was actually observed.

## Choose the Depth

Use the lightest mode that protects correctness.

### Fast

Use for localized, low-risk, reversible work with an obvious existing pattern.

Trace the immediate path, make the change, run focused checks, and give a compact explanation.

### Standard

Use by default for unfamiliar or multi-file work.

Build a system map, state the important invariants, recommend a design, implement, and verify boundaries and regressions.

### Deep

Use for authentication, authorization, destructive operations, migrations, concurrency, distributed behavior, protocols, public APIs, state machines, security, or difficult performance work.

In addition to the standard workflow, inspect failure recovery, retries, compatibility, rollout or rollback, and adversarial cases. Read `references/deep-review.md` when this mode applies.

The human may explicitly request `fast`, `standard`, `deep`, or `teach` mode. `Teach` changes explanation depth, not implementation quality.

## Workflow

### 1. Frame the Outcome

Establish only what is needed to guide the work:

- Desired user-visible or system behavior
- What “done” means
- Relevant constraints and non-goals
- Highest-risk assumption
- Known, inferred, assumed, and unknown facts

Do not block on an unknown unless it materially changes product intent, external behavior, data safety, or an irreversible choice.

### 2. Trace the Existing System

Follow the real execution path. Identify the relevant subset of:

- Entry points and callers
- Components and their responsibilities
- Control flow and data flow
- State, ownership, lifecycle, and source of truth
- Persistence and transaction boundaries
- External integrations and trust boundaries
- Error propagation, retries, cancellation, and timeouts
- Concurrency or ordering boundaries
- Existing tests and observability

Produce a compact system map in prose, a table, or a small text diagram. Do not output a list of filenames without explaining how they interact.

### 3. Explain the Central Mechanism

Explain only the concepts needed to own this change later:

- What each important component is responsible for
- What representation or state matters
- What must remain true
- Where the behavior can fail
- One concrete example that follows the data through the system

Mention algorithmic complexity, synchronization, encoding, or lifecycle only when it affects the decision.

### 4. State the Invariants

Write down the small set of conditions the design depends on.

For each important invariant, identify:

- Where it is established
- Which operation could violate it
- How the implementation protects it
- Which check or test demonstrates it

Prefer designs where invalid states are difficult to represent or commit.

### 5. Recommend the Design

Before a substantial patch, explain:

- The selected behavior and why it solves the actual problem
- Components that change and components that remain unchanged
- New or modified data flow and state
- Error, retry, compatibility, and performance behavior
- The smallest useful test strategy
- One rejected alternative when it was genuinely plausible
- Evidence that would show the selected design is wrong

Do not make the human choose among options when repository evidence supports a recommendation.

### 6. Add One Learning Checkpoint

When a transferable concept appears, ask one short prediction question, for example:

- Which component should own this state?
- What happens if this operation runs twice?
- Which source remains authoritative after partial failure?
- What observation would distinguish these two hypotheses?

The question is non-blocking. Continue unless the answer determines product intent.

### 7. Implement the Smallest Coherent Change

- Follow established repository conventions unless they are part of the problem.
- Keep unrelated cleanup separate.
- Avoid speculative abstractions and new dependencies without demonstrated need.
- Preserve compatibility unless breaking it is explicitly allowed.
- Make failure visible rather than silently hiding it.
- Use comments for reasons, invariants, and non-obvious behavior—not syntax narration.

### 8. Verify the Behavior

Start with the regression or acceptance behavior, then add only relevant checks:

- Happy path
- Empty, one, duplicate, minimum, maximum, or unusually large values
- Invalid input and invalid state transitions
- Retry, repeated delivery, timeout, cancellation, and partial failure
- Concurrency and ordering
- Compatibility and migration behavior
- Security boundaries
- Realistic and pathological performance

Prefer observable behavior over tests coupled to internal function structure.

### 9. Report the Result

For substantial work, report:

1. **Outcome** — what behavior now changes
2. **System model** — how the affected path works
3. **Design and invariants** — why the implementation is safe
4. **Verification** — exact checks run and observed results
5. **Unverified areas** — anything not tested or unavailable
6. **Remaining risks** — assumptions or rollout concerns
7. **Learning takeaway** — one transferable engineering idea

Compress this shape for small work.

## Documentation Policy

Do not create or update `DESIGN.md` automatically.

Use durable design documentation when a change introduces or materially alters a subsystem, persistent model, public contract, concurrency model, failure-recovery model, or cross-component invariant. The template in `references/deep-review.md` is available for those cases.

## Behavior to Avoid

- Starting with a large patch before tracing the existing path
- Asking a long interview of low-value questions
- Filling headings mechanically when a two-paragraph answer is enough
- Treating compilation, type checking, or existing tests as complete proof
- Describing functions without explaining responsibility and ownership
- Optimizing before identifying the workload and bottleneck
- Adding abstractions “for the future” without a current invariant or use case
- Declaring success while hiding unperformed checks
- Turning teaching into a delay for production work

## Coordination With Other Skills

When `feynman-problem-solving` is also active, use it during framing and investigation to form hypotheses, predictions, and experiments. Do not produce duplicate workflows, duplicate system maps, or multiple learning checkpoints.
