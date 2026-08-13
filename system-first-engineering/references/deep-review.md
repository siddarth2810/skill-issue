# Deep Review Reference

Read this reference only for high-risk or architecturally significant work.

## Review Order

### 1. Model

- Does the implementation match the actual component and data-flow model?
- Is responsibility located in the component that owns the relevant state or policy?
- Did the change accidentally create a second source of truth?

### 2. Invariants

- What must remain true before, during, and after the operation?
- Can invalid or partially initialized state become externally visible?
- Which invariant depends only on programmer discipline and could be structural instead?

### 3. State and Lifecycle

- Who creates, reads, mutates, persists, caches, and deletes the state?
- Can it become stale, leaked, duplicated, orphaned, or partially updated?
- What survives restart, deploy, retry, or failover?

### 4. Failure and Recovery

- What happens if the process stops after each meaningful step?
- Can the operation be retried safely?
- Can the system report success before the intended effect is durable?
- Are timeouts and cancellation propagated or ignored?
- Is compensation, cleanup, reconciliation, or manual repair required?

### 5. Concurrency and Ordering

- Can two callers perform the operation simultaneously?
- Are there lost updates, duplicate work, stale reads, races, deadlocks, or ordering assumptions?
- Is deduplication scoped to the correct logical operation?
- Does a lock protect the actual shared resource, and what releases it after failure?

### 6. Compatibility

- Can old data, old clients, and mixed-version processes still operate?
- Is the migration expand-and-contract when required?
- Are serialized formats, event schemas, and public APIs versioned safely?
- Is rollback possible after new data has been written?

### 7. Security

- Where are the trust boundaries?
- Is authentication distinct from authorization?
- Can a caller access data outside its tenant or role?
- Are untrusted inputs bounded and parsed safely?
- Could the change expose secrets, permit injection, or create denial-of-service work?

### 8. Performance

- Which operation dominates latency, CPU, memory, network, or database work?
- Does work scale with total corpus size, active items, retries, or fan-out?
- Are there repeated queries, unbounded collections, unnecessary serialization, or N+1 paths?
- Was the relevant workload measured rather than guessed?

### 9. Operability

- Can an operator tell whether the operation is queued, running, partial, failed, or complete?
- Are logs and metrics tied to a stable request, job, actor, or resource identifier?
- Is there a safe way to inspect, retry, cancel, or repair the operation?
- Does graceful shutdown leave durable work recoverable?

## Adversarial Questions

Use the relevant subset:

- What assumption is most likely false?
- What input makes this implementation behave worst?
- What happens at zero, one, and the maximum supported size?
- What happens if it runs twice?
- What happens if it stops halfway?
- What happens if two instances run it simultaneously?
- What happens if a dependency is slow, unavailable, stale, or inconsistent?
- What state survives a restart?
- What grows without a bound?
- Could an old client or record break this path?
- Could success be reported without completing the intended outcome?
- Which single test catches the most dangerous plausible bug?
- Is there a simpler design with fewer states or weaker coupling?

## QA Matrix

Choose tests by invariant and failure model, not by checklist completion.

| Area | Useful checks |
|---|---|
| Regression | Reproduce the old failure; demonstrate the new behavior |
| Boundaries | Empty, one, duplicate, min, max, large, malformed |
| State transitions | Valid, invalid, repeated, and out-of-order transitions |
| Failure injection | Dependency error, timeout, partial write, restart, cancellation |
| Concurrency | Simultaneous callers, duplicate delivery, contention, ordering |
| Compatibility | Old data, old client, mixed versions, rollback |
| Security | Role and tenant boundaries, untrusted input, resource exhaustion |
| Performance | Representative workload and pathological workload |
| Operability | Status, logs, metrics, repair, retry, graceful shutdown |

For each important test, state the invariant or failure mode it demonstrates.

## Durable `DESIGN.md` Template

Use this only when the design will help a future engineer own a significant system.

```markdown
# Design: <system or feature>

## Purpose
What problem does the system solve?

## Non-goals
What is intentionally outside its responsibility?

## Mental model
How should an engineer reason about it?

## Architecture
What are the major components and ownership boundaries?

## Data flow
How does information move through the system?

## State and data structures
Where does state live, how is it represented, and who owns it?

## Invariants
What must always remain true?

## Algorithms
What important algorithms or non-obvious implementation choices exist?

## Failure and recovery model
How can it fail, retry, reconcile, or be repaired?

## Concurrency model
What can happen simultaneously and how is correctness maintained?

## Compatibility and rollout
What migration, versioning, deployment, and rollback constraints exist?

## Performance model
What dominates time, memory, storage, and network cost?

## Security model
What are the trust and authorization boundaries?

## Alternatives considered
Which real alternatives were rejected, and why?

## Testing and observability
How are invariants demonstrated and operation health observed?

## Open questions
What remains uncertain or likely to change?
```

The document should explain ideas and constraints, not restate file and symbol names.
