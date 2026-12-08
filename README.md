# Agent Raft

![Agent Raft](assets/cover.jpg)

**Agent infrastructure optimization** for teams that run agents: less RAM, fewer tokens, and a model that is **unable to wander**.

This is the public floor under your agents — an installable **Agent Host + tool raft**. You still build the agents; the raft is what they stand on.

## The problem

Agent stacks get expensive in two places:

1. **RAM** — fat runtimes and one container per tiny job.
2. **Tokens** — tools that dump huge answers into the model context.

They also get risky when an agent can call anything, write anywhere, or exfiltrate through open egress.

## The approach

A **raft** of small, long-lived tools (often Rust MCP servers) that many agents share:

| Plank | Job | Repo |
| --- | --- | --- |
| Gather | Search docs; return **capped** chunks | [rag-mcp](https://github.com/cryptoblinx/rag-mcp-rs) |
| Move / read CRM | Inspect CRM records; **GET only** | [twenty-mcp-rs](https://github.com/cryptoblinx/twenty-mcp-rs) |
| Recognize | Pull emails, UUIDs, dates, amounts from text; **no LLM** | [recognize-mcp-rs](https://github.com/cryptoblinx/recognize-mcp-rs) |
| Redact | Mask emails, phones, amounts, UUIDs in prose; **no LLM** | [redact-mcp-rs](https://github.com/cryptoblinx/redact-mcp-rs) |
| Video | Local ffmpeg probe/cut/concat/title; **root jail, tiny JSON** | [video-mcp-rs](https://github.com/cryptoblinx/video-mcp-rs) |

Design rules for every plank:

- **One job** per binary or server.
- **Hard output caps** (context diet).
- **Read-only by default** for anything an LLM can call.
- **Fail closed and short** — small errors, not stack traces in the prompt.
- **Measure** RSS and median output bytes when you replace a fat tool.

## Unable to wander

Confidentiality is not a slogan. It is the shape of the raft:

- Agents do not get the database, the shell, or the open internet.
- They only call allowlisted tools with capped answers.
- Sensitive classes of data stay behind redaction / ceilings / deny lists on the host.
- Writes (CRM create/update, outbound mail) stay in **trusted jobs**, not in the model’s hands.
- Tool calls can be audited (who, which tool, how many bytes) without logging secrets.

Open source describes the **pattern**. Customer-specific allowlists, keys, and internal wiring stay private.

See [CONFIDENTIALITY.md](CONFIDENTIALITY.md), [SECURITY.md](SECURITY.md) (omit vs redact + ceiling), and [HOST.md](HOST.md) (host pipeline).

## What this repo is

- The **umbrella** for Agent Raft: thesis, links, and shared conventions.
- Not a Linux distro and not a token.
- Not your full agent product — you (or we) still **build agents for people** on top of the raft.

## Demo wiring

High-sensitivity Cursor snippet (placeholders only): [examples/mcp-high-sensitivity.json](examples/mcp-high-sensitivity.json) — sets `RAFT_SENSITIVITY_CEILING=public` on recognize, redact, and twenty.

## Status

**v0** — public thesis + first planks. Dogfooded in production agent workflows; sauce (exact host compose, budgets, private techos) stays out of this tree.

## License

MIT OR Apache-2.0. Individual planks carry their own license files.
