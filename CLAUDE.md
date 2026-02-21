# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working on this repository.

---

## Repository Overview

This is a new repository (`Inspo128/Coding`) currently being set up. This CLAUDE.md will evolve as the project grows. When the codebase is populated, update this file to reflect the actual structure, technologies, and conventions in use.

---

## Quick-Start Commands

> Update this section once the project is initialized with a build system, package manager, or language toolchain.

```bash
# Example placeholders — replace with real commands as the project matures
# Install dependencies
<install-command>

# Run the project
<run-command>

# Run tests
<test-command>

# Lint / format
<lint-command>

# Build for production
<build-command>
```

---

## Repository Structure

```
Coding/
├── CLAUDE.md          # This file — AI assistant guidance
└── ...                # Project files to be added
```

Update this tree as directories and files are added.

---

## Development Workflow

### Branching Strategy

- **Main branch**: `main` (or `master`) — always production-ready
- **Feature branches**: `claude/<short-description>-<session-id>` for AI-assisted work
- **Human feature branches**: `feature/<short-description>`
- **Bug fixes**: `fix/<short-description>`

### Commit Conventions

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(optional scope): <short imperative summary>

[optional body]

[optional footer(s)]
```

Common types:

| Type       | When to use                                      |
|------------|--------------------------------------------------|
| `feat`     | New feature                                      |
| `fix`      | Bug fix                                          |
| `docs`     | Documentation changes only                       |
| `style`    | Formatting, missing semicolons, etc. (no logic)  |
| `refactor` | Code restructuring without feature change or fix |
| `test`     | Adding or updating tests                         |
| `chore`    | Build process, tooling, dependency updates       |
| `ci`       | CI/CD configuration changes                      |

Example:

```
feat(auth): add JWT-based login endpoint

Implements POST /auth/login that returns a signed JWT on success.
Closes #12
```

### Pull Request Guidelines

- Keep PRs small and focused on a single concern.
- Include a clear description of **what** changed and **why**.
- Link to the relevant issue if one exists.
- Ensure all checks pass before requesting review.

---

## Code Conventions

> Populate this section based on the languages and frameworks adopted.

### General Principles

- **Clarity over cleverness** — write code that is easy to read and reason about.
- **Minimal surface area** — only add what is needed for the current task. Avoid speculative abstractions.
- **No dead code** — remove unused variables, functions, imports, and files entirely rather than commenting them out.
- **Consistent naming** — follow the convention already present in the file you are editing.

### Formatting

- Use the project's auto-formatter (e.g., Prettier, Black, gofmt, rustfmt) rather than enforcing personal style.
- Do not reformat files unrelated to the current change.

### Error Handling

- Handle errors at the boundary where they can be meaningfully acted upon.
- Propagate errors with enough context to diagnose the root cause.
- Do not swallow errors silently.

### Testing

- Write tests for new logic; do not leave new functionality untested.
- Prefer small, focused unit tests over large integration tests where possible.
- Tests should be deterministic and not depend on external services unless explicitly integration tests.

---

## AI Assistant Instructions

These instructions apply specifically to Claude and other AI coding assistants.

### Before Making Changes

1. **Read before editing.** Never modify a file without reading it first.
2. **Understand the context.** Explore related files to understand how the piece you are changing fits into the whole.
3. **Ask when unclear.** If the requirements are ambiguous, ask rather than guessing.

### Scope of Changes

- Make only the changes that are directly requested or clearly necessary.
- Do not refactor surrounding code, add extra features, or "clean up" unrelated areas.
- Do not add comments, docstrings, or type annotations to code you did not write unless explicitly asked.

### Security

- Never introduce command injection, SQL injection, XSS, path traversal, or other OWASP Top 10 vulnerabilities.
- Do not hard-code secrets, credentials, API keys, or tokens. Use environment variables or a secrets manager.
- Validate input at system boundaries (user input, external APIs); trust internal code.

### Git Operations

- Always develop on the designated feature branch.
- Use `git push -u origin <branch-name>` when pushing.
- Branch names for AI-assisted work must start with `claude/`.
- Commit messages should follow the Conventional Commits format above.
- Never force-push to `main` or `master`.
- Never amend a previous commit unless explicitly instructed.

### When Tests Exist

- Run the test suite before committing to confirm nothing is broken.
- Fix failing tests before marking work as complete.
- Do not comment out or delete tests to make the suite pass.

---

## Environment Variables

> Document required environment variables here as the project grows.

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| _(none yet)_ | | | |

Store secrets in a `.env` file (never commit it) and provide a `.env.example` with placeholder values.

---

## CI/CD

> Document CI/CD pipelines here once they are configured (GitHub Actions, GitLab CI, etc.).

---

## Updating This File

This document should be kept current. When you add:

- A new language or framework → update **Quick-Start Commands** and **Code Conventions**
- A new directory → update **Repository Structure**
- A new environment variable → update **Environment Variables**
- A new CI/CD pipeline → update **CI/CD**

The goal is that any AI assistant (or new human contributor) can read this file and immediately understand how to work effectively in this repository.
