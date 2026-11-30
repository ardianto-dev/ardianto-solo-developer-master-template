# First project setup

1. Create a repository using the GitHub template. Choose visibility deliberately and confirm license and branding rights.
2. Verify default branch, squash-only merge, automatic branch deletion and PR-only ruleset. Template creation does not guarantee inherited administrative settings.
3. Keep required approvals at zero for a solo maintainer. Block force pushes and deletion of the default branch; resolve review threads.
4. Run Template CI and CodeQL. Once successful, register the exact GitHub Actions check name (Validate template files) as required in the ruleset. Verify a failing check blocks merging. Add CodeQL as required only after confirming reliable availability and execution on every PR.
5. Enable available dependency graph, Dependabot alerts and security updates, secret scanning, push protection and private vulnerability reporting. Verify plan limitations before relying on enforcement, particularly for private repositories. Do not purchase services automatically.
6. Select the application stack and document actual setup, lint, test, build and runtime commands in AGENTS.md. Add application CI, relevant CodeQL languages and Dependabot ecosystems when manifests exist.
7. Keep credentials outside Git. Configure deployment and environments only when needed.

The template itself requires no application runtime or database. GitHub-hosted CI uses the workflow tools declared in the repository.
