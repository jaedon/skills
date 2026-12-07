# Agent Skills

This repository contains reusable skills for AI agents. Each skill provides guidance for a specific task or area of work.

## Skills

| Skill | Use it when |
| --- | --- |
| [C Rebuild](skills/c-rebuild/SKILL.md) | You need to map, analyze, rebuild, or verify a legacy C program. Use the `graph`, `analyze`, `implement`, or `verify` command. |
| [Korean Business Writing](skills/korean-business-writing/SKILL.md) | You need to copy-edit Korean business or technical prose. |
| [Korean Only](skills/korean-only/SKILL.md) | You need assistant replies to stay in Korean for the current conversation until you disable the mode. |
| [Korean Prompt Refinement](skills/korean-prompt-refinement/SKILL.md) | You need to restate a Korean task request as a clear English prompt and then execute it. |

`c-rebuild` provides four commands in one chain: `graph` → `analyze` → `implement` → `verify`. Each command can also run on its own.

## Install

Replace `<username>` with the GitHub account that owns this repository. List the available skills, then install the selected skill globally for the listed agents:

```sh
npx skills add <username>/skills --list

npx skills add <username>/skills \
  --skill c-rebuild \
  --global \
  --agent codex claude-code opencode cursor
```

## Repository Structure

Each skill has its own directory under `skills/`. The `SKILL.md` file in each directory is the main guide. A skill can be a single `SKILL.md`, or include supporting resources in that directory, such as the `commands/` files that `c-rebuild` uses.

## Contributing

Read the relevant `SKILL.md` before editing a skill. Preserve its purpose, scope, and workflow. For documentation changes, inspect the full edited file and run `git diff --check` and `git diff` before submitting the change.
