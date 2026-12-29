# Contributing to MindFrame

First off, thank you for considering contributing to MindFrame! 🎉

This document provides guidelines and information about contributing to our project. Following these guidelines helps communicate that you respect the time of the developers managing and developing this project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [How to Contribute](#how-to-contribute)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Commit Guidelines](#commit-guidelines)
- [Community](#community)

## Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to [conduct@mindframe.com](mailto:conduct@mindframe.com).

## Getting Started

### Repository Structure

MindFrame uses a polyrepo architecture:

| Repository | Purpose | Tech Stack |
|------------|---------|------------|
| `platform-api` | Backend API | Python 3.12, FastAPI |
| `platform-web` | Frontend apps | TypeScript, Solid.js, Vite |
| `platform-infra` | Infrastructure | Terraform, Docker |
| `platform-docs` | Documentation | Docusaurus |

### What We're Looking For

- **Bug fixes** — Help us squash bugs!
- **Feature implementations** — Check our roadmap and open issues
- **Documentation improvements** — Typos, clarifications, examples
- **Test coverage** — More tests are always welcome
- **Performance improvements** — Make things faster

## Development Setup

### Prerequisites

- **Git** (latest stable)
- **Python 3.12+** (for `platform-api`)
- **Node.js 20+** (for `platform-web`)
- **pnpm 8+** (for `platform-web`)
- **Docker & Docker Compose** (for local development)

### Backend (`platform-api`)

```bash
# Clone the repository
git clone https://github.com/manifold-eng/platform-api.git
cd platform-api

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # or `.venv\Scripts\activate` on Windows

# Install dependencies
pip install -e ".[dev]"

# Start dependencies (PostgreSQL, Redis)
docker-compose up -d postgres redis

# Run migrations
alembic upgrade head

# Start the development server
uvicorn mindframe_api.main:app --reload
```

### Frontend (`platform-web`)

```bash
# Clone the repository
git clone https://github.com/manifold-eng/platform-web.git
cd platform-web

# Install dependencies
pnpm install

# Start the platform app
pnpm --filter @mindframe/platform dev

# Or start the marketing site
pnpm --filter @mindframe/marketing dev
```

### Running Tests

```bash
# Backend tests
cd platform-api
pytest

# Frontend tests
cd platform-web
pnpm test

# E2E tests
pnpm test:e2e
```

## How to Contribute

### Reporting Bugs

1. **Search existing issues** to see if it's already reported
2. **Use our bug report template** when creating a new issue
3. **Include reproduction steps** — the more detail, the better
4. **Add screenshots** for UI issues

### Suggesting Features

1. **Search existing issues** for similar suggestions
2. **Use our feature request template**
3. **Explain the use case** — why would this be valuable?
4. **Consider the scope** — is it a small tweak or a major feature?

### Your First Contribution

Looking for a place to start? Check issues labeled:

- `good first issue` — Simple issues for newcomers
- `help wanted` — Issues where we need community help
- `documentation` — Documentation improvements

## Pull Request Process

### Before You Start

1. **Open an issue first** for significant changes
2. **Discuss your approach** before investing time
3. **Check that no one else is working on it**

### Branch Naming

```
feature/ISSUE-123-add-chatbook-export
fix/ISSUE-456-token-refresh-loop
docs/update-api-reference
```

### Creating a Pull Request

1. **Fork the repository**
2. **Create a feature branch** from `develop`
3. **Make your changes** with clear, atomic commits
4. **Add/update tests** as appropriate
5. **Update documentation** if needed
6. **Ensure all tests pass** locally
7. **Submit a pull request** to `develop`

### PR Requirements

- [ ] All CI checks pass
- [ ] Code follows our style guidelines
- [ ] Tests added/updated
- [ ] Documentation updated (if applicable)
- [ ] CHANGELOG updated (for user-facing changes)
- [ ] At least one approval from maintainers

### Review Process

1. A maintainer will review your PR within 3 business days
2. Address any feedback or requested changes
3. Once approved, a maintainer will merge your PR
4. Your contribution will be included in the next release 🎉

## Coding Standards

### Python (Backend)

- **Formatter**: Ruff (`ruff format`)
- **Linter**: Ruff (`ruff check`)
- **Type Hints**: Required for all functions
- **Docstrings**: Google style

```python
def create_chatbook(
    title: str,
    collection_id: UUID,
    *,
    description: str | None = None,
) -> Chatbook:
    """Create a new chatbook in the specified collection.

    Args:
        title: The chatbook title.
        collection_id: The parent collection's UUID.
        description: Optional description for the chatbook.

    Returns:
        The newly created Chatbook instance.

    Raises:
        CollectionNotFoundError: If the collection doesn't exist.
    """
    pass
```

### TypeScript (Frontend)

- **Formatter**: Prettier
- **Linter**: ESLint
- **Types**: Strict TypeScript mode
- **Components**: Functional components with JSX

```typescript
interface CellProps {
  cell: Cell;
  onExecute: (cellId: string) => void;
  isExecuting?: boolean;
}

export const Cell: Component<CellProps> = (props) => {
  // Component implementation
};
```

### CSS/Styling

- **Framework**: Tailwind CSS
- **Conventions**: BEM-like for custom classes
- **Theme**: Use CSS custom properties from design system

## Commit Guidelines

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

### Types

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `style` | Formatting, no code change |
| `refactor` | Code restructuring |
| `perf` | Performance improvement |
| `test` | Test additions/fixes |
| `build` | Build system changes |
| `ci` | CI configuration |
| `chore` | Maintenance tasks |

### Examples

```
feat(chatbook): add export to training format

Implements JSON Lines export format compatible with
fine-tuning workflows.

Closes #123
```

```
fix(auth): prevent infinite refresh token loop

- Add exponential backoff
- Limit retries to 3 attempts
- Clear tokens after max retries

Fixes #456
```

## Community

- **GitHub Discussions** — Questions and ideas
- **Discord** — Real-time chat (coming soon)
- **Twitter** — Follow [@mindframe_io](https://twitter.com/mindframe_io)

## Recognition

Contributors are recognized in:

- Release notes
- The project README (for significant contributions)
- Our website's contributors page (coming soon)

---

Thank you for contributing to MindFrame! 🙏
