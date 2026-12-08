# Confidentiality — unable to wander

Agent Raft treats the model as untrusted for data movement. The host and the tools decide what can leave.

## Public pattern (safe to share)

1. **Choke point = tools**  
   No raw filesystem or DB for the LLM. Only named MCP/CLI tools.

2. **Sensitivity levels** (convention for planks)  
   - `public` — fine in prompts  
   - `internal` — capped / summarized  
   - `restricted` — never returned to the model (deny or redact on the host)  

   Host ceiling and field mapping: [SECURITY.md](SECURITY.md).

3. **Defaults**  
   - LLM-facing tools: read-only  
   - Hard max on output size  
   - Egress allowlist (gateway + approved tools only)

4. **Audit**  
   Log tool name, allow/deny, byte counts — not payloads or API keys.

5. **Human paths for export**  
   Email, Slack, file export, CRM writes: trusted automation or a human gate — not free agent tools.

## Private (not in this repo)

Per-tenant ceilings, forbidden partitions, medical/legal rules, real keys, network maps, and production compose. Those are the install-specific sauce.

## Medical and high-sensitivity tenants

Treat as `restricted` by default. Prefer local/VPC retrieval. If a cloud LLM is used at all, send only redacted minimal context under a clear contract. Agent Raft does not replace compliance advice; it removes easy wander paths.
