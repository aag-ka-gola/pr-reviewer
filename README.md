# PR auto-reviewer

Finds every open PR where you're a requested reviewer, reviews it with Claude, and either:

- **dry-run** (default): sends the draft review to Slack and writes `review-report.md`, without touching GitHub, or
- **post**: posts it on the PR under your account as a `COMMENT` review, with inline comments on the exact lines.

It never approves or requests changes on its own. You still decide that.

## Setup

1. **Create a private repo** (e.g. `himanshu/pr-reviewer`) and push these files to it.
2. **GitHub token**: create a [fine-grained personal access token](https://github.com/settings/personal-access-tokens/new)
   - Resource owner: your Infinity org (the org may need to approve it)
   - Repositories: the repos you review
   - Permissions: **Pull requests: Read and write**, **Contents: Read**, **Metadata: Read**
3. **Anthropic API key** from the Claude Console.
4. **Slack** (optional): create an [incoming webhook](https://api.slack.com/messaging/webhooks) pointing at a private channel or your DMs.
5. In the repo: **Settings → Secrets and variables → Actions**, add:
   - `GH_REVIEW_TOKEN`
   - `ANTHROPIC_API_KEY`
   - `SLACK_WEBHOOK_URL` (optional)
6. Edit `review-config.json`: set `githubUser`, optionally limit `repos` (e.g. `["infinity/web-app", "infinity/payments-api"]`), and tune `reviewGuidelines`.

It then runs every weekday at 9:00 IST. To run it now: **Actions → Auto PR review → Run workflow**.

## Going from drafts to posting

Run in dry-run for a week or two and check the Slack drafts. When you trust them, either:
- pick `post` when you run it manually, or
- set the repo variable `REVIEW_MODE=post` (Settings → Variables) so scheduled runs post too.

## Run locally

```bash
export GH_REVIEW_TOKEN=github_pat_...
export ANTHROPIC_API_KEY=sk-ant-...
export SLACK_WEBHOOK_URL=https://hooks.slack.com/...   # optional
node review-prs.mjs                     # dry-run
REVIEW_MODE=post node review-prs.mjs    # post to GitHub
```

Needs Node 20+. No npm install.

## Config reference

| Key | What it does |
|---|---|
| `githubUser` | Your GitHub login. Leave empty to detect it from the token. |
| `mode` | `dry-run` or `post`. `REVIEW_MODE` env var overrides it. |
| `model` | Claude model used for reviews. |
| `repos` / `excludeRepos` | Allowlist / blocklist as `owner/repo`. Empty `repos` = everything you're requested on. |
| `includeTeamRequests` | Also review PRs requested from a team you're on, not just you. |
| `skipDraftPrs` | Skip PRs still marked as draft. |
| `maxPrsPerRun` | Cap per run, to control API cost. |
| `minSeverity` | Drop comments below this level: `blocker` › `major` › `minor` › `nit`. |
| `maxDiffChars` | Files past this diff size are left out (and listed for Claude). |
| `ignorePaths` | Glob patterns for files to skip (lockfiles, build output…). |
| `reviewGuidelines` | Your review standards, sent to Claude with every PR. |
| `footer` | Appended to every posted review. Empty string to remove it. |

## How it avoids duplicates

A PR is reviewed again only when it gets new commits. It's skipped if the latest commit is already in `.review-state.json` (kept between runs by the Actions cache) or if you already left a review on that commit.

## Notes

- Inline comments can only land on lines that appear in the diff. Anything Claude points at outside the diff goes into the review summary under "Other notes".
- PR descriptions and code are treated as untrusted input in the prompt, so a PR can't tell the reviewer to approve itself.
- Check your company's policy on sending source code to third-party APIs before pointing this at private repos.
