# Host Rules

![Host rules](images/host-rules.png)

**Host rules** in the top bar: one set for the whole machine, whatever the
clusters. See [Memory and the Start Queue](Memory-and-the-Start-Queue) for how
they fit together.

| Rule | Default | What it does |
|---|---|---|
| Swap allowance | 12 GiB | How much swap the budget may count on. Raise it if maps that run fine together are refused. |
| Reserve | 2 GiB | Never handed to maps: desktop, browser, this app. |
| Maps at once | 2 | A ceiling on top of the budget. |
| Minimum need per map | 16 GiB | The running need of a map never measured. |
| Margin over the learned peak | 1.10 | A map's need is its recent peak × this. |
| Startup needs more | 1.25 | A start reserves at least running need × this. |
| Settle time | 60 s | After a map is ready, wait before measuring it and starting the next. |
| Check memory every | 30 s | A start that does not fit waits and checks again. |
| Wait for memory at most | 900 s | Then it gives up. |
| Tries per start | 2 | A crash or hang while loading retries. |
| Pause before a retry | 30 s | |
| Ready timeout | 1200 s | A start not ready by then fails (and is stopped). |
| RCON timeout | 180 s | After it is ready, RCON must answer. |
| Save timeout | 180 s | SaveWorld may take this long. |
| Stop grace | 300 s | ASA gets this long to exit before it is killed. |
| Update timeout | 2400 s | An update boot (download + first load). |
| Memory watchdog | on | Save and stop a map before the kernel's OOM killer acts. |
| Warn below | 6 GiB | Free RAM + free swap under this: a warning. |
| Act below | 3 GiB | Under this (or at critical pressure) for… |
| For at least | 20 s | …this long, the watchdog stops a map. |
| Critical pressure | 40 % | Share of time every task stalled on memory (PSI). |
| Between actions | 300 s | At most one watchdog stop per this. |
| Restart after a crash | on | For app-owned maps in their cluster's lineup. |

A cluster can only be stricter: on its **Maps & basics** tab, under **More**,
"Maps at once" and a memory cap for that cluster.
