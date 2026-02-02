# Claude Workflows

Reusable GitHub Actions workflows for Claude Code integration.

[![Release](https://img.shields.io/github/v/release/sazary/claude-workflows)](https://github.com/sazary/claude-workflows/releases)

## Features

- **Claude Code** - Respond to `@claude` mentions in issues and PRs
- **Code Review** - Automatic code review on PRs
- **Auto-Fix CI** - Automatically fix CI failures on PRs

## Quick Start

### 1. Set up secrets

Add these secrets to your repository (Settings → Secrets and variables → Actions):

| Secret | Required | Description |
|--------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | Your Anthropic API key |
| `ANTHROPIC_BASE_URL` | No | Custom API base URL (uses default if not set) |
| `CLAUDE_API_KEY_HELPER` | No | Helper script for API key rotation |

### 2. Set up variables (optional)

Add these variables to customize behavior (Settings → Secrets and variables → Actions → Variables):

| Variable | Default | Description |
|----------|---------|-------------|
| `CLAUDE_MODEL` | `claude-sonnet-4-20250514` | Claude model to use |

### 3. Create workflow files

#### Claude Code (responds to @claude mentions)

Create `.github/workflows/claude.yml`:

```yaml
name: Claude Code

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  issues:
    types: [opened, assigned]
  pull_request_review:
    types: [submitted]

jobs:
  claude:
    uses: sazary/claude-workflows/.github/workflows/claude.yml@v1
    secrets: inherit
    # Optional: customize inputs
    # with:
    #   model: "claude-opus-4-5-20251101"
    #   trigger_phrase: "@ai"
```

#### Code Review (automatic on PRs)

Create `.github/workflows/claude-code-review.yml`:

```yaml
name: Claude Code Review

on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]

jobs:
  review:
    uses: sazary/claude-workflows/.github/workflows/claude-code-review.yml@v1
    secrets: inherit
    # Optional: customize inputs
    # with:
    #   model: "claude-opus-4-5-20251101"
    #   allowed_bots: "claude[bot],dependabot[bot]"
```

#### Auto-Fix CI Failures

Create `.github/workflows/claude-auto-fix.yml`:

```yaml
name: Claude Auto-Fix CI Failures

on:
  workflow_run:
    workflows: ["CI"]  # Add your CI workflow names here
    types: [completed]

jobs:
  auto-fix:
    uses: sazary/claude-workflows/.github/workflows/claude-auto-fix.yml@v1
    secrets: inherit
    # Optional: customize inputs
    # with:
    #   model: "claude-opus-4-5-20251101"
```

### 4. Add CLAUDE.md (recommended)

Copy `CLAUDE.md.template` to your repo as `CLAUDE.md` and customize it with project-specific instructions.

## Inputs

### claude.yml

| Input | Default | Description |
|-------|---------|-------------|
| `model` | `claude-sonnet-4-20250514` | Claude model (can also use `CLAUDE_MODEL` variable) |
| `trigger_phrase` | `@claude` | Phrase that triggers Claude |
| `allowed_bots` | `""` | Comma-separated list of allowed bot usernames |

### claude-code-review.yml

| Input | Default | Description |
|-------|---------|-------------|
| `model` | `claude-sonnet-4-20250514` | Claude model (can also use `CLAUDE_MODEL` variable) |
| `allowed_bots` | `claude[bot]` | Comma-separated list of allowed bot usernames |

### claude-auto-fix.yml

| Input | Default | Description |
|-------|---------|-------------|
| `model` | `claude-sonnet-4-20250514` | Claude model (can also use `CLAUDE_MODEL` variable) |

## Model Selection Priority

The model is selected in this order:
1. `model` input in workflow call
2. `CLAUDE_MODEL` repository variable
3. Default: `claude-sonnet-4-20250514`

To use Opus for all workflows, set the `CLAUDE_MODEL` variable to `claude-opus-4-5-20251101`.

## Permissions

The workflows request appropriate permissions automatically:

- **claude.yml**: `contents: write`, `pull-requests: write`, `issues: write`, `actions: read`
- **claude-code-review.yml**: `contents: read`, `pull-requests: read`, `issues: read`
- **claude-auto-fix.yml**: `contents: write`, `pull-requests: write`, `issues: write`, `actions: read`, `checks: read`

## Versioning

This repo follows semantic versioning. We recommend pinning to a major version:

```yaml
# Recommended: pin to major version (gets non-breaking updates)
uses: sazary/claude-workflows/.github/workflows/claude.yml@v1

# Pin to exact version (most stable)
uses: sazary/claude-workflows/.github/workflows/claude.yml@v1.0.0

# Latest (may have breaking changes)
uses: sazary/claude-workflows/.github/workflows/claude.yml@main
```

When a new version is tagged (e.g., `v1.2.0`), the major version tag (`v1`) is automatically updated to point to it.

## License

MIT
