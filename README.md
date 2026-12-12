# uni-dev-lab/.github

Org-wide GitHub configuration for uni-dev-lab.

## Shared AI PR review

[`.github/workflows/claude-code-review.yml`](.github/workflows/claude-code-review.yml) is a
reusable workflow. Each repository calls it from a small workflow that runs when a PR gets
the `ready4review` label (and on every push while the label stays on). Claude runs that
repository's own `/review-pr` skill, then `github-actions[bot]` posts the review.

The review only starts once the repository's build check (the caller's `build-check`
input) has passed on the PR's head commit. If the build fails, Claude does not run and
no review is posted; the next push tries again.

The review it posts:

- **APPROVE** when there are no Critical or Important findings.
- **COMMENT** with inline comments otherwise.
- **COMMENT only** for PRs that change `.github/`, `.claude/` or `CLAUDE.md` — a human
  must approve those.

The header of the workflow file lists what a calling repository needs (review skill,
`checks: read` permission and the `build-check` input, `ai-reviewer` environment limited to `main` with `CLAUDE_CODE_OAUTH_TOKEN`, Actions
allowed to approve PRs, branch rules).

Changes here affect how every repository is reviewed, so they need a human approval.
