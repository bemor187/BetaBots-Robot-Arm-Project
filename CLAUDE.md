# Agent rules

- This repo is the BetaBots robot arm only.
- Do not commit secrets, cookies, or `.env` files.
- Do not copy this tree into `bemor187/grokbot-backup`. That repo only stores the URL.
- Grok Build uses branch `agent/grok`.
- Claude Code uses branch `agent/claude`.
- Open a pull request into the default branch. Do not push both agents onto the same branch.
- Local model is LM Studio at http://localhost:1234. Do not send the repo to a cloud model unless asked.

## File claims (owner rule, 2026-12-30)

All agents (Claude, GrokBot / Grok, local models, any other) coordinate through comments on GitHub issues and PRs. Before changing any file:
1. Check open issues and PRs for an active `CLAIM` comment on it.
2. If it is free, post your own `CLAIM` comment listing your files on your issue (or draft PR), then start.
3. The first claim on a file wins. If a file is taken, do not touch it: go back and pick another task.

Claims end when the PR merges or closes, on a `RELEASE` comment, or after 24 hours with no push or comment. Full protocol: [AGENT_CLAIMS.md](AGENT_CLAIMS.md).

Shared logs in this repo, never claimed (add only your own entry): `HANDOFF.md`, `promotion.md`.
