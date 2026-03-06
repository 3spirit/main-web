# CLAUDE.md

This file provides guidance to AI assistants (Claude Code and similar tools) working in this repository.

## Project Overview

**Repository:** `main-web`
**Purpose:** Website project (early stage — no source code yet)
**Remote:** `http://local_proxy@127.0.0.1:27878/git/3spirit/main-web`

This repository is at its initial state. As the project evolves, update this file to reflect the actual stack, structure, and conventions in use.

---

## Repository State

As of initial setup, the repository contains only:
- `README.md` — minimal project description
- `CLAUDE.md` — this file

There are no source files, build configs, dependencies, or tests yet. When those are added, update the relevant sections below.

---

## Git Workflow

### Branch Strategy
- `master` — stable, production-ready code
- `claude/<task-id>` — Claude Code session branches (auto-created per session)
- Feature branches should follow: `feature/<short-description>`
- Bug fix branches: `fix/<short-description>`

### Commit Conventions
Use clear, descriptive commit messages in the imperative mood:
```
Add user authentication flow
Fix broken navigation link on mobile
Update dependencies to latest versions
```

### Push Rules
- Always push to the designated branch for your session
- Never force-push to `master` without explicit permission
- Use `git push -u origin <branch-name>` for new branches

---

## Development Setup

> This section should be updated once a tech stack is chosen and dependencies are added.

Expected setup steps (to be filled in):
```bash
# Install dependencies
# <package manager> install

# Set up environment
# cp .env.example .env

# Start development server
# <start command>
```

---

## Project Structure

> Update this section as directories and files are created.

```
main-web/
├── README.md
└── CLAUDE.md
```

When source code is added, document the structure here with a brief description of each major directory.

---

## Tech Stack

> Fill in once decisions are made.

- **Framework:** TBD
- **Language:** TBD
- **Styling:** TBD
- **Testing:** TBD
- **Build tool:** TBD
- **Package manager:** TBD

---

## Testing

> Update once a test framework is configured.

To run tests:
```bash
# <test command>
```

- Write tests alongside new features
- All tests must pass before merging to `master`
- Include unit tests for logic-heavy code and integration tests for critical flows

---

## Code Style & Conventions

> These are placeholder conventions. Update to match the actual tooling in use.

- Follow the formatting rules enforced by the project's linter/formatter
- Run linting before committing: `<lint command>`
- Keep functions small and single-purpose
- Prefer explicit variable names over short abbreviations
- Avoid leaving `console.log` / debug statements in committed code

---

## Environment Variables

> Document any required environment variables here once added.

Copy `.env.example` to `.env` and fill in values. Never commit `.env` to version control.

```
# Example (to be replaced with actual vars)
# API_URL=
# DATABASE_URL=
```

---

## CI/CD

> Update once a pipeline is configured.

No CI/CD is configured yet. When added, document:
- What triggers builds
- How deployments work
- Branch protection rules

---

## Notes for AI Assistants

- This repo is in early setup — avoid assuming any framework or library is present until confirmed
- Before creating new files, check if an appropriate one already exists
- Keep changes minimal and focused on what was requested
- Update this `CLAUDE.md` whenever the stack, structure, or conventions change significantly
- Do not commit `.env` files or secrets
- Prefer editing existing files over creating new ones when possible
