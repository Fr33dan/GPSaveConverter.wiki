## Save files transferred but the game doesn't recognise them

This tool is fundamentally a file renaming and moving tool — it handles the Xbox packaging layer, but it cannot change the content of the save files themselves.

Some games ship slightly different versions across storefronts. The Xbox/Game Pass build and the Steam/GOG build may not be identical despite appearing the same. In these cases the save file format itself can differ between versions, and even a correctly transferred save will not load — this is a limitation of the game, not this tool.

Common symptoms:
- The game launches and loads but shows a blank or corrupt save slot
- The game crashes when trying to load the transferred save
- Progress loads but certain data is missing or reset (e.g. settings, DLC content, achievements)

There is no general fix for this. The save formats are controlled entirely by the game developer. If you've confirmed that your files were transferred correctly (i.e. they are in the right location with the right names), then the issue is save format incompatibility between the two versions of the game.

This is a list of games that have been tested, or have a translation waiting to be tested. If it is not on this list it may need [file translations](https://github.com/Fr33dan/GPSaveConverter/wiki/File-Translations) created for that game to be tested.

| Status | What it means |
| ------ | ------------- |
| 🟩 Compatible | The tool moves the save and the game loads it. The notes may say which files to take. |
| 🟨 With extra steps | The game accepted the save only after a step this tool does not do, such as converting the file or editing it by hand. Someone reported it working, and the steps are in the linked issue. Nobody maintaining the tool has tried them, so back up your saves first. |
| 🟥 Not Compatible | The files land in the right place and the game rejects them, and nobody has found a way round it. |
| 🟦 Being tested | A translation for the game is in the tool, waiting for someone to confirm that the game accepts the save. To try it with v.0.4.13 or later, choose **File ▸ Preferences**, tick **Use translations being tested**, and press **Save**. Please say how it went in the linked issue. |

From v.0.4.16 the tool warns about most of the 🟥 and 🟨 games below. The warning comes up when you select the game, and again before you copy files in the direction it is about. Games whose package name nobody has posted yet get no warning.

| Game Title                        | Compatibility       | Notes |
| --------------------------------- | ------------------- | ----- |
| A Plague Tale: Requiem            | 🟥 Not Compatible  | Files transfer correctly, but the game reports them as corrupt ([#166](https://github.com/Fr33dan/GPSaveConverter/pull/166), [#24](https://github.com/Fr33dan/GPSaveConverter/issues/24)) |
| Abiotic Factor                    | 🟥 Not Compatible  | Game Pass to a dedicated server: the Game Pass version keeps a whole world in one blob and the server keeps it as a folder of files, so the files do not correspond ([#143](https://github.com/Fr33dan/GPSaveConverter/issues/143), [#141](https://github.com/Fr33dan/GPSaveConverter/issues/141)) |
| Avowed                            | 🟥 Not Compatible  | A Steam save is one file and a Game Pass save is a container of three blobs (`MetaData`, `SaveGame`, `Screenshot`). A Steam file put in place of `SaveGame` crashes the game ([#119](https://github.com/Fr33dan/GPSaveConverter/issues/119)). A user reports bringing Steam saves to Game Pass through the Battle.net version and Xbox cloud saves |
| Call of the Wild: The Angler      | 🟦 Being tested    | Written from the file tables posted in [#92](https://github.com/Fr33dan/GPSaveConverter/issues/92) |
| Control                           | 🟩 Compatible      | The Epic version: a user reports that the translation they posted worked. The Steam version names its files another way, and a translation for those is being tested ([#82](https://github.com/Fr33dan/GPSaveConverter/issues/82)) |
| Day of the Tentacle Remastered    | 🟥 Not Compatible  | Steam to Game Pass: the copied saves show up in the game, and loading one closes it ([#11](https://github.com/Fr33dan/GPSaveConverter/issues/11)) |
| Death Stranding                   | 🟦 Being tested    | Written from the file tables posted in [#61](https://github.com/Fr33dan/GPSaveConverter/issues/61). PCGamingWiki notes that the game ties a save to the profile and version that made it, so a copied save may be refused |
| DIRT 5                            | 🟩 Compatible      | Copy `profile/items.prf`, `private.prf` and `public.prf`: a user moved their progress from Xbox to Steam that way by hand. A translation for these three files is being tested ([#108](https://github.com/Fr33dan/GPSaveConverter/issues/108)) |
| Disgaea 4 Complete+               | 🟦 Being tested    | [#150](https://github.com/Fr33dan/GPSaveConverter/issues/150) |
| DOOM Eternal                      | 🟥 Not Compatible  | Game Pass to Steam: the game finds the copied profile and save slot, and reports both as corrupt ([#120](https://github.com/Fr33dan/GPSaveConverter/issues/120)) |
| Dragon Ball Xenoverse 2           | 🟥 Not Compatible  | Transfers correctly in both directions, but the game reports the save as corrupt ([#155](https://github.com/Fr33dan/GPSaveConverter/issues/155), [#184](https://github.com/Fr33dan/GPSaveConverter/issues/184)) |
| Eiyuden Chronicle: Hundred Heroes | 🟥 Not Compatible  | The Game Pass version writes its save as plain text and the Steam version as binary files that look encrypted. A correctly mapped save was called corrupt and deleted ([#93](https://github.com/Fr33dan/GPSaveConverter/issues/93), [#97](https://github.com/Fr33dan/GPSaveConverter/issues/97)) |
| Eiyuden Chronicle: Rising         | 🟦 Being tested    | Written from the file tables posted in [#17](https://github.com/Fr33dan/GPSaveConverter/issues/17) |
| Empire of Sin                     | 🟥 Not Compatible  | The Steam version writes its save as plain text and the Game Pass version as binary data, so the files do not correspond ([#12](https://github.com/Fr33dan/GPSaveConverter/issues/12)) |
| Fallout 4                         | 🟥 Not Compatible  | The Game Pass version keeps each save as a container of parts, `ChunkData0` to `ChunkData2` and a `toc`, and the Steam version as one `.fos` file, so the files do not correspond. The same case as Starfield. Nobody has tried a transfer; from v.0.4.16 the tool warns about the game ([#260](https://github.com/Fr33dan/GPSaveConverter/issues/260)) |
| Final Fantasy VII Remake Intergrade | 🟦 Being tested  | Steam to Game Pass ([#180](https://github.com/Fr33dan/GPSaveConverter/issues/180)) |
| Final Fantasy XII: The Zodiac Age | 🟥 Not Compatible  | Game Pass to Steam: the Xbox save copied under its Steam name was called corrupt. The Xbox files are larger than the Steam saves ([#69](https://github.com/Fr33dan/GPSaveConverter/issues/69)) |
| Final Fantasy XVI                 | 🟨 With extra steps | Steam to Game Pass: the Steam version keeps each save inside a PNG picture and the Game Pass version as a block of data, so the save has to be converted first. A user reports that a save converted with [FF16Tools](https://github.com/Nenkai/FF16Tools) and then copied across loaded and played normally in the Xbox version ([#134](https://github.com/Fr33dan/GPSaveConverter/issues/134)) |
| Forza Horizon 4                   | 🟥 Not Compatible  | Profile copies files correctly, but game rejects save file |
| Forza Horizon 5                   | 🟩 Compatible      | Only the base profile works, liveries and garages can be transfered but are rejected by the game on load. From v.0.4.13, copying to Xbox can ask **Create Xbox containers?** for each livery or tune the Xbox save lacks: answer No, or try a single one first |
| Gears 5                           | 🟩 Compatible      | Two users report the translation worked, and it is built into the tool ([#124](https://github.com/Fr33dan/GPSaveConverter/issues/124)) |
| Generation Zero                   | 🟦 Being tested    | [#144](https://github.com/Fr33dan/GPSaveConverter/issues/144) |
| Halo Infinite                     | 🟨 With extra steps | Game Pass to Steam: the files pair one for one, but the Steam version loads a save only once the first 272 bytes of one of its own saves are added to the front of the file with a hex editor. A user describes the steps ([#76](https://github.com/Fr33dan/GPSaveConverter/issues/76)) |
| Hellblade: Senua's Sacrifice      | 🟦 Being tested    | The translation is the profile a user posted in [#148](https://github.com/Fr33dan/GPSaveConverter/issues/148) |
| High on Life                      | 🟩 Compatible      |       |
| Hogwarts Legacy                   | 🟩 Compatible      | Copy the `HL-…` saves together with `SaveGameList`. One user found that the save shown on the main menu did not load and another one did. The translation is built into the tool ([#147](https://github.com/Fr33dan/GPSaveConverter/issues/147), [#152](https://github.com/Fr33dan/GPSaveConverter/issues/152)) |
| Kunitsu-Gami: Path of the Goddess | 🟥 Not Compatible  | Game Pass to Steam: the files land under the right names, and the Steam version reports "Failed to load system saved data" ([#156](https://github.com/Fr33dan/GPSaveConverter/issues/156)) |
| LEGO Star Wars: The Skywalker Saga | 🟩 Compatible     | Steam to Game Pass: a user reports a 100% save carried over. The Steam version names its folders and files in capitals and the Xbox save in small letters. From v.0.4.15 the tool matches them as they are. Older versions need the Steam ones renamed to small letters first, and should not be let create containers for this game ([#52](https://github.com/Fr33dan/GPSaveConverter/issues/52), [#27](https://github.com/Fr33dan/GPSaveConverter/issues/27)) |
| Life is Strange: True Colors      | 🟩 Compatible      |       |
| Like a Dragon: Infinite Wealth    | 🟦 Being tested    | [#145](https://github.com/Fr33dan/GPSaveConverter/issues/145) |
| Lords of the Fallen (2023)        | 🟦 Being tested    | One user reports that saves copied by hand under the matching names were called corrupt ([#98](https://github.com/Fr33dan/GPSaveConverter/issues/98)) |
| Manor Lords                       | 🟦 Being tested    | Written from the file tables posted in [#87](https://github.com/Fr33dan/GPSaveConverter/issues/87) |
| Marvel's Guardians of the Galaxy  | 🟩 Compatible      |       |
| Monster Hunter Rise               | 🟥 Not Compatible  | The files land under the right names, and the game hangs on loading or treats the save as corrupt ([#34](https://github.com/Fr33dan/GPSaveConverter/issues/34)) |
| Mount & Blade II: Bannerlord      | 🟦 Being tested    | Written from the file tables posted in [#44](https://github.com/Fr33dan/GPSaveConverter/issues/44) |
| One Piece: Pirate Warriors 4      | 🟦 Being tested    | Steam to Game Pass, written from the file tables posted in [#267](https://github.com/Fr33dan/GPSaveConverter/issues/267). It replaces slots the Xbox save already has; a slot the Game Pass version has never saved in needs one save there first, because its container's second name is not understood yet |
| Ori and the Blind Forest          | 🟩 Compatible      |       |
| Persona 3 Portable                | 🟩 Compatible      | Copy each `.BIN` file together with its `.BINslot` file ([#48](https://github.com/Fr33dan/GPSaveConverter/issues/48)). A translation that covers both is being tested ([#168](https://github.com/Fr33dan/GPSaveConverter/issues/168)) |
| Persona 3 Reload                  | 🟥 Not Compatible  | Steam saves copied to Game Pass show up as empty slots ([#165](https://github.com/Fr33dan/GPSaveConverter/issues/165)) |
| Persona 4 Golden                  | 🟩 Compatible      | Copy each `.bin` file together with its `.binslot` file. A user reports that the translation they posted worked, and it is built into the tool ([#37](https://github.com/Fr33dan/GPSaveConverter/issues/37)) |
| Persona 5 Royal                   | 🟩 Compatible      |       |
| PlateUp!                          | 🟥 Not Compatible  | The Game Pass version keeps the whole save in one blob and the Steam version as a folder of many files, so the files do not correspond ([#81](https://github.com/Fr33dan/GPSaveConverter/issues/81)) |
| Resident Evil 2                   | 🟦 Being tested    | Each Game Pass container pairs by name with a Steam `.bin` file, but holds several blobs with numbers for names, and which one is the save is not known. The translation being tested tries blob `1230789541`; `2246640833` is next. Two other Capcom games refused correctly copied saves ([#263](https://github.com/Fr33dan/GPSaveConverter/issues/263), [#96](https://github.com/Fr33dan/GPSaveConverter/issues/96), [#163](https://github.com/Fr33dan/GPSaveConverter/issues/163)) |
| Resident Evil 7: Biohazard        | 🟦 Being tested    | The same layout as Resident Evil 2; the translation being tested tries blob `1230789541` first ([#270](https://github.com/Fr33dan/GPSaveConverter/issues/270)) |
| Resident Evil Village             | 🟦 Being tested    | The same layout as Resident Evil 2; the translation being tested tries blob `1230789541` first ([#262](https://github.com/Fr33dan/GPSaveConverter/issues/262)) |
| Resonance: A Plague Tale Legacy   | 🟥 Not Compatible  | The Xbox version discards a copied Steam save and starts a new one ([#182](https://github.com/Fr33dan/GPSaveConverter/issues/182)) |
| Return to Monkey Island           | 🟦 Being tested    | Written from the file tables posted in [#49](https://github.com/Fr33dan/GPSaveConverter/issues/49) |
| RoadCraft                         | 🟩 Compatible      | Game Pass to Steam: a user reports the save carried over. Copy the files in the `MainSave` container into the Steam version's `Main\save` folder; the settings in `MainConfig` stay where they are. The translation is built into the tool ([#164](https://github.com/Fr33dan/GPSaveConverter/issues/164)) |
| Starfield                         | 🟥 Not Compatible  | The Game Pass version keeps each save in many parts in one container, and the Steam version as one `.sfs` file, so the files do not correspond. A user linked [XGP-save-extractor](https://github.com/Z1ni/XGP-save-extractor), which has code for Starfield's saves; nobody here has tried it ([#64](https://github.com/Fr33dan/GPSaveConverter/issues/64)) |
| TCG Card Shop Simulator           | 🟦 Being tested    | Written from the file tables posted in [#254](https://github.com/Fr33dan/GPSaveConverter/issues/254). Each Xbox slot goes to `savedGames_ReleaseN.gd` on Steam; if the game ignores it, the `.json` of the same slot is the one to try next |
| Teenage Mutant Ninja Turtles: Shredder's Revenge | 🟥 Not Compatible  | Game Pass to Steam: the file lands in the right place, but the Steam version does not load it and starts a new game ([#183](https://github.com/Fr33dan/GPSaveConverter/issues/183)) |
| TerraTech Legion                  | 🟩 Compatible      | Reported working by the contributor of its translation ([#179](https://github.com/Fr33dan/GPSaveConverter/pull/179)) |
| The Alters                        | 🟩 Compatible      | Copy the saves but not `PlayerProfile`, which crashed the game when copied. The translation built into the tool leaves it out ([#135](https://github.com/Fr33dan/GPSaveConverter/issues/135)) |
| The Outer Worlds: Spacer's Choice Edition | 🟥 Not Compatible  | The save data is `SaveGame.dat` on Steam and Epic and `SavedState.dat` in the Microsoft Store version, and the two files do not begin the same way ([#154](https://github.com/Fr33dan/GPSaveConverter/issues/154), [#174](https://github.com/Fr33dan/GPSaveConverter/issues/174)) |
| The Riftbreakers                  | 🟩 Compatible      |       |
| Tunic                             | 🟥 Not Compatible  | The Game Pass version keeps every save slot in one blob and the Steam version keeps one file per slot, so the files do not correspond ([#6](https://github.com/Fr33dan/GPSaveConverter/issues/6)) |
| Two Point Hospital                | 🟩 Compatible      |       |
| Wo Long: Fallen Dynasty           | 🟨 With extra steps | The files map one for one, but the game calls a copied save corrupt until the start of the file is patched by hand with a hex editor. A user describes the steps, after which their progress and items were back; DLC owned on only one side causes an error ([#45](https://github.com/Fr33dan/GPSaveConverter/issues/45), [#118](https://github.com/Fr33dan/GPSaveConverter/issues/118)) |