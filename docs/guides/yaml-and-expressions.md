# YAML Syntax & Expressions

Worpen workflows are defined declaratively in YAML using **Workflow Spec v1**.

## Top-Level Structure

```yaml
name: example_workflow
version: "1.0.0"
description: Short description of what the MCP tool does
input_schema:
  type: object
  properties:
    user_id: { type: string }
    limit: { type: integer }
  required: [user_id]

policy:
  read_only_sql: true
  allowed_tables: [users, orders]
  block_private_ips: true
  allowed_hosts: [api.example.com]

steps:
  - id: fetch_user
    op: sql
    query: "SELECT id, email FROM users WHERE id = $1;"
    args: ["{{user_id}}"]
    output_var: user_row

return:
  status: 200
  value:
    user: "{{user_row}}"
```

## Expression Interpolation

- **Input & Step Variables:** Reference input fields or prior step `output_var` values using `{{variable_name}}` or nested paths like `{{stripe_res.id}}`.
- **Late-Binding Secrets:** Reference secrets with `{{secret:ENV_OR_SECRET_NAME}}`. Secrets are injected only at the final outbound boundary (e.g., HTTP headers) and are automatically redacted (`[REDACTED]`) from all logs, errors, and agent-visible outputs.
- **Built-in Approval Metadata:** After an `approval` step resumes, `{{__approved_by}}` contains the operator identity recorded at approval time.

## Strict Registration Validation

When you run `worpen workflow register` or `worpen test --file wf.yaml`, Worpen validates:
1. Valid JSON Schema for `input_schema`.
2. Defined variable references (undefined variables fail at registration, not mid-run).
3. Bounded `max_iterations` on all loop steps.
4. Valid `policy` constraints (host allowlists, SQL table allowlists).
