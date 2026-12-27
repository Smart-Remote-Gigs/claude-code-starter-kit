# Claude Code Starter Kit

A minimal, production-ready starter kit for running Claude Code in the terminal without context bloat or accidental file mutations.

## 1. Quick Installation

Install the native standalone binary (macOS, Linux, WSL):

```bash
curl -fsSL https://claude.ai/install.sh | bash
claude --version
```

*(Alternative npm installation with Node.js 18+: `npm install -g @anthropic-ai/claude-code`)*

### Windows Install Commands & Errors

PowerShell and CMD need different install commands. [TROUBLESHOOTING.md](TROUBLESHOOTING.md) has both, plus the fix for:

- `The token '&&' is not a valid statement separator`
- `'irm' is not recognized`
- `'claude' is not recognized`
- npm 12 finishes, but `claude` can't run
- `CRYPT_E_NO_REVOCATION_CHECK`

## 2. Minimal CLAUDE.md Template

Run `/init` inside your repository root, then trim `CLAUDE.md` down to deterministic project facts:

```markdown
# Project Memory

## Stack & Commands
- Runtime: Node.js / TypeScript
- Test: `npm test`
- Lint: `npm run lint`
- Build: `npm run build`

## Architecture Rules
- Keep API validation strictly inside `/src/schemas/`.
- Never modify database migration files without explicit approval.

## Verification Gate
- Run `npm test` and `npm run lint` before declaring any task finished.
```

## 3. Safe PreToolUse Hook Example

Add deterministic guardrails in `.claude/settings.json` to block destructive shell commands before execution:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.command' | grep -qE '(rm -rf|git reset --hard)' && exit 2 || exit 0"
          }
        ]
      }
    ]
  }
}
```

*(Exit code `2` blocks the tool call and sends feedback directly back to Claude).*

## 4. Core Terminal Shortcuts

| Command / Key | Purpose |
| :--- | :--- |
| `Shift+Tab` | Toggle Plan Mode (read-only planning before edits) |
| `/clear` | Wipe conversation history between unrelated tasks |
| `/compact` | Summarize long sessions without losing active decisions |
| `/cost` | Check real-time session token usage |
| `Escape` | Interrupt active agent execution cleanly |

---

### Full Documentation & AI Coding Benchmarks
* **Complete Guide:** [How to Use Claude Code: Setup & Terminal Workflow](https://smartremotegigs.com/how-to-use-claude-code/)
* **Claude Code Cluster:** [Claude Code Guides & Recipes](https://smartremotegigs.com/tag/claude-code/)
* **IDE Alternatives:** [AI Coding Tools & Editor Comparisons](https://smartremotegigs.com/tag/ai-coding-tools/)
