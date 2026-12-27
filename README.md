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

## 3. PreToolUse Hook Example

This hook stops recursive `rm` and `git reset --hard` before they run. It needs [`jq`](https://jqlang.org/download/). Add it to `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "c=$(jq -er '.tool_input.command // \"\"') || { echo 'Blocked: this hook cannot read the command. Is jq installed?' >&2; exit 2; }; if printf '%s\\n' \"$c\" | grep -qiE '(^|[^a-z0-9_-])rm +([^;&|]* )?-(-recursive|[a-z]*r)|git +([^;&|]* )?reset +([^;&|]* )?--hard'; then echo 'Blocked: recursive rm or git reset --hard. Ask the user first.' >&2; exit 2; fi"
          }
        ]
      }
    ]
  }
}
```

- **When it blocks:** exit code `2` stops the command, and Claude gets the message the hook writes to stderr.
- **If `jq` is missing:** the hook blocks every Bash command and says why, instead of letting everything through.
- **What it stops:** recursive `rm`, such as `rm -rf`, `rm -fr`, `rm -r -f` and `rm --recursive`, and `git reset` with `--hard`. It also stops harmless matches, such as `git rm -r --cached` or a commit message that mentions `rm -rf`.
- **What it misses:** other ways to delete, such as `find -delete`, `git clean -fd`, a script that calls `rm`, or a command built from variables. On Windows, it does not check commands that Claude runs through the PowerShell tool.

This is a text match that catches common mistakes, not a security boundary. To enforce a rule, use [permission rules](https://code.claude.com/docs/en/permissions) or [sandboxing](https://code.claude.com/docs/en/sandboxing).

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
