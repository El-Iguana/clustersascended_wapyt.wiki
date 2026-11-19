# Clusters and Maps

![A cluster](images/cluster-maps.png)

## Every map stopped first

Adding a map, creating a cluster and importing one all need **every map on
the machine stopped**, in every cluster. Copying or downloading 15 GB of game
files competes with a running map, and a new map's first start must be the
only start. These pages show what is still running, with **Save and stop
every map** (it asks first: players on those maps are disconnected). Their
buttons stay greyed out until everything is stopped, then turn on by
themselves.

## Make a new cluster

**New cluster** in the top bar. A name is enough; you can also set players per
map and a join password. Under **Details**: the admin password (picked for
you), the ClusterId (made from the name) and the folder its maps, worlds and
backups go in (`~/asa-clusters/<name>` by default).

**Create and add a map** makes the cluster, with its own ClusterId and
transfer folder, and opens the add-a-map wizard. Players can travel between
maps of the same cluster, never to another cluster.

![New cluster](images/new-cluster.png)

A cluster with no maps can be deleted: **Delete this cluster** on its page.
Only its empty folders are removed.

## Bring in an existing cluster (Import)

**Import** in the top bar reads a podman-compose file of POK
(`acekorneya/asa_server`) services that share one `CLUSTER_ID` and transfer
folder. **Preview** shows the cluster and its maps; **Import** only writes the
app's database: containers and files are not touched, and a copy of the
compose file is kept. Each map's past "(xx GB Mem)" readings seed its memory
need. A map whose mod list differs keeps its exact list (ASA cares about mod
order).

Importing never changes a cluster or map the app already has. Importing the
same file again only adds maps that are new. A compose file whose ClusterId,
transfer folder, ports or container names clash with another cluster is
refused as a whole.

Then, per map, **Adopt** (on its Overview): the app saves and stops it,
renames the compose container to `<name>.compose-old`, and creates its own.
**Roll back** puts the compose container back. Once adopted, don't run
`podman-compose up` for those services any more: it would recreate
containers behind the app's back.

When you are happy with the app, **Remove old compose container** (on the
map's Overview) deletes the kept compose container. Its world and game files
are not touched, but you can no longer roll back.

To bring in the game settings your maps already use, open the cluster's
**Game settings** tab and press **Bring in current settings**.

## The cluster's page

- **Maps & basics**: its maps, and what they share: cluster name, players per
  map, join password, admin password (also used by the app for saving and
  player lists). Under **More**: BattlEye, launch flags, and limits that can
  only be stricter than the host's (maps at once, a memory cap).
- **Game settings**, **Mods**, **Backups & schedules**: see their pages.

## Add a map

![Add a map](images/add-map.png)

**Add a map** (cluster header or the Maps tab). Every map on the machine
must be stopped first (see above).

1. **Pick a map**: the official maps (ones already in the cluster are
   greyed out) or type a mod map's `MAP_NAME` (add its mod on the Mods tab).
2. **Name it**: a name in the app, and the name in the server list (it
   continues your pattern, e.g. OldManGan4). Ports are picked for you: free
   on the machine and unused by any map.
3. **Game files**: **copy** an existing map's install (fast, no download)
   or **download** a fresh one with SteamCMD on its first boot (about 13 GiB;
   a few minutes on a fast connection, longer on a slow one). The first boot
   downloads, loads the map once and stops it; then it starts normally if you
   asked for that. Copying is faster: any map on the machine, in any cluster,
   can be the source. Downloading is needed only when there is none yet.
4. **Add it**, optionally starting it when ready.

Progress shows in the start queue ("Copying game files: 6.1 of 14.8 GiB").
The new map gets the cluster's settings, mods and transfer folder, comes last
in priority, and has autostart off. If anything fails, everything it made is
removed again.

## Remove a map

On a stopped map's Overview, open **Remove this map**. It takes the map out
of the app (with its run history, player history and backup list) and removes
its container. Its world and game files stay on the disk, unless you tick
**Also delete its world, game files and backups**, which cannot be undone.
Even then, a folder another map or the cluster's transfer folder uses is never
deleted.

## A map's own settings

On a map's **Settings** tab: its name, name in the server list, `MAP_NAME`,
ports, **priority** (1 = most important; the least important map is stopped
first to make room), **autostart** (start after a reboot and restart after a
crash), a fixed memory need if you want one, and anything it does
differently from the cluster (players, BattlEye, launch flags, passwords,
mods, game settings).

![A map's settings](images/map-settings.png)
