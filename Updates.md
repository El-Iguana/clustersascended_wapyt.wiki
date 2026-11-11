# Updates

When ARK is patched, players' games update and can no longer join a server on
the old version.

- The app checks Steam for the latest ASA build every 30 minutes. A map
  behind it shows **update available** on its card.
- **Update** on a map's Overview (only for maps the app owns):
  1. backs the map up ("Before an update");
  2. boots it once in update mode (SteamCMD downloads the patch, then the map
     loads; allowed up to 40 minutes);
  3. checks the installed build is the latest;
  4. stops it, and starts it normally if it was running.
  It goes through the [start queue](Memory-and-the-Start-Queue) like any start.
  If a stopped map has no room, the app saves and stops the least important
  running map for the update and brings it back afterwards.
- Update one map at a time: each map has its own copy of the game.

![A map's overview](images/map-overview.png)
