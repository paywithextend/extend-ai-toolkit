# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex and others) working in this repository. `CLAUDE.md` is a symlink to this file.

## Security pull requests

- Add the `security` label to any PR whose main purpose is security: fixing a vulnerability or a Vanta, SAST or DAST finding, bumping a dependency to fix CVEs, or closing a gap such as a missing auth or validation check, session handling, data exposure or a leaked secret. In the description, say where the problem was found and the scanner's severity rating, if it has one. Use `gh pr create --label security`, or `gh pr edit <number> --add-label security` after opening. A PR that only touches security code on the way to something else doesn't get the label.
