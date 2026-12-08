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

The command word comes from the invocation argument. Claude Code supplies it through `$ARGUMENTS`; other agents leave the word in the user's prompt. Read it from whichever source is present.

| Command | Reads | Writes | Instructions |
| --- | --- | --- | --- |
| `graph` | C source, headers, build files | `specs/call-graph.md` | [`commands/graph.md`](commands/graph.md) |
| `analyze` | source, tests, optional `specs/call-graph.md` | `specs/behavior.md` | [`commands/analyze.md`](commands/analyze.md) |
| `implement` | `specs/behavior.md`, project files | program source, tests, `specs/decisions.md` | [`commands/implement.md`](commands/implement.md) |
| `verify` | `specs/behavior.md`, both executables | `specs/verification.md` | [`commands/verify.md`](commands/verify.md) |

- Read only the file for the selected command. Do not load all four.
- If the command is absent or unrecognized, infer it from the request when the intent is unambiguous and name the command you selected. Otherwise, ask the user to choose.
- Do not run a later command automatically after the selected one finishes.

## Shared rules

- Read the applicable `AGENTS.md` files first. Repository instructions take precedence over this skill.
- Default paths are `specs/call-graph.md`, `specs/behavior.md`, `specs/decisions.md`, and `specs/verification.md`. Use a different path only when the user or repository instructions specify one.
- Treat `specs/behavior.md` as the behavioral requirements source. Use other files under `specs/` for decisions, evidence, and context. Report conflicts instead of choosing one source silently.
- Only `implement` changes program source and build files. The other commands write reports under `specs/` or the user-specified path.
- Inspect a binary or script before running it. Use a disposable workspace for runs that write files or change state.
- Each command ends with a completion report that names the next command in the chain.

## Handoff

`graph` feeds `analyze` with execution paths and state evidence. `analyze` produces the specification for `implement`. `implement` hands its results to `verify`. Never treat analysis as implementation, or verification as permission to edit the specification.
