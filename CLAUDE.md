# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repository is for creating **skills and agents** for use in Claude Code and GitHub Copilot. Skills are reusable prompt-driven workflows that extend Claude Code's capabilities via slash commands.

## Skill Structure

A Claude Code skill is a markdown file. Each skill file:

- Has a YAML frontmatter block with `name`, `description`, and optionally `version`
- Contains a prompt body that Claude executes when the skill is invoked
- Is triggered via `/skill-name` in the Claude Code CLI

## Repository Layout

All artifacts must be placed in their respective directories at the repo root:

```
skills/     # Claude Code skill definitions (.md files)
agents/     # Agent definitions (.md files)
plugins/    # Plugin definitions (.md files)
```

Each directory follows the same file convention:
```
skills/
  my-skill.md       # skill definition
  my-skill.test.md  # eval/test cases (optional)
```

## Development Workflow

Use the `skill-creator` skill to create, modify, and evaluate skills:
- `/skill-creator` — interactive skill creation and iteration
- `/skill-creator:skill-creator` — direct invocation

Skills are tested by running them in Claude Code and verifying output against expected behavior.

## Conventions

- Skill names should be lowercase, hyphen-separated
- Descriptions must be precise — they determine when Claude auto-triggers the skill
- Keep skill prompts focused and single-purpose
- Skills that invoke other skills should reference them by name explicitly
- Agent definitions follow the same structure but describe autonomous multi-step workflows

## GitHub Copilot Instructions

Copilot instructions live in `.github/copilot-instructions.md`. These are repo-level instructions injected into Copilot's context, similar to CLAUDE.md for Claude Code.
