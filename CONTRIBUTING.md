# Contributing

This guide applies to every `labrats-work` repository that has none of its own.

1. Create a branch from `main` named `<type>/<description>`: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/` or `test/`.
2. Make one change per branch and run the repo's tests. Its README and CLAUDE.md say how.
3. Open a pull request against `main`. All checks must pass before it merges.

## Commits and pull requests

- Commit messages and pull request titles use the conventional format `<type>(<scope>): <description>`. The scope is optional. An `!` before the colon marks a breaking change.
- Every pull request has at least one label and names the issue it belongs to: `Closes #N` when it finishes the issue, `Part of #N` when more follows.
- Never commit secrets, tokens or passwords.
