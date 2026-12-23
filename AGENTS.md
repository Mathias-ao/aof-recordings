# aof-recordings: read this first

Genuine Age of Empires II: DE recordings used by [League-of-Friends](https://github.com/Mathias-ao/League-of-Friends).

**Only build 188329 (save 68.9) is supported. Work only in folders named `current-188329*`.**

| Folder | Use |
|---|---|
| `current-188329/` | The test corpus. Tests select Games by their position in `MANIFEST.json`. Never add, remove, rename or reorder files here without updating those tests. |
| `current-188329-<group>/` | Extra Games. `current-188329-lowelo/` is also used by League-of-Friends tests, so do not remove or rename its files without updating them. TownBell reports go in its `townbell/` subfolder. |
| `current-188329-settings/` | Genuine Games with a supported non-standard setting, to test that AoF handles settings correctly. **Never use them to set or check honour numbers.** Both 4v4s start in the Feudal Age with 18 to 25 Villagers. |

## Standard settings only (owner rule)

New recordings outside `current-188329-settings/` must have all of these, checked in the recording's own header:

- build 188329 (save 68.9), Random Map, Normal speed (1.69)
- **not a custom scenario:** the scenario file name in the header must be empty. The start-setting fields still read "standard" in a scenario, so they prove nothing on their own.
- Dark Age start, standard resources, population 200, no treaty
- normal map visibility, read from the `Map Visibility` line of the header's instructions text. `reveal_map_id` reads 0 even on an explored map, so it proves nothing.
- one Town Center each, and the civilization's usual starting Villagers (normally 3; Mayans 4 and Chinese 6 by civilization bonus). A map that gives more, such as Budapest or Michi, is not standard, even when the settings say so.

Five recordings in `current-188329/` do **not** meet this. They stay only while League-of-Friends tests need them. **Never use them to set or check honour numbers:**

| File | Why |
|---|---|
| `4v4_188329` | 9 starting Villagers and explored map (Michi) |
| `FFA_188329_1` | Custom scenario (LOTR, Wars of the Second Age) |
| `FFA_188329_2` | Custom scenario (The Hobbit, 3v3) |
| `FFA_diplo_nomad_1`, `FFA_diplo_nomad_2` | Custom scenario (Western Europe Diplomacy, 500 population), speed 2.0. Not Nomad, despite the names |

`current-188329-lowelo/2v2_blackforrest_elo400-800` was played on an **explored** map. It stays where it is because League-of-Friends tests use it as the explored-map example. **Never use it for scouting honours or numbers.**

Custom scenarios are never accepted, in any folder.

**There is no standard FFA or diplomacy recording yet.**

## Rules

- Recordings from older builds (158041 to 185872) were deleted on 23 December 2026. Do not restore them from history.
- A test that fails only because an old recording is missing, or is rejected as an unsupported build, is a retired test. Do not make old builds work again. Report it and move on.
- Check the build inside a recording, never its file name. `MANIFEST.json` lists it for every file.
- Never edit, rename or re-encode an original. Its SHA-256 is its identity.
- Do not copy player names from recordings into code, logs, commits or pull requests.
- League-of-Friends CI reads a pinned commit (`.github/actions/recordings/action.yml`), so changes here reach CI only when that pin is moved.
- When the game's build changes, start a new `current-<build>/` folder and retire this one the same way.
