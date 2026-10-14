## Save files transferred but the game doesn't recognise them

This tool is fundamentally a file renaming and moving tool — it handles the Xbox packaging layer, but it cannot change the content of the save files themselves.

Some games ship slightly different versions across storefronts. The Xbox/Game Pass build and the Steam/GOG build may not be identical despite appearing the same. In these cases the save file format itself can differ between versions, and even a correctly transferred save will not load — this is a limitation of the game, not this tool.

Common symptoms:
- The game launches and loads but shows a blank or corrupt save slot
- The game crashes when trying to load the transferred save
- Progress loads but certain data is missing or reset (e.g. settings, DLC content, achievements)

There is no general fix for this. The save formats are controlled entirely by the game developer. If you've confirmed that your files were transferred correctly (i.e. they are in the right location with the right names), then the issue is save format incompatibility between the two versions of the game.

This is a list of games that have been tested. If it is not on this list it may need [file translations](https://github.com/Fr33dan/GPSaveConverter/wiki/File-Translations) created for that game to be tested.

| Status | What it means |
| ------ | ------------- |
| 🟩 Compatible | The tool moves the save and the game loads it. The notes may say which files to take. |
| 🟨 With extra steps | The game accepted the save only after a step this tool does not do, such as converting the file or editing it by hand. Someone reported it working, and the steps are in the linked issue. Nobody maintaining the tool has tried them, so back up your saves first. |
| 🟥 Not Compatible | The files land in the right place and the game rejects them, and nobody has found a way round it. |

| Game Title                        | Compatibility       | Notes |
| --------------------------------- | ------------------- | ----- |
| A Plague Tale: Requiem            | 🟥 Not Compatible  | Files transfer correctly, but the game reports them as corrupt ([#166](https://github.com/Fr33dan/GPSaveConverter/pull/166)) |
| Abiotic Factor                    | 🟥 Not Compatible  | Game Pass to a dedicated server: the Game Pass version keeps a whole world in one blob and the server keeps it as a folder of files, so the files do not correspond ([#143](https://github.com/Fr33dan/GPSaveConverter/issues/143), [#141](https://github.com/Fr33dan/GPSaveConverter/issues/141)) |
| Avowed                            | 🟥 Not Compatible  | A Steam save is one file and a Game Pass save is a container of three blobs (`MetaData`, `SaveGame`, `Screenshot`). A Steam file put in place of `SaveGame` crashes the game ([#119](https://github.com/Fr33dan/GPSaveConverter/issues/119)). A user reports bringing Steam saves to Game Pass through the Battle.net version and Xbox cloud saves |
| DOOM Eternal                      | 🟥 Not Compatible  | Game Pass to Steam: the game finds the copied profile and save slot, and reports both as corrupt ([#120](https://github.com/Fr33dan/GPSaveConverter/issues/120)) |
| Dragon Ball Xenoverse 2           | 🟥 Not Compatible  | Transfers correctly in both directions, but the game reports the save as corrupt ([#155](https://github.com/Fr33dan/GPSaveConverter/issues/155), [#184](https://github.com/Fr33dan/GPSaveConverter/issues/184)) |
| Eiyuden Chronicle: Hundred Heroes | 🟥 Not Compatible  | The Game Pass version writes its save as plain text and the Steam version as binary files that look encrypted. A correctly mapped save was called corrupt and deleted ([#93](https://github.com/Fr33dan/GPSaveConverter/issues/93), [#97](https://github.com/Fr33dan/GPSaveConverter/issues/97)) |
| Final Fantasy XVI                 | 🟨 With extra steps | Steam to Game Pass: the Steam version keeps each save inside a PNG picture and the Game Pass version as a block of data, so the save has to be converted first. A user reports that a save converted with [FF16Tools](https://github.com/Nenkai/FF16Tools) and then copied across was recognised by the Xbox version ([#134](https://github.com/Fr33dan/GPSaveConverter/issues/134)) |
| Forza Horizon 4                   | 🟥 Not Compatible  | Profile copies files correctly, but game rejects save file |
| Forza Horizon 5                   | 🟩 Compatible      | Only the base profile works, liveries and garages can be transfered but are rejected by the game on load. From v.0.4.13, copying to Xbox can ask **Create Xbox containers?** for each livery or tune the Xbox save lacks: answer No, or try a single one first |
| High on Life                      | 🟩 Compatible      |       |
| Kunitsu-Gami: Path of the Goddess | 🟥 Not Compatible  | Game Pass to Steam: the files land under the right names, and the Steam version reports "Failed to load system saved data" ([#156](https://github.com/Fr33dan/GPSaveConverter/issues/156)) |
| Life is Strange: True Colors      | 🟩 Compatible      |       |
| Marvel's Guardians of the Galaxy  | 🟩 Compatible      |       |
| Monster Hunter Rise               | 🟥 Not Compatible  | The files land under the right names, and the game hangs on loading or treats the save as corrupt ([#34](https://github.com/Fr33dan/GPSaveConverter/issues/34)) |
| Ori and the Blind Forest          | 🟩 Compatible      |       |
| Persona 3 Portable                | 🟩 Compatible      | Copy each `.BIN` file together with its `.BINslot` file ([#48](https://github.com/Fr33dan/GPSaveConverter/issues/48)) |
| Persona 3 Reload                  | 🟥 Not Compatible  | Steam saves copied to Game Pass show up as empty slots ([#165](https://github.com/Fr33dan/GPSaveConverter/issues/165)) |
| Persona 5 Royal                   | 🟩 Compatible      |       |
| Resident Evil 2                   | 🟥 Not Compatible  | A Steam save is one file and a Game Pass save is a container of several blobs with numbers for names, so the files do not correspond ([#96](https://github.com/Fr33dan/GPSaveConverter/issues/96)) |
| Resonance: A Plague Tale Legacy   | 🟥 Not Compatible  | The Xbox version discards a copied Steam save and starts a new one ([#182](https://github.com/Fr33dan/GPSaveConverter/issues/182)) |
| Teenage Mutant Ninja Turtles: Shredder's Revenge | 🟥 Not Compatible  | Game Pass to Steam: the file lands in the right place, but the Steam version does not load it and starts a new game ([#183](https://github.com/Fr33dan/GPSaveConverter/issues/183)) |
| TerraTech Legion                  | 🟩 Compatible      | Reported working by the contributor of its translation ([#179](https://github.com/Fr33dan/GPSaveConverter/pull/179)) |
| The Outer Worlds: Spacer's Choice Edition | 🟥 Not Compatible  | The save data is `SaveGame.dat` on Steam and Epic and `SavedState.dat` in the Microsoft Store version, and the two files do not begin the same way ([#154](https://github.com/Fr33dan/GPSaveConverter/issues/154), [#174](https://github.com/Fr33dan/GPSaveConverter/issues/174)) |
| The Riftbreakers                  | 🟩 Compatible      |       |
| Tunic                             | 🟥 Not Compatible  | The Game Pass version keeps every save slot in one blob and the Steam version keeps one file per slot, so the files do not correspond ([#6](https://github.com/Fr33dan/GPSaveConverter/issues/6)) |
| Two Point Hospital                | 🟩 Compatible      |       |
| Wo Long: Fallen Dynasty           | 🟨 With extra steps | The files map one for one, but the game calls a copied save corrupt until the start of the file is patched by hand with a hex editor. A user describes the steps, after which their progress and items were back; DLC owned on only one side causes an error ([#45](https://github.com/Fr33dan/GPSaveConverter/issues/45), [#118](https://github.com/Fr33dan/GPSaveConverter/issues/118)) |