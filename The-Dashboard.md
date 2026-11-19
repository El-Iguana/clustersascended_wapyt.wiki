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

- **Start all**: queues every stopped map, most important first.
- **Update all**: updates every map that is behind the latest ARK build, then
  starts the ones that were running again (see [Updates](Updates)). It is
  highlighted when an update is available.
- quick links to **Add a map**, **Game settings** and **Mods**.

## A map's card

- **Status**: Running, Starting (or its stage), Stopped.
- **Needs**: its running need and its larger startup need.
- **Memory**: what it holds now and its peak this run.
- **Players**: how many are on (opens the map's Players tab).
- **Chips**: *autostart*, *update available*, *settings change at next
  start*, *not managed yet* (still on a container the app did not make).
- **Will it fit?** A green line when a start would fit now; otherwise the
  reason, with **Why** (the numbers) and:
  - **Queue start**: it waits its turn and starts once memory allows (up to
    the wait limit);
  - **Make room and start**: saves and stops the least important running
    map(s) first.
- **Restart** and **Stop** (both save the world first).
- **Details**: map file name, ports, priority, container.

Click a map's name for its page: Overview (with its memory chart), Players,
Console, Settings, Backups, [Files](Files).

## Banners

- **Memory is getting tight / critical** (the watchdog).
- **podman is not answering**: Podman Desktop can hold Podman's database;
  readings still come from the kernel and actions wait until Podman answers.
