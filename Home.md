GPSaveConverter copies save files between the Xbox app or PC Game Pass version of a game and its Steam, Epic or GOG version, in either direction.

**[Download the latest version](https://github.com/Fr33dan/GPSaveConverter/releases/latest).** It is one file, `GPSaveConverter.exe`, for Windows 10 and 11. There is nothing to install.

![The main window, with Two Point Hospital selected](https://user-images.githubusercontent.com/4670572/159533555-dbc49599-7620-4774-bd78-501e997ac22c.png)

# What it does, and what it does not

The Xbox app does not keep a save as ordinary files. It keeps it in *containers*, in files with made-up names that only an index makes sense of. This tool reads that index, shows the save files of both versions side by side, and copies them across under the names each side expects.

- **It moves and renames files. It does not change what is in them.** Some games store a save differently on each store, and then a save that was copied correctly still does not load. [[Game Compatibility]] lists the games that have been tried.
- **Each game needs a file translation,** a rule that says which Xbox file is which ordinary file. The tool comes with translations for about twenty games, and fetches new ones when it starts if you allow it internet access. For any other game, one has to be written. See [If your game has no translation](#if-your-game-has-no-translation).
- **It works between the PC versions of a game.** The Xbox save has to be on this PC, which it is once the Xbox app version has run here. A save from a PlayStation or a Switch is in another format, and the tool cannot convert it.

# Moving a save

Before you start:

- Run each version of the game once on this PC and let it save. That creates the folders the tool looks for.
- Close the game, and its launcher if it has one.

Then:

1. Start `GPSaveConverter.exe`. The first time, it asks whether it may look up save folders on pcgamingwiki.com.
2. Select the game under **Potential Xbox Packages**. If there is more than one **Xbox Profile**, pick yours.
3. Look at the **Non-Xbox Save Files** list, the lower one. If the tool knows where the other version saves, the list fills in. If there is a choice under **Non-Xbox Profile**, pick your account there. If the list stays empty, click **Select non-Xbox Location** and pick the folder the other version saves to.
4. Click a file in either list. Its partner in the other list is highlighted. If no file you click finds a partner, the game has no file translation yet.
5. Copy with the arrow buttons between the two lists. The table below says which is which.
6. Start the game you copied to and check the save.

| Button | What it copies |
| ------ | -------------- |
| Single **˄** | The files selected in the lower list, to Xbox |
| Double **˄** | Every file in the lower list, to Xbox |
| Single **˅** | The Xbox files selected in the upper list, to the other version |
| Double **˅** | Every Xbox file, to the other version |

From v.0.4.12 the tool backs up what a transfer is about to change. If the result is not what you wanted, **File ▸ Backups** puts it back. See [[Backups]].

# Copying into a save slot the Xbox version has never used

On the Xbox side a file has to go into a container. From v.0.4.13, when the Xbox save has no container for a file, the tool asks **Create Xbox containers?** and lists the ones it would make.

- **No** copies only the files that already have a place.
- **Yes** creates the containers. The Xbox app uploads them the next time the game runs, and after that this tool cannot take them out of the cloud. Deleting that save in the game does.

So far it has worked with two games, DOOM Eternal and Banishers: Ghosts of New Eden. If it is new for your game, create one container first and see whether the game accepts it. Please [say how it went](https://github.com/Fr33dan/GPSaveConverter/issues), so that it can be noted on the [[Game Compatibility]] page.

Versions up to v.0.4.12 refuse such a file. With those, the Xbox version has to save in that slot first.

# If your game has no translation

You can tell at step 4 above: no file you click finds a partner on the other side.

- **Let the tool work one out.** From v.0.4.17, **File ▸ Suggest a Translation** looks for one in the names of the files on both sides, and shows which files it would pair before it adds anything.
- **Write one.** From v.0.4.17, **Edit...** in **View ▸ Show File Translations** takes one in plain words, such as `SaveSlot{number}` on Xbox and `saveFile{number}.sav` on your PC, and lists the files it pairs as you type. [[File Translations]] explains it, and the patterns underneath, with two worked examples. There is also a [video](https://youtu.be/EdCjEr4-jfc).
- **Ask for one.** From v.0.4.17, **File ▸ Request a Translation** opens a request on GitHub with everything filled in. With an older version, select the game, choose **File ▸ Copy Save File Table(s)**, and paste the result into a [new issue](https://github.com/Fr33dan/GPSaveConverter/issues/new). That table holds what is needed to write a translation: the game's package name, the files on both sides, and the save folder. Look through the [existing issues](https://github.com/Fr33dan/GPSaveConverter/issues) first, in case someone has asked for your game already.

A translation that was asked for is offered for testing first, because nobody maintaining this tool owns most of these games. If you are asked to try one:

1. Use v.0.4.13 or later.
2. Choose **File ▸ Preferences**, tick **Use translations being tested**, and press **Save**. **Allow Internet Game Info Sources** has to be ticked as well.
3. Select the game. The status line at the bottom says that a translation being tested is in use.

Once the person who asked says that the game accepts the save, the translation goes into the tool for everyone.

# When something goes wrong

| What you see | What to do |
| ------------ | ---------- |
| The game is not in the list | Its Xbox save has to be on this PC. Start the Xbox version once and let it save. |
| Nothing to pick under **Non-Xbox Profile**, or a transfer asks you to select a profile | The other version has not saved on this PC yet. Start it once and let it save, or pick its save folder with **Select non-Xbox Location**. |
| No file you click finds a partner on the other side | The game needs a file translation. See [If your game has no translation](#if-your-game-has-no-translation). |
| The game says the copied save is corrupt, or ignores it | If the files went to the right place, the two versions store their saves differently, and no translation can change that. See [[Game Compatibility]]. **File ▸ Backups** puts your old save back. |
| A window titled **Something went wrong** | Press **Copy Details** and paste the text into a [new issue](https://github.com/Fr33dan/GPSaveConverter/issues/new). |

When you open an issue, say which version of the tool you use and paste the output of **File ▸ Copy Save File Table(s)**. With those two, most questions can be answered in the first reply.

# The pages of this wiki

| Page | What is in it |
| ---- | ------------- |
| [[File Translations]] | How a file translation works, and how to write one |
| [[Game Compatibility]] | The games that have been tried, and why a save that was copied correctly can still fail to load |
| [[Backups]] | What the tool backs up before a transfer, and how to put it back |
| [[Xbox Save Format]] | How the Xbox app keeps a save on disk, for the curious |
