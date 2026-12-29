---
"@huaweicloud/agentarts-protocol-agui": patch
---

Record a message-only `input` projection on each built-in history `RUN_STARTED` event so AG-UI reducers can restore user messages when replaying `/ag-ui/history`. The live stream remains unchanged.
