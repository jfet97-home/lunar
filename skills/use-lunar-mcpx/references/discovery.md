# Discovery and execution

The lazy MCPX interface exposes `mcpx_list_servers`, `mcpx_search_tools`,
`mcpx_get_tool_schema` and `mcpx_call_tool`, plus permitted built-in management tools.
Use the current client definitions; older installations or cached sessions may
advertise a different catalog.

## Payloads

These examples show MCP tool names and JSON arguments, not shell commands.

```text
mcpx_list_servers({})
mcpx_search_tools({"query": "<service> <task>", "limit": 5})
mcpx_get_tool_schema({"name": "<exact name returned by search>"})
mcpx_call_tool({"name": "<same exact name>", "arguments": {}})
```

Replace the final arguments object with the input required by the selected schema.
An empty object is valid only for a target that accepts it. Client tool prefixes
belong to the advertised callable tool; names inside discovery payloads are the
exact gateway target strings returned by search.

Search returns names, descriptions and annotations, not complete input schemas.
The default limit is five and the maximum is twenty. If relevant results are missing,
refine the service/task query or use `offset` with a returned `nextOffset`. Keep
paging bounded to the user's task. Schema retrieval precedes execution.

## Compact or full schema

Newer gateways accept an optional `format` in `mcpx_get_tool_schema`; check its
advertised definition. The default `"full"` returns the complete definition
unchanged.

```text
mcpx_get_tool_schema({"name": "<exact name>", "format": "compact"})
-> {"name":"<exact name>","format":"compact","description":"...","required":["id"],"inputType":"{ id: string; mode?: \"raw\" | \"html\" }","complete":true}
```

When present, `required` lists the argument names declared in the schema's
top-level `required` list. Nested details can be cut from `inputType` without
removing that list. Fetch the full schema for conditional or nested constraints.

`inputType` is a TypeScript-like summary of the `arguments` object: names, `?`
for optional properties, types, nested objects, arrays and enums. `complete` is
`true` when the renderer detects no omissions. Use the full schema for exact
validation rules, including whether undeclared object properties are accepted.
When `complete` is `false`, `omitted` lists differences such as `pattern`, `minimum`,
`integer` (shown as `number`), `oneOf` when alternatives can overlap, or
`size limit` when the summary was cut.

Use the compact view to compare candidate tools, to see which arguments are
required, or to write a call with simple arguments. Get the full schema when
`complete` is `false` and a left-out constraint can matter, when a call fails
validation, when you need `outputSchema`, or when the user asks for the exact
schema. The summary is informational only: the gateway does not validate or
approve calls with it, and the upstream tool validates against its own schema.
Hidden tools are unavailable in both formats. Older gateways reject `format` as
an unrecognized argument; retry without it.

## Read-only eligibility

Newer gateways add `readOnlyEligibility` to each search result. It is the
gateway's own decision whether `mcpx_execute_readonly` would run that tool now,
for example `{"eligible": false, "reason": "declares_write"}`. Other reasons are
`not_trusted` (the operator does not trust it as a read), `reserved` (a gateway
wrapper) and `unavailable` (this gateway has no read-only execution).
`annotations` stay the upstream's own hints; a `readOnlyHint` alone does not make
a tool eligible. Add `"readOnly": true` to return only eligible tools;
`totalMatches` and `nextOffset` then count only those. Search without it to see
why a tool was left out.

Eligibility is not a permission: the read-only tool checks each call again when
it runs. Older gateways have no such field and reject `readOnly` as an
unrecognized argument. Treat a missing field as unknown, not as eligible.

Server listing uses visible tool metadata. Disabled, blocked or inactive services
can be absent; a service awaiting authentication can appear if its login tool is
visible. Permissions are checked again when tools are called.

## Full endpoint and management tools

On the full-catalog endpoint (`/mcp`), use directly advertised upstream tools
with their supplied definitions. Use the client's existing endpoint for ordinary
work. If you switch between `/mcp` and `/mcp/lazy`, start a new MCP session.

Built-in `mcpx__management_*` tools are directly callable when advertised on either
interface. They do not need to be searched for or wrapped in `mcpx_call_tool`.
Use their current schemas; having management access does not imply authorization
to change unrelated connections.

## Results and retries

The wrapper returns the upstream tool result without converting it into a new
success contract. Inspect `isError`, returned text and structured result fields.
Search success, schema retrieval or an HTTP-level success is not proof that the
requested business operation completed.

The execution wrapper is conservatively marked potentially destructive. Assess the
selected target and the user's request rather than assuming all calls are reads.
Read-only calls may be retried when appropriate. For an uncertain write, look for
the existing result through a read, provider operation ID or supported idempotency
mechanism before any retry. A reconnect does not retry the upstream operation.

If a known tool is not advertised, inspect the current server/permission state
instead of guessing a hidden name. Client sessions may retain stale definitions;
report the discrepancy without reconfiguring or restarting clients implicitly.
