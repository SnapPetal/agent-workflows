# SnapPetal Agent Workflows

Central global reusable GitHub Actions workflows for Amazon Bedrock coding and PR review agents across `SnapPetal/*` repositories (excluding `SnapPetal/status`).

Zero secrets live in this repository. Each consuming repository keeps only thin ~20-line caller stubs declaring its toolchain capability and any optional per-repo rule overrides (plus its own `AGENTS.md`).

## Global Defaults

- **Coding agent (`agent-code-reusable.yml`)**:
  - Model: `us.anthropic.claude-sonnet-4-6` (`--max-turns 50`)
  - OIDC role: `GitHubActionsCodingAgentBedrock` (invoke-only)
  - 3-pass automated limit (`max_passes: 3`): passes 2–3 iterate on existing `agent/issue-<N>` PR comments and CI failures; pass 3 failure escalates to `needs-human`.
- **Review agent (`agent-review-reusable.yml`)**:
  - Model: `us.anthropic.claude-sonnet-4-6[1m]` (1M-token context window, `--max-turns 10`)
  - OIDC role: `GitHubActionsReviewAgentBedrock` (separate read-only review role)
  - Ignores PRs not explicitly tied to a GitHub issue (`require_linked_issue: true`).
  - Verdicts: `Ready to merge`, `Changes requested` (triggers next pass up to `max_passes`, then `needs-human`), or `Human review required` (immediate `needs-human`).
  - Separate deterministic `Auto-Merge Low-Risk PR` job (zero AI): squash-merges `agent-ready` + `risk:low` PRs once CI + review pass, while blocking auto-merge on protected IAM/DB/workflow paths (plus any repo `extra_protected_paths`).

## Per-Repo Customization

Override any default via `with:` inputs in the calling repo's `.github/workflows/agent-code.yml` or `.github/workflows/agent-review.yml` (`allow_auto_merge`, `max_passes`, `max_turns`, `bedrock_model`, `require_linked_issue`, `extra_safety_rules`, `extra_review_rules`, `extra_protected_paths`) and document repository conventions in `AGENTS.md`.
