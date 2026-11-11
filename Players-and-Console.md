# Players and Console

On a map's page (click its name on the dashboard, or its player count).

## Players

![Players](images/players.png)

- **Send a message**: *in chat* or as a *big on-screen message*, to *this map*
  or *every map in the cluster*. Enter sends it.
- **Online now**: who is on and for how long; **Kick** (they can come back),
  **Ban**.
- **Survivors seen in this cluster**: everyone who has played, last seen,
  total time played and on which maps; **Ban** or **Unban**.
- **Bans** belong to the **whole cluster**: a ban reaches every running map at
  once, and a stopped map right after it next starts. The list shows which
  maps have it. **Unban** reaches running maps; a map that was stopped keeps
  refusing that player until you unban again while it runs.
- **Recent sessions on this map**: joined, left, how long.

The history comes from the app's player check (every 30 s on running maps).

## Console

![Console](images/console.png)

- The map's game log as it happens (errors red, warnings amber, joins green).
  **Follow new lines** keeps it scrolled to the bottom.
- One-click: **Save the world**, **Who is on**, **Make it morning**,
  **Respawn all wild creatures** (asks first; tames are safe).
- A command line for any admin command (sent over RCON as the server's
  admin). Replies show in blue. ↑ / ↓ bring back earlier commands.

Some commands to know: `ServerChat <text>`, `Broadcast <text>`, `SaveWorld`,
`ListPlayers`, `KickPlayer <id>`, `BanPlayer <id>`, `UnbanPlayer <id>`,
`SetTimeOfDay 08:00`, `DestroyWildDinos`.
