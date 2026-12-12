# Troubleshooting

**A map won't start: "Not enough memory".** Open **Why** on its card. If it
is a pair you know runs fine together, raise the **swap allowance** on
[Host Rules](Host-Rules). Otherwise **Make room and start**, or stop a map.

**It sits on "Waiting for memory".** Something else is holding memory (another
map, or a program on the machine). Stop something, or **Cancel**. It gives up
after the wait limit and the next map gets its turn.

**A start failed.** Open its **Log** (start queue or **Jobs**). "Hang detected
on GameThread" usually means memory pressure; "exited while loading" is
usually a mod or a broken save (try the map's **Console** and its last
backup).

**A map won't stop, or its stop has run for ages.** A normal stop waits for
the save and for ARK to quit (up to the stop grace on [Host Rules](Host-Rules)).
If the map has frozen, use **Force stop** on its card or Overview: it is killed
at once, without saving, even while the normal stop is still going (see
[The Dashboard](The-Dashboard#stopping-a-map)). If the Force stop job fails,
its log says why; the map's container is then beyond what the app can do, and
restarting Podman (or the machine) is the next step.

**"Crash loop" on a map.** It crashed or failed to start twice in 30 minutes,
so automatic restarts are paused. Start it yourself (or **Clear hold**) once
you have looked at its log.

**My settings change didn't apply.** Settings reach a map at its next start:
restart it. Changing ARK's files by hand while a map runs is undone by ARK when
it stops; use the app.

**Players can't join after an ARK patch.** Update the map (see
[Updates](Updates)).

**"podman is not answering".** Podman Desktop can hold Podman's database.
Close Podman Desktop (or restart `podman.socket`); the app retries.

**The browser warns about the certificate.** Import Caddy's root certificate
(see [Installing and Running](Installing-and-Running)).

**It still asks me to sign in, with `CA_REQUIRE_LOGIN=false`.** Restart the
app after changing `.env`; its log then says "Sign-in is OFF for the local
network". The form still appears for an address that isn't on your network,
such as a browser on a VPN or reaching the machine from outside.

**I need the old setup back for a map.** On its Overview, **Roll back** puts
its compose container back, if it was adopted from one and you haven't
removed the old compose container yet.

**"Add the map", "Create" or "Import" is greyed out.** Every map on the
machine, in every cluster, must be stopped first. The page lists what is
still running and offers **Save and stop every map**.

**My maps are stopped after an update.** "Update all" and "Auto-update" only
start the maps that were running before. A map that failed to update is
listed in the job's summary; open its **Log**.

**The game settings page says wild creatures go up to level 120, but I set
the difficulty offset low.** When **Difficulty** (OverrideOfficialDifficulty)
is set, wild levels go up to 30 × that value and the offset is ignored. Lower
Difficulty itself (1.2 gives level 36).

**Where are things?**
- The app's data: `data/` in the app's folder (database, job logs, ini backups).
- World backups: `<cluster folder>/Backups/<map>/`.
- A map's game log: `<cluster folder>/Instance_<Map>/Saved/Logs/ShooterGame.log`.
- The app's own log: `journalctl --user -u clusters-ascended`.
