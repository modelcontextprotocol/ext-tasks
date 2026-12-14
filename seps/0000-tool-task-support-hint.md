# SEP-0000: Tool-Level Task Support Hint

- **Status**: Draft
- **Type**: Extensions Track
- **Created**: 2026-12-14
- **Author(s)**: Luca Chang (@LucaButBoring)
- **Extension Identifier**: `io.modelcontextprotocol/tasks`
- **PR**: TBD

## Abstract

This SEP adds an optional `taskSupport` hint to `Tool` definitions returned by `tools/list`, carried in `_meta["io.modelcontextprotocol/tasks"]`. It lets a server advertise whether a tool may return `CreateTaskResult`. The hint is purely informational: it does not change the capability handshake, does not add a per-request opt-in, and does not constrain how the client issues `tools/call`.

## Motivation

[SEP-2663](./2663-tasks-extension.md) removed the tool-level `execution.taskSupport` field from the [`2025-11-25` tasks design](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks) because it gated client behavior: a client had to read `tools/list` before it was allowed to attach a `task` parameter, and **MUST NOT** attach one to tools that did not declare support. SEP-2663 replaced that handshake with server-directed, per-request task creation, which this SEP keeps unchanged.

Removing the field also removed the only signal a client had about which tools are likely to run as tasks. The Core Primitives WG's [async tool return types decision doc](https://github.com/modelcontextprotocol/core-primitives-wg/pull/8) shows where this matters: Programmatic Tool Calling (PTC) runtimes generate typed stubs from `tools/list` before any call is made, and need to decide per tool whether to return `T` or `Async[T]`. Without a tool-level signal, a runtime must either type every tool as `Async[T]` (erasing the long-running signal the model uses to parallelize, bound waits, and detach work) or guess from names and descriptions.

## Specification

A server that supports this extension **MAY** include `taskSupport` in a tool's `_meta`:

```json
{
  "name": "generate_region_report",
  "inputSchema": { "type": "object" },
  "_meta": {
    "io.modelcontextprotocol/tasks": {
      "taskSupport": "optional"
    }
  }
}
```

| Value         | Meaning                                                                                                                       |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `"forbidden"` | The server does not expect to return `CreateTaskResult` for this tool.                                                         |
| `"optional"`  | The server may return either `CallToolResult` or `CreateTaskResult` for this tool.                                            |
| `"required"`  | The server expects to always return `CreateTaskResult` for this tool, and returns `-32021` to clients lacking the capability. |

When `taskSupport` is absent, clients **MUST NOT** infer anything about whether the tool may create tasks.

`taskSupport` is a hint. It does not alter any requirement in the Tasks extension:

- Clients **MUST** still handle `CallToolResult` and `CreateTaskResult` for any `tools/call` request that declares the extension capability, regardless of `taskSupport`.
- Clients **MUST NOT** be required to read `tools/list` or `taskSupport` before issuing `tools/call`.
- Servers remain the sole decider of task creation per request. A server **SHOULD** keep its behavior consistent with the declared value, but a client receiving a result that contradicts the hint **MUST NOT** treat it as a protocol error.

## Rationale

**`_meta` instead of a top-level `Tool` field.** Extensions do not own core schema fields. Namespacing under the extension identifier keeps the hint scoped to clients that understand Tasks and leaves `Tool` untouched.

**Reusing the `2025-11-25` value names.** `forbidden`/`optional`/`required` are already familiar to implementers of the earlier design. Their meaning shifts from a caller obligation to a description of server behavior.

**Hint, not contract.** Making the value binding would reintroduce the fragile handshake SEP-2663 removed and would turn moving a tool to tasks into a breaking change. As a hint, PTC runtimes can pick `T` or `Async[T]` per tool and still fall back safely (for example, by polling transparently) when the server deviates.

## Backward Compatibility

The field is optional and namespaced. Servers that omit it and clients that ignore it behave exactly as under SEP-2663.

## Security Implications

None beyond those of the Tasks extension. Clients should treat the hint as untrusted server metadata, like other tool annotations.

## Reference Implementation

TBD.
