# Game Settings

![Game settings](images/game-settings.png)

On the cluster's **Game settings** tab. Every map in the cluster uses these
unless its own page changes one.

## Presets

**Official**, **Casual 3×**, **Boosted 10×**, **Solo / small tribe** fill in
the sliders. Nothing changes until you press **Save settings**. The bar at
the top shows how many settings differ from Official and the highest level of
common wild creatures; its buttons jump to each group.

The wild level is 30 × the **Difficulty** setting (OverrideOfficialDifficulty),
so 5.0 gives level 150. When Difficulty is set, **Difficulty offset** (under
Advanced) is ignored; it only matters when Difficulty is 0. This follows the
[ARK wiki's Difficulty page](https://ark.wiki.gg/wiki/Difficulty) and what
players report from ASA servers.

## Groups

| Group | For example |
|---|---|
| Difficulty | how strong wild creatures get |
| Experience | all XP, and from kills, gathering, crafting, over time |
| Taming | taming speed, creature hunger |
| Gathering | resources per hit, regrow time, creature gathering, crops |
| Breeding & raising | mating interval and speed, hatching, baby growth and food, cuddle interval, imprint per cuddle |
| Stacks & items | stack sizes (global), how long food and dropped items last |
| Survival & combat | hunger, thirst, stamina, healing, damage dealt and taken |
| Day & night | the length of days and nights |
| Rules | PvE, map position, third person, crosshair, flyer carry, building rules, decay… |
| Cluster travel | block arriving or leaving survivors, creatures, items |
| Advanced | difficulty offset, regrow distances |

Each slider says the official value and whether lower is faster. The game
settings keys and ranges follow the ARK wiki's server configuration page.

## When changes apply

Saved settings are written into each map's files **the next time it starts**.
After saving, running maps can be restarted right away ("Restart them now,
one at a time"). The app writes only the settings it manages: a setting
already in the file is rewritten in place, a missing one is only added when it
differs from Official, and nothing is ever deleted. The previous files are
kept in `data/ini-backups/<map>/`.

Before the first save the app leaves the files alone; **Bring in current
settings** takes what your maps use now (settings equal on every map become
the cluster's, the rest stay with their map).

## A map that plays differently

On a map's **Settings** tab, **Game settings for this map**: choose "Change a
setting for this map…", set it, **Save map settings**. **Use cluster value**
removes the change.

## Stack sizes per item

![Stack sizes](images/stack-sizes.png)

Below the sliders. About 60 common items (resources, refined, food, ammo):
ARK's normal size, what it is now with the global stack slider, and a box for
its own size. **What you type is exactly the stack size**, whatever the
slider says. Leave it empty for the normal size. "An item that is not listed"
adds any item by its class name (on its ARK wiki page, ending in `_C`).

Worth knowing:

- Items that stack to 1 (raw prime meat, raw prime fish, raw mutton,
  fertilizer) ignore the global slider: only a size here changes them.
- Players report a mutton size may not take effect on servers.
- A crop plot uses a whole stack of fertilizer at once.
- Cryopods are not offered: stacking them breaks them.
- Items keep their weight each, so big stacks are heavy. Lowering sizes later
  can shrink existing stacks.

The app writes them as `ConfigOverrideItemMaxQuantity` lines in Game.ini
(`bIgnoreMultiplier=true`). Once you save sizes here, the app owns those lines.
