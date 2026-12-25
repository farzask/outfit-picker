# Decisions

One line per decision: date | decision | source

- 2026-12-25 | Project folder is D:\FARZA\outfit-picker | user
- 2026-12-25 | Connect the existing GitHub repo https://github.com/farzask/outfit-picker (public); access verified with git ls-remote | user
- 2026-12-25 | PRs opened with the GitHub CLI (gh, logged in as farzask) | user (gh already set up)
- 2026-12-25 | Install plugins: context7, code-review, security-guidance, superpowers, ponytail | user
- 2026-12-25 | Do not install example-skills or playwright (web-focused; app targets Android) | user
- 2026-12-25 | Plugins installed at user scope, the CLI default, same as devloop | agent default, reported to user
- 2026-12-25 | ponytail optional settings (ledger, webhook URL/token, send names) left unset; nothing sent externally | agent default, reported to user
- 2026-12-25 | Defer the web search for extra skills/MCP servers to the plan step | user
- 2026-12-25 | Default branch is main; even the setup change goes through its own branch and a PR that the user reviews and merges | user
- 2026-12-25 | Global git user.name set to farzask | user
- 2026-12-25 | main starts with a README-only commit (so the PR has a base); .gitignore and .devloop/ arrive through PR chore/devloop-setup | user
- 2026-12-25 | Existing PRD to seed requirements: https://claude.ai/artifact/1VecGcPa18GfXcqwP3Xfhz | user (written with the user earlier in this conversation)
