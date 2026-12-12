# uni-dev-lab/.github

Org-wide GitHub configuration for uni-dev-lab.

## Shared AI PR review

[`.github/workflows/claude-code-review.yml`](.github/workflows/claude-code-review.yml) is a
reusable workflow. Each repository calls it from a small workflow that runs when a PR gets
the `ready4review` label (and on every push while the label stays on). Claude runs that
repository's own `/review-pr` skill, then `github-actions[bot]` posts the review:

- **APPROVE** when there are no Critical or Important findings.
- **COMMENT** with inline comments otherwise.
- **COMMENT only** for PRs that change `.github/`, `.claude/` or `CLAUDE.md` — a human
  must approve those.

The header of the workflow file lists what a calling repository needs (review skill,
`ai-reviewer` environment limited to `main` with `CLAUDE_CODE_OAUTH_TOKEN`, Actions
allowed to approve PRs, branch rules).

Changes here affect how every repository is reviewed, so they need a human approval.
