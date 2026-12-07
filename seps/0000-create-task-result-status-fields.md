# SEP-0000: Status Fields on `CreateTaskResult`

- **Status**: Draft
- **Type**: Extensions Track
- **Created**: 2026-12-14
- **Author(s)**: Luca Chang (@LucaButBoring)
- **Extension Identifier**: `io.modelcontextprotocol/tasks`
- **PR**: TBD

## Abstract

This SEP recommends that a `CreateTaskResult` whose initial `status` is `"completed"`, `"input_required"`, or `"failed"` carry the same `result`, `inputRequests`, or `error` field that status carries in a `tasks/get` response.

## Motivation

[SEP-2663](./2663-tasks-extension.md) allows a task to be created in any valid status, including `"completed"`, `"input_required"`, and `"failed"`. But `CreateTaskResult` is defined as `Result & Task`, and `Task` does not carry the status-specific fields (only `DetailedTask` does), so nothing tells the server to include them. A client that receives a task created as `"completed"` must issue a `tasks/get` immediately to read a result the server already had when it responded.

This round trip is pure overhead. It matters most for servers that create a task by default and finish quickly, and for tasks that need input before doing any work.

## Specification

If a server returns `CreateTaskResult` with `status` set to one of the following, it **SHOULD** include the corresponding field, with the same semantics as in [Task Polling](./2663-tasks-extension.md#task-polling):

| `status`           | Field           |
| ------------------ | --------------- |
| `"completed"`      | `result`        |
| `"input_required"` | `inputRequests` |
| `"failed"`         | `error`         |

If the field is absent, the client **MUST** retrieve it with `tasks/get`. A client **MUST NOT** treat an absent field as an error.

Example:

```json
{
  "resultType": "task",
  "taskId": "786512e2-9e0d-44bd-8f29-789f320fe840",
  "status": "completed",
  "createdAt": "2026-12-14T21:00:00Z",
  "lastUpdatedAt": "2026-12-14T21:00:00Z",
  "ttlMs": 60000,
  "result": {
    "content": [{ "type": "text", "text": "Done." }],
    "isError": false
  }
}
```

## Rationale

**SHOULD, not MUST.** Servers implemented against SEP-2663 may return a bare `Task` for any status, and they conform today. A **MUST** would make them non-conformant retroactively. Under a **SHOULD**, clients that rely on `tasks/get` keep working, and clients can use the inlined field when it is present.

**Reusing the `tasks/get` fields.** The field names and semantics already exist in `DetailedTask`, so clients can parse both responses with the same code.

**Optional fields on `Task`, not a new `CreateTaskResult` shape.** This SEP adds `result?`, `inputRequests?`, and `error?` to `Task` itself. `CreateTaskResult` stays `Result & Task`, and the `DetailedTask` variants keep narrowing the relevant field to required, so `tasks/get` and `notifications/tasks` are unchanged.

## Backward Compatibility

Additive. Clients that ignore the field and call `tasks/get` see no change. Servers that omit it remain conformant.

## Security Implications

None. The inlined data is what an immediate `tasks/get` would have returned to the same requester.

## Reference Implementation

TBD.
