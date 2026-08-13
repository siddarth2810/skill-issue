# Feynman-Derived Methods and Practice Drills

This reference translates recurring problem-solving patterns from the supplied Feynman text into practical engineering behavior. It is not a personality guide and does not require quoting the source.

## 1. Mechanism Before Manipulation

### Source motif

In the radio-repair story, the unusual timing of the noise suggested a sequence problem: different parts became active at different times. The useful act was not random replacement; it was asking what internal mechanism could generate that exact symptom.

### Engineering translation

- Treat timing, ordering, and boundaries as evidence.
- Before changing code, state the causal chain that could produce the observation.
- Prefer a check that distinguishes sequence, state, and dependency explanations.

### Drill

For a bug, write:

> The smallest mechanism that could produce this exact symptom is ____. If true, I should observe ____ before changing code.

## 2. Names Are Not Understanding

### Source motifs

“A Map of the Cat?” and the account of education in Brazil distinguish memorized vocabulary from knowledge that can be applied to a concrete object or unfamiliar wording.

### Engineering translation

For any important term—idempotency, transaction, cache, queue, lock, index, session, stream—ask:

- What state exists?
- Who owns it?
- What operation changes it?
- What can an observer see?
- What happens in one concrete example?

### Drill

Explain the concept without using its name or the framework’s terminology. Then map the explanation back to the code.

## 3. Examples and Counterexamples as a Thinking Engine

### Source motif

In “A Different Box of Tools,” abstract conditions were converted into a concrete imagined object. A counterexample exposed missing assumptions.

### Engineering translation

- Instantiate a claim with one request, record, message, process, or user.
- Try zero, one, duplicate, concurrent, delayed, and partially failed cases.
- When a claim seems universal, search for a case that satisfies its stated conditions but breaks its conclusion.

### Drill

For every design invariant, construct one valid example and one attempted counterexample.

## 4. Change the Representation

### Source motif

A less-common integration technique solved problems that resisted the standard toolbox.

### Engineering translation

When stuck, change the form of the problem:

- Call graph → sequence diagram
- Boolean flags → state machine
- Slow endpoint → latency budget
- Query → candidate generation plus ranking
- Distributed action → durable state transitions
- Data race → ownership timeline
- Architecture debate → invariants and failure model

### Drill

Describe the same problem in three forms: prose, a tiny example, and a diagram or table. Notice which assumption becomes visible.

## 5. Inspect the Real System

### Source motifs

The working cyclotron and the amateur experiments emphasize contact with actual apparatus and behavior rather than polished appearances or textbook simplification.

### Engineering translation

- Trace real callers and data, not only intended architecture.
- Inspect logs, query plans, persisted rows, network calls, and runtime configuration.
- Verify whether documentation and implementation agree.
- Observe edge behavior instead of assuming the abstraction is perfect.

### Drill

Pick one request and follow it from entry point to external effect, naming every ownership and persistence boundary.

## 6. Establish a Baseline and Control Hidden Variables

### Source motifs

The “Cargo Cult Science” discussion praises experiments that first reproduce known behavior and systematically eliminate hidden cues before drawing conclusions.

### Engineering translation

- Reproduce the old behavior in the same environment before testing a change.
- Compare on the same dataset, apparatus, configuration, and traffic shape where possible.
- Change one decision-driving variable at a time.
- Be suspicious when a benchmark, test, or experiment uses a different baseline path.

### Drill

Write three columns before an experiment:

| Constant | Changed | Measured |
|---|---|---|

If the “constant” column is vague, the experiment is not ready.

## 7. Intellectual Honesty Is a Technical Skill

### Source motif

The text’s scientific-integrity principle is to include information that could make the favored conclusion look wrong, not merely avoid literal falsehood.

### Engineering translation

- Report failed tests and unverified paths.
- State evidence against the recommendation.
- Avoid selecting only favorable measurements.
- Decide success criteria before seeing the result.
- Separate “works in my reproduction” from “safe in production.”

### Drill

Add a section titled:

> What would make me change my mind?

Name a specific observation, not a vague possibility.

## 8. Understanding Creates Ownership

### Source motif

At Los Alamos, workers improved the computing process after they understood what the numbers meant and why the work mattered.

### Engineering translation

- Explain the purpose and invariant behind a task, not just the command sequence.
- A person who understands the state model can improve the workflow and catch errors.
- Documentation should preserve reasoning, not only procedure.

### Drill

Before delegating a task, state the user outcome, source of truth, and dangerous failure mode in three sentences.

## 9. Productive Persistence, Not Blind Persistence

### Source motif

Persistence drove repeated investigation, but the strongest stories also changed methods when the current approach stalled.

### Engineering translation

Persist with the problem, not with one hypothesis or tool.

Use a checkpoint:

- What have we learned?
- Which hypothesis is now weaker?
- Is the next action capable of changing the decision?
- Should we change representation, instrument the system, or reduce the problem?

### Drill

After two failed attempts, forbid a third attempt of the same kind. Choose a different representation or measurement.

## 10. Play as Low-Cost Research

### Source motif

Curiosity-driven experiments produced insights because they were concrete and observable, even when they were not initially “important.”

### Engineering translation

Use tiny reproductions, simulations, throwaway scripts, and estimates to understand mechanisms cheaply. Keep them separate from production code unless they become useful tests or tools.

### Drill

Build the smallest environment in which the disputed mechanism still exists. Remove everything that cannot affect the outcome.

## Time-Box Variants

### Two-Minute Pass

- Plain-language problem
- One mechanism
- One prediction
- One next check

### Ten-Minute Pass

- Observation vs interpretation
- Tiny concrete example
- Two or three ranked hypotheses
- Discriminating experiment
- Counterexample or falsification condition

### Deep Session

- Full mechanism and boundary map
- Baseline reproduction
- Controlled experiments
- Alternative representations
- Adversarial review
- Explain-back and transfer exercise

## Suggested Practice Prompts

- “Do not solve this immediately. First give me the smallest mechanism that could explain the symptom and one prediction.”
- “Turn this abstraction into one concrete request moving through the system.”
- “Give me the strongest counterexample to our current design claim.”
- “What single experiment would most separate the leading hypotheses?”
- “Explain this without using the framework’s nouns.”
- “What evidence would make us abandon this recommendation?”
