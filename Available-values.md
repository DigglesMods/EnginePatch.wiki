# Available values

Defined in `EnginePatch/catalog.json`:

| id | type | vanilla | meaning | works on |
| --- | --- | --- | --- | --- |
| `ground.maskPixels` | int32 | 4096 | pixels of the ground transition blend (64×64). Only applied if all `gnd_*`/`msk_*` textures in `Data/Ground` have width×height = the new value | all exes¹ |
| `transport.Holzkiepe` | int32 | 4 | extra slots of the small basket | all exes¹ |
| `transport.Grosse_Holzkiepe` | int32 | 8 | extra slots of the big basket | all exes¹ |
| `transport.Schubkarren` | int32 | 6 | extra slots of the barrow | all exes¹ |
| `transport.Hamsterkarren` | int32 | 6 | extra slots of the hamster cart (needs `fix.hamsterkarrenName`) | all exes¹ |
| `fix.hamsterkarrenName` | cstring | `Hamsterkaren` | set to `Hamsterkarren`: vanilla typo, the hamster cart gives no extra slots | all exes¹ |
| `inventory.base` | int32 | 6 | inventory slots of a gnome without transport item | CD 1.0.844, Steam 2020, GOG |
| `inventory.bothBasketsEmpty` | int8 | 4 | slots removed when both baskets are carried and the small one is empty (set it to the small basket value) | CD 1.0.844, Steam 2020, GOG |
| `inventory.bothBasketsFilled` | int8 | 8 | slots removed when both baskets are carried and the small one is not empty (set it to the big basket value) | CD 1.0.844, Steam 2020, GOG |

¹ found by a signature, so it most likely also works on other versions of the exe.

These ids can be used in `"values"` of your mod file without anything else. Other values can be described by your mod
itself, see [own values](Own-values). Proven entries of mods may move into the catalog later.
