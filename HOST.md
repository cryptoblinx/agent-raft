# Agent Host (public contract)

The **Agent Host** is the process boundary under your agents. Planks are the tools; the host decides what they may return toward a cloud LLM.

This repo describes the **pattern**. Install-specific compose, keys, and deny lists stay private.

## Responsibilities

1. **Set the ceiling** — `RAFT_SENSITIVITY_CEILING=public|internal|restricted` for agent-facing tools (see [SECURITY.md](SECURITY.md)).
2. **Allowlist tools** — only named MCP/CLI planks; no raw shell, DB, or open filesystem for the model.
3. **Egress** — deny the open internet from agent processes; allow only gateway / approved tools.
4. **Audit** — log tool name, allow/deny, ceiling, byte or category counts — never raw payloads or API keys.
5. **Trusted writes** — CRM updates, mail, file export stay in jobs outside the LLM tool path.

## Confidentiality pipeline

```text
store / CRM / docs
        ↓
   raft plank (capped, read-only)
        ↓
   omit fields  OR  redact prose   ← local, deterministic
        ↓
   host ceiling check
        ↓
   cloud LLM sees only at-or-below ceiling
```

- **Structured** answers (CRM JSON, extract lists) → **omit** fields above the ceiling.
- **Free text** (tickets, notes, RAG snippets) → **redact** in place with [redact-mcp-rs](https://github.com/cryptoblinx/redact-mcp-rs), then pass the scrubbed string.
- **Restricted** source material should not be fed into the agent path at all on high-sensitivity hosts.

## What stays private

Per-tenant ceilings, forbidden partitions, medical/legal rules, real API keys, network maps, and production compose. Those are the sellable install — not this tree.
