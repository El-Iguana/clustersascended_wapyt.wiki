# Updates

When ARK is patched, players' games update and can no longer join a server on
the old version. Each map has its own copy of the game, so each map is updated
on its own, one at a time. A patch is often around 15 GB, so once one map has
it, the others **copy it from that map** instead of downloading it again (see
[Download once, copy to the rest](#download-once-copy-to-the-rest)).

The app checks Steam for the latest ASA build every 30 minutes. A map behind
it shows **update available** on its card, and the cluster's **Update all**
button is highlighted.

## Which version a map is on

Every map card, and a map's Overview, shows its **Version**, for example
`101.19 (build 27334769)`:

- **101.19** is ARK's own version number, the one players see in the server
  list and in their game. Players can only join a map on the same version as
  their game.
- **build 27334769** is Steam's number for the same release; it is what the
  app compares with Steam to know a map is behind.

ARK writes its version to the map's log each time the map starts, and the app
remembers it for that build. So once any map has started on a new build, every
map on that build shows the version, even one that was updated by copying and
has not run since. Until then the card shows only the build number.

There are three ways to update:

| | What it updates | Players warned? | Maps afterwards |
|---|---|---|---|
| **Update** on a map's Overview | that map | no | running again if it was running |
| **Update all** on the dashboard | every map in the cluster that is behind | no | the ones that were running start again |
| **Auto-update** schedule | every map in the cluster that is behind, only when one is | yes, a countdown in chat | the ones that were running start again |

## Updating one map

**Update** on a map's Overview (only for maps the app owns):

1. backs the map up ("Before an update");
2. gets the new game files:
   - if another map already has the latest build, **copies the changed files
     from it** (a minute or so, no download, the map is not started);
   - otherwise boots it once in update mode (SteamCMD downloads the patch,
     then the map loads; allowed up to 40 minutes);
3. checks the installed build is the latest;
4. starts it normally if it was running.

The update-mode boot goes through the [start queue](Memory-and-the-Start-Queue)
like any start. If a stopped map has no room, the app saves and stops the least
important running map for the update and brings it back afterwards. A copy
needs no memory, so it never does that.

![A map's overview](images/map-overview.png)

## Update all

**Update all** in the cluster's header on the [dashboard](The-Dashboard):

1. saves and stops every running map in the cluster at once (a map that is
   slow to quit is forced down after its world is saved);
2. updates each map that is behind, one at a time, as above: the first one
   downloads the patch (unless a map is already on the latest build), the
   rest copy it;
3. starts the maps that were running again, one at a time through the start
   queue. Maps that were stopped before stay stopped.

There is no countdown for players: it starts as soon as it reaches the front
of the queue. Use Auto-update when players might be on.

## Download once, copy to the rest

Every map's game files are the same for a given build, apart from a few
things that belong to that map. So when a map needs an update and another map
(in any cluster) already has the latest build, the app copies the game files
over from that map instead of downloading them.

- **What is copied:** only the files that really differ (compared by content),
  so unchanged files are left alone. The job's log says how many files and how
  much data, and which map they came from.
- **What is never touched:** the map's mods, its mod data, its world (which is
  stored separately anyway), and the small files the server container and the
  game keep for themselves (update markers, crash reports, runtime settings).
- **Which map it copies from:** one in the same cluster first, and a stopped
  one before a running one. A map that is itself being updated, restored,
  added or removed is never used.
- **Checked afterwards:** the map must report the latest build, or the update
  fails like any other.
- **If the copy fails** (a full disk, say), the map is updated the usual way,
  by downloading the patch. The log says so.

The backup before the update is taken either way.

On 2026-12-12 a 14.8 GB patch took about 30 to 45 seconds per map this way,
backup included, against a full download and a map load before.

## Auto-update

A schedule on the cluster's [Backups & schedules](Backups-and-Schedules) tab,
**off** until you switch it on (default **06:00**, every day). At that time:

- if every map is already on the latest build, nothing happens (its card says
  "Up to date");
- otherwise it does an **Update all**, but first counts down in chat on every
  running map (default 15, 5 and 1 minutes, with your message, then "Updating
  now").

**Cancel** on the job during the countdown calls it off: nothing is stopped,
and players are told. A run missed while the app was not running is skipped,
not run late. **Run now** on the card does the same check straight away.
