# Clusters and Maps

![A cluster](images/cluster-maps.png)

## Bring in an existing cluster (Import)

**Import** in the top bar reads a podman-compose file of POK
(`acekorneya/asa_server`) services that share one `CLUSTER_ID` and transfer
folder. **Preview** shows the cluster and its maps; **Import** only writes the
app's database: containers and files are not touched, and a copy of the
compose file is kept. Each map's past "(xx GB Mem)" readings seed its memory
need. A map whose mod list differs keeps its exact list (ASA cares about mod
order).

Then, per map, **Adopt** (on its Overview): the app saves and stops it,
renames the compose container to `<name>.compose-old`, and creates its own.
**Roll back** puts the compose container back. Once adopted, don't run
`podman-compose up` for those services any more: it would recreate
containers behind the app's back.

To bring in the game settings your maps already use, open the cluster's
**Game settings** tab and press **Bring in current settings**.

## The cluster's page

- **Maps & basics**: its maps, and what they share: cluster name, players per
  map, join password, admin password (also used by the app for saving and
  player lists). Under **More**: BattlEye, launch flags, and limits that can
  only be stricter than the host's (maps at once, a memory cap).
- **Game settings**, **Mods**, **Backups & restarts**: see their pages.

## Add a map

![Add a map](images/add-map.png)

**Add a map** (cluster header or the Maps tab). It only runs with **every
map on the machine stopped**: copying 15 GB of game files, or downloading
them, competes with a running map, and the new map's first start must be
the only start. The wizard offers **Save and stop every map**.

1. **Pick a map**: the official maps (ones already in the cluster are
   greyed out) or type a mod map's `MAP_NAME` (add its mod on the Mods tab).
2. **Name it**: a name in the app, and the name in the server list (it
   continues your pattern, e.g. OldManGan4). Ports are picked for you: free
   on the machine and unused by any map.
3. **Game files**: **copy** an existing map's install (fast, no download)
   or **download** a fresh one with SteamCMD on its first boot (slower; not
   yet tried against the real image, so copying is the safe choice).
4. **Add it**, optionally starting it when ready.

Progress shows in the start queue ("Copying game files: 6.1 of 14.8 GiB").
The new map gets the cluster's settings, mods and transfer folder, comes last
in priority, and has autostart off. If anything fails, everything it made is
removed again.

## A map's own settings

On a map's **Settings** tab: its name, name in the server list, `MAP_NAME`,
ports, **priority** (1 = most important; the least important map is stopped
first to make room), **autostart** (start after a reboot and restart after a
crash), a fixed memory need if you want one, and anything it does
differently from the cluster (players, BattlEye, launch flags, passwords,
mods, game settings).

![A map's settings](images/map-settings.png)
