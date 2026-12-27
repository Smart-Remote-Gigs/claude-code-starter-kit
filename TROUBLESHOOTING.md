# Troubleshooting Claude Code

Match your error and copy the fix. Sources are linked under each one.

## Install errors on Windows

### Pick the command for your shell

PowerShell and CMD need different commands. Your prompt shows which one you are in. Neither needs an Administrator window.

**`PS C:\Users\you>` is PowerShell:**

```powershell
irm https://claude.ai/install.ps1 | iex
```

**`C:\Users\you>` is CMD:**

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

Then open a new window and run `claude --version`. A working install prints a version number followed by `(Claude Code)`.

### Find your error

| What you see | Cause | Fix |
| :--- | :--- | :--- |
| `The token '&&' is not a valid statement separator` | CMD command in PowerShell | Run the [PowerShell command](#pick-the-command-for-your-shell) |
| `'irm' is not recognized` | PowerShell command in CMD | Run the [CMD command](#pick-the-command-for-your-shell) |
| `A parameter cannot be found that matches parameter name 'fsSL'` | macOS/Linux command in PowerShell | Run the [PowerShell command](#pick-the-command-for-your-shell) |
| `'bash' is not recognized` | macOS/Linux command on Windows | Run the [command for your shell](#pick-the-command-for-your-shell) |
| Script text prints and nothing installs | Only part of the command ran | Copy the [whole command](#pick-the-command-for-your-shell) |
| `'claude' is not recognized` | Install folder is not in your PATH | [Add it to PATH](#claude-is-not-recognized) |
| npm finishes, but `claude` can't run. PowerShell 7 may say `The specified executable is not a valid application for this OS platform` | npm left a placeholder instead of the real program | [Switch to the native install](#npm-finishes-but-claude-cannot-run) |
| `CRYPT_E_NO_REVOCATION_CHECK` or `CRYPT_E_REVOCATION_OFFLINE` | Network blocks a certificate check | [Add one flag](#certificate-revocation-check-fails) |

### claude is not recognized

Open a new window and try `claude --version` again. If it still fails, check in PowerShell that the program is there:

```powershell
Test-Path "$env:USERPROFILE\.local\bin\claude.exe"
```

**`True`:** add its folder to your user PATH, then open a new window. If your terminal is inside an editor, restart the whole editor.

```powershell
$currentPath = [Environment]::GetEnvironmentVariable('PATH', 'User')
[Environment]::SetEnvironmentVariable('PATH', ("$currentPath;$env:USERPROFILE\.local\bin" -replace ';+', ';').TrimStart(';'), 'User')
```

**`False`:** there is no native install. Run the [command for your shell](#pick-the-command-for-your-shell). If you installed with npm or WinGet, the program is in a different folder, so this check does not apply.

If the error started right after an update, [restore `claude.exe` from its backup](https://code.claude.com/docs/en/troubleshoot-install#claude-exe-missing-after-an-update-on-windows) instead.

Source: [Verify your PATH](https://code.claude.com/docs/en/troubleshoot-install#verify-your-path)

### npm finishes but claude cannot run

npm left a small placeholder where the real `claude.exe` should be. Run `npm --version`. If it starts with `12`, the likely cause is that npm 12 skips install scripts by default. For any other version, see the [other causes](https://code.claude.com/docs/en/troubleshoot-install#native-binary-not-found-after-npm-install).

**Recommended:** run the [native install command for your shell](#pick-the-command-for-your-shell), then remove the npm copy:

```powershell
npm uninstall -g @anthropic-ai/claude-code
```

**To stay on npm:** close Claude Code and reinstall it with its script allowed. On a work computer, ask first if your company restricts install scripts.

```powershell
npm i -g @anthropic-ai/claude-code --allow-scripts=@anthropic-ai/claude-code
```

This repairs the current install only. To cover later updates, save the [npm setting](https://code.claude.com/docs/en/troubleshoot-install#fix-an-npm-12-install).

On macOS and Linux, the same problem prints `Error: claude native binary not installed.`

Sources: [Native binary not found after npm install](https://code.claude.com/docs/en/troubleshoot-install#native-binary-not-found-after-npm-install), and [issue #96265](https://github.com/anthropics/claude-code/issues/96265) for the PowerShell 7 message

### Certificate revocation check fails

Your network blocks the lookup that tells `curl` whether a certificate was revoked. This is common behind company firewalls. In CMD, run:

```batch
curl --ssl-revoke-best-effort -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

The flag accepts a revocation server that can't be reached. It still rejects a certificate known to be revoked. The [PowerShell command](#pick-the-command-for-your-shell), run in PowerShell, avoids this check too.

Source: [TLS or SSL connection errors](https://code.claude.com/docs/en/troubleshoot-install#tls-or-ssl-connection-errors)

## What was tested

Unless a source says otherwise, error messages and fixes come from [Anthropic's install troubleshooting page](https://code.claude.com/docs/en/troubleshoot-install), checked on December 27, 2026. We ran the PowerShell install and the switch from npm to native on one Windows 11 PC on November 16, 2026. We did not reproduce the errors.

Not listed here? Search Anthropic's page above, or see the full [Claude Code install guide](https://smartremotegigs.com/how-to-install-claude-code/) for Mac, Linux, WSL and updates.
