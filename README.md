<div align="center">
  <img src="readme-files/logo-light.png#gh-light-mode-only" width="42%" alt="Lunar.dev" />
  <img src="readme-files/logo-dark.png#gh-dark-mode-only" width="42%" alt="Lunar.dev" />
</div>

# Lunar MCPX · jfet97's fork

**Discover and run tools across your MCP services through one gateway.**

MCPX combines multiple MCP servers behind a single gateway. Clients such as Claude Code and Codex can use services such as Honeycomb, Sentry, and Atlassian through that connection. You choose which servers to configure; MCPX manages their connections, authentication, and tool access.

This fork adds on-demand discovery, compact tool schemas, and Code Mode for running
multi-tool workflows inside MCPX. It also adds upstream connection recovery,
local saved setups, and gateway backup and restore. The fork is based on
[TheLunarCompany/lunar](https://github.com/TheLunarCompany/lunar) and also contains
the original Lunar Proxy for managing outbound API traffic.

[Connect a client](#connect-a-client) · [Discover tools](#discover-tools-without-loading-the-whole-catalog) · [Code Mode](#chain-tool-calls-inside-the-gateway) · [Server management](#manage-mcp-servers-from-an-mcp-client) · [Saved setups and backups](#saved-setups-and-backups) · [Run the fork](#run-the-fork)

```mermaid
flowchart LR
    C[Your MCP clients] --> G[MCPX gateway]
    G --> H[Honeycomb MCP]
    G --> S[Sentry MCP]
    G --> A[Atlassian MCP]
    G --> O[Other configured MCP servers]
```

## What this fork adds

| Addition | What it does for you |
| --- | --- |
| Complete upstream catalogs | Follows every page of an upstream server's tool list, so tools beyond the first page are available. |
| On-demand tool discovery | Find services and tools, then load only the schemas you need. Compact schemas summarize arguments and list required fields separately when the list fits. |
| Local semantic search | Finds tools by meaning as well as keywords, using a bundled multilingual model on CPU. No external inference service is required; keyword search remains available if the model cannot run. |
| Code Mode | Chain MCP calls and filter results in sandboxed JavaScript. Use a separate read-only tool for calls trusted by the gateway. |
| Server management and recovery | Manage servers from your MCP client, refresh stale schemas on the existing connection, and recover failed connections or expired upstream HTTP sessions. |
| Immediate access control and OAuth logout | Enforces the existing activation toggle for connected clients and lets you clear a server's saved authentication before signing in again. |
| Local saved setups | Lets a standalone gateway save named configurations and restore them from the UI. |
| Gateway backup and restore | Exports configuration, durable authentication state, and available deployment and client files. A standalone gateway can preview and import its state from the backup. |
| Published fork images | Builds Linux ARM64 images from the fork, with commit tags and regression checks. |

## Connect a client

The [MCPX usage skill](skills/use-lunar-mcpx/SKILL.md) packages discovery, tool-call
and sign-in workflows for installation in an agent's skills directory. Its bundled
references support usage without a checkout of this repository.

Once MCPX is running, point your client at one of these Streamable HTTP endpoints.

| Endpoint | How the client sees tools |
| --- | --- |
| `http://localhost:9000/mcp/lazy` | Four discovery tools and permitted built-in management tools. Discover upstream tools as needed. |
| `http://localhost:9000/mcp` | The full tool catalog visible to the client, including permitted built-in management tools. |

Both endpoints include `mcpx_execute` and `mcpx_execute_readonly` when Code Mode
is enabled. The examples below use the on-demand endpoint. Replace
`localhost:9000` with your gateway address when running it elsewhere.

### Claude Code

Add this entry to your MCP configuration:

```json
{
  "mcpServers": {
    "mcpx": {
      "type": "http",
      "url": "http://localhost:9000/mcp/lazy"
    }
  }
}
```

### Codex

Add this entry to your configuration:

```toml
[mcp_servers.mcpx]
url = "http://localhost:9000/mcp/lazy"
startup_timeout_sec = 60
```

Start a new session when switching endpoints. After a gateway upgrade, reconnect
if your client still shows the previous tool catalog.

## Discover tools without loading the whole catalog

The `/mcp/lazy` startup instructions ask the client to list available servers
first. Management tools can be called directly. Use these four tools for
upstream discovery and calls.

| Step | Tool | Result |
| --- | --- | --- |
| 1. Learn what is connected | `mcpx_list_servers` | Visible server names and their existing descriptions, when available. |
| 2. Find a tool for the task | `mcpx_search_tools` | Ranked matches with read-only eligibility. Pass `readOnly: true` to return only tools eligible for read-only Code Mode. |
| 3. Inspect its arguments | `mcpx_get_tool_schema` | The selected tool's full schema, or with `"format": "compact"` a short TypeScript-like summary of its arguments. |
| 4. Use it | `mcpx_call_tool` | The upstream tool's result. |

Compact schemas are generated from each tool's current input schema. For
example, a compact view of Honeycomb's `run_query` can still list `team` in
`required` when its nested `query_spec` makes the type summary hit its size
limit. Fetch the full schema for exact constraints and the output schema.

Discovery and calls use the caller's gateway permissions. Server descriptions
use a configured description first, then upstream metadata or the MCPX catalog.

See the [tool discovery guide](mcpx/docs/lazy-tools.md) for search pagination, local embeddings, and execution behavior.

## Chain tool calls inside the gateway

Pass a JavaScript program as the `code` argument to `mcpx_execute`. The program
runs in an isolated sandbox within MCPX and can discover tools, inspect schemas,
make conditional calls, and filter large results before the model sees them.
The response includes the program's return value and a report with tool call
outcomes and byte counts. By default, the client controls approval of the outer
call. MCPX applies the caller's gateway permissions and records an audit event
for each inner tool call.

Use `mcpx_execute_readonly` when every inner call must be a trusted read.
MCPX checks eligibility again at execution. For example, this script uses the
built-in server list to return only the names of enabled servers.

```js
const result = await mcpx.callTool("mcpx__management_list_servers", {});
return result.data.servers
  .filter((server) => server.enabled)
  .map((server) => server.name);
```

See the [Code Mode guide](mcpx/docs/code-mode.md) for result shape inspection
with `mcpx.describe()`, read-only trust settings, approvals, and script limits.

## Manage MCP servers from an MCP client

Both endpoints advertise the built-in management tools you have permission to
use. Call them directly by their qualified names, such as
`mcpx__management_list_servers`.

The tools list servers; add, update, enable, disable, and remove server
configurations; refresh tool schemas or retry failed connections; create backups;
and start OAuth login or clear saved OAuth
authentication. Existing MCPX authentication applies, and each tool uses its
configured `mcpx` tool permission for discovery and execution. These
administrative actions can manage any configured upstream server. Enabling or
disabling preserves its configuration and authentication. OAuth login returns
a sign-in URL and optional device code for the user to complete in a browser.

Setup backups use the existing local or Hub saved-setup owner. Full backups
write to MCPX's configured private backup directory and return metadata and
omissions; they do not return file contents or accept caller-selected paths.
Hub-managed data and unavailable optional sources are omitted and reported.
See the [management tools guide](mcpx/docs/management-tools.md) for details.

### Recover connections and refresh schemas

MCPX retries failed upstream connections with backoff and can replace expired
upstream Streamable HTTP sessions with fresh sessions using the saved
configuration and authentication. The retry covers the connection handshake.
An interrupted tool call returns an error to the caller.

Use `mcpx__management_reconnect_server` to retry a failed connection now. Use
`mcpx__management_refresh_server` to update tool definitions on an existing
connection, including schema changes for tools that kept the same name.
See the [upstream recovery guide](mcpx/docs/upstream-recovery.md).

## Manage server access and authentication

Use the existing server activation toggle to enable or disable an MCP server.
Disabling immediately blocks new calls for connected clients, including requests
using cached tool names or results. Calls already executing may finish. Re-enabling
restores access without reconnecting the client; disabling preserves saved authentication.

OAuth servers also offer **Logout** in the MCP Servers list and server details
drawer. Logout closes the connection, clears saved OAuth credentials, and returns
the server to **Authentication required**. Choose **Authenticate** to sign in again.
Pending login flows and old callbacks are cancelled, and cached results from the
previous login are not reused. The server configuration is preserved.

Logout clears authentication stored by MCPX; the provider's browser session is
managed separately. See the [server authentication guide](mcpx/docs/server-authentication.md)
for details and the logout API.

## Saved setups and backups

Both actions live on the **Saved Setups** page, but solve different problems:

| Question | Saved setup | Gateway backup |
| --- | --- | --- |
| Use it when… | You want to keep a configuration and switch back to it later. | You want a copy for recovery after losing gateway data or moving an installation. |
| Example | Save your working setup before experimenting with servers or access rules, then restore it from the UI. | Export before moving machines, then import gateway state and recover companion services separately. |
| Server and gateway configuration | Included. | Included. |
| Previously saved setups | Each saved setup stores its own configuration. | Includes locally stored saved setups. |
| OAuth login state | Not included. | Includes durable tokens and registered OAuth client information. |
| Deployment and client configuration | Not included. | Included when the files are available to the gateway. |
| Companion MCP services | Connection settings only. | Connection settings and explicitly selected files; images and service data need separate recovery. |
| How you restore it | Choose **Restore** in the UI. | Preview and queue **Import Gateway Backup**, then restart MCPX; deployment, client, and companion files are recovered manually. |

### Save a setup to switch configurations

A saved setup records the configured MCP servers and gateway settings. Restoring it applies those settings to the running gateway. OAuth authentication state is separate, so a saved setup cannot recover lost login tokens.

Standalone restores handle catalog IDs that changed after a gateway restart.
When the server's connection settings match, MCPX can reuse the current
connection and its existing OAuth state.

For example, suppose MCPX connects to Honeycomb through OAuth and to an
`atlassian-media` Docker service at `http://atlassian-media:9005/mcp`. Save a setup
named **Working configuration** before changing access rules or removing a server.
Restoring it brings back those connection settings and access rules. It does not
recreate the `atlassian-media` container, restore its environment variables, or
recover a lost Honeycomb login.

Literal environment values entered in an MCPX server entry are included. A
reference such as `{ "fromEnv": "API_TOKEN" }` preserves the reference; the value
must still be supplied from its external source. Variables defined only in another
container's Compose or `.env` file are outside that saved setup.

Standalone instances store setups in `.mcpx/saved-setups`, inside MCPX's persistent state. Enterprise instances and instances authenticated to Hub keep using Hub storage. A locally saved setup lives with the gateway's data; losing that data also loses the setup.

### Export a gateway backup for recovery

Choose **Export Gateway Backup** to write a separate directory containing configuration, locally saved setups, durable OAuth state, and any available deployment and client configuration files. The export includes a manifest showing what was included or omitted, an upstream service inventory, and `RESTORE.md` with manual recovery steps. Hub-managed data must be recovered through Hub.

Companion service files can be included through an explicit file selection. Docker installation, images, other services' volumes, and their running environments are not exported. Deployment and client files are reference copies: adapt their paths and networks on another machine. See the guide below for selecting companion Compose, environment, and configuration files.

The default destination is `~/.config/mcpx/backups`. With Docker, mount a host directory and configure the export destination so the files are accessible outside the container. Exports use private file permissions because they can contain credentials.

Backups are created when you choose to export them. To import a gateway backup on a standalone instance, place the exported folder in the destination gateway's backup directory, choose **Import Gateway Backup**, preview it, then queue it and restart MCPX. The import replaces gateway configuration, locally saved setups, and OAuth state before connections open. It retains previous gateway files for manual rollback. Deployment, client, and companion files still require manual recovery. The Saved Setups **Restore** action only applies a saved configuration.

See the [backup and restore guide](mcpx/docs/local-saved-setups-and-export.md) for exact coverage and restore steps, and the [Compose overlay](mcpx/examples/compose.local-export.yaml) for host mounts.

See [Understanding MCPX backups](mcpx/docs/backup-examples.md) for worked examples
covering remote MCPs, local processes, Docker services, literal credentials,
environment references, and recovery when images or services are missing.

## Run the fork

The fork publishes its MCPX image to a private GitHub Container Registry package.
Sign in to GHCR with an account that has package access to pull these tags.
[MCPX container package](https://github.com/orgs/jfet97-home/packages/container/package/mcpx)

```text
ghcr.io/jfet97-home/mcpx:main
ghcr.io/jfet97-home/mcpx:<full-commit-sha>
```

Published images target **Linux ARM64**, including Docker on Apple Silicon. The moving `main` tag follows successful builds; commit tags identify a source revision. Pin the published digest when you want to keep an installation on a specific image.

For setup instructions and the control-plane UI, start with the [MCPX guide](mcpx/README.md). Preserve the gateway's configuration and `.mcpx` state in persistent volumes so settings, OAuth state, and local saved setups survive container replacement.

Build the local deployment image from the canonical checkout at
`~/Developer/lunar-jfet97` on a clean, committed `main`:

```sh
bash mcpx/scripts/build-main-image.sh
```

The script verifies the branch and working tree, builds the full ARM64 image from
the repository root, and tags and labels it with the `main` commit SHA. The build
includes the shared core under `ai-gateway-shared/public`.

Changes to MCPX, the shared core, or the publishing workflow on `main` run regression checks and publish an image. Pull requests touching MCPX also check types, changed-file lint, regressions, and the UI build. A push that only changes this root README does not trigger an image build. Publishing an image does not upgrade an existing installation.

## Repository guide

| Location | Purpose |
| --- | --- |
| [MCPX](mcpx/README.md) | MCP server aggregation, connection management, and the control-plane UI. This fork's additions live here. |
| [Lunar Proxy](proxy/README.md) | Outbound API traffic visibility and policies, including rate limits, retries, queues, and circuit breakers. |
| [Shared core](ai-gateway-shared/public/README.md) | Shared infrastructure used by the gateway components. |
| [Tool discovery guide](mcpx/docs/lazy-tools.md) | The four gateway tools, search behavior, and client configuration. |
| [Code Mode guide](mcpx/docs/code-mode.md) | Server-side scripts with `mcpx_execute` and `mcpx_execute_readonly`, approvals, isolation, and limits. |
| [Management tools guide](mcpx/docs/management-tools.md) | Built-in server administration, permissions, OAuth, and backup behavior. |
| [Upstream recovery guide](mcpx/docs/upstream-recovery.md) | Reconnect behavior, expired sessions, and schema refresh. |
| [Backup and restore guide](mcpx/docs/local-saved-setups-and-export.md) | Saved setup behavior, export coverage, Docker mounts, and manual recovery. |

Lunar MCPX and Lunar Proxy are developed upstream by [The Lunar Company](https://github.com/TheLunarCompany/lunar). Upstream product documentation is available at [docs.lunar.dev](https://docs.lunar.dev/). Fork-specific behavior is documented in this repository.

This repository is distributed under the [MIT license](LICENSE). See each component's license file for its notices.
