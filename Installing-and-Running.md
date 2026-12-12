# Installing and Running

## What you need

- Linux with **rootless Podman** 4.9 or newer, cgroup v2, `zstd` and GNU `tar`.
- Memory for the maps you want to run at once (about 12–20 GiB each while
  running, more while loading). Swap helps: part of it counts toward the
  [memory budget](Host-Rules).
- About 15 GB of disk per map, plus room for backups.
- Python 3.13+ and [uv](https://docs.astral.sh/uv/).
- "Lingering" for your user (`loginctl enable-linger $USER`), so the app
  and its maps start at boot without anyone logged in.

## Get it

```bash
mkdir -p ~/development && cd ~/development
git clone https://github.com/El-Iguana/clustersascended_wapyt.git
git clone https://github.com/WAwesome-AI/wa_pytincture_widgetset.git
cd clustersascended_wapyt
uv sync --group dev
# The browser loads the widget set from a wheel built into appcode/:
PYTHON=<a python ≥ 3.13 that has pip> ../wa_pytincture_widgetset/scripts/dev_wheel.sh appcode
```

## Try it on this machine

```bash
echo 'CA_ADMIN_PASSWORD=choose-one' > .env
scripts/dev.sh start        # http://127.0.0.1:8098/clusters_ascended/
scripts/dev.sh log          # follow its log; scripts/dev.sh stop to stop it
```

Opened on the same machine, it signs you in by itself (turn that off with
`CA_LOCAL_LOGIN=false`). Otherwise sign in as `admin` with the password.

## Run it for real: a service, HTTPS on your network

The sign-in only works over HTTPS when you open it from another computer,
so a small **Caddy** sits in front with its own certificate.

1. Install Caddy into `~/.local/bin` (a single file from
   [Caddy's releases](https://github.com/caddyserver/caddy/releases); check
   it against the release's checksums).
2. `.env` for HTTPS mode (use your machine's address):
   ```
   CA_ADMIN_PASSWORD=choose-one
   CA_CANONICAL_ORIGIN=https://192.168.1.97:8099
   CA_ALLOWED_HOSTS=192.168.1.97,127.0.0.1
   ```
3. Edit `deploy/clusters-ascended-caddy.service` (`CA_LAN_HOST`, `CA_LAN_PORT`) and install both units:
   ```bash
   cp deploy/clusters-ascended.service deploy/clusters-ascended-caddy.service ~/.config/systemd/user/
   systemctl --user daemon-reload
   systemctl --user enable --now clusters-ascended clusters-ascended-caddy
   ```
4. Open **https://192.168.1.97:8099/clusters_ascended/** from any computer
   at home.

The first visit warns about the certificate. To stop the warning, import
Caddy's root certificate as a trusted authority on each computer (or
browser): `~/.local/share/caddy/pki/authorities/local/root.crt`.

- Chrome / Edge: Settings → Privacy and security → Security → Manage certificates → Authorities → Import.
- Firefox: Settings → Privacy & Security → Certificates → View Certificates → Authorities → Import.

The app's unit uses `KillMode=process`: restarting the app never stops a map.

## No sign-in on your home network

If only your own network can reach the app, you can skip the sign-in
entirely. Add this to `.env` and restart the app
(`systemctl --user restart clusters-ascended`):

```
CA_REQUIRE_LOGIN=false
```

Any browser on your network then opens straight onto the dashboard, and the
**Sign out** button is gone. "Your network" means local addresses: this
machine, `192.168.x.x`, `10.x.x.x`, `172.16–31.x.x`, and their IPv6
equivalents. A browser from anywhere else still gets the sign-in form, so keep
`CA_ADMIN_PASSWORD` set.

You still open it through Caddy (`https://…:8099`): the app needs HTTPS for
any browser that isn't on this machine.

## After a reboot

The app starts, then brings back each map in its cluster's
[lineup](Clusters-and-Maps#the-lineup) that was running before, in lineup
order, one at a time through the [start queue](Memory-and-the-Start-Queue).

## Settings in `.env`

| Setting | Default | What it does |
|---|---|---|
| `CA_ADMIN_PASSWORD` | – | The `admin` sign-in password |
| `CA_ADMIN_USER` | `admin` | The sign-in name |
| `CA_LOCAL_LOGIN` | `true` | Sign in without the form on this machine (loopback only) |
| `CA_REQUIRE_LOGIN` | `true` | `false`: no sign-in for browsers on your local network; Sign out is hidden |
| `PORT` | `8098` | The app's own port (Caddy forwards to it) |
| `CA_CANONICAL_ORIGIN` | `http://127.0.0.1:8098` | The address people open; `https://…` turns on HTTPS mode |
| `CA_ALLOWED_HOSTS` | `127.0.0.1` | Host names it answers to |
| `CA_DATA_DIR` | `./data` | The database, job logs, backups of ini files |
| `CA_PODMAN` | `podman` | The podman binary |
