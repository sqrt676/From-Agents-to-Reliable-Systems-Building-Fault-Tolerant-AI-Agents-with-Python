# From Agents to Reliable Systems: Building Fault-Tolerant AI Agents with Python

**PyCon US 2027 · 30-minute Talk**

## Why impressive agents still fail

A multi-step agent can work perfectly in a notebook and become unreliable at its first production boundary: a tool times out, a worker restarts, or an external operation succeeds before its acknowledgement is lost.

A naive retry turns one logical operation into two side effects. A missing checkpoint starts the workflow from the beginning. Invalid tool output silently corrupts downstream state. These failures are not edge cases—they define the engineering discipline required to turn agent demonstrations into dependable systems.

This project explores the patterns that make Python agent workflows resilient: bounded retries, stable operation identities, persisted state, validation, explicit recovery paths, and human control for ambiguous outcomes.

## Reliability has system boundaries

```text
User intent
    │
    ▼
Agent state machine
    │
    ├── validate input and tool schema
    ├── record operation identity
    ├── classify execution outcome
    └── decide: continue, retry, resume, or escalate
          │
          ▼
External tool or mock service
          │
          ├── success
          ├── timeout / lost acknowledgement
          └── invalid or partial response
```

The key architectural distinction is that workflow state and external side effects are separate concerns. Persisting a checkpoint does not cancel an operation. A retry does not become safe without an operation contract that supports deduplication or reconciliation.

## Failure-driven architecture

| Boundary failure | Uncontrolled behavior | Reliability pattern |
| --- | --- | --- |
| Tool timeout | Infinite retries or abandoned state | Bounded retries with classified outcomes |
| Lost acknowledgement | Duplicate external operation | Stable idempotency keys |
| Worker restart | Workflow re-executes from scratch | Durable checkpoints and resume logic |
| Invalid tool output | Bad state propagates downstream | Schema validation and typed failure states |
| Ambiguous side effect | Agent proceeds automatically | Reconciliation or human approval |
| Sensitive operation | Autonomous execution | Explicit authorization and audit trail |

Reliability is not a framework feature supplied automatically by installing LangGraph or Temporal. It emerges from contracts, state transitions, evidence, and deliberate handling of uncertain outcomes.

## The execution contract

A robust agent should distinguish at least these states:

```text
PENDING → RUNNING → COMPLETED
                  ↘ RETRYABLE_FAILURE
                  ↘ TERMINAL_FAILURE
                  ↘ UNKNOWN_OUTCOME
                         │
                         ├── reconciled
                         └── needs approval
```

Every side-effecting request should carry an operation identity that remains stable across retries and process restarts. Every transition should preserve enough state to explain how the workflow reached its current outcome.

## Idempotency in a small, local example

The following SQLite pattern demonstrates one local deduplication mechanism. It illustrates the contract; it is not a claim of distributed exactly-once execution.

```python
import sqlite3

with sqlite3.connect(":memory:") as db:
    db.execute(
        "CREATE TABLE operations (operation_id TEXT PRIMARY KEY, result TEXT NOT NULL)"
    )

    def record_once(operation_id: str, result: str) -> str:
        db.execute(
            "INSERT OR IGNORE INTO operations (operation_id, result) VALUES (?, ?)",
            (operation_id, result),
        )
        db.commit()
        row = db.execute(
            "SELECT result FROM operations WHERE operation_id = ?", (operation_id,) 
        ).fetchone()
        return row[0]

    assert record_once("demo-001", "created") == "created"
    assert record_once("demo-001", "created-again") == "created"
```

In a real system, storage durability, external API support, stable operation identifiers, and reconciliation must work together. Exactly-once side effects require both a workflow guarantee and an external execution contract.

## Framework roles

- **Python:** State machines, exceptions, validation, retry policy, and testable tool adapters.
- **LangGraph:** Agent state transitions and checkpoint-oriented graph execution.
- **Temporal:** Durable workflow coordination, retry scheduling, and resumable activity execution.
- **MCP:** A standard tool interface, with reliability supplied by surrounding state and execution logic.

These tools solve different parts of the system. Their value lies in making state, retries, and recovery policies explicit rather than hidden inside prompt logic.

## Demonstration journey

1. **Happy path:** a multi-step mock operation completes successfully.
2. **Timeout injection:** the external operation succeeds while the acknowledgement disappears.
3. **Naive retry:** the logical operation is submitted a second time.
4. **Recovery:** stable identities and persisted progress produce one consistent outcome.
5. **Worker restart:** execution resumes at the latest checkpoint instead of restarting.
6. **Human control:** an ambiguous result is surfaced for reconciliation rather than guessed through.

The demonstration uses only mock or synthetic operations. It never needs to trigger real financial transactions, messages, or other consequential side effects.

## Signals worth measuring

- Logical operations versus tool executions.
- Duplicate side effects prevented or detected.
- Recovery and successful-completion rates.
- Retry count, latency, and recovery duration.
- Checkpoint and restart behavior.
- Outcomes that require reconciliation or approval.

A benchmark should include the injected fault, configuration, code revision, and result trail—not only the successful happy path.

## Operating principles

- Bounded retries are safer than endless retries.
- State should be explicit, typed, persisted, and inspectable.
- Timeouts are uncertain outcomes, not necessarily failures.
- Side effects require identity, verification, or an external deduplication contract.
- Human approval is a reliability mechanism, not a user-interface afterthought.
- Mock boundaries make fault injection deterministic and reproducible.

## Scope and safety

Retries are not inherently safe. Checkpoints do not guarantee external exactly-once execution. Idempotency depends on API contracts, and ambiguous outcomes may require human judgment.

Examples should remain independent of internal infrastructure and use mock or publicly shareable data.

## Conference context

- **Event:** PyCon US 2027
- **Format:** 30-minute talk
- **Topic:** Python, AI agents, distributed systems, DevOps, and reliability
- **Author:** Sumit Pandey ([`@sqrt676`](https://github.com/sqrt676))
