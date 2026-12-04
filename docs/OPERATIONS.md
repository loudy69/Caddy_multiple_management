# Operating procedures

Day-to-day use of Caddy Console. Install and setup steps are in the [install guide](INSTALL.md).

## Select a server
Use the **Server** dropdown at the top. Everything below (File manager, Sites, Caddyfile) applies to the selected server only.
The last dropdown entry, **+ Add server…**, adds a new one; its SSH username is entered in **Settings → Servers**.

## Upload content
**File manager**: navigate with the breadcrumbs, then **New folder**, **Upload files**, **Upload folder**, drag and drop, or
**Upload & extract zip**. Uploads are limited by *Max upload size* in Settings. Ticking **Make uploads read-only** applies
read-only permissions to new files.

## Create a site
**Sites → Add site**:

- **Name** - lowercase letters, digits, `.`, `_`, `-`
- **Domains** - one per line
- **Folder** - under the web root (defaults to the name)
- **URL path** (optional) - e.g. `/advent2026` serves `domain/advent2026` from the folder
- Options: single-page-app mode, Caddy-managed HTTPS (leave off when TLS is terminated upstream), Disabled

Saving validates the Caddyfile and reloads Caddy. If validation fails the server is left unchanged and the error is shown.

## Change permissions
Select items, then **Make read-only** (files 444 / folders 555), **Make read-write** (644 / 755) or **Permissions…** for a custom
octal mode (optionally recursive).

## Reload Caddy
With **Auto-reload Caddy** on, uploads and deletes trigger `systemctl reload caddy` after the configured delay.
**Reload Caddy** (top right) reloads immediately. The status pill shows *reload pending* until it runs.

## View or validate the Caddyfile
**Caddyfile** tab: read-only view of `/etc/caddy/Caddyfile` plus **Validate**. Only blocks between `# >>> sitemgr` and
`# <<< sitemgr` are managed by the console; everything else is untouched. Each change makes a backup in
`/var/backups/sitemgr/` on that server (last 30 kept).

## Roll back a Caddyfile change
On the Caddy server:

```sh
ls -t /var/backups/sitemgr/ | head
sudo cp /var/backups/sitemgr/<file> /etc/caddy/Caddyfile && sudo systemctl reload caddy
```

## Edit or remove a server
**Settings → Servers**: change name, address, port, SSH username or web root and press **Save** (changing the address or port
clears the pinned host key). **Forget host key** re-pins on next connect (use after rebuilding a server). **Remove** only removes the
server from the console - its content is untouched.

## Change the admin password
**Settings → Change admin password** (minimum 10 characters).

## Forgotten password
On the console host:

```sh
sudo -u caddy-console caddy-console reset-password -config /etc/caddy-console/config.json
sudo cat /etc/caddy-console/initial-admin-password.txt
```

Sign in with the new random password; you will be asked to change it.

## Command-line reference

| Command | Purpose |
|---|---|
| `caddy-console serve` | Run the web UI (the systemd service does this) |
| `caddy-console init` | Create config and a random initial password |
| `caddy-console reset-password` | Generate a new random password (must change at next sign-in) |
| `caddy-console passwd` | Set a password interactively |
| `caddy-console keygen` / `pubkey` | Create / print the SSH key |
| `caddy-console check` | Validate the config file and show the server count |
| `caddy-console version` | Print the version |

All accept `-config <path>` (default `/etc/caddy-console/config.json`).

## Service management

```sh
sudo systemctl status caddy-console
sudo journalctl -u caddy-console -f
sudo systemctl restart caddy-console
```

## Troubleshooting

| Symptom | Check |
|---|---|
| "no SSH username is set" | Settings → Servers: enter the username and Save |
| Connection refused / timeout | Reachability of the server's SSH port from the console host; firewall |
| Permission denied (publickey) | `remote-setup.sh` run on that server with the console's current public key and the same `--user`; `--from` matches the console's IP |
| Host key changed | Server was rebuilt: confirm it is genuine, then **Forget host key** |
| Reload / validate fails | The error output is shown; fix the Caddyfile - nothing was applied |
| Page is served but looks broken | Browser or CDN cache of an old asset - hard refresh or purge the CDN cache |
| Locked out after failed sign-ins | Wait 15 minutes, or `reset-password` and restart the service |
