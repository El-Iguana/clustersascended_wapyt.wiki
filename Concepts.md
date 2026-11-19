# Concepts

## Host, clusters, maps

- **Host**: the machine. It has one memory budget, shared by everything on
  it (see [Host Rules](Host-Rules)).
- **Cluster**: a set of maps that share a **ClusterId** and a **transfer
  folder**, so survivors, creatures and items can travel between them
  through obelisks and terminals. A cluster also holds what its maps share:
  game settings, mods, players per map, passwords, launch flags. A host can
  run several clusters.
- **Map** (a server): one ARK map in a cluster, for example Lost Colony.
  It starts from the cluster's settings and can change a few for itself.

Even a single map is a one-map cluster: you always start from the cluster.

## The app writes ARK's files for you

ARK keeps its settings in `GameUserSettings.ini` and `Game.ini`, and it
**rewrites GameUserSettings.ini when it shuts down**, which is why edits
made while a server runs get lost. Clusters Ascended keeps your settings in
its own database and writes them into each map's files **right before the
map starts**, while it is stopped. It only touches the settings it manages;
every other line in those files stays exactly as it was.

## Containers

Each map runs in its own Podman container made by the app from the POK
image (`acekorneya/asa_server`), with host networking and the map's own copy
of the game (about 15 GB). Containers have **no automatic restart**: the app
restarts a crashed map itself, so the memory rules apply to that too.

## Memory first

An ARK map needs a lot of memory, more while it loads. The app knows how much
each map needs (it measures every start), starts maps one at a time, and
refuses or queues a start that would not fit. See
[Memory and the Start Queue](Memory-and-the-Start-Queue).

## Jobs

Everything that changes a map (start, stop, restart, update, updating a whole
cluster, backup, restore, adding or removing a map) is a **job**. Jobs have a log (**Jobs** in the top
bar) and a stage you can follow on the dashboard.
