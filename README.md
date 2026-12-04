# Caddy Console

**One web UI to manage the websites on any number of Caddy servers.**
Upload files and folders, set read-only / read-write permissions, map domains to folders in the
`Caddyfile`, and reload Caddy - without logging in to each server.

![Caddy Console - File manager](docs/images/ui-files.png)

> The screenshots show sample data (example domains and placeholder servers).

**What's new in 1.1** - the **File manager** tab now comes first (upload content, then map it to a site on the **Sites** tab)
and is the default view after sign-in. Fixes from 1.0: a second path-based site on the same domain is now written inside the
shared host block.

## What it does

| Area | Capabilities |
|---|---|
| **Servers** | Add your own Caddy servers from the dropdown at the top (**+ Add server…**) and set the SSH username for each in *Settings*. Nothing is hard-coded. |
| **File manager** | Create folders, upload files, whole folders or zips (extracted server-side), rename, download, delete. Make items **read-only**, **read-write** or a custom octal mode. |
| **Sites** | Map one or more domains - optionally with a URL path such as `example.com/promo` - to a folder under the web root (default `/var/www/html`). Writes the block into `/etc/caddy/Caddyfile`, validates it, reloads Caddy, and rolls back on error. |
| **Reload** | `systemctl reload caddy` runs automatically after uploads/deletes (configurable) or on demand with **Reload Caddy**. |
| **Caddyfile** | View the live file and validate it. Only the blocks managed by the console are changed; everything else is left alone. Backups are kept on each server. |
| **Security** | Random initial admin password (forced change at first sign-in), key-only SSH to servers, a locked-down sudo helper, pinned SSH host keys, CSRF protection and login lock-out. |
| **About** | The *About* button (top right) shows author, build tooling, version and dates. |

Each customer's server stays physically separate: the console keeps one SSH connection per server and never mixes data between them.
No reverse-proxy settings are generated - sites are plain `file_server` blocks; proxying and TLS are handled elsewhere.

### Sites

![Sites](docs/images/ui-sites.png)

### Servers and SSH usernames

![Settings - servers](docs/images/ui-settings.png)

### First sign-in

The installer generates a random admin password. On first sign-in you must choose a new one before doing anything else.

![First sign-in - change the initial password](docs/images/first-login-change-password.png)

## Get started

1. Download **`caddy-console-1.1.0.tar.gz`** from the [latest release](../../releases/latest).
2. Follow the **[step-by-step install guide](docs/INSTALL.md)**.
3. Read the **[architecture overview](docs/ARCHITECTURE.md)** to see how the console talks to your Caddy servers.

Quick version:

```sh
tar xzf caddy-console-1.1.0.tar.gz && cd caddy-console-1.1.0
sudo ./install.sh                 # prints the initial admin password
# open http://<console-host>:8091, sign in, change the password
# then on each Caddy server:  sudo ./remote-setup.sh --user sitemgr '<public key shown by the installer>'
```

## Documentation

- [Install guide](docs/INSTALL.md) - requirements, installation, initial password, first launch, adding servers, upgrade, uninstall
- [Architecture overview](docs/ARCHITECTURE.md) - components, network flows, security model
- [Operating procedures](docs/OPERATIONS.md) - sites, files, permissions, reloads, rollback, password reset, troubleshooting

## About

Built by Mark Loudon, Sr Solution Engineer, AI Business Solutions, Microsoft - using GitHub Copilot
(Claude Sonnet 5.5), Go, SSH/SFTP and plain HTML/CSS/JavaScript. Version 1.1.0 (released 4 December 2026), created 3 December 2026.
