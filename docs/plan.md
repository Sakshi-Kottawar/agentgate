# AgentGate: project plan

## What it is
A gateway (proxy) that sits between AI agents (Claude Code, Copilot, any MCP client) and MCP servers. On every tool call it:
- enforces per-tool access rules (deny by default) from a YAML policy file,
- applies rate limits per agent and per tool,
- redacts personal data (email, phone, SSN, card numbers, configured names) from results,
- writes a tamper-evident (hash-chained) audit log entry.
The gateway makes no LLM calls, so there is no API cost.

## Stack
- Java 25, Spring Boot 4.2.1, Maven wrapper (`./mvnw`). Maven is not installed globally.
- Official MCP Java SDK (check the current version and API before using it).
- Bucket4j (rate limits), Postgres (audit log), Docker Compose.
- JUnit 5 + Testcontainers, JMH (latency benchmark), GitHub Actions CI.
- Docker is NOT installed yet. It's needed by Dec 29 (Postgres/Testcontainers).

## Current state (Dec 21)
- Spring Initializr skeleton (web, validation, actuator), `git init` on `main`, `./mvnw test` passes.
- No CLAUDE.md, no .claude/ config, no commits, no GitHub repo yet. These are created in the steps below.

## How we work: learn the Claude Code workflow step by step
The developer wants to learn how an experienced engineer uses Claude Code. Go ONE step at a time:
explain the feature and why it's used, do it together, then stop and wait before the next step.

0. [done] Project folder + skeleton; start Claude Code inside this folder.
1. Spec + plan mode: write `docs/spec.md` together (actors, requirements, non-goals, threat model, acceptance criteria). Ask clarifying questions first. No code yet.
2. CLAUDE.md: run `/init`, then edit by hand (stack, commands, conventions, "tests required for every change", "read docs/spec.md first").
3. Settings, permissions, hooks: `.claude/settings.json` allowlist (./mvnw, git); a hook to run formatting/tests after edits (use the update-config skill).
4. MCP servers: GitHub (or `gh` CLI), a docs source for MCP SDK / Spring docs; later register AgentGate itself as an MCP server in Claude Code to test it on itself.
5. Subagents in `.claude/agents/`: test-writer, security-reviewer (policy/redaction/audit), spec-checker.
6. Skills in `.claude/skills/`: a `/new-feature` skill: spec → plan → tests → code → review → commit.
7. Feature loop for each build step below: plan mode → approve → small steps → read every diff → tests → `/code-review` → commit.
8. Git + GitHub + CI: public repo `agentgate` (ASK before creating it), branch and PR per feature, GitHub Actions.

## Build order (Dec 22 → Jan 1, about 1.5–2 hrs/day)
1. Dec 22: steps 1–6 above, CI, a sample MCP server with 2–3 simple tools to proxy.
2. Dec 23–24: transparent proxy (stdio first): tools/list and tools/call pass through; works with Claude Code as client.
3. Dec 25–26: policy engine: YAML rules (agent → servers/tools → allowed argument patterns), deny by default, clear errors, hot reload.
4. Dec 27: rate limits per agent and per tool (Bucket4j); rate-limit error with a retry hint.
5. Dec 28: personal data redaction on results (patterns + Luhn check + name list); count redactions.
6. Dec 29: audit log in Postgres, each row hashes the previous row; `verify` command finds tampering.
7. Dec 30: test gaps (policy edge cases, redaction false positives/negatives, tamper detection); JMH benchmark, target under 5 ms p99 added.
8. Dec 31: /code-review pass, fixes, metrics endpoint (allowed / denied / rate-limited / redacted).
9. Jan 1: README with architecture diagram, threat model, "How I built it with Claude Code", demo GIF, real numbers.

## Scope guardrails
- stdio transport first; streamable HTTP only if there's time.
- Pattern-based redaction only, no ML.
- Synthetic data only.
