---
"@huaweicloud/agentarts-protocol-agui": patch
---

Record and return AG-UI events in the built-in history. `GET {path}/history`
keeps its `{ messages, pageIdx, pageSize, totalPages }` JSON envelope, but each
`messages` entry is now a validated event from the run stream rather than a
reduced `Message`. Completed, failed and interrupted runs keep their terminal
`RUN_FINISHED` / `RUN_ERROR` event, so an interrupted run's final prompt and
interrupt outcome are returned. Trimming keeps whole runs and always retains the
newest one. `readHistory` providers now return AG-UI events instead of messages.
