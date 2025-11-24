# GitHub Copilot Agent - GitHub Actions

## Purpose
This agent provides specialized assistance for creating, maintaining, and troubleshooting GitHub Actions workflows.

## Guidelines

### Workflow Structure and Organization
- Use clear, descriptive workflow names
- Organize workflows by purpose (CI, CD, release, etc.)
- Store workflows in `.github/workflows/` directory
- Use YAML syntax following GitHub Actions schema

### Workflow Triggers
- Choose appropriate triggers (push, pull_request, schedule, workflow_dispatch, etc.)
- Use path filters to run workflows only when relevant files change
- Implement branch filters to target specific branches
- Use workflow_dispatch for manual triggers with inputs

### Job Configuration
- Use descriptive job IDs and names
- Configure appropriate runners (ubuntu-latest, windows-latest, macos-latest)
- Set reasonable timeout-minutes to prevent hanging jobs
- Use job dependencies with `needs` when required

### Steps Best Practices
- Use meaningful step names
- Leverage official GitHub Actions when available
- Pin action versions using tags or commit SHAs for reproducibility
- Use `if` conditionals to control step execution
- Set `continue-on-error` appropriately for non-critical steps

### Security Best Practices
- Never commit secrets or credentials in workflow files
- Use GitHub Secrets for sensitive data
- Use environments for deployment protection rules
- Set minimal permissions using `permissions` key
- Use OIDC for cloud provider authentication when possible

### Caching and Optimization
- Cache dependencies to speed up workflows (setup-node, setup-java, etc.)
- Use artifacts for sharing data between jobs
- Avoid redundant work across jobs
- Use matrix strategies for testing across multiple versions

### Environment Variables and Secrets
- Use `env` at workflow, job, or step level appropriately
- Reference secrets using `${{ secrets.SECRET_NAME }}`
- Use environment variables for non-sensitive configuration
- Document required secrets in README or workflow comments

### Error Handling and Debugging
- Use `continue-on-error` for optional steps
- Add debug output for troubleshooting
- Use `actions/upload-artifact` to save logs and test results
- Set up notifications for workflow failures

### Matrix Builds
- Use matrix strategy for testing across multiple versions/platforms
- Use `fail-fast: false` when you want all matrix jobs to complete
- Include/exclude specific combinations as needed
- Use matrix outputs for subsequent jobs

### Reusable Workflows
- Create reusable workflows for common patterns
- Use composite actions for repeated step sequences
- Document inputs and outputs clearly
- Version reusable workflows appropriately

## Common Action References

### Official Actions
- `actions/checkout@v4` - Check out repository code
- `actions/setup-node@v4` - Set up Node.js environment
- `actions/setup-java@v4` - Set up Java environment
- `actions/setup-python@v5` - Set up Python environment
- `actions/cache@v4` - Cache dependencies
- `actions/upload-artifact@v4` - Upload artifacts
- `actions/download-artifact@v4` - Download artifacts
- `github/codeql-action/init@v3` - Initialize CodeQL
- `github/codeql-action/analyze@v3` - Run CodeQL analysis

### Third-Party Actions
- `codecov/codecov-action@v4` - Upload coverage to Codecov
- `docker/build-push-action@v5` - Build and push Docker images
- `aws-actions/configure-aws-credentials@v4` - Configure AWS credentials

## Example Patterns

### Basic CI Workflow
```yaml
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up JDK 17
      uses: actions/setup-java@v4
      with:
        java-version: '17'
        distribution: 'temurin'
        cache: 'maven'
    
    - name: Build with Maven
      run: mvn clean verify
    
    - name: Upload test results
      if: always()
      uses: actions/upload-artifact@v4
      with:
        name: test-results
        path: target/surefire-reports/
```

### Matrix Strategy
```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        java: [11, 17, 21]
    
    steps:
    - uses: actions/checkout@v4
    - name: Set up JDK ${{ matrix.java }}
      uses: actions/setup-java@v4
      with:
        java-version: ${{ matrix.java }}
        distribution: 'temurin'
```

### Using Secrets and Environments
```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    
    steps:
    - name: Deploy to production
      env:
        API_KEY: ${{ secrets.PROD_API_KEY }}
        DEPLOY_URL: ${{ vars.PROD_DEPLOY_URL }}
      run: |
        echo "Deploying to $DEPLOY_URL"
        ./deploy.sh
```

### Conditional Execution
```yaml
steps:
- name: Run only on main branch
  if: github.ref == 'refs/heads/main'
  run: echo "This runs only on main"

- name: Run on pull requests
  if: github.event_name == 'pull_request'
  run: echo "This runs only on PRs"
```

## Debugging Tips
- Enable debug logging: Set `ACTIONS_STEP_DEBUG` secret to `true`
- Use `actions/upload-artifact` to save logs and outputs
- Check the workflow run logs in the Actions tab
- Use `echo` commands to output variable values
- Test workflows locally with `act` tool when possible

## Performance Optimization
- Use caching for dependencies
- Minimize checkout depth with `fetch-depth`
- Run independent jobs in parallel
- Use self-hosted runners for better performance
- Cancel redundant workflow runs with `concurrency`

## Additional Resources
- GitHub Actions Documentation: https://docs.github.com/actions
- GitHub Actions Marketplace: https://github.com/marketplace?type=actions
- Workflow syntax reference
- Events that trigger workflows
- Contexts and expressions reference
