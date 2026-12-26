# PBSGui fork documentation

PBSGui backs up Windows files and SQL Server databases to Proxmox Backup Server.
This fork adds a standalone web interface, a complete terminal interface and
repeatable operational validation for headless Windows Server Core use.

**Current documented release** is [RC38](https://github.com/Cormier-Solutions-LLC/pbsgui/releases/tag/v0.4.0-cs.rc.38).
The service installer adds staging-folder browsing for new installations and
keeps the full certificate fingerprint and acceptance checkbox visible.
See [release notes](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Release-Notes) for every release since RC20,
including relay upgrades, encrypted configuration, guided SQL restore and job reports.

The fork publishes an online Windows controller installer and a separate
SQL-host service installer. See [Getting started](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Getting-Started) to
choose a package or plan an upgrade from an older release.

| Guide | Contents |
| --- | --- |
| [Release notes](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Release-Notes) | Features, upgrade steps, validation limits and downloads by release |
| [Configuration backup and recovery](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Configuration-Backup) | Encrypted downloads, scheduled PBS copies, portable credentials and offline administration |
| [Configuration encryption](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Configuration-Encryption) | Protection on disk, machine keys and recovery on another Windows installation |
| [Installation choices](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Installation-Choices) | Original Desktop, Web, CLI or All; graphical, console and unattended installation |
| [SQL-host backup services](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Backup-Services) | Separate service-only installation, enrollment, configuration, status and job management |
| [Remote service installation](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Remote-Service-Installation) | WinRM verification, diagnostics, retry, and manual or managed alternatives |
| [Application and relay updates](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Automatic-Updates) | Online installers, scheduling, compatibility and rollback. See [relay push upgrades](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Relay-Updates) for one or many hosts |
| [Proxmox VE sign-in](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Proxmox-Authentication) | Root PAM setup, access-group membership, application roles and single-use local admin recovery |
| [Security validation](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Security-Validation) | Source, dependency, workflow and secret scans; remediation of all ten advisory warnings |
| [Getting started](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Getting-Started) | Downloads, prerequisites, full or CLI-only installation, first backup and upgrades |
| [Windows Server Core and web configuration](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Windows-Server-Core) | Listener, HTTPS certificates, access keys, sessions, firewall and web service commands |
| [Complete CLI reference](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/CLI-Reference) | Guided menus, scripting, JSON, jobs, connections, restores and secret handling |
| [Backup and restore workflows](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Backup-and-Restore) | Practical file/SQL workflows and encryption key handling |
| [SQL restore and Tasks](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/SQL-Restore-and-Tasks) | Five-step restore, mandatory safety copy for overwrite, post-restore actions and recovery |
| [Reports and job maintenance](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Reports-and-Job-Maintenance) | Live output, run history, storage reports, retries and reviewed staging cleanup |
| [Job logging](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Job-Logging) | SQL progress, estimates, syslog forwarding and retention |
| [Pause and resume](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Pause-and-Resume) | Safe SQL database boundaries, saved continuation and update readiness |
| [Application workflows](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Application-Workflows) | Shared Settings, notification integrations, account controls and connection wizards |
| [Architecture](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Architecture) | How the engine, web host, consoles, stores and optional desktop client fit together |
| [Operational testing](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Operational-Testing) | Offline/package validation, live recovery profiles and JSON/JUnit evidence |
| [Manual integration checklist](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Manual-Integration-Checklist) | VSS, SQL point-in-time, Always On, scheduling and real notification qualification |
| [Troubleshooting](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Troubleshooting) | Engine access, sign-in, HTTPS, paths, credentials and recovery failures |
| [Change history](https://github.com/Cormier-Solutions-LLC/pbsgui/wiki/Change-History) | Implemented development changes and validation boundaries |

Start with **Getting started**, then use either a workstation browser or an
elevated terminal on the backup server. Both interfaces share the same jobs and
connections. The web listener is optional; scheduled backups and CLI management
are owned by the engine service.

The automated local and native package checks have passed. Live PBS/SQL recovery,
VSS, service reboot behavior and Always On qualification must still be performed
against the intended environment before production use. The test guide makes
those boundaries explicit.
