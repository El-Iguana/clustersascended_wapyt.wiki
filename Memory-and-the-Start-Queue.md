# Memory and the Start Queue

An ARK: Survival Ascended map uses 12–20 GiB once running, and more while it
loads, sometimes much more (a map holding 17 GiB can peak near 27 GiB while
loading). Start too many and the machine runs out of memory, and the kernel
then kills something. Capping each map's memory is no
answer either: a hard 18 GiB cap killed a map while it loaded. So the app
decides **before** anything starts.

## Two needs per map

- **Running need**: what the map holds once it is fully up. Measured after
  each start (once it has settled), and while it runs; the need is the
  highest recent reading × a margin. A map never measured counts as 16 GiB.
- **Startup need**: what it may take while loading. Always assumed to be more
  than running: at least the running need × 1.25, or more if a measured start
  peaked higher.

Both show on the map's card ("Needs 18.6 GiB running · 23.3 GiB to start").

## Will it fit?

```
budget    = RAM + swap allowance − reserve
committed = every map starting (at its startup need) or running (at its running need)
projected = committed + everything else using memory + the new map's startup need
```

A start is allowed when the projection fits the budget, no more than the
allowed number of maps run at once (host and cluster), and the memory is
really free right now (RAM + swap). The card's **Why** shows the numbers.

## The start queue

Starts form a queue, **one entry per map**, and run one at a time:

1. **Waiting its turn**.
2. **Waiting for memory**: when its turn comes, memory is checked again
   against what is really running. If it does not fit, it waits and checks
   again every 30 s, up to 15 minutes, then gives up so the next map gets a
   turn. (A map that could never fit, even with every other map stopped, is
   refused straight away.)
3. **Getting ready**: its container and game settings files.
4. **Loading the world**: until ASA says it is "advertising for join"
   (only a line from *this* start counts).
5. **Checking it answers**: RCON responds.
6. **Settling**: 60 s; memory keeps climbing after a map is ready.
7. **Measuring memory**: its startup peak and running memory are recorded.

Only then does the next map start.

- **Retries**: a crash, hang ("Hang detected on GameThread") or timeout while
  loading stops the map, waits 30 s, re-checks memory and tries again (2 tries
  in all).
- **Cancel**: a waiting start is dropped; **Stop this start** stops a loading
  map again. **Cancel everything waiting** clears the queue.
- **Start lineup** on a cluster queues its stopped [lineup](Clusters-and-Maps#the-lineup)
  maps, in order; **Start all** queues every stopped map, lineup first.
- **Stop all** on a cluster cancels its waiting starts, then saves and stops
  each running map.
- **Make room and start** saves and stops the least important map(s) first
  (maps outside the lineup first, then the lineup from the bottom up; then
  fewest players, then most recently started).

## The watchdog

Checks every 5 s. When free RAM + free swap falls under 6 GiB (or memory
pressure is high) it warns on the dashboard; under 3 GiB for 20 s it saves and
stops one map (one still loading first, else the least important), at most
once every 5 minutes, and holds it (it is not brought back automatically) until you start it again.

## Crashes

A map the app owns, in its cluster's [lineup](Clusters-and-Maps#the-lineup), that exits without being asked is
started again through the queue. Two crashes or failed starts within 30
minutes hold it ("Crash loop") until you start it yourself.

## Memory history

![Memory history](images/memory-history.png)

The app records memory once a minute and keeps 14 days. **Memory history**
(under the dashboard's memory bar) shows every running map stacked, plus
"Everything else" on the machine, with lines for RAM and the budget. Pick 6
hours, 24 hours, 7 days or 14 days. Each point is the **highest** reading in
its stretch of time, so short peaks aren't hidden. Above the RAM line the
machine is using swap. A gap means the app wasn't running.

Each map's Overview has its own chart, with a line at its running need.
**Table** shows the numbers instead of the chart.

All the numbers above are adjustable: see [Host Rules](Host-Rules).
