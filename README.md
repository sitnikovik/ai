# ai

The repo to store and share the skills I use with AI agents.

## How to use

1. Copy the skill folder into your agent's skills directory:

   - **OpenCode**:
     - Global: `~/.config/opencode/skills/<name>/SKILL.md`
     - Per-project: `.opencode/skills/<name>/` in the project root
   - **Claude Code**: `.claude/skills/<name>/SKILL.md` in the project root
   - **Cursor**: `.cursor/skills/<name>/SKILL.md` in the project root
   - **GitHub Copilot**: `.github/skills/<name>/SKILL.md` in the project root
   - **Other agents**: follow your tool's custom-instructions convention

2. Keep the front matter (`--- name: … description: … ---`) — it's how the skill is discovered.
3. Invoke the skill via its command (e.g., `/godoc …`).

> [!NOTE]
> The paths above may not match the actual flow at the moment you read this.
> Always double-check with your vendor's current convention.

## Skills

### godoc

Documents all code in a Go package following [GoDoc conventions](https://go.dev/doc/comment).
Documents both exported and unexported symbols, handles edge cases
(`*_test.go`, `//go:build`, embedded fields), and verifies the result with `go build`.

**Arguments:** `path` (required), `auto` (optional), `target` (optional), `lang` (optional, English by default).

```plaintext
/godoc internal/path/to/directory auto target lang
```

See [`skills/godoc/SKILL.md`](skills/godoc/SKILL.md) for the full instruction set and examples.

## Project layout

- `skills/` — the skills themselves (one folder per skill)
- `CHANGELOG.md` — versioned change log
