Save files within the Xbox ecosystem have a different organizational structure than non-Xbox games. Each game has its own way of organization within the structure provided. In order to import or export save files a translation between the ecosystem's structure and a normal file system must be provided.

A game may have any number of file translations associated with it and some files may not have a translation available.

From v.0.4.17, most translations can be made without knowing regular expressions (Regex): see **Without patterns** below. Earlier versions, and some games, need the patterns described in the rest of this page.

# Without patterns (v.0.4.17 and later)

Select the game and your Xbox profile first, so that both file lists are filled in. Then:

- **File ▸ Suggest a Translation** works one out from the names of the files on both sides, when they match up. It knows four kinds: the same name everywhere, one container holding a blob for each file, a container for each file, and a folder for each container. It shows which files it would pair before it adds anything.
- **Edit...**, under the list in **View ▸ Show File Translations**, shows a translation in plain words. A double-click on a translation does the same. To start a new one, click **+** and then **Edit...**. Write each name as it is, and put a placeholder where it changes from file to file:

  | Placeholder | Stands for |
  | --- | --- |
  | `{number}` | a number, such as a slot number |
  | `{name}` | any name, without folders |
  | `{profile}` | your Xbox profile's ID |

  A placeholder used on both sides carries its value across. As you type, the window lists the files the translation pairs, and the ones it would create on the other side. A translation from the game library may show placeholders of its own, such as `{FileSlot}`. They work as they always did.
- **File ▸ Request a Translation** opens a request on GitHub with the game and both file lists filled in, for when neither of the above finds one.

Example 2 below, written this way, is four names:

| Field | Name |
| --- | --- |
| Container name | `SaveGame` |
| Second container name | (empty) |
| Blob name | `SaveSlot{name}` |
| File name | `saveFile{name}.sav` |

`{name}` takes `0`, `1` and `0_bkup1` alike, so the backup slots are covered too, and the settings files are left alone.

To write a translation for a save that is not on your PC, such as one someone sent you, open it with **File ▸ Open Xbox Save Folder**.

# Xbox Structure overview

Xbox save files are stored in collections of files called containers. Each container has 2 names, both of which are displayed and used for file translation. Many games use a single container (Ori and the Blind Forest), other games use a seperate container per saved file (Marvel's Guardians of the Galaxy), and others use a more complex structure with multiple containers each containing related ingame save information (Forza Horizon 5). _**Versions up to v.0.4.12 cannot create a container: to import a file into the Xbox ecosystem with them, the container it belongs in must already exist. From v.0.4.13 the tool asks whether to create it. For that, the container names in the translation have to spell out one name, as in the examples below.**_

A translation that someone asked for can be tried before it is part of the tool: see "If your game has no translation" on the [[Home]] page.

How containers are stored on disk is described on the [[Xbox Save Format]] page.

Each file within these containers is referred to as a blob. Each blob has it's own unique name within a container.

# File Translation format

Each file translation consists of 5 parts. The Non-Xbox file name, Xbox Blob ID, Container Name 1, and Container Name 2 are all regex substitutions. These substitutions also serve as Regex patterns by substituting the group target with the group pattern. The fifth part is a collection of named regex groups that are used for resolving the substitutions.

## Named Regex groups

A named regex group is a section of a regex pattern that can be used by this name in a substitution. They take the following format: `(?<GroupName>GroupPattern)`. These groups are used to move information from one file structure to another.

## Substitution's as patterns

Each regex substitution will also be used as a pattern by replacing the group targets with the group patterns. These are used to match each source file to a translation, and then within the translation to populate the data for the target file.

Which substitution is used will depend on the direction of the file transfer. If a file in the non-Xbox saves is to be moved, then Non-Xbox file name will be converted into a pattern. If this pattern matches the save file selected then the same pattern will be used as the input for a regex replace with the Xbox Blob and Container names as the replacements.

If a file is to go from the Xbox save files to the non-Xbox files then the Container and Blob name are converted and used as a pattern.

# Examples

## Example 1 (Marvel's Guardians of the Galaxy)

### Xbox Save Files
| Container Name 1 | Container Name 2 | Blob Name |
| ---------------- | ---------------- | --------- |
| game_profile.bin | game_profile.bin | game_profile.bin |
| gotgsavegame0000.dat | gotgsavegame0000.dat | gotgsavegame0000.dat |
| gotgsavegame0001.dat | gotgsavegame0001.dat | gotgsavegame0001.dat |
| gotgsavegame0002.dat | gotgsavegame0002.dat | gotgsavegame0002.dat |

### Non-Xbox Save Files
| File Path |
| --------- |
| game_profile.bin |
| gotgsavegame0000.dat |
| gotgsavegame0001.dat |
| gotgsavegame0002.dat |

This could use the default translation, but lets create a more customized translation for the .dat files.

The only thing that varies between these files is the number at the end of the file. We will need to use this information on both types of file structures so we need to create a named regex group for it. I'll call this group `FileNumber` so and have it match any number of numeric digits. Thus it will look like this `(?<FileNumber>[0-9]+)`

Now I can construct my Regex substitutions/patterns with this group. `gotgsavegame${FileNumber}.dat` will translate to `gotgsavegame(?<FileNumber>[0-9]+).dat` as a pattern, which matches all the dat files. Since the container, blob and file name are all the same this pattern can be used in all 4 places and we are done.

| Option              | Value                         |
| ------------------  | ----------------------------- |
| Non-Xbox File Name  | gotgsavegame${FileNumber}.dat |
| Xbox Blob ID        | gotgsavegame${FileNumber}.dat |
| Container Name 1    | gotgsavegame${FileNumber}.dat |
| Container Name 2    | gotgsavegame${FileNumber}.dat |
| Named Regex Group 0 | `(?<FileNumber>[0-9]+)`       |

## Example 2 (Ori and the Blind Forest)

### Xbox Save Files
| Container Name 1 | Container Name 2 | Blob Name |
| ---------------- | ---------------- | --------- |
| Save Game |  | SaveSlot0 |
| Save Game |  | SaveSlot0_bkup0 |
| Save Game |  | SaveSlot0_bkup1 |
| Save Game |  | SaveSlot0_bkup2 |
| Save Game |  | SaveSlot0_bkup3 |
| Save Game |  | SaveSlot0_bkup4 |
| Save Game |  | SaveSlot1 |

### Non-Xbox Save Files
| File Path |
| --------- |
| ControlerButtonsRemaps.txt |
| KeyRebindings.txt |
| saveFile0.sav |
| saveFile0_bkup0.sav |
| saveFile0_bkup1.sav |
| saveFile0_bkup2.sav |
| saveFile0_bkup3.sav |
| saveFile0_bkup4.sav |
| saveFile1.sav |
| settings.bin |

One thing to note here, one is that some files do not have an equivelent in the Xbox save files. This is often the case for settings files because Xbox has a different storage mechanism for settings. I believe the idea is that settings will vary from machine to machine, where the save files will be sycronized no matter where you are playing.

With this in mind we only need to translate the .sav files. With these the only variablity between the files is the section just before the extension. We need to create a named regex group for this section. I'll call it `FileSlot`. It is slightly more complex a pattern than the previous example, needing to include the "_bkupX" if it is there. The final pattern devised is `(?<FileSlot>[0-9](_bkup[0-9]|))`.

We will need slightly different patterns/substitutions since the Xbox blob name is slightly different than the non-Xbox path. The container name is always the same, so the pattern for them contains no groups.

| Option              | Value                             |
| ------------------  | --------------------------------- |
| Non-Xbox File Name  | saveFile${FileSlot}.sav           |
| Xbox Blob ID        | SaveSlot${FileSlot}               |
| Container Name 1    | SaveGame                          |
| Container Name 2    |                                   |
| Named Regex Group 0 | `(?<FileSlot>[0-9](_bkup[0-9]\|))`  |

## Extra substitution tokens for file translations

In addition, two built-in tokens are available that don't require a named group:

| Token | Description |
|---|---|
| `${XboxProfileID}` | Your Xbox profile ID in the hex format Xbox uses internally |
| `${XboxProfileID_Int}` | Your Xbox profile ID converted to a plain decimal number |

These are only needed for games that embed the user's Xbox ID directly in the save filename or container name, which is uncommon.

