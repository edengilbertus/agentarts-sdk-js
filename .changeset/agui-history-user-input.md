---
"@huaweicloud/agentarts-protocol-agui": patch
---

Record a message-only `input` projection on each built-in history `RUN_STARTED` event so AG-UI reducers can restore user messages when replaying `/ag-ui/history`. The live stream remains unchanged. When storage rejects the merged record on its own node/size budget, `saveHistory` sheds the oldest complete runs and retries — never dropping the newest run and its terminal event — so history keeps recording new runs instead of freezing.
