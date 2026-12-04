---
'@modelcontextprotocol/core-internal': patch
'@modelcontextprotocol/client': patch
'@modelcontextprotocol/server': patch
---

End the OpenTelemetry span of a request whose result has a kind registered with `acceptResultType`. The span was started but never ended, so it was never exported and its `mcp.client.operation.duration` was never recorded. That covered both a `request()` with a result schema and a typed call that rejects with `UnsupportedResultType`.
