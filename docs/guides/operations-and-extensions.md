# Operations & Extensions

Every side-effecting operation in Worpen passes through the Sandbox Policy Engine before execution.

## SQL Operations (`op: sql`)

- **Parameterized Queries:** Always pass parameters via `args: [...]` (`$1`, `$2`, ...) to prevent SQL injection.
- **Tokenized Sanitization:** Comments and string literals are stripped during validation; DDL/DML statements are blocked when `read_only_sql: true`.
- **Table Allowlists:** `policy.allowed_tables` restricts queries (including multi-table joins) strictly to approved tables.
- **SQLite C-Engine Guard:** Read-only queries execute under `PRAGMA query_only = ON;`.

## Outbound HTTP (`op: http`)

- **Deny-by-Default:** Outbound requests are blocked unless `policy.allowed_hosts` explicitly lists the target host (exact match or explicit subdomain suffix; substring matching is rejected).
- **SSRF Defense & IP Pinning:** DNS is resolved pre-flight, private/loopback/metadata ranges (`127.0.0.1`, `169.254.169.254`, RFC 1918, CGNAT, IPv4-mapped IPv6) are rejected, and the outbound socket is pinned to the validated IP.
- **Late-Binding Credentials:** Use `{{secret:NAME}}` inside headers so agents never observe raw tokens.

## Human Approval Gates (`op: approval`)

- **Channel Separation:** Agents cannot self-approve runs via MCP tools. Approval requires `worpen workflow approve` from the operator CLI or an authenticated management endpoint.
- **Anti-Self-Approval:** The initiator identity is forbidden from approving its own run.
- **Timeout & Durability:** Pending runs persist in SQLite across restarts until approved, rejected, or expired (`timeout_seconds`).

## Cryptographic Audit Trail

Every step and approval decision is appended to an HMAC-SHA256 hash-chained log (`WORPEN_AUDIT_KEY`). Verify integrity with `worpen audit verify` or export to SIEM formats via `worpen audit export --format cef`.
