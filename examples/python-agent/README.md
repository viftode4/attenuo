# Python agent example

A planner agent gives part of its job to a coder agent. The coder works only through attenuo's proxy, with a narrower token than the planner's. The example uses the Python SDK (`sdk/python`).

It shows five things:

- The planner's token is narrowed before it goes to the coder: only `read_file`, only in `alice/public-` repositories.
- A run limit: the coder may read one of the public repositories, and a second read is refused (`budget_exhausted`).
- A prompt-injected instruction tries a private repository and `create_issue`. Both are denied, and the coder stops instead of retrying.
- An approval: the planner's `create_issue` is held (JSON-RPC `-32008`) until a person grants it, then the same call goes through.
- The planner revokes its own lease. The coder's next call is refused (`lease_revoked`).

The full story is in the header comment of [`agent.py`](agent.py).

## Run it

You need Python, a Rust toolchain (the version in `rust-toolchain.toml`), and a checkout of this repository. From the repository root:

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

3. Install the Python SDK and run the agent:

   ```sh
   pip install -e sdk/python
   ATTENUO_SERVER=http://127.0.0.1:18080 ATTENUO_ADMIN_TOKEN=demo-admin-token \
       python examples/python-agent/agent.py
   ```

The server listens on `127.0.0.1:18080`, as the config says. The admin token is the demo's token; do not use it anywhere else.

## `mcp_client_example.py`

This file shows how to connect the official `mcp` Python client to attenuo. attenuo's proxy speaks MCP over HTTP at `<server>/mcp/<upstream>`, and every request needs a delegation token in the `Authorization` header. `attenuo.mcp` builds the URL and the header; the rest is the normal `mcp` client setup. Run it the same way, with the server and fake upstream from steps 1 and 2 still running:

```sh
ATTENUO_SERVER=http://127.0.0.1:18080 ATTENUO_ADMIN_TOKEN=demo-admin-token \
    python examples/python-agent/mcp_client_example.py
```

Use it as the starting point when your own agent talks MCP. A denied call comes back as an error with code `-32003`, and the `mcp` client raises it as an `McpError`.
