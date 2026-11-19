# Files

![The Files tab](images/files.png)

Each map's **Files** tab lets you look at its files from the browser, so you
don't need to log in to the machine.

## Three folders

| Folder | What is in it | Can you change it? |
|---|---|---|
| **World and settings** | the map's `Saved` folder: world saves, `Config/WindowsServer` (GameUserSettings.ini, Game.ini, Engine.ini), logs | small config files, while the map is stopped |
| **Game files** | the map's own copy of ASA (about 14 GiB) | no, look only |
| **Cluster transfers** | the cluster's transfer folder (survivors, creatures and items travelling between maps) | no, look only |

Click a folder to open it and `..` to go up. The path at the top takes you
straight back to any folder above.

## Looking at a file

Click a text file (`.ini`, `.txt`, `.log`, `.json`, `.cfg`, `.csv`, `.yaml`,
`.xml`, `.md`) to see it on the right. A big file, such as a long log, shows
its **end**, which is where the newest lines are. World saves and other binary
files are listed, but their contents aren't shown.

## Changing a file

You can edit `.ini`, `.txt`, `.json` and `.cfg` files in the **World and
settings** folder, but only while the map is **stopped**: ASA rewrites some of
its files while it runs and when it shuts down, so a change made then would be
lost.

- **Save** keeps the file's line endings, and keeps the previous version (the
  last 10 per map, in `data/file-backups/<map>/`).
- If the file changed on disk after you opened it, the app refuses to save
  over it. Reload it and make your change again.

**GameUserSettings.ini and Game.ini** show a reminder: the app writes the game
settings it manages into these files every time the map starts. Change those
on the cluster's [Game settings](Game-Settings) tab instead, or a by-hand change
to one of them is overwritten. Lines the app doesn't manage are left alone.
