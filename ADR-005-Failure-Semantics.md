# ADR-005 — Failure Semantics of Distributed Computation

[Русский](ADR-005-Failure-Semantics-RU)

**Status: Draft — deferred pending discussion.**

GLOBAL_ACK describes successful completion, but not failure.

Consider distinguishing computation errors, executor failures, and transport failures; the states ACTIVE, COMPLETED, FAILED, and UNKNOWN; and the events FAIL and GLOBAL_FAIL. Failure detection, accounting, and recovery are separate concerns. Preserve the existing responsibility boundaries between Go, Elixir, and Prolog.

Open questions: retries, timeouts, cancellation of remaining branches, side effects, and state recovery.

**Principle: failure semantics are independent of the recovery strategy.**

No decision has been adopted or implemented.
