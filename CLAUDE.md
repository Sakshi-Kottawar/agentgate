# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

AgentGate is a gateway that sits between AI agents (any MCP client) and MCP servers. It makes no LLM calls itself.

The code is currently only a Spring Boot skeleton; the behaviour described under Architecture is planned, not built. `docs/plan.md` holds the build order, scope and current status. Read it before starting a feature.

## Commands

Java 25 is required. Use the Maven wrapper; Maven is not installed globally.

```bash
./mvnw test                                                # all tests
./mvnw test -Dtest=AgentgateApplicationTests               # one test class
./mvnw test -Dtest=AgentgateApplicationTests#contextLoads  # one test method
./mvnw spring-boot:run                                     # run the app
./mvnw clean package                                       # build the jar into target/
```

No linter or formatter is configured.

## Architecture (planned)

Every `tools/call` from an agent passes through the gateway, which:

1. checks per-tool access rules from a YAML policy file (agent → servers/tools → allowed argument patterns), **denying by default**;
2. applies rate limits per agent and per tool (Bucket4j), returning a retry hint when exceeded;
3. forwards the call to the MCP server;
4. redacts personal data from the result (patterns, Luhn check for card numbers, configured name list);
5. writes an audit row to Postgres that includes the previous row's hash, so a `verify` command can detect tampering.

Constraints that affect design:

- stdio transport comes first; streamable HTTP only if time allows. With stdio, stdout carries only MCP protocol messages, so the Spring banner and console logging (both on stdout by default) must be turned off or sent elsewhere.
- Target under 5 ms p99 added latency, measured with JMH.
- Redaction is pattern-based only, no ML. Use synthetic data only.
- Check the current version and API of the official MCP Java SDK before using it.

## Working agreement

- The developer is using this project to learn the Claude Code workflow. Take one step of `docs/plan.md` at a time: explain the feature and why it is used, do it together, then stop and wait.
- Ask before creating the public GitHub repo.
- `notes/` is gitignored personal material. Keep its contents out of committed files.
