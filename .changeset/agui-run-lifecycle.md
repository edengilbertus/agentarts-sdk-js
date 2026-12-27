---
"@huaweicloud/agentarts-protocol-agui": patch
---

Add opt-in AG-UI run lifecycle controls to `createAguiAgent`. `threadId` is now required for `replayByRunId` lookups. `detachOnDisconnect` keeps a run executing after its SSE connection closes, `attachRunning` lets a reconnect for the same thread and run replay retained events and continue streaming without executing again, and `POST {path}/stop` explicitly cancels an active run with the `agui.stop_result` envelope. Also raises the live event window and reports `HISTORY_LOST` when an attaching client falls behind.
