# Updates

When ARK is patched, players' games update and can no longer join a server on
the old version. Each map has its own copy of the game, so each map is updated
on its own, one at a time.

The app checks Steam for the latest ASA build every 30 minutes. A map behind
it shows **update available** on its card, and the cluster's **Update all**
button is highlighted.

There are three ways to update:

| | What it updates | Players warned? | Maps afterwards |
|---|---|---|---|
| **Update** on a map's Overview | that map | no | running again if it was running |
| **Update all** on the dashboard | every map in the cluster that is behind | no | the ones that were running start again |
| **Auto-update** schedule | every map in the cluster that is behind, only when one is | yes, a countdown in chat | the ones that were running start again |

## Updating one map

**Update** on a map's Overview (only for maps the app owns):

1. backs the map up ("Before an update");
2. boots it once in update mode (SteamCMD downloads the patch, then the map
   loads; allowed up to 40 minutes);
3. checks the installed build is the latest;
4. stops it, and starts it normally if it was running.

It goes through the [start queue](Memory-and-the-Start-Queue) like any start.
If a stopped map has no room, the app saves and stops the least important
running map for the update and brings it back afterwards.

![A map's overview](images/map-overview.png)

## Update all

**Update all** in the cluster's header on the [dashboard](The-Dashboard):

1. saves and stops every running map in the cluster at once (a map that is
   slow to quit is forced down after its world is saved);
2. updates each map that is behind, one at a time, as above;
3. starts the maps that were running again, one at a time through the start
   queue. Maps that were stopped before stay stopped.

There is no countdown for players: it starts as soon as it reaches the front
of the queue. Use Auto-update when players might be on.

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
