# aof-recordings: read this first

Genuine Age of Empires II: DE recordings used by [League-of-Friends](https://github.com/Mathias-ao/League-of-Friends).

**Only build 188329 (save 68.9) is supported. Work only in folders named `current-188329*`.**

| Folder | Use |
|---|---|
| `current-188329/` | The test corpus. Tests select Games by their position in `MANIFEST.json`. Never add, remove, rename or reorder files here without updating those tests. |
| `current-188329-<group>/` | Extra Games for measurement, such as `current-188329-lowelo/`. Not used by tests. TownBell reports go in its `townbell/` subfolder. |
| `fixtures/`, `regression-185872/` | **RETIRED. Old builds (158041 to 185872).** Do not open, measure, debug, extend or cite. Present only until the last old-build tests are removed from League-of-Friends. |

- A test that fails only because an old recording is missing, or is rejected as an unsupported build, is a retired test. Do not make old builds work again. Report it and move on.
- Check the build inside a recording, never its file name. `MANIFEST.json` lists it for every file.
- Never edit, rename or re-encode an original. Its SHA-256 is its identity.
- Do not copy player names from recordings into code, logs, commits or pull requests.
- League-of-Friends CI reads a pinned commit (`.github/actions/recordings/action.yml`), so changes here reach CI only when that pin is moved.
- When the game's build changes, start a new `current-<build>/` folder and retire this one the same way.
