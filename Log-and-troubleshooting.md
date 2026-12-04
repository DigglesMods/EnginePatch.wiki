# Log and troubleshooting

`enginepatch.log` in the game folder after a start:

```
EnginePatch 1.0.0 (format 1)
exe 3BE946EA_00336F33, base 00400000, 1 sections, 9 catalog values
mod file BiggerBaskets.json
mod file DigglesHDmod.json
  inventory.base               found via "builds" (fixed address for this exe)
applying:
    59 textures in Data/Ground checked
  ground.maskPixels            4096 -> 65536 at 005447B6 (DigglesHDmod.json)
  transport.Holzkiepe          4 -> 7 at 00571AC1 (BiggerBaskets.json)
  inventory.base               6 -> 8 at 004E00CA (BiggerBaskets.json)
done
```

Typical problems:

| log line | meaning |
| --- | --- |
| `X.json: invalid JSON in line N ... - file skipped` | syntax error, often `$print:` without quotes |
| `X.json: unknown value id - skipped` | id not in `catalog.json` and not defined by any mod |
| `id = 5 conflicts with 7 from Y.json` / `mods disagree - not applied` | two mods want different values |
| `id   not found in this exe (pattern ambiguous ...)` | signature matches several times: smaller window or `"occurrence"` |
| `id   not found in this exe (pattern not found)` | other exe version or wrong window/pattern; check with `locate.py` |
| `id   check failed - not applied` | e.g. not all ground textures have the required size |

No log at all: the game did not load the DLL. Under Linux/Wine set `WINEDLLOVERRIDES="dsound=n,b"` (Lutris/Steam:
launch options; not tested yet). The DLL needs the Universal C runtime (part of Windows 10/11 and Wine).
Some antivirus programs may warn about a new DLL in the game folder.
