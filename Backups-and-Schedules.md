# Backups and Schedules

![Backups and schedules](images/backups.png)

On the cluster's **Backups & schedules** tab: three schedules (nightly
backup, daily restart, auto-update) and every map's backups.

Each schedule has a time, the days it runs, **Save** and **Run now**. Times
are the machine's local time.

## Nightly backup

On by default at **04:00**, every day, keeping the newest **7** nightly
backups per map. It backs up every map of the cluster one after another:

- a running map is told to **save** first, and the backup waits until the new
  save is really on disk (ASA answers "World Saved" a moment before it writes);
- a stopped map that has not changed since its last backup is skipped.

Change the time, days and how many to keep, then **Save**. **Run now** runs it
straight away.

## What a backup holds

The map's world (`SavedArks/<map>`: the `.ark` world file, which holds the
survivors too, plus tribe files) and its settings folder, compressed (about
10–25 MB per map). ASA also keeps its own short history in the same folder
(timestamped copies every couple of hours and rolling ones every 15 minutes);
those are left out, because ASA deletes them while it runs.

Backups are saved in `<cluster folder>/Backups/<map>/` and checked after
writing.

## The list

For each map: when, what kind (nightly, by hand, before an update, before a
restore), size, and:

- **☆ Keep forever**: never removed by the "keep the newest" rule.
- **Restore**.
- **Delete** (not for kept ones).

**Back up every map now** makes a backup of each map by hand (kept: newest 10).

## Restore

Puts a map back to how it was at that backup. Everything built, tamed or found
on that map since then is lost; other maps are not affected. The app:

1. saves and stops the map, if it runs;
2. backs up what it has now ("Before a restore");
3. moves the current world aside (`Saved/.pre-restore-<time>`; the newest one is kept);
4. unpacks the backup (checked first: only that map's world and settings);
5. starts the map again through the start queue, if it was running.

The cluster's game settings are written into the restored map's files at that
start, as always.

## Daily restart

Off until you switch it on (default **05:00**). Each running map in turn:
players see a countdown in chat (default 15, 5 and 1 minutes, with your
message), the world is saved, the map stops and comes back through the start
queue. A restart missed while the app was not running is skipped; a missed
backup runs late.

## Auto-update

Off until you switch it on (default **06:00**). When Steam has a newer ARK
build than one of the cluster's maps, players get a countdown in chat, the
maps are saved and stopped, each map that is behind is backed up and updated,
and the maps that were running start again. When every map is up to date it
does nothing. See [Updates](Updates).
