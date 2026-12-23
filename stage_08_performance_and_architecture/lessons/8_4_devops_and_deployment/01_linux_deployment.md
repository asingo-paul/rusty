# Linux deployment

Usual path: build a release binary, copy it to the server, run it as a **systemd** service under its own user, and put a proxy such as Nginx or Caddy in front for HTTPS.

systemd starts the service at boot, restarts it after a crash and collects its logs: `systemctl status app`, `journalctl -u app`.

Open only the ports you need, log in with SSH keys, and install updates.
