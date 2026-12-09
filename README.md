# ci-templates

Reusable GitHub Actions workflows shared across `dephekt` repos. Each repo opts
in with a small **caller** workflow that references a template here at `@main`
or at a commit.

Templates live in [`.github/workflows/`](.github/workflows/) and are keyed on
`on: workflow_call`, so they don't run on their own — a caller in the consuming
repo defines the trigger and delegates to them.

## Available workflows

| Template | Purpose |
|----------|---------|
| [`docker-build.yml`](.github/workflows/docker-build.yml) | Build a Docker image, derive tags from the upstream `FROM` version, and push to GHCR. |
| [`claude-assistant.yml`](.github/workflows/claude-assistant.yml) | Interactive `@claude` assistant for comments and issues. |

## Opting in

Add the caller file(s) below to `.github/workflows/` in your repo. Callers must
declare the `permissions:` the template needs (a called workflow can't escalate
its own token) and pass any required secrets explicitly.

### Docker build

```yaml
name: Build and Publish Image
on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
    branches: [main]

jobs:
  build:
    uses: dephekt/ci-templates/.github/workflows/docker-build.yml@main
    permissions:
      contents: read
      packages: write
    with:
      image_name: ghcr.io/dephekt/your-image
      upstream_image_search: docker.io/node
      upstream_name_short: node
```

`extra_tags` adds tag rules, one per line, to the computed ones, for example
`type=raw,value=sha-abc1234` to tag by a commit other than the one being built.

### Claude `@claude` assistant

No secret: the template authenticates through Anthropic Console workload
identity federation, whose rule lists the repositories allowed to use it, so a
new repo must be added to that rule. The template only acts when a person's
comment, review or issue mentions `@claude`.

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
    uses: dephekt/ci-templates/.github/workflows/claude-assistant.yml@main
    permissions:
      contents: read
      pull-requests: read
      issues: read
      id-token: write
      actions: read
```
