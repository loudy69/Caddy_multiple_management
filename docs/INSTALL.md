# Install guide

Follow these steps to install Caddy Console and connect it to your Caddy servers.

## 1. Requirements

### Console host (where the web UI runs)

| Item | Requirement |
|---|---|
| OS | Linux with **systemd** - Debian 11+/Ubuntu 20.04+ or any comparable distribution |
| CPU | x86-64 (**amd64**) or ARM64 (**aarch64**); the installer picks the right binary |
| Access | `root` / `sudo` |
| Network | Outbound **TCP 22** (or your custom SSH port) to every Caddy server; inbound **TCP 8091** from the admins' browsers |
| Disk / RAM | Under 50 MB disk, under 100 MB RAM |
| Software | None beyond the base OS: the console is a single static binary. The installer uses `bash`, `tar`, `useradd`/`groupadd`, `runuser` and `systemctl`, all present on standard Debian/Ubuntu installs. |

### Each Caddy server (managed target)

| Item | Requirement |
|---|---|
| OS | Linux with **systemd** |
| Caddy | **Caddy 2** installed and running as the `caddy` systemd service, using `/etc/caddy/Caddyfile` |
| SSH | `openssh-server` running and reachable from the console host |
| Sudo | `sudo` installed (the setup script adds a restricted rule) |
| Web root | `/var/www/html` (default; configurable per server in the UI) |
| Access | `root` / `sudo`, once, to run `remote-setup.sh` |

### Your browser
Any current Chrome, Edge, Firefox or Safari.

## 2. Install the console

Copy `caddy-console-1.0.0.tar.gz` (from the [Releases](../../../releases/latest) page) to the console host, then:

```sh
tar xzf caddy-console-1.0.0.tar.gz
cd caddy-console-1.0.0
sudo ./install.sh
```

The installer:

- creates a `caddy-console` system user and `/etc/caddy-console/`
- installs the binary to `/usr/local/bin/caddy-console`
- generates the console's SSH key (`/etc/caddy-console/id_ed25519`)
- creates the configuration (`/etc/caddy-console/config.json`) with an **empty server list**
- generates a **random initial admin password**
- installs and starts the `caddy-console` systemd service on port **8091**

At the end it prints the web address, the initial password and the SSH public key.

## 3. Find the initial admin password

The password is shown at the end of the installer output **and** saved in a text file readable only by root:

```sh
sudo cat /etc/caddy-console/initial-admin-password.txt
```

```
Caddy Console - initial administrator password
==============================================
Password: <20 random characters>
```

## 4. First launch - change the password

1. Browse to `http://<console-host>:8091`.
2. Sign in with the initial password.
3. A dialog **"Choose a new admin password"** appears and cannot be dismissed. Enter the initial password, then your new password (minimum 10 characters) twice.
4. When the change succeeds, `initial-admin-password.txt` is **deleted automatically** and the console opens.

![Forced password change at first sign-in](images/first-login-change-password.png)

Lost the password later? Run `sudo -u caddy-console caddy-console reset-password -config /etc/caddy-console/config.json` - it generates a new random password, writes it to the same file, and requires another change at next sign-in.

> **Use HTTPS in production.** The console serves plain HTTP. Put it behind your reverse proxy / VPN with TLS, or restrict port 8091 to trusted networks. If a trusted proxy sets `X-Forwarded-For`, set `"trust_proxy": true` in `config.json` and restart the service.

## 5. Prepare each Caddy server

Do this once per server, as root on the Caddy server.

1. Get the console's public key: in the UI go to **Settings → SSH public key**, or on the console host run `sudo -u caddy-console caddy-console pubkey -config /etc/caddy-console/config.json`.
2. Copy `remote-setup.sh` from the package to the Caddy server (`scp remote-setup.sh admin@caddy-server:`).
3. Run it with the public key (in single quotes):

   ```sh
   sudo ./remote-setup.sh --user sitemgr 'ssh-ed25519 AAAA... caddy-console'
   ```

   Recommended: only accept the key from the console's address:

   ```sh
   sudo ./remote-setup.sh --user sitemgr --from <console-ip> 'ssh-ed25519 AAAA... caddy-console'
   ```

   - `--user` is the SSH account the console will use (default `sitemgr`, created if missing). **Remember it - you enter it in the UI.**
   - The script is safe to re-run.
4. It creates the account (key-only login), gives it ownership of `/var/www/html`, installs `/usr/local/sbin/sitemgr-helper` with a sudoers rule allowing only five fixed commands, and creates `/var/backups/sitemgr/` for Caddyfile backups.

Servers that were prepared with the earlier Caddy Manager need no changes.

## 6. Add the servers in the UI

1. Open the **Server** dropdown at the top and choose **+ Add server…** (the last entry).
2. Enter a name, the address (IP or hostname) and, if not 22, the SSH port. Click **Add server**.
3. You are taken to **Settings → Servers** with the new row highlighted. Type the **SSH username** (the `--user` value from step 5) and click **Save**.
4. Select the server in the dropdown. The status pill should show **Caddy active**. The first connection pins the server's SSH host key.

![Settings - servers and SSH usernames](images/ui-settings.png)

Repeat for each Caddy server. You can now create sites, upload content and reload Caddy - see the [operating procedures](OPERATIONS.md).

## 7. Verify

```sh
sudo systemctl status caddy-console      # active (running)
sudo journalctl -u caddy-console -n 50   # recent log lines
```

## Upgrade

Extract the new package and run `sudo ./install.sh` again. The binary is replaced and the service restarted; configuration, SSH key and password are kept.

## Uninstall

```sh
sudo systemctl disable --now caddy-console
sudo rm /etc/systemd/system/caddy-console.service /usr/local/bin/caddy-console
sudo rm -r /etc/caddy-console /var/lib/caddy-console
sudo userdel caddy-console
```

On each Caddy server: `sudo ./remote-setup.sh --uninstall` (removes the helper, sudoers rule and the console's key; website content is kept).

## Troubleshooting install

| Symptom | Cause / fix |
|---|---|
| Installer: "systemd is required" | Run on a systemd-based Linux host |
| Cannot open `http://host:8091` | Firewall / security group blocks 8091; check `systemctl status caddy-console` |
| "no SSH username is set" | Enter the username in Settings → Servers and click Save |
| "Permission denied (publickey)" | `remote-setup.sh` was not run with this console's key, the `--user` name differs from the UI, or `--from` does not match the console's IP |
| "Host key changed" | The server was rebuilt - confirm that is expected, then **Forget host key** in Settings |
