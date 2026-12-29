# .github

This repository contains organization-wide GitHub configurations for the [Manifold](https://github.com/manifold-eng) engineering organization.

## Contents

```
.github/
├── profile/
│   └── README.md           # Organization profile (shown on github.com/manifold-eng)
├── ISSUE_TEMPLATE/
│   ├── bug_report.yml      # Bug report template
│   ├── feature_request.yml # Feature request template
│   └── config.yml          # Issue template configuration
├── workflows/
│   ├── ci-python.yml       # Reusable Python CI workflow
│   ├── ci-node.yml         # Reusable Node.js CI workflow
│   ├── release.yml         # Reusable release workflow
│   └── codeql.yml          # Security scanning workflow
├── PULL_REQUEST_TEMPLATE.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── CODEOWNERS
├── FUNDING.yml
├── dependabot.yml
└── README.md               # This file
```

## Usage

### Issue & PR Templates

These templates are automatically used across all repositories in the organization that don't have their own templates.

### Reusable Workflows

Call these workflows from your repository's workflows:

```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  python-ci:
    uses: manifold-eng/.github/.github/workflows/ci-python.yml@main
    with:
      python-version: '3.12'

  node-ci:
    uses: manifold-eng/.github/.github/workflows/ci-node.yml@main
    with:
      node-version: '20'
```

### Dependabot

Dependabot configuration is set at the repository level. Each repo should have its own `dependabot.yml` based on its specific needs. This repo contains a template that can be copied.

## Maintenance

This repository is maintained by [@manifold-eng/devops-team](https://github.com/orgs/manifold-eng/teams/devops-team).

## License

MIT License - See [LICENSE](LICENSE) for details.
