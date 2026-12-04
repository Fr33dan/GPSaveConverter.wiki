From v.0.4.12 the tool keeps a copy of whatever a transfer is about to change, and can put it back. There is nothing to set up. With an older version, back up both save folders by hand before a transfer.

# What is backed up

| When you copy | What is kept |
| ------------- | ------------ |
| To Xbox | The whole Xbox save of that game and profile, before the first file is written. |
| From Xbox | Each non-Xbox file, just before it is replaced. For a file that does not exist yet, the tool notes that it was not there. |

The two sides are treated differently on purpose. The files of an Xbox save refer to each other, so they only make sense as a set. The non-Xbox folder is one you picked, and it may hold other things, so only the files a transfer touches are kept.

# Putting a backup back

1. Close the game.
2. Select the game in the tool.
3. Choose **File ▸ Backups**.
4. Select a backup. Each line shows when it was made, whether it holds the Xbox save or non-Xbox files, what the tool was about to do, and its size.
5. Press **Restore** and confirm.

What a restore does:

- **An Xbox save** is put back exactly as it was. Anything added to the Xbox save folder since the backup is removed.
- **Non-Xbox files** that the transfer replaced are put back, and files the transfer created are removed. Every other file in the folder is left alone.
- **A restore can be undone.** What it replaces is backed up first and appears as the newest line in the list.

After restoring an Xbox save, the Xbox app may still bring back a newer save from the cloud, if the game has synced one since the backup was made. If you can, restore before you start the game again.

# Settings

**File ▸ Preferences** has two:

- **Back up saves before a transfer.** On unless you turn it off. With it off, a transfer cannot be undone.
- **Backups to keep per game.** 10 unless you change it. When a transfer makes one more than that, the oldest backup of that game is deleted.

# Where backups are kept

`%LOCALAPPDATA%\GPSaveConverter\Backups\`, in one folder per game and one folder per backup inside it.

A backup holds the copied files in their original layout, in a folder called `files`, and a `backup.json` that describes them. **Open Folder** in the Backups window opens the selected one, and **Delete** removes it.

A backup of an Xbox save is a full copy of that game's save. For a game with very large saves, each one takes that much disk space. The size is shown in the list.

# If a backup cannot be made

- **Copying to Xbox:** the tool tells you why and asks whether to copy anyway. The answer it suggests is No.
- **Copying from Xbox:** the file is left as it is, and the tool tells you which file and why.

Two things that cause it are a full disk, and a game that is still running and has a file open.
