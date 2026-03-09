# Contributing Guide

## Git Workflow & Semantic Versioning

This project uses **Commitizen** for structured commit messages and **Release Please** for automated semantic versioning and changelog generation.

## Making Commits

Instead of using `git commit`, use:

```bash
npm run commit
```

This will launch an interactive prompt that guides you through creating a properly formatted commit message.

### Commit Types

- **feat**: A new feature (bumps MINOR version, e.g., 1.0.0 → 1.1.0)
- **fix**: A bug fix (bumps PATCH version, e.g., 1.0.0 → 1.0.1)
- **docs**: Documentation only changes
- **style**: Code style changes (formatting, missing semicolons, etc.)
- **refactor**: Code changes that neither fix bugs nor add features
- **perf**: Performance improvements
- **test**: Adding or updating tests
- **chore**: Maintenance tasks, dependency updates, etc.

### Breaking Changes

If your change introduces breaking changes, indicate this in the commit prompt. This will bump the MAJOR version (e.g., 1.0.0 → 2.0.0).

## Releases

Releases are fully automated via [Release Please](https://github.com/googleapis/release-please-action), a GitHub Action that runs on every push to `main`.

### How It Works

1. Push conventional commits to `main` (directly or via merged PRs)
2. Release Please automatically creates or updates a **Release PR** titled `chore(main): release x.y.z`
3. The Release PR accumulates changelog entries from all new commits since the last release
4. When you are ready to release, **merge the Release PR**

### What Happens on Merge

Merging the Release PR triggers the following automatically:

- Version bump in `package.json`
- `CHANGELOG.md` updated with grouped entries (Features, Bug Fixes, etc.)
- Git tag created (e.g., `v1.0.1`)
- GitHub Release published with release notes

No manual version commands are needed. The version bump type is determined entirely by your commit messages.

### Changelog Sections

Only the following commit types appear in the changelog:

| Commit type | Changelog section |
| --- | --- |
| `feat` | Features |
| `fix` | Bug Fixes |
| `refactor` | Code Refactoring |
| `perf` | Performance Improvements |

Other types (`chore`, `docs`, `style`, `test`, `ci`, `build`) are hidden from the changelog but still tracked in git history.

## Workflow Example

```bash
# 1. Make your changes
git add .

# 2. Create a commit using Commitizen
npm run commit

# 3. Push to your branch
git push

# 4. Open a PR to main (or push directly if on main)
# 5. Release Please will automatically create/update a Release PR
# 6. Merge the Release PR when ready to publish a new version
```

## Branch Strategy

- **main**: Production-ready code
- **develop**: Integration branch for features
- **feature/\***: Feature branches
- **fix/\***: Bug fix branches

## Pull Request Guidelines

1. Keep PRs focused and small
2. Ensure all tests pass
3. Update documentation if needed
4. Use conventional commit format in PR title
5. Link related issues

## Questions?

If you're new to this workflow, don't worry! The interactive prompts will guide you through the process.
