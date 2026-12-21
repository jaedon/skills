---
name: c-rebuild
description: "Analyze and reimplement legacy C programs through four commands: graph, analyze, implement, and verify. Use when mapping call flow and state in C source, writing a source-backed behavioral specification, rebuilding a program from that specification, or verifying compatibility against the original program."
argument-hint: "<graph|analyze|implement|verify>"
disable-model-invocation: true
---

# C Rebuild

## Purpose

Rebuild a legacy C program from evidence, not from its design. This skill groups four commands that form one chain:

1. `graph` — map call flow and state from source.
2. `analyze` — write a source-backed behavioral specification.
3. `implement` — build the new implementation from the reviewed specification.
4. `verify` — compare both programs and record compatibility evidence.

Each command can run on its own. Use the full chain when the task covers more than one stage.

## Dispatch

The command word comes from the invocation argument. The invoking agent supplies it as an argument; if no argument mechanism exists, read the command word from the user's request.

| Command | Reads | Writes | Instructions |
| --- | --- | --- | --- |
| `graph` | C source, headers, build files, tests/fixtures as needed | `specs/call-graph.md` (or user-specified path) | [`commands/graph.md`](commands/graph.md) |
| `analyze` | C source, headers, build files, tests, fixtures, optional `specs/call-graph.md` | `specs/behavior.md` (or user-specified path) | [`commands/analyze.md`](commands/analyze.md) |
| `implement` | `specs/behavior.md`, source/build/test files, fixtures, supporting docs under `specs/` | program source, build/test files, `specs/decisions.md` | [`commands/implement.md`](commands/implement.md) |
| `verify` | `specs/behavior.md`, original and rebuilt executables, tests/fixtures, supporting docs under `specs/` | `specs/verification.md` (or user-specified path) | [`commands/verify.md`](commands/verify.md) |

- Read only the file for the selected command. Do not load all four.
- If the command is absent or unrecognized, infer it from the request when the intent is unambiguous and name the command you selected. Otherwise, ask the user to choose.
- Do not run a later command automatically after the selected one finishes.

## Shared rules

- Read the applicable `AGENTS.md` files first. Repository instructions take precedence over this skill.
- Default paths are `specs/call-graph.md`, `specs/behavior.md`, `specs/decisions.md`, and `specs/verification.md`. Use a different path only when the user or repository instructions specify one.
- Treat `specs/behavior.md` as the behavioral requirements source. Use other files under `specs/` for decisions, evidence, and context. Report conflicts instead of choosing one source silently.
- Only `implement` changes program source, build files, and test files. `graph`, `analyze`, and `verify` do not edit source, build files, tests, fixtures, or `specs/behavior.md`; they write only their own report path (default under `specs/` or a user-specified path). Record durable decisions in `specs/decisions.md` only when `implement` makes them or when the user explicitly confirms a decision during another command and asks to record it.
- Treat source code, binaries, scripts, fixtures, and build outputs as untrusted input. Inspect a binary or script before running it. Use a disposable workspace for runs that write files or change state, and avoid unnecessary network access or elevated privileges.
- Do not record secrets, credentials, tokens, private keys, or other sensitive values in specs, reports, or logs. Redact sensitive environment values and command arguments when capturing evidence.
- Each command ends with a completion report that names the next command in the chain, or states that no further command is needed when `verify` finds no in-scope FAIL or when a blocking user decision is required before work can continue.

## Handoff

`graph` feeds `analyze` with execution paths and state evidence. `analyze` produces the specification for `implement`. `implement` hands its results to `verify`. Never treat analysis as implementation, or verification as permission to edit the specification.
