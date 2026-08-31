# GIITZ

![npm](https://img.shields.io/npm/v/@wizdomic/giitz)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Node](https://img.shields.io/badge/Node.js-18%2B-green)
![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20macOS%20%7C%20Windows%20%7C%20WSL-brightgreen)

> Git workflow automation with AI-powered commit messages.  
> One command to stage, commit, and push — on any branch.

---

## Why GIITZ?

Every day developers run the same four commands:

```bash
git add .
git commit -m "..."
git push
```

GIITZ wraps them into one, generates your commit message using AI, and handles edge cases like new branches, upstream setup, and rejected pushes — automatically.

---

## Install

```bash
npm install -g @wizdomic/giitz
```

Requires Node.js 18+. No Python, no pip, no system dependencies.

---

## Quick Start

```bash
# 1. Configure your AI provider (optional)
giitz setup

# 2. Run inside any git repo
giitz
```

---

## Usage

```
Changes:
 M src/auth.js
 M src/utils.js

Files to add (. for all) [.]: .
✓ Staged: .

Generate commit message with AI? (y/n) [y]: y
ℹ Generating via anthropic...

  Add token validation to auth middleware

Use this? (y / r=regenerate / m=manual) [y]: y
✓ Committed: Add token validation to auth middleware

Push to remote? (y/n) [y]: y
✓ Pushed to origin/feature/auth
```

---

## Branch Aware

GIITZ always pushes to your **current branch** — never assumes main.

```bash
# On any branch — just run giitz
git checkout devops/integration
giitz                          # pushes to devops/integration

# Or switch branch and commit in one command
giitz --branch feature/login   # switches, commits, pushes
```

Works naturally with multi-developer, multi-branch workflows. Merging branches is done via pull requests on GitHub as usual — GIITZ does not touch other branches.

---

## AI Providers

Run `giitz setup` to configure. Skippable — works without AI too.

| Provider  | Model                      | Free Tier | Get Key |
|-----------|----------------------------|-----------|---------|
| Gemini    | gemini-2.5-flash           | ✅        | [aistudio.google.com](https://aistudio.google.com/app/apikey) |
| OpenAI    | gpt-4o-mini                | ❌        | [platform.openai.com](https://platform.openai.com/api-keys) |
| Anthropic | claude-3-5-sonnet-20241022 | ❌        | [console.anthropic.com](https://console.anthropic.com/settings/keys) |

AI SDKs are installed on first use into `~/.giitz/node_modules` — nothing is bundled at install time.

If the AI service is temporarily unavailable (503, timeout), GIITZ retries automatically with exponential backoff before falling back to manual input.

---

## Commands

| Command | Description |
|---------|-------------|
| `giitz` | Full workflow — add → commit → push |
| `giitz setup` | Configure AI provider and API key |
| `giitz --no-push` | Commit only, skip push |
| `giitz --no-ai` | Skip AI, enter message manually |
| `giitz --force-push` | Force push ⚠️ overwrites remote history |
| `giitz --branch <name>` | Switch or create branch before committing |
| `giitz --version` | Print current version |
| `giitz --help` | Show all commands |

---

## Smart Push

GIITZ handles common push failures automatically:

| Situation | What GIITZ does |
|-----------|-----------------|
| New branch | Sets upstream automatically |
| Remote is ahead | Auto-rebases, then pushes |
| Merge conflict | Stops and prints step-by-step resolution guide |
| Force push | Warns before executing |

---

## Upgrade & Uninstall

```bash
npm update -g @wizdomic/giitz
npm uninstall -g @wizdomic/giitz
```

---

## Contributing

1. Fork the repo
2. Create a branch — `git checkout -b feature/my-feature`
3. Make changes in `bin/gitauto.js`
4. Run tests — `node --test tests/`
5. Open a pull request

Bug reports and feature requests welcome via [GitHub Issues](https://github.com/wizdomic/giitz/issues).

---

## License

MIT — see [LICENSE.md](LICENSE.md) for details.
