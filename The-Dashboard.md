# The Dashboard

![Dashboard](images/dashboard.png)

## Host memory

The bar shows what each running map really holds (one colour per map), what
everything else on the machine uses (striped), the end of RAM, and the
**budget** (red line): RAM plus the swap the app may count on, minus a
reserve. "Committed" is what running and starting maps are counted at.
See [Memory and the Start Queue](Memory-and-the-Start-Queue).

**Memory history** under the bar opens a chart of memory over time (see
[Memory and the Start Queue](Memory-and-the-Start-Queue#memory-history)).

## Start queue

Appears whenever something is starting or waiting. One map at a time, each
with its stage ("Waiting for memory", "Loading the world: 7.4 GiB so far",
"Settling", "Measuring memory"…), which try it is on, **Log**, and
**Cancel** (waiting) or **Stop this start** (already loading: the map is
stopped again).

## A cluster

Each cluster has its own section. Its name (opens the cluster), ClusterId and
transfer folder, and:

- **Start lineup** (when the cluster has a [lineup](Clusters-and-Maps#the-lineup)):
  queues every stopped lineup map, in lineup order.
- **Start all**: queues every stopped map, lineup first.
- **Stop all** (shown while any of its maps runs): saves and stops every
  running map, least important first, and cancels starts still waiting in the
  queue so nothing comes back up afterwards.
- **Update all**: updates every map that is behind the latest ARK build, then
  starts the ones that were running again (see [Updates](Updates)). It is
  highlighted when an update is available.
- **Lineup**: opens the cluster's lineup, to choose which maps start
  automatically and in what order.
- quick links to **Add a map**, **Game settings** and **Mods**.

## A map's card

- **Status**: Running, Starting (or its stage), Stopped.
- **Needs**: its running need and its larger startup need.
- **Memory**: what it holds now and its peak this run.
- **Version**: the game version players see in the server list, then Steam's
  build number, e.g. `101.19 (build 27334769)` (see
  [Updates](Updates#which-version-a-map-is-on)).
- **Players**: how many are on (opens the map's Players tab).
- **Chips**: *lineup #2* (its place in the cluster's lineup), *update available*, *settings change at next
  start*, *not managed yet* (still on a container the app did not make).
- **Will it fit?** A green line when a start would fit now; otherwise the
  reason, with **Why** (the numbers) and:
  - **Queue start**: it waits its turn and starts once memory allows (up to
    the wait limit);
  - **Make room and start**: saves and stops the least important running
    map(s) first.
- **Restart** and **Stop** (both save the world first).
- **Force stop**, while a stop is under way: kills the map at once without
  saving (see [Stopping a map](#stopping-a-map)).
- **Details**: map file name, ports, place in the lineup, container.

Click a map's name for its page: Overview (with its memory chart), Players,
Console, Settings, Backups, [Files](Files).

## Stopping a map

**Stop** is the normal way: ARK saves the world, is asked to quit, and is
only forced down once the save is confirmed (or after the stop grace on
[Host Rules](Host-Rules) if it never confirms). It can take a few minutes.

**Force stop** kills the map straight away, with no save, for a map that has
frozen or a stop that seems stuck. **Anything since the last autosave is
lost**, so use Stop first. It is on the map's Overview whenever the map is
running, loading or stopping, and on its dashboard card while a stop is under
way. It:

- happens at once, outside the queue (a stuck stop cannot hold it up);
- works in the middle of a normal stop too: a map still saving or quitting is
  killed, not taken for already stopped;
- makes sure the map is really down: if it is still up a few seconds after
  the kill, its server process is killed directly, and if even that fails the
  job says so (it never reports a stop that did not happen);
- cancels anything waiting for that map, and stops a start that is loading;
- counts as a stop you asked for: autostart does not treat it as a crash and
  start the map again;
- is refused while the map is being updated, restored, added or removed,
  since killing it then could break its game files. Wait for that job, or
  cancel it.

Each force stop has its own entry under **Jobs**.

## Banners

- **Memory is getting tight / critical** (the watchdog).
- **podman is not answering**: Podman Desktop can hold Podman's database;
  readings still come from the kernel and actions wait until Podman answers.
