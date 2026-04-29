# Git Workflow Lite

Essential Git operations and history management for professional teams.

## 🔄 Core Operations
- **Atomic Commits**: One logical change per commit.
- **Interactive Rebase**: Cleaning up history before pushing (`git rebase -i`).
- **Safety Net**: Using `git reflog` to recover lost commits.

## 🌿 Branching Strategy
- **Feature Branches**: Branching from `main` for each task.
- **Pull Requests**: Using PRs for code review and automated checks.
- **Merge vs Rebase**: Rebase for a clean linear history.

## 🛡️ Git Guardrails
- **Force Push Safety**: Always use `--force-with-lease`.
- **Secrets**: Never commit `.env` or sensitive credentials.
- **Conventional Commits**: `feat:`, `fix:`, `refactor:`, `chore:`.
