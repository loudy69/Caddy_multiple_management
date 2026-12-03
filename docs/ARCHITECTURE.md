# Architecture overview

Caddy Console is a single Go binary that runs on one **console host**. It has no database and no agent on
the managed servers: it reaches each Caddy server over **SSH** (commands) and **SFTP** (files) using one key pair.

## Component and network view

```mermaid
flowchart LR
    admin["Administrator<br/>(web browser)"]

    subgraph console["Console host (Linux, systemd)"]
        direction TB
        ui["Caddy Console service<br/>web UI + REST API<br/>TCP 8091"]
        cfg[("/etc/caddy-console<br/>config.json<br/>SSH private key<br/>pinned host keys")]
        ui --- cfg
    end

    subgraph a["Caddy server 1 (customer A)"]
        direction TB
        sshA["sshd :22"]
        wwwA[("/var/www/html<br/>site folders")]
        helperA["sudo sitemgr-helper<br/>show · validate · status<br/>reload · apply"]
        caddyA["Caddy service<br/>/etc/caddy/Caddyfile"]
        sshA --> wwwA
        sshA --> helperA --> caddyA
    end

    subgraph b["Caddy server 2 (customer B)"]
        direction TB
        sshB["sshd :22"]
        wwwB[("/var/www/html")]
        helperB["sudo sitemgr-helper"]
        caddyB["Caddy service"]
        sshB --> wwwB
        sshB --> helperB --> caddyB
    end

    subgraph n["Caddy server N …"]
        sshN["same layout"]
    end

    admin -- "HTTPS via your reverse proxy / VPN<br/>(HTTP :8091 to the console)" --> ui
    ui -- "SSH + SFTP :22<br/>key-only, host key pinned" --> sshA
    ui -- "SSH + SFTP :22" --> sshB
    ui -- "SSH + SFTP :22" --> sshN
```

Each Caddy server is a completely separate machine. The console opens **one SSH connection per server** and
never routes data between servers, so customer separation is preserved at the physical server level.

## How an operation travels

| Action in the UI | Channel | What happens on the Caddy server |
|---|---|---|
| Browse / create folder / rename / delete / chmod | SFTP | Performed as the SSH account inside the web root (`/var/www/html` by default); paths are confined to it |
| Upload files, folders or a zip | SFTP | Files are written into the web root; a zip is unpacked by the console with safe path checks and uploaded |
| Add / edit / remove a site | SSH + SFTP | The console reads the Caddyfile (`sudo sitemgr-helper show`), changes only its own `# >>> sitemgr` … `# <<< sitemgr` block, stages the new file over SFTP, then `sudo sitemgr-helper apply` validates it (`caddy validate`), backs up the old file to `/var/backups/sitemgr/`, installs the new one and reloads Caddy. If validation fails nothing changes. |
| Reload Caddy / auto-reload after uploads | SSH | `sudo sitemgr-helper reload` → `systemctl reload caddy` |
| Status pill | SSH | `sudo sitemgr-helper status` (service state, Caddy version) |

### Typical sequence: publish a site

```mermaid
sequenceDiagram
    actor Admin
    participant Console as Caddy Console
    participant Server as Caddy server (sshd)
    participant Helper as sitemgr-helper (sudo)
    participant Caddy as Caddy service

    Admin->>Console: Create folders, upload site files
    Console->>Server: SFTP: mkdir / write files in /var/www/html/<folder>
    Admin->>Console: Add site (domain + folder, optional URL path)
    Console->>Server: SSH: sudo sitemgr-helper show
    Console->>Server: SFTP: stage updated Caddyfile
    Console->>Helper: SSH: sudo sitemgr-helper apply
    Helper->>Helper: caddy validate, back up current Caddyfile
    Helper->>Caddy: install Caddyfile, systemctl reload caddy
    Helper-->>Console: success / validation output
    Console-->>Admin: Site saved and Caddy reloaded
```

## Security model

| Layer | Control |
|---|---|
| Admin → console | Random initial password with forced change; bcrypt-hashed password; HttpOnly, SameSite=Strict session cookie; CSRF token on every state-changing request; lock-out after 5 failed sign-ins for 15 minutes. Terminate TLS in front of the console. |
| Console → server | One ed25519 key; key-only SSH. Server **host keys are pinned** on first connection and a change is refused until you choose *Forget host key*. |
| On the server | The SSH account's key is installed with `restrict` (no port/agent/X11 forwarding, no pty) and optionally `from="<console-ip>"`. |
| Privilege | The account has **no general sudo**: the sudoers rule allows only `sitemgr-helper` with five fixed sub-commands (`show`, `validate`, `status`, `reload`, `apply`). |
| Caddy config | Only the console-managed marker blocks are rewritten; every change is validated first and backed up (last 30 kept). No reverse-proxy settings are generated. |
| Console host | Runs as an unprivileged `caddy-console` user under a hardened systemd unit; config and key are mode 0600/0750. |

## Files and ports

| Where | Item |
|---|---|
| Console host | `/usr/local/bin/caddy-console`, `/etc/caddy-console/config.json`, `/etc/caddy-console/id_ed25519`, `/etc/caddy-console/initial-admin-password.txt` (deleted after first password change), service `caddy-console`, TCP **8091** |
| Each Caddy server | `/usr/local/sbin/sitemgr-helper`, `/etc/sudoers.d/sitemgr`, `/var/backups/sitemgr/`, `/var/www/html`, `/etc/caddy/Caddyfile`, TCP **22** |
