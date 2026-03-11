# CLAUDE.md

> This file provides guidance for AI assistants (including Claude Code) working in this repository.
> Last updated: 2026-03-11

## Repository Overview

- **Repository**: kps-kimpyoungsik/github
- **Remote**: `http://local_proxy@127.0.0.1:41305/git/kps-kimpyoungsik/github`
- **Status**: Newly initialized — only `CLAUDE.md` exists so far
- **Default branch**: `master`

## Project Structure

This repository is in its initial setup phase. Only the AI guidance file exists at this time.

```
/
└── CLAUDE.md          # AI assistant guidance (this file)
```

Update this section as files and directories are added.

## Development Setup

### Prerequisites

- Git

### Getting Started

```bash
git clone <repository-url>
cd github
# Add language-specific setup steps here as the project grows
# e.g., npm install, pip install -r requirements.txt, etc.
```

## Common Commands

| Task   | Command              |
|--------|----------------------|
| Build  | _Not configured yet_ |
| Test   | _Not configured yet_ |
| Lint   | _Not configured yet_ |
| Format | _Not configured yet_ |

Populate this table as tooling is added.

## Git Workflow

### Branch Naming

| Type           | Pattern                          | Example                          |
|----------------|----------------------------------|----------------------------------|
| Features       | `feature/<short-description>`    | `feature/add-auth`               |
| Bug fixes      | `fix/<short-description>`        | `fix/login-crash`                |
| Chores         | `chore/<short-description>`      | `chore/update-deps`              |
| AI/Claude work | `claude/<task-id>-<session-id>`  | `claude/claude-md-abc123-XyZwV`  |

### Commit Messages

- Start with an imperative verb: `Add`, `Fix`, `Update`, `Remove`, `Refactor`
- Keep the subject line under 72 characters
- One logical change per commit

### Push Workflow

```bash
# Push a branch and set its upstream tracking
git push -u origin <branch-name>
```

AI assistants must only push to `claude/`-prefixed branches assigned for their session.

## Coding Conventions

### General

- Write clear, self-documenting code; add comments only where logic is non-obvious
- Keep functions focused and small
- Prefer explicit over implicit
- Follow the principle of least surprise
- No trailing whitespace; end files with a newline

### Code Style

- Follow the language-specific conventions adopted by this project
- Run the linter and formatter before committing (once configured)

## Testing Guidelines

- Write tests for new functionality
- Ensure all tests pass before pushing
- Place test files alongside source files or in a dedicated `tests/` directory (to be decided once the project language/framework is chosen)

## Key Files

| File / Directory | Purpose                                       |
|------------------|-----------------------------------------------|
| `CLAUDE.md`      | AI assistant guidance and project conventions |

Add rows here as the project grows.

## Architecture Notes

_No architectural decisions recorded yet. Document them here as they are made._

## AI Assistant Instructions

When working in this repository:

1. **Read before writing** — always read existing files before modifying them
2. **Stay focused** — only make changes that are directly requested or clearly necessary
3. **Don't over-engineer** — prefer simple, minimal solutions; avoid abstractions until there is a clear need
4. **Respect existing patterns** — match the style and conventions already in use
5. **Test your changes** — run the test suite after modifications (once configured)
6. **Use the correct branch** — develop on the `claude/` branch assigned for your session; never push to `master` without explicit permission
7. **Update this file** — when adding tooling, conventions, or architectural decisions, keep `CLAUDE.md` current and note the date of the update
