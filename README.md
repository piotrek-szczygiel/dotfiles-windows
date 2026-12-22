# Dotfiles for Windows

## Setup

~~~powershell
winget install Git.Git Microsoft.PowerShell
& "$env:ProgramFiles\Git\cmd\git.exe" clone https://github.com/piotrek-szczygiel/dotfiles-windows $env:LOCALAPPDATA\dotfiles
& "$env:ProgramFiles\PowerShell\7\pwsh.exe" $env:LOCALAPPDATA\dotfiles\install.ps1
~~~

Sign out and back in. Install Claude Code, Codex CLI and T3 Code using their official Windows installers. Create a Dev Drive at `D:` if needed.

## Remote access

Run in an elevated PowerShell after reopening the terminal.

~~~powershell
tailscale up --login-server=https://headscale.szczygiel.dev --unattended
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Set-Service sshd -StartupType Automatic
Start-Service sshd
~~~

Approve the device in Headscale. Check `tailscale debug prefs` for `ForceDaemon: true`.

Add `~\.ssh\id_ed25519.pub` to [GitHub](https://github.com/settings/keys), [Forgejo](https://git.szczygiel.dev/user/settings/keys) and the `piotr` account on both peers. Test `ssh hp-server` and `ssh cachy-os`. Both use the local key directly.

For inbound SSH, add trusted peers’ public keys to `C:\ProgramData\ssh\administrators_authorized_keys` for an administrator or `~\.ssh\authorized_keys` for a standard user.

## Local changes

Use `~\.ssh\config.local` for host overrides. Windows Terminal settings are copied, so copy edits back to the repo manually.
