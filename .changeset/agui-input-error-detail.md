---
'@huaweicloud/agentarts-sdk': patch
'@huaweicloud/agentarts-protocol-agui': patch
---

Add bounded, value-free `detail` entries to AG-UI HTTP validation errors (`INVALID_INPUT`, resume failures and legacy text-length limits) while keeping the existing `error` code and HTTP status unchanged. `ProtocolHttpError` accepts an optional sanitized detail array; failures that are not `ProtocolHttpError` remain `INTERNAL_ERROR` without a message or stack.
