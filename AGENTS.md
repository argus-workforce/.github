# Agent instructions

This file is for every coding agent: Cursor, Copilot, Codex and others read `AGENTS.md`, and Claude Code reads it through [`CLAUDE.md`](CLAUDE.md). The rules are the same for every agent and every person.

1. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before you change anything. The files here are the defaults of every `argus-workforce` repository, so a change reaches all of them.
2. Commit, push and open a pull request only when the person asks for it. All commits and the pull request title are Conventional Commits with a scope, and the branch starts with `feat/`, `fix/`, `chore/`, `refactor/`, `test/`, `docs/` or `ci/`.
3. Open every pull request as a draft: `gh pr create --draft`, or `draft: true` through an API or another tool. The person who asked for the work reads the diff and marks it ready for review; an agent marks it ready (`gh pr ready`) only when that person asks.
