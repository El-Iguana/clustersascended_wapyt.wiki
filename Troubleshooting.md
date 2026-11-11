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

**I need the old setup back for a map.** On its Overview, **Roll back** puts
its compose container back (if it was adopted from one).

**Where are things?**
- The app's data: `data/` in the app's folder (database, job logs, ini backups).
- World backups: `<cluster folder>/Backups/<map>/`.
- A map's game log: `<cluster folder>/Instance_<Map>/Saved/Logs/ShooterGame.log`.
- The app's own log: `journalctl --user -u clusters-ascended`.
