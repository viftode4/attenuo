# TypeScript agent example

The same scenario as the [Python agent example](../python-agent/README.md), with the TypeScript SDK (`sdk/typescript`). A planner agent gives part of its job to a coder agent. The coder works only through attenuo's proxy, with a narrower token than the planner's.

It shows five things:

- The planner's token is narrowed before it goes to the coder: only `read_file`, only in `alice/public-` repositories.
- A run limit: the coder may read one of the public repositories, and a second read is refused (`budget_exhausted`).
- A prompt-injected instruction tries a private repository and `create_issue`. Both are denied, and the coder stops instead of retrying.
- An approval: the planner's `create_issue` is held (JSON-RPC `-32008`) until a person grants it, then the same call goes through.
- The planner revokes its own lease. The coder's next call is refused (`lease_revoked`).

The full story is in the header comment of [`agent.ts`](agent.ts).

## Run it

You need Node.js, a Rust toolchain (the version in `rust-toolchain.toml`), and a checkout of this repository. From the repository root:

1. Build the server and the fake GitHub MCP upstream:

   ```sh
   cargo build -p attenuo-server
   cargo build -p attenuo-proxy --features testing --example fake_mcp
   ```

2. Start the fake upstream on port 13001, then the server with the demo config. Both run in the background:

   ```sh
   target/debug/examples/fake_mcp --port 13001 &
   target/debug/attenuo-server --config examples/github-leak-demo/config.toml &
   ```

3. Build the TypeScript SDK, install this example's dependencies, and run the agent:

   ```sh
   (cd sdk/typescript && npm install && npm run build)
   cd examples/typescript-agent && npm install
   ATTENUO_SERVER=http://127.0.0.1:18080 ATTENUO_ADMIN_TOKEN=demo-admin-token npm run agent
   ```

The server listens on `127.0.0.1:18080`, as the config says. The admin token is the demo's token; do not use it anywhere else.

## `mcp_client_example.ts`

This file shows how to connect the official `@modelcontextprotocol/sdk` client to attenuo. attenuo's proxy speaks MCP over HTTP at `<server>/mcp/<upstream>`, and every request needs a delegation token in the `Authorization` header. `mcpUrl` and `mcpHeaders` build the URL and the header; the rest is the normal MCP client setup. With the server and fake upstream from steps 1 and 2 still running:

```sh
cd examples/typescript-agent
ATTENUO_SERVER=http://127.0.0.1:18080 ATTENUO_ADMIN_TOKEN=demo-admin-token npm run mcp
```

Use it as the starting point when your own agent talks MCP. A denied call comes back as an error with code `-32003`, and the MCP client raises it as an `McpError` whose `data` holds `reason` and `decision_id`.
