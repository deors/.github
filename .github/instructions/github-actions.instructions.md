---
applyTo: ".github/workflows/**"
---

## Workflow Structure and Organization
- Use clear, descriptive workflow and job names
- Organize workflows by purpose (CI, CD, release, security, etc.) in separate files
- Always set `permissions` at the workflow or job level using least-privilege; default to `contents: read`

## Workflow Triggers
- Choose appropriate triggers (`push`, `pull_request`, `schedule`, `workflow_dispatch`, etc.)
- Use `paths` filters so workflows run only when relevant files change
- Use `branches` filters to target specific branches; combine with `paths-ignore` where needed
- Use `workflow_dispatch` with typed `inputs` for manually triggered workflows

## Job Configuration
- Use descriptive job IDs and `name` fields
- Set `timeout-minutes` on all jobs to prevent hanging runs
- Use `needs` to declare job dependencies; use `if` conditionals to skip jobs when not needed
- Set `concurrency` with `cancel-in-progress: true` to avoid redundant runs on the same branch

## Steps Best Practices
- Pin action versions to a full-length commit SHA for production workflows, or to a semantic version tag (e.g., `@v4`) for lower-risk use cases
- Use official GitHub-maintained actions (`actions/*`) before third-party alternatives
- Name every step clearly; use `if` conditionals to control optional step execution

## Security
- Store all secrets in GitHub Secrets and reference them with `${{ secrets.SECRET_NAME }}`; never hardcode credentials
- Use GitHub OIDC (`id-token: write`) for authenticating to cloud providers instead of long-lived static credentials
- Set minimal `permissions` — explicitly grant only what each job needs
- Use `github/codeql-action` for automated security scanning on push and pull request events
- Use environments with protection rules (required reviewers, deployment branches) for production deployments
- Pin third-party actions to a commit SHA and review them before use

## Caching and Optimization
- Cache dependencies using tool-specific built-in caching (`setup-java cache: maven`, `setup-node cache: npm`) before falling back to `actions/cache@v4`
- For Java workflows, always use the latest LTS version; verify at https://adoptium.net/temurin/releases/ and update `java-version` accordingly rather than hardcoding an older release
- Use `actions/upload-artifact@v4` and `actions/download-artifact@v4` to share data between jobs
- Run independent jobs in parallel; use `needs` only when there is a true dependency
- Use `fetch-depth: 1` (shallow clone) unless full history is required
- Use `concurrency` groups to cancel superseded runs on feature branches

## Matrix Builds
- Use `strategy.matrix` to test across multiple versions or platforms
- Set `fail-fast: false` when you want all matrix combinations to complete even if one fails
- Use `include`/`exclude` to add or remove specific combinations
- Keep matrix dimensions small to avoid excessive job counts

## Reusable Workflows and Composite Actions
- Extract repeated patterns into reusable workflows (`workflow_call`) or composite actions
- Document all `inputs`, `outputs`, and `secrets` in reusable workflows with descriptions and types
- Version composite actions with tags; reference them by tag or commit SHA

## Environment Variables and Secrets
- Prefer `vars.*` (repository/environment variables) for non-sensitive configuration and `secrets.*` for sensitive values
- Set `env` at the lowest applicable scope (step > job > workflow)
- Document required secrets and variables in the workflow file comments or the repository README

## Common Action Versions
- `actions/checkout@v4`
- `actions/setup-node@v4`
- `actions/setup-java@v4`
- `actions/setup-python@v5`
- `actions/cache@v4`
- `actions/upload-artifact@v4`
- `actions/download-artifact@v4`
- `github/codeql-action/init@v3`
- `github/codeql-action/analyze@v3`
- `codecov/codecov-action@v5`
- `docker/build-push-action@v6`
- `docker/login-action@v3`
- `aws-actions/configure-aws-credentials@v4`

## Example: Basic CI Workflow
```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 30

    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 25
        uses: actions/setup-java@v4
        with:
          java-version: '25'
          distribution: 'temurin'
          cache: 'maven'

      - name: Build and test
        run: mvn --batch-mode clean verify

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: target/surefire-reports/
```

## Debugging Tips
- Enable step debug logging by setting the `ACTIONS_STEP_DEBUG` secret to `true`
- Use `actions/upload-artifact@v4` to preserve logs and test results for failed runs
- Output variable values with `echo "value=${{ env.MY_VAR }}"` in run steps
- Test workflows locally with the `act` CLI when possible
