# CLAUDE.md

> This file provides guidance for AI assistants (including Claude Code) working in this repository.

## Repository Overview

- **Repository**: kps-kimpyoungsik/github
- **Status**: Newly initialized repository

## Project Structure

This repository is in its initial setup phase. As the project grows, update this section to reflect the directory layout.

```
/
├── CLAUDE.md          # AI assistant guidance (this file)
└── (project files)    # To be added
```

## Development Setup

### Prerequisites

<!-- Update with actual prerequisites as the project takes shape -->
- Git

### Getting Started

```bash
git clone <repository-url>
cd github
# Add setup steps here (e.g., npm install, pip install, etc.)
```

## Common Commands

<!-- Populate these as the project adds tooling -->

| Task       | Command             |
|------------|---------------------|
| Build      | _Not configured yet_ |
| Test       | _Not configured yet_ |
| Lint       | _Not configured yet_ |
| Format     | _Not configured yet_ |

## Coding Conventions

### General

- Write clear, self-documenting code; add comments only where the logic is non-obvious
- Keep functions focused and small
- Prefer explicit over implicit
- Follow the principle of least surprise

### Git Workflow

- Use descriptive commit messages: start with a verb in imperative mood (e.g., "Add", "Fix", "Update")
- Keep commits atomic — one logical change per commit
- Branch naming: use prefixes like `feature/`, `fix/`, `chore/` for topic branches

### Code Style

- Follow the language-specific conventions adopted by this project
- Run the linter and formatter before committing (once configured)
- No trailing whitespace; end files with a newline

## Testing Guidelines

- Write tests for new functionality
- Ensure all tests pass before pushing
- Place test files alongside source files or in a dedicated `tests/` directory (to be decided)

## Key Files to Know

| File / Directory | Purpose |
|------------------|---------|
| `CLAUDE.md`      | AI assistant guidance and project conventions |

<!-- Add rows as the project grows -->

## Architecture Notes

<!-- Document architectural decisions, patterns, and design principles here as the project evolves -->

_No architecture decisions recorded yet._

## AI Assistant Instructions

When working in this repository:

1. **Read before writing** — always read existing files before modifying them
2. **Stay focused** — only make changes that are directly requested or clearly necessary
3. **Don't over-engineer** — prefer simple, minimal solutions
4. **Respect existing patterns** — match the style and conventions already in use
5. **Test your changes** — run the test suite after making modifications (once available)
6. **Update this file** — when adding new tooling, conventions, or architectural decisions, keep CLAUDE.md current
