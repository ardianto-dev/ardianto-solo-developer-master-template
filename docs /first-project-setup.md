# First Project Setup

Use this checklist after creating a new repository from the template.

## 1. Define the project

- [ ] Replace the template README with the product purpose, target users, core features, and non-goals.
- [ ] Choose a runtime and framework based on requirements, team skills, ecosystem maturity, and hosting constraints.
- [ ] Record supported runtime versions and the package manager/toolchain.
- [ ] Define the first milestone and a small, testable vertical slice.

## 2. Establish the codebase

- [ ] Add the minimal application skeleton and lockfile.
- [ ] Add formatting, linting, type checking (where applicable), and unit tests.
- [ ] Add a safe `.env.example`; document each variable and never include real values.
- [ ] Add health checks and structured logging when the app needs a server or worker.
- [ ] Add database migrations only when persistence is introduced.
- [ ] Update `AGENTS.md` with real commands, architecture, module boundaries, and current constraints.
- [ ] Add the matching Dependabot ecosystem(s) in `.github/dependabot.yml` once dependency manifests and lockfiles are committed (for example npm, pip, bundler, or cargo). Do not enable ecosystems the project does not use.

## 3. Security baseline

- [ ] Enable GitHub secret scanning and push protection if available for the repository/plan.
- [ ] Enable Dependabot alerts and security updates.
- [ ] Review repository Actions permissions; use read-only defaults.
- [ ] Store deployment credentials in GitHub Environments or an external secret manager.
- [ ] Use synthetic test data and least-privilege service accounts.
- [ ] Define backup, restore, and incident-response expectations before production.
- [ ] Apply the recommended `main` branch ruleset from [GitHub Security Baseline](github-security-baseline.md).

## 4. Delivery baseline

- [ ] Make CI install from the lockfile and run lint, typecheck, tests, and build.
- [ ] Add integration tests for critical persistence or external-service flows.
- [ ] Build immutable artifacts and deploy by commit SHA or image digest.
- [ ] Add a manual production approval gate for a solo-maintained production system.
- [ ] Document rollback and migration compatibility.

## 5. Keep scope small

Do not add Kubernetes, microservices, queues, caches, or multiple databases by default. Introduce each component only when a measurable requirement justifies its operational cost.
