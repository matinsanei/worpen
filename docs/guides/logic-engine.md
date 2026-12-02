# Logic Engine Reference

Worpen's in-memory VM executes deterministic control flow, data transforms, and bounded iteration without extra LLM round-trips.

## Supported Constructs

### Transforms
Evaluate expressions and bind results to `output_var`:

```yaml
- id: compute_total
  op: transform
  expr: "{{price}} * {{quantity}}"
  output_var: total
```

### Conditionals (`if` / `switch`)
Branch deterministically based on prior step outputs or inputs before invoking external APIs or approval gates.

### Bounded Loops
All loops must declare an explicit `max_iterations` cap to prevent runaway execution or denial-of-service:

```yaml
- id: process_items
  op: for_each
  items: "{{orders}}"
  max_iterations: 100
  steps:
    - id: normalize
      op: transform
      expr: "{{item.id}}"
```

### Parallel Execution
Independent read-only steps can execute concurrently within bounded worker limits while respecting policy guards.

### Error Handling & Dry-Run Mode
- Use `worpen test --file wf.yaml` or `--dry-run` to simulate execution. Side-effecting operations (`sql` mutations, `http`, `approval`) return structured mock envelopes (`_worpen_dry_run: true`) without touching external systems.
- Runtime errors return structured envelopes containing `code`, `message`, `hint`, and `retryable` fields so calling agents can recover cleanly.
