# Contributing

This repository is a reusable template. Keep contributions generic unless a project-specific stack has been deliberately introduced.

## Before changing files

1. Read `AGENTS.md` and the relevant files under `.github/instructions/`.
2. Inspect the current tree; do not assume that application code, package scripts, Dockerfiles, or deployment infrastructure exist.
3. For multi-file changes, state a short plan and acceptance criteria first.

## Development expectations

- Keep changes focused and explain the reason for new dependencies or infrastructure.
- Update documentation when behavior, configuration, or operational steps change.
- Add tests when application behavior is introduced or changed.
- Never commit secrets, production data, generated credentials, or local environment files.
- Run the checks that are actually configured in the project and report their exact results.

## Commit and pull request

Use Conventional Commits where practical, for example:

- `feat: add account recovery`
- `fix: handle expired sessions`
- `docs: clarify local setup`
- `chore: update workflow dependencies`

Open a pull request with a clear summary, verification notes, and security/data/deployment impact. A solo maintainer should still inspect the full diff before merging.

## Local tooling

The template itself does not require Node.js, pnpm, Docker, or a database. Install the tools required by the application only after choosing its stack.
