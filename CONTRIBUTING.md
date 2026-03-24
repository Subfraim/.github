# Contributing to Subfraim

## Commit Message Convention

We use [Conventional Commits](https://www.conventionalcommits.org/) to automate versioning and changelog generation via [Release Please](https://github.com/googleapis/release-please).

### Format

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Types

| Type | Description | Version bump |
|------|-------------|-------------|
| `feat` | New feature | Patch (pre-1.0) / Minor (post-1.0) |
| `fix` | Bug fix | Patch |
| `perf` | Performance improvement | Patch |
| `refactor` | Code change that neither fixes a bug nor adds a feature | None |
| `docs` | Documentation only | None |
| `chore` | Maintenance (deps, CI, tooling) | None (hidden from changelog) |

### Breaking Changes

Append `!` after the type or add a `BREAKING CHANGE:` footer:

```
feat!: redesign capture pipeline API

BREAKING CHANGE: CaptureConfig struct fields renamed
```

Breaking changes bump **Minor** (pre-1.0) or **Major** (post-1.0).

### Scoped Commits (Multi-Project Repos)

For repos with multiple projects (e.g. video-suite has `capture` and `video-editor`), use scopes to target a specific project:

```
feat(capture): add new encoding pipeline
fix(video-editor): resolve timeline rendering bug
```

Scoped commits only trigger a release for the specified project. Unscoped commits may trigger releases for all projects.

### Examples

```
feat: add actor filtering to property tracker
fix: resolve TLS handshake timeout on slow connections
perf(capture): reduce frame encoding latency by 30%
refactor: extract IPC protocol into shared module
docs: update architecture diagram
chore: bump flatbuffers to 24.12
```

## How Releases Work

We use **Release Please** to automate releases:

1. Push conventional commits to `main` (via merged PRs)
2. Release Please automatically opens a **release PR** that:
   - Bumps the version based on commit types
   - Generates a changelog from commit messages
3. When you're ready to release, **merge the release PR**
4. Release Please creates a git tag and GitHub Release
5. CI publishes artifacts (NuGet packages, zips, etc.)

You control when releases happen by choosing when to merge the release PR. Multiple feature PRs can land on `main` before you release.

### Pre-1.0 Versioning

While a project is below version 1.0.0:
- `fix:` bumps patch (0.0.1 → 0.0.2)
- `feat:` bumps patch (0.0.2 → 0.0.3)
- `feat!:` bumps minor (0.0.3 → 0.1.0)

## Branch Workflow

```
feature-branch → PR to main → code review → merge
                                              ↓
                              Release Please updates release PR
                                              ↓
                              Merge release PR when ready → publish
```

- **Feature branches**: all development happens here
- **main**: stable, releasable code only (via merged PRs)
- **Release PRs**: auto-managed by Release Please, merge to publish

## Code Formatting

### C/C++ (clang-format)

All repos include a `.clang-format` config and a pre-commit hook.

**Setup the hook (one-time per clone):**
```bash
git config core.hooksPath scripts
```

This auto-formats staged C/C++ files on commit. CI also runs a format check.

### TypeScript/JavaScript

Use the project's configured linter (`npm run lint`).

### Rust

Use `cargo fmt` before committing.

## Pull Requests

- Keep PRs focused — one feature or fix per PR
- Use conventional commit messages
- Ensure CI passes before requesting review
- Link related issues in the PR description
