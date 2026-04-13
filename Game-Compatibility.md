## Save files transferred but the game doesn't recognise them

This tool is fundamentally a file renaming and moving tool — it handles the Xbox packaging layer, but it cannot change the content of the save files themselves.

Some games ship slightly different versions across storefronts. The Xbox/Game Pass build and the Steam/GOG build may not be identical despite appearing the same. In these cases the save file format itself can differ between versions, and even a correctly transferred save will not load — this is a limitation of the game, not this tool.

Common symptoms:
- The game launches and loads but shows a blank or corrupt save slot
- The game crashes when trying to load the transferred save
- Progress loads but certain data is missing or reset (e.g. settings, DLC content, achievements)

There is no general fix for this. The save formats are controlled entirely by the game developer. If you've confirmed that your files were transferred correctly (i.e. they are in the right location with the right names), then the issue is save format incompatibility between the two versions of the game.

This is a list of games that have been tested. If it is not on this list it may need [file translations](https://github.com/Fr33dan/GPSaveConverter/wiki/File-Translations) created for that game to be tested.

| Game Title                        | Compatibility       | Notes |
| --------------------------------- | ------------------- | ----- |
| Forza Horizon 4                   | 🟥 Not Compatible  | Profile copies files correctly, but game rejects save file |
| Forza Horizon 5                   | 🟩 Compatible      | Only the base profile works, liveries and garages can be transfered but are rejected by the game on load |
| High on Life                      | 🟩 Compatible      |       |
| Life is Strange: True Colors      | 🟩 Compatible      |       |
| Marvel's Guardians of the Galaxy  | 🟩 Compatible      |       |
| Ori and the Blind Forest          | 🟩 Compatible      |       |
| Persona 5 Royal                   | 🟩 Compatible      |       |
| The Riftbreakers                  | 🟩 Compatible      |       |
| Two Point Hospital                | 🟩 Compatible      |       |