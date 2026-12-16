# PBSGui fork documentation

PBSGui backs up Windows files and SQL Server databases to Proxmox Backup Server.
This fork adds a standalone web interface, a complete terminal interface and
repeatable operational validation for headless Windows Server Core use.

**Released version:** [Cormier Core 2](https://github.com/cormierconsulting/pbsgui/releases/tag/v0.4.0-cormier-core.2), from fork main. It includes Desktop/Web/CLI, configurable TLS, machine certificates and port diagnostics.

**Proposed updates:** [PR 4](https://github.com/cormierconsulting/pbsgui/pull/4) adds engine firewall Try to enable / Show command; [PR 5](https://github.com/cormierconsulting/pbsgui/pull/5) adds local inventory/uninstall/full wipe and optional WinRM setup. These features are not in Core 2. The installation guide below describes the PR 5 package and marks its maintenance options separately.

| Guide | Contents |
| --- | --- |
| [Installation choices](https://github.com/cormierconsulting/pbsgui/wiki/Installation-Choices) | Original Desktop, Web, CLI or All; graphical, console and unattended installation |
| [Security validation](https://github.com/cormierconsulting/pbsgui/wiki/Security-Validation) | Source, dependency, workflow and secret scans; remediation of all ten advisory warnings |
| [Getting started](https://github.com/cormierconsulting/pbsgui/wiki/Getting-Started) | Downloads, prerequisites, full or CLI-only installation, first backup and upgrades |
| [Windows Server Core and web configuration](https://github.com/cormierconsulting/pbsgui/wiki/Windows-Server-Core) | Listener, HTTPS certificates, access keys, sessions, firewall and web service commands |
| [Complete CLI reference](https://github.com/cormierconsulting/pbsgui/wiki/CLI-Reference) | Guided menus, scripting, JSON, jobs, connections, restores and secret handling |
| [Backup and restore workflows](https://github.com/cormierconsulting/pbsgui/wiki/Backup-and-Restore) | Practical file/SQL workflows and encryption key handling |
| [Architecture](https://github.com/cormierconsulting/pbsgui/wiki/Architecture) | How the engine, web host, consoles, stores and optional desktop client fit together |
| [Operational testing](https://github.com/cormierconsulting/pbsgui/wiki/Operational-Testing) | Offline/package validation, live recovery profiles and JSON/JUnit evidence |
| [Manual integration checklist](https://github.com/cormierconsulting/pbsgui/wiki/Manual-Integration-Checklist) | VSS, SQL point-in-time, Always On, scheduling and real notification qualification |
| [Troubleshooting](https://github.com/cormierconsulting/pbsgui/wiki/Troubleshooting) | Engine access, sign-in, HTTPS, paths, credentials and recovery failures |
| [Change history](https://github.com/cormierconsulting/pbsgui/wiki/Change-History) | Implemented development changes and validation boundaries |

Start with **Getting started**, then use either a workstation browser or an
elevated terminal on the backup server. Both interfaces share the same jobs and
connections. The web listener is optional; scheduled backups and CLI management
are owned by the engine service.

The automated local and native package checks have passed. Live PBS/SQL recovery,
VSS, service reboot behavior and Always On qualification must still be performed
against the intended environment before production use. The test guide makes
those boundaries explicit.
