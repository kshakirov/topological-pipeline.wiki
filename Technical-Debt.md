# Technical Debt

[Русская версия](Technical-Debt-RU)

## Generator may stall when TCP disconnects

**Status:** Open · [Generator node #9](https://github.com/kshakirov/topological-pipeline/issues/9)

If the TCP connection closes while the pending window is full, the generator can keep waiting for a GLOBAL_ACK that will never arrive. The ACK reader must report EOF or a terminal read error to the runtime so the generator can stop without waiting for pending entries to clear. Reconnect and retry are out of scope.

Acceptance: disconnect TCP with a full pending window and verify that the generator runtime exits without receiving an ACK.
