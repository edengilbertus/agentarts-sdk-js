---
"@huaweicloud/agentarts-protocol-agui": patch
---

Return the active run's `threadId` and `runId` in AG-UI `409 RUN_ALREADY_ACTIVE` responses so callers can cancel it through `POST {path}/stop`. This applies to the full `createAguiAgent` conflict paths and the legacy text adapter.
