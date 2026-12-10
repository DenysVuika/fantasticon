# AGENTS.md

Guide for AI agents and developers working on the Fantasticon project.

## Project Overview

**Fantasticon** is a TypeScript-based icon font generation tool that converts SVG icons into web-ready font formats (TTF, WOFF, WOFF2, EOT) with multiple output formats (CSS, SCSS, SASS, HTML, JSON, TypeScript).

- **Language:** TypeScript
- **Package Manager:** pnpm (v10.12.4)
- **Node Version:** ≥24.14.0
- **Testing:** Vitest (5.1.2)
- **Build Tool:** tsup
- **Linter:** oxlint + oxfmt
- **Release Automation:** semantic-release (auto-publishes to npm)

## Workflow & Branch Strategy

### Branch Naming

Create feature branches for all new units of work:

```
feature/[description]      # New features
fix/[description]          # Bug fixes & security updates
chore/[description]        # Maintenance (no release triggered)
docs/[description]         # Documentation
ci/[description]           # CI/CD improvements
refactor/[description]     # Code refactoring
```

### Creating a New Feature

1. **Create a feature branch** from `master`:

   ```bash
   git checkout master && git pull origin master
   git checkout -b feature/my-feature-name
   ```

2. **Make your changes** and test locally:

   ```bash
   pnpm test          # Run all tests
   pnpm run typecheck # Type check
   pnpm run lint      # Lint code
   ```

3. **Commit with proper prefix** (see Commit Message Conventions below)

4. **Push and create PR**:

   ```bash
   git push --set-upstream origin feature/my-feature-name
   # Then create PR via GitHub web or: gh pr create
   ```

5. **Merge when green** (all checks pass)

## Commit Message Conventions

**Critical:** Semantic-release uses commit message prefixes to determine version bumps and npm publication.

### Recognized Prefixes

| Prefix             | Meaning                                         | Version Bump  | Publishes | Example                               |
| ------------------ | ----------------------------------------------- | ------------- | --------- | ------------------------------------- |
| `fix:`             | Bug fixes, security updates, dependency updates | Patch (0.0.X) | ✅ Yes    | `fix: update dependencies`            |
| `feat:`            | New features                                    | Minor (0.X.0) | ✅ Yes    | `feat: add JSON export format`        |
| `BREAKING CHANGE:` | Breaking API changes                            | Major (X.0.0) | ✅ Yes    | Add to footer or conventional commits |
| `chore:`           | Maintenance, config changes                     | None          | ❌ No     | `chore: update linter config`         |
| `docs:`            | Documentation only                              | None          | ❌ No     | `docs: add setup guide`               |
| `ci:`              | CI/CD pipeline changes                          | None          | ❌ No     | `ci: add GitHub Actions`              |
| `refactor:`        | Code refactoring (no behavior change)           | None          | ❌ No     | `refactor: simplify code`             |
| `test:`            | Test additions/changes                          | None          | ❌ No     | `test: add unit tests`                |

### Examples

**Will publish to npm:**

```
fix: resolve security vulnerabilities in dependencies

Updated @xmldom/xmldom and cross-spawn to patch CVE issues.
```

```
feat: add WebFont format support

Implements automatic WebFont (.woff) generation for icon sets.
```

**Won't publish (use sparingly):**

```
chore: remove Jest configuration

Migrated test suite to Vitest.
```

## Testing Requirements

All changes require passing tests before merging:

```bash
# Run all tests
pnpm test

# Expected output: All tests pass
# Test Files  27 passed (27)
# Tests  193 passed (193)
```

If adding new functionality or fixing bugs, **add corresponding tests** in the same PR.

## Code Quality

Before pushing, ensure code quality:

```bash
# Type checking
pnpm run typecheck

# Linting
pnpm run lint

# Building
pnpm run build
```

## Pull Request Process

1. **Title:** Use same prefix as commit (e.g., `fix:`, `feat:`)
2. **Description:** Explain what changed and why
3. **Linked Issues:** Reference any related issues (`Fixes #123`)
4. **Tests:** Confirm all tests pass locally
5. **No WIP:** Only create draft PRs if actively soliciting early feedback

Example PR description:

```markdown
## Summary

Adds support for WOFF2 font format output.

## Why

Users requested WOFF2 support for better compression and browser support.

## Changes

- Added wawoff2 dependency
- Implemented WOFF2 generator
- Added tests for format conversion

## Testing

✅ All 193 tests pass
```

## Security & Dependencies

### Dependency Updates

- Dependabot creates automated PRs for dependency updates
- For security fixes, use `fix:` prefix so they trigger releases
- For regular updates, `chore:` is fine (but won't auto-publish)
- Use `pnpm update --latest` to bulk update and audit

### Running Security Audits

```bash
pnpm audit                       # View all vulnerabilities
pnpm audit --audit-level=moderate  # Filter by severity
```

## Semantic Release & npm Publishing

**Automatic on merge to `master`:**

- ✅ Detects commit messages
- ✅ Bumps version in package.json
- ✅ Generates CHANGELOG.md
- ✅ Creates GitHub Release with notes
- ✅ Publishes to npm

**No action needed** — semantic-release handles everything via GitHub Actions.

## Common Tasks

### Add a New Feature

```bash
git checkout -b feature/my-new-feature
# ... make changes ...
# ... add tests ...
pnpm test
git add -A
git commit -m "feat: add my new feature

Detailed description of what was added and why."
git push --set-upstream origin feature/my-new-feature
# Create PR via GitHub
```

### Fix a Bug

```bash
git checkout -b fix/bug-description
# ... fix the issue ...
# ... verify test passes ...
pnpm test
git add -A
git commit -m "fix: resolve bug with X functionality

Steps to reproduce:
- Do A
- Do B
- Observe issue C

This PR fixes it by..."
git push --set-upstream origin fix/bug-description
# Create PR via GitHub
```

### Update Dependencies

```bash
git checkout -b fix/update-dependencies
pnpm update --latest
pnpm test  # Ensure no breakage
pnpm run typecheck
pnpm run lint
git add -A
git commit -m "fix: update dependencies

Updated all direct dependencies to latest versions.
Resolved N security vulnerabilities."
git push --set-upstream origin fix/update-dependencies
# Create PR via GitHub
```

### Documentation Only

```bash
git checkout -b docs/add-setup-guide
# ... edit markdown files ...
git add -A
git commit -m "docs: add comprehensive setup guide"
git push --set-upstream origin docs/add-setup-guide
# Create PR — this won't trigger npm publish
```

## Project Structure

```
fantasticon/
├── src/
│   ├── cli/              # CLI command-line interface
│   ├── core/             # Core generation logic
│   ├── generators/       # Format generators (CSS, SCSS, etc)
│   │   └── asset-types/  # Individual asset type implementations
│   ├── types/            # TypeScript type definitions
│   ├── utils/            # Utility functions
│   └── __tests__/        # Test files (mirror src structure)
├── templates/            # Handlebars templates for output formats
├── vitest.config.js      # Test runner configuration
├── tsconfig.json         # TypeScript configuration
├── package.json          # Project metadata & scripts
├── AGENTS.md             # This file
├── README.md             # User documentation
└── LICENSE               # MIT License
```

## Common Gotchas

### ❌ Using `chore:` for Release-Worthy Changes

If you fix a security issue or update dependencies, use `fix:` not `chore:`. The `fix:` prefix ensures semantic-release publishes a new version.

### ❌ Forgetting to Add Tests

Any new feature or bug fix should include tests. The repo has strong test coverage (193 tests).

### ❌ Pushing Directly to master

Always use feature branches and PRs. This allows CI checks to run and maintains history.

### ❌ Large Monolithic Changes

Prefer smaller PRs focusing on a single unit of work. Easier to review, test, and revert if needed.

## Useful Commands

```bash
# Testing
pnpm test                 # Run all tests
pnpm test --ui            # Run tests with UI

# Building
pnpm run build            # Build dist/ and type definitions
pnpm run typecheck        # Type check without building

# Code Quality
pnpm run lint             # Run oxlint + oxfmt checks

# Git/GitHub
git log --oneline -10     # Recent commits
gh pr list --state all    # All PRs (open/closed/merged)
gh pr create              # Create a PR interactively
```

## Troubleshooting

### Tests failing locally but passing on CI

- Ensure you're using Node 24.14.0+: `node --version`
- Clear cache: `pnpm install && pnpm test`
- Check vitest is updated: `pnpm ls vitest`

### Type errors after updating dependencies

Run: `pnpm run typecheck` to identify issues
Update type definitions if needed

### Linting fails on push

Run locally: `pnpm run lint`
Most issues can auto-fix: `oxfmt --write .`

## Questions?

Refer to:

- **User docs:** See README.md
- **Issue tracker:** GitHub Issues for bugs/features
- **Code:** Source is well-structured and commented where needed

---

**Last Updated:** 2026-12-10  
**Node Version Requirement:** ≥24.14.0  
**pnpm Version:** 10.12.4
