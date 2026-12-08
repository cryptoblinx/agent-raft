# Security contract (v0)

How Agent Raft planks stay **unable to wander**. This is the public contract. Tenant-specific deny lists stay private.

## Sensitivity levels

| Level | Meaning | May return to an LLM |
| --- | --- | --- |
| `public` | Non-identifying or already shareable | Yes |
| `internal` | Business-useful, not public | Yes, **capped** |
| `restricted` | Secrets, PHI, full charts, raw payroll | **No** — deny or redact on the host |

Every plank should document which fields/outputs map to which level.

## Host ceiling

Installs set an env ceiling, for example:

```text
RAFT_SENSITIVITY_CEILING=public|internal|restricted
```

Default for open-source demos: `internal`.  
High-sensitivity tenants: `public` on agent-facing tools, or dedicated hosts.

If a tool would return data **above** the ceiling, it must:

1. **Omit** those fields, or  
2. **Refuse** the call with a short error (no payload dump),

and leave a short `note` when something was withheld.

## Required tool properties

LLM-facing tools:

- `read_only` (no create/update/delete)
- hard **output size** cap
- no open-world HTTP from the tool process (or egress allowlist only)
- never put API keys in errors or logs

## Audit (minimal)

On each call, log at most:

- tool name  
- allow / deny  
- sensitivity ceiling  
- output byte count (or category counts)

Do **not** log raw args or response bodies in production.

## Reference implementation

[recognize-mcp-rs](https://github.com/cryptoblinx/recognize-mcp-rs) honors `RAFT_SENSITIVITY_CEILING`:

- `public` — dates and UUIDs only (emails and amounts withheld)  
- `internal` — all categories (default)  
- `restricted` — same as internal for this tool’s fields; still no network; host should not feed restricted *source text* into the agent
