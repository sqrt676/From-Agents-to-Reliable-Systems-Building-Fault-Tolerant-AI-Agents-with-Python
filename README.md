# From Agents to Reliable Systems: Building Fault-Tolerant AI Agents with Python

**PyCon US 2027 | 30-minute Talk | Architecture and demo companion**

A multi-step agent can look impressive in a notebook and still fail in ordinary production conditions. A tool times out. A worker restarts. An external operation succeeds but its acknowledgement is lost. The agent retries, and suddenly the same action has happened twice.

This project explores how to make Python agent workflows recover from failures without losing state or repeating important side effects.

> **Project status:** This README documents the proposed talk demonstration and design decisions. Match the repository's implementation status and run instructions to code actually present before publishing. No completed demo or test results are claimed here.

## The failure-driven story

| Failure | Naive behavior | Pattern to explore |
| --- | --- | --- |
| Tool request times out | Retry forever or abandon work | Bounded retries and error classification |
| Tool succeeds but acknowledgement is lost | Repeat an operation accidentally | Idempotency keys and side-effect-aware recovery |
| Worker restarts mid-workflow | Start the whole run again | Durable state and resumable execution |
| Tool output is invalid | Continue with bad state | Schema validation and explicit failure handling |
| A sensitive action needs approval | Agent proceeds automatically | Human-in-the-loop control and audit trail |

## Python and platform concepts

- **Python:** Tool interfaces, exceptions, retries, state validation, and tests.
- **LangGraph:** Agent state transitions and checkpoint-oriented graph execution.
- **Temporal:** Durable workflow execution, retries, and recovery across worker restarts.
- **MCP:** A standard interface for connecting tools; it does not by itself provide durable execution.

These technologies have different responsibilities. The goal is to show where reliability guarantees come from, rather than suggesting that installing a framework makes an agent fault tolerant.

## Conceptual execution flow

```text
User request
    |
Python agent / state machine
    |
Tool request with operation ID ----> External tool or mock API
    |                                     |
    |<---------- result / timeout --------|
    |
Record state and decide: continue, retry, resume, or request approval
    |
Final outcome + trace of what happened
```

A durable workflow engine may coordinate these steps. The implementation must distinguish recording workflow state from controlling a real external side effect.

## Minimal idempotency example

This tiny SQLite example illustrates a local idempotency record, not a complete distributed transaction guarantee:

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

In a real workflow, the operation ID must be stable across retries, storage must survive process restarts, and the external system must support idempotency or reconciliation. A local database record alone cannot guarantee exactly-once external execution.

## Proposed demonstration sequence

1. **Happy path:** An agent completes a multi-step task.
2. **Injected timeout:** The mock external tool processes an operation, but the client does not receive acknowledgement.
3. **Naive retry:** The tool is called again without deduplication.
4. **Recovery:** Use stable operation identifiers, persisted progress, and bounded retries.
5. **Tests:** Assert the workflow reaches a consistent outcome and identify ambiguous cases requiring human intervention.

The demo should use mock or synthetic operations. It must not trigger real financial transactions, emails, or other consequential external actions.

## What to measure

- Successful completion and recovery rate for each injected failure.
- Number of tool executions versus logical operations.
- Duplicate side effects prevented or detected.
- Execution time, retry count, and recovery duration.
- Cases that cannot be reconciled automatically.

Measurements must include the test scenario, configuration, and exact code revision.

## Planned repository additions

- Minimal agent state machine and mock tool service.
- Deterministic fault injection for timeout and worker-restart scenarios.
- Checkpoint or durable-workflow examples with clearly separated responsibilities.
- Unit and repeatable integration tests.
- Diagrams and instructions for reproducing the demo locally.

## Boundaries and limitations

Retries are not inherently safe. Checkpoints are not the same as external side-effect guarantees. Idempotency often depends on the external API contract. Human approval may be needed when an operation has an ambiguous outcome.

Examples should be independent of internal employer infrastructure and use mock or publicly shareable data.

## Conference context

- **Event:** PyCon US 2027
- **Format:** Talk (30 minutes)
- **Topic:** Python, AI agents, distributed systems, DevOps, and reliability
- **Author:** Sumit Pandey ([@sqrt676](https://github.com/sqrt676))
