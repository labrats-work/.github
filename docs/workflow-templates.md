# Workflow Templates

This directory documents the reusable workflow templates available to all repositories in the `labrats-work` organization.

## How Templates Work

GitHub surfaces workflow templates from `workflow-templates/` in any repo's **Actions → New workflow** page under the organization section. Each template requires:

1. **`<name>.yml`** — The workflow YAML. Use `$default-branch` as a placeholder for the repo's default branch.
2. **`<name>.properties.json`** — Metadata displayed in the GitHub UI.

### Properties JSON Schema

```json
{
  "name": "Human-readable template name",
  "description": "Short description shown in GitHub UI",
  "iconName": "octicon icon name (e.g. check-square)",
  "categories": ["Text"],
  "filePatterns": ["optional glob patterns that suggest this template"]
}
```

## Available Templates

### `release`

Cuts a semver release on every merge that changes the app, then builds and pushes the container image. It uses the `semver-release` and `buildx-build` actions of [actions.common](https://github.com/labrats-work/actions.common) and runs on `k8s-bor-arc`.

**Before use:** the repo needs a `Dockerfile` and push access to the registry.

**File:** `workflow-templates/release.yml`

The pull request gates need no template: an org ruleset runs them in every repo.

## Adding a New Template

1. Create `workflow-templates/<name>.yml` with your workflow.
2. Create `workflow-templates/<name>.properties.json` with metadata.
3. Open a PR against `main`.
4. Once merged, the template is immediately available org-wide.

## References

- [GitHub Docs — Creating workflow templates](https://docs.github.com/en/actions/using-workflows/creating-starter-workflows-for-your-organization)
