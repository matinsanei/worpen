# Getting Started

This guide covers building Worpen from source, verifying your environment, scaffolding a project, and running your first policy-governed workflow.

## Prerequisites

- **Rust 1.80+** (`rustup update stable`)
- **SQLite** (bundled or system library for durable run state and audit logs)

## 1. Build from Source

```bash
git clone https://github.com/matinsanei/worpen.git
cd worpen/backend
cargo build --release --bin worpen
```

Verify the environment and sandbox capabilities:

```bash
./target/release/worpen doctor
```

## 2. Initialize a Workspace

```bash
./target/release/worpen init my-action-plane
cd my-action-plane
```

This creates:
- `workflows/` with starter YAML definitions (including `refund.yaml`)
- `data/` for SQLite durable state and hash-chained audit logs

## 3. Start the Server or STDIO MCP Mode

### HTTP Mode (REST + MCP over HTTP)

```bash
worpen serve --port 3000
```

### STDIO Mode (Claude Desktop / Cursor / MCP Clients)

```bash
worpen mcp serve-stdio
```

## 4. Register and Execute a Workflow

```bash
worpen workflow register --file workflows/refund.yaml

worpen workflow run --name refund --payload '{"customer_id": "cust_99", "amount": 75.0, "reason": "Damaged goods"}'
```

If the workflow hits an `approval` step, execution pauses safely in SQLite (`WaitingForApproval`) until an operator approves or rejects it:

```bash
worpen workflow pending
worpen workflow approve --run-id <RUN_ID> --approver "operator" --reason "Verified"
```

Verify the cryptographic audit chain at any time:

```bash
worpen audit verify
```
