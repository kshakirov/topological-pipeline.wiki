# Technical Debt

[Русская версия](Technical-Debt-RU)

## Generator may stall when TCP disconnects

**Status:** Open · [Generator node #9](https://github.com/kshakirov/topological-pipeline/issues/9)

If the TCP connection closes while the pending window is full, the generator can keep waiting for a GLOBAL_ACK that will never arrive. The ACK reader must report EOF or a terminal read error to the runtime so the generator can stop without waiting for pending entries to clear. Reconnect and retry are out of scope.

Acceptance: disconnect TCP with a full pending window and verify that the generator runtime exits without receiving an ACK.

## Deferred checks and issue cleanup

- [#7](https://github.com/kshakirov/topological-pipeline/issues/7) — verify GLOBAL_ACK on a branching computation and update the DATA description for UUIDs.
- [#8](https://github.com/kshakirov/topological-pipeline/issues/8) — check lengths above 255 and partial next-frame headers; update the DATA description for UUIDs.
- [#9](https://github.com/kshakirov/topological-pipeline/issues/9) — verify out-of-order ACKs and DATA without BEGIN when RootID is uuid.Nil.
- [#1](https://github.com/kshakirov/topological-pipeline/issues/1) — review the old backlog for still-relevant tasks.
