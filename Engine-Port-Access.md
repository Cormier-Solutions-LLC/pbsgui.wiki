> Available in [Cormier Core 4](https://github.com/cormierconsulting/pbsgui/releases/tag/v0.4.0-cormier-core.4).

### Engine firewall helper

The engine also provides local Windows Firewall management, independently of the
backup CLI's IPC connection:

```powershell
.\pbsgui-engine.exe port-access --port 8097
.\pbsgui-engine.exe port-access --port 8097 --show-command
.\pbsgui-engine.exe port-access --port 8097 --try-enable
```

The interactive command offers **Try to enable**, **Show command** and Cancel.
With redirected input it defaults to printing the command. `--show-command`
never executes PowerShell and can be used without elevation; its output can be
saved as a `.ps1` file. `--try-enable` runs the same rule-management script through
the trusted Windows system PowerShell, requires administrator privileges and
reports failure instead of claiming access was enabled. On failure it prints the
manual command. No UAC dialog or automatic privilege escalation is launched.

The rule allows inbound TCP for the selected port on Domain/Private networks from
any remote address. Public profiles are unchanged. A helper-owned rule is
re-enabled/updated idempotently; an existing rule with another owner marker is
left alone. Without `--port`, the helper reads the web listener port, falling
back to 8079 only if no web configuration exists. Specify the port explicitly
when the protected web configuration is not readable by your current account.

This opens a standalone firewall rule, not a web listener. Use `pbsgui-config`
to change the listener and restart its service, then `pbsgui-config test` to check
it. Confirm inbound access from another computer with
`Test-NetConnection SERVER -Port 8097`. Group Policy/block rules and routing can
still prevent access despite a saved allow rule.

The helper rule is separate from the installer's managed rule and persists across
application upgrades/downgrades. To remove the example rule in elevated PowerShell:

```powershell
Remove-NetFirewallRule -PolicyStore PersistentStore -Name 'PBSGui-Web-Port-8097'
```


See [installation and maintenance](https://github.com/cormierconsulting/pbsgui/wiki/Installation-Choices) for application and firewall cleanup, and [web settings](https://github.com/cormierconsulting/pbsgui/wiki/Windows-Server-Core#browser-settings) for listener, TLS, sessions and certificates.
