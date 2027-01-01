# Org-Wide Secret Scanning (`secret-scan.yml`)

Central required workflow in `appetizers-io/.github` that scans every pull request across the `appetizers-io` GitHub organization for leaked credentials using the MIT-licensed [Gitleaks CLI](https://github.com/gitleaks/gitleaks) (0 EUR, no commercial `gitleaks-action` license required).

## How It Works

- **Trigger:** `pull_request` (`opened`, `synchronize`, `reopened`, `ready_for_review`). Draft PRs are scanned directly (never skipped with a job-level `if:`, because GitHub treats skipped required checks as passing).
- **Runner Routing:**
  - Private org repositories run on the zero-DinD Proxmox ARC pool (`appetizers-gate`).
  - Public repositories run on GitHub-hosted `ubuntu-latest` so untrusted fork PRs never touch LAN runners.
- **Pinned & Verified Binary:** Downloads Gitleaks `v8.30.1` for the runner's architecture (`linux_x64` or `linux_arm64`) and verifies its SHA256 checksum before executing:
  - `gitleaks_8.30.1_linux_x64.tar.gz`: `551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb`
  - `gitleaks_8.30.1_linux_arm64.tar.gz`: `e4a487ee7ccd7d3a7f7ec08657610aa3606637dab924210b3aee62570fb4b080`
- **Commit-Range Accuracy:** Computes `git merge-base <base> <head>` and scans `<merge-base>..<head>` with `gitleaks git`. Every commit introduced in the PR is scanned (including secrets overwritten by later commits in the same PR), while unrelated commits on the base branch are excluded.
- **Strict Redaction:** Always runs with `--redact` and `--no-banner`. Only safe metadata (`RuleID`, `File`, `StartLine`, short `Commit`, `Fingerprint`) is written to the job summary and sticky PR comment (`<!-- appetizers-secret-scan -->`). Raw secret values are never logged or posted.
- **Quiet When Clean:** Clean PRs receive a job summary only and no PR comment. If an earlier run posted a findings comment, a clean re-run updates that single sticky comment to `Secret Scan passed`.

## Central Gitleaks Configuration

Because an Organization Repository Ruleset runs `secret-scan.yml` from `appetizers-io/.github` against each target repository, `actions/checkout` checks out the target repository rather than `.github`. The workflow writes the central configuration into `$RUNNER_TEMP/gitleaks/gitleaks.toml` and passes it via `--config` (which also prevents a PR from weakening detection with a local `.gitleaks.toml`).

The central configuration extends Gitleaks' built-in ruleset (`[extend] useDefault = true`) with Appetizer Labs-specific rules and allowlists:

### Custom Rules

| Rule ID | Target | Notes |
| --- | --- | --- |
| `onepassword-service-account-token` | 1Password Service Account tokens (`ops_eyJ...`, 100+ chars) | Replaces built-in `1password-service-account-token` (which requires 250+ chars and excludes `-`/`_`) to prevent duplicate findings. |
| `werk-automation-token` | Werk automation tokens (`wkt_...`, 24+ chars) | Custom Appetizer Labs token prefix. |
| `brevo-api-key` | Brevo (formerly Sendinblue) API keys (`xkeysib-...`) | Replaces built-in `sendinblue-api-token` to also match uppercase hex and prevent duplicate findings. |
| `openrouter-api-key` | OpenRouter API keys (`sk-or-v1-...`, 64 hex chars) | Matches OpenRouter key format. |
| `hetzner-cloud-token` | Hetzner Cloud API tokens (`HCLOUD_TOKEN` / `hcloud_token`, 64 alnum chars) | Contextual keyword + entropy rule to avoid false positives. |

### Allowlists

- **Lockfiles:** `package-lock.json`, `pnpm-lock.yaml`, `go.sum`, `Cargo.lock`, `uv.lock`
- **Container Image Digests:** Lines containing `@sha256:[a-f0-9]{64}`

## Resolving Findings

If `Secret Scan` fails on a pull request:

1. **Rotate or revoke** any real credential immediately — treat any secret pushed to GitHub as compromised even if later removed.
2. **Remove the secret from PR git history** (e.g., `git rebase -i` or `git commit --amend`, then force-push) so no commit in the PR range contains it.
3. **Verified non-secret test fixture or false positive?** Add the exact `Fingerprint` reported in the PR comment to `.gitleaksignore` at the repository root (one fingerprint per line) and have a reviewer approve the entry. The workflow automatically passes `--gitleaks-ignore-path .gitleaksignore` when that file exists.

## Enabling Org-Wide via GitHub Organization Repository Ruleset

1. Open **GitHub Organization Settings -> Rules -> Rulesets** (`https://github.com/organizations/appetizers-io/settings/rules`) and select the active org-wide PR ruleset (or create a new branch ruleset targeting all repositories and the default branch).
2. Under **Require workflows to pass before merging**, click **Add workflow**:
   - **Repository:** `appetizers-io/.github`
   - **Workflow path:** `.github/workflows/secret-scan.yml`
   - **Ref:** `refs/heads/main` (or pin to a commit SHA)
3. Save the ruleset. Every PR across `appetizers-io` will now require `Secret Scan` to pass before merging.
