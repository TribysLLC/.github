# TribysLLC Engineering Workflow

Org-wide rules for every Tribys repository. Repo-specific docs (e.g. `docs/deployment.md`) build on top of these — they never override them.

## Branch & release flow (testing-first)

- Feature branches come off `testing` and PR back into `testing` — never into `main` directly.
- Merging to `testing` auto-deploys to the testing environment.
- `testing` → `main` happens via a promotion PR (the only PRs `main` accepts). Production deploys are manual, version-tagged dispatches (`vX.Y.Z`) — merging to `main` alone ships nothing.
- Single-trunk repos (e.g. `tribys_infra`) use `main` directly with the same PR rules.

## Merge strategy

| Merge | Method | Why |
|---|---|---|
| PR → `testing` | **Squash** | 1 PR = 1 commit; linear, revertable, bisectable trunk |
| `testing` → `main` promotion | **Merge commit** | keeps `main` an ancestor-superset of `testing` — **never squash a promotion**; the histories diverge permanently and every later promotion diff turns to garbage |
| Single-trunk repos | **Squash** | same trunk rationale |

Rebase merging is disabled everywhere. These are enforced per-repo (settings + branch rulesets), not just documented — see the checklist below.

## Reviews

- Every PR into a protected branch requires **1 approving review** plus all required status checks. `enforce_admins` is on: no exceptions, including admins.
- Claude contributes through the **tribys-claude GitHub App**: it authors PRs for a human to review, and reviews/approves human-authored PRs. GitHub forbids self-approval, so author and approver always differ.
- Merging is always a deliberate human decision — approval ≠ merge.

## ClickUp task tracking

Every PR references a ClickUp task — enforced by the reusable `clickup-task-check` workflow in this repo, a required status check in every app repo.

- Work starts as a task in **Product → Tasks**, tagged by the repo(s) it touches (`app` / `back` / `infra`). Cross-repo work is one task with multiple linked PRs.
- Branch off `testing` named exactly `CU-<taskid>` — no description suffix. The PR title carries the description: `CU-<taskid>: <description>`. Squash-merging keeps the task ID in trunk history, so the contents of any future promotion are derivable from `git log main..testing`.
- Promotion PRs reference a task in **Product → Prod-Deploys** (one per repo promotion, task-linked to every task it ships): title `CU-<deploytaskid>: Promote testing → main (vX.Y.Z)`. When the version tag ships, the shipped tasks flip to `Deployed`.
- The **only** exemption is the `no-task` label — one-off chores and bot PRs alike (give dependabot the label via `labels:` in `dependabot.yml`). No author-based bypasses; the label keeps untracked work visible and auditable.
- Task statuses flow automatically via ClickUp's GitHub integration: branch linked → `In Progress`, PR opened → `In Review`, PR merged → `In Testing`. Single-trunk repos skip `In Testing` (merge = deploy).

## CI guardrails

- Every workflow job sets `timeout-minutes` (cost cap).
- Security scans gate merges. Overrides must be **documented and expiring** — `.trivyignore` entries carry a reason and an `exp:` date (expired = red check); Checkov skips carry inline reasons.
- GitHub Environment/repo variables hold **pipeline parameters only**. Anything an app reads at runtime — secret or not — lives in GCP Secret Manager.
- CI auth is keyless (GitHub OIDC → Workload Identity Federation / AWS web identity). No long-lived cloud keys in GitHub.
- Dependabot: weekly (Mondays), direct dependencies only, minor/patch grouped. Dependabot-authored runs are actor-gated away from anything that mints OIDC.

## New repo checklist

Org-wide rulesets are an Enterprise feature, so each new repo gets configured once (after the first commits to its protected branches):

```bash
REPO="TribysLLC/<name>"

# 1. Merge methods: squash + merge commit only (drop merge commit too on single-trunk repos)
gh api -X PATCH "repos/$REPO" -F allow_rebase_merge=false

# 2. Branch protection per protected branch: required checks (contexts vary by
#    repo), 1 approval, enforce_admins
gh api -X PUT "repos/$REPO/branches/<branch>/protection" --input protection.json

# 3. Merge-method rulesets (two-branch repos): main = ["merge"], testing = ["squash"]
#    (see tribys_back rulesets as the template; ruleset approval count stays 0 —
#    approvals are owned by branch protection, rules layer and strictest wins)

# 4. Add the repo to the tribys-claude GitHub App installation:
#    Org Settings → GitHub Apps → tribys-claude → Configure → add repository

# 5. Copy .github/dependabot.yml from an existing repo and adjust ecosystems
#    (keep the 'no-task' label so dependabot PRs pass the ClickUp task check)

# 6. Copy .github/workflows/clickup-task-check.yml (caller) from an existing
#    repo and add it to the required checks in step 2
```
