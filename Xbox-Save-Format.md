How the Xbox app and PC Game Pass keep a game's save on disk, as far as this project has worked it out.

None of this comes from Microsoft. The layout was read out of real saves, and the meaning of the fields was found by recording what the Xbox app writes while a game runs. One game was recorded, DOOM Eternal, on 10 October 2026. Where something is a guess, it says so.

# Where a save is

```
%LOCALAPPDATA%\Packages\<package>\SystemAppData\wgs\
    <profile folder>\
        containers.index
        <container folder>\
            container.<N>
            <blob file>
            <blob file>
        <container folder>\
            ...
    t\
```

- **Profile folder.** Named `<Xbox user ID>_<game ID>`: 16 hex digits, an underscore, 32 hex digits. The second part is the same for everyone who plays the game.
- **Container folder.** Named with 32 hex digits, an ID from the index. One per container.
- **Blob file.** Also named with 32 hex digits, and no extension. The file's content is the save data, exactly as the game wrote it.
- **`t`.** A working folder. While the index is being rewritten, a file named after the profile folder appears here for a moment.

The Xbox app can leave more than one profile folder for the same user. Only one of them holds containers. The others hold an index that lists nothing ([#29](https://github.com/Fr33dan/GPSaveConverter/issues/29), [#114](https://github.com/Fr33dan/GPSaveConverter/issues/114)).

# Who writes these files

Not the game. A game saves through the Xbox save API, and the Xbox services on the PC write the files. The same services upload the save to the cloud.

That matters for anyone who edits a save. `containers.index` is not only a list of containers. It is also the services' record of what has been uploaded. They read it when the game starts and when it closes, and act on what it says. A tool has to write what the services would have written themselves.

# containers.index

Numbers are little-endian. A *text* is a 4-byte count of characters followed by that many UTF-16 characters, with nothing after them. A *time* is a Windows FILETIME: 8 bytes, 100-nanosecond steps since 1601, in UTC.

## Header

| Size | Field | Notes |
|---|---|---|
| 4 | Format number | 14 in every save seen. |
| 4 | Number of containers | |
| 4 | Unknown | 0 in every save seen. |
| text | Package | The package name, `!`, and an app ID, as in `BethesdaSoftworks.DOOMEternal-PC_3275kfvn8vcwc!Game`. One save had no `!` part ([#113](https://github.com/Fr33dan/GPSaveConverter/issues/113)). |
| time | Last change | When something in the save last changed on this PC. An upload does not change it. |
| 4 | **Sync state of the save** | See [Sync states](#sync-states). |
| text | An ID | A GUID written as text, in most saves. What it identifies is not known. At least one save had something else here ([#21](https://github.com/Fr33dan/GPSaveConverter/issues/21)). |
| 8 | Constant | `0x10000000` in every save seen. That is 256 MB, so it is probably the room a game is given. |

## One entry per container

The entries follow the header, in order of the first name, compared character by character. Capital letters come before small ones: `SystemSave` is listed before `save.001`. Every file table posted in an issue is in that order, and a container the game adds goes in at its place, not at the end.

| Size | Field | Notes |
|---|---|---|
| text | Name 1 | The name the game gave the container. |
| text | Name 2 | The same as name 1 in most games, empty in some. |
| text | **Cloud tag** | What the cloud calls its copy of the container, for example `"0x8DF26F0B0826728"`, quotes included. Empty for a container that has never been uploaded. |
| 1 | Container file number | The `N` in `container.N`. |
| 4 | **Sync state of the container** | See [Sync states](#sync-states). |
| 16 | Folder ID | A GUID, stored as Windows stores one. Written as text without the dashes, it is the name of the container's folder. |
| time | Last change | When the game last wrote the container. |
| 8 | Unknown | 0 in every save seen. |
| 8 | Size | The total size of the container's blobs in bytes. `container.N` is not counted. |

The cloud tag has the form of an Azure Storage ETag. The hex number in it is a time: 100-nanosecond steps since the year 1, which comes out as the moment of the upload.

# container.N

One per container. It lists the container's blobs.

| Size | Field | Notes |
|---|---|---|
| 4 | Constant | 4 in every save seen. |
| 4 | Number of blobs | |

Then, for each blob, 160 bytes:

| Size | Field | Notes |
|---|---|---|
| 128 | Name | UTF-16, filled up with zero bytes. |
| 16 | **Cloud copy** | A GUID: the ID of the version of the blob that the cloud has. All zeros if the blob has never been uploaded. |
| 16 | **Local copy** | A GUID: the name of the blob's file in the container folder. |

`N` is a counter, not a version of the format. Each time the container is written, a new file with the next number is made and the old one is deleted.

# Sync states

The save as a whole, in the index header:

| Value | Meaning |
|---|---|
| 2 | Modified: something in the save has not been uploaded. |
| 3 | Synced: the save is the same as the copy in the cloud. |

Each container, in its entry:

| Value | Meaning |
|---|---|
| 1 | Synced. |
| 2 | Modified: the cloud has the container, and it has changed on this PC since. |
| 3 | Deleted: removed on this PC, and the cloud still has it. |
| 5 | Created: made on this PC, and the cloud has never seen it. |

The names are the ones [libNOM.io](https://github.com/zencq/libNOM.io) uses. Each value was then seen in the change it is named for. What 0 and 4 mean, and 0 and 1 for the save, is not known.

# What happens over time

Recorded from DOOM Eternal. Each row is what the Xbox services wrote.

| Event | Container file | Container state | Cloud tag | Blobs | Save state |
|---|---|---|---|---|---|
| The game makes a new container | `container.1` | 5 | empty | Cloud copy zero, local copy new | 2 |
| The game saves into it again | `container.2`, then `.3` | 5 | empty | A changed blob gets a new local copy, and the old file is deleted | 2 |
| The game changes a synced container | Next number | 2 | Kept | Cloud copy kept, local copy new. The old file is deleted | 2 |
| The game closes, and the container is uploaded | Next number | 1 | New | Cloud copy set to the local copy | 3 once every container is done |
| The game deletes a container | Files deleted | 3, with size 0 | Kept | None left | 2 |
| The next sync after that | Entry removed from the index | | | The empty folder is left behind | 3 |

Two more things from the recording:

- The index is rewritten each time the game starts, before the game has saved anything.
- Uploads happened when the game and its launcher had closed, not while the game was running.

# What GPSaveConverter does with this

- **Reading.** Everything above.
- **A container it does not touch.** Written back to the index exactly as it was read.
- **Creating a container.** Versions up to v.0.4.12 cannot. From v.0.4.13 the tool asks first, and then writes one as in the first row of the table: `container.1`, state 5, no cloud tag, blobs with no cloud copy, entered at its place in the order of names, and the save marked 2. A container made this way was loaded by DOOM Eternal and uploaded by the Xbox app when the game closed. A player also reports Banishers: Ghosts of New Eden accepting saves copied into containers the tool made, without saying whether they were uploaded ([#359](https://github.com/Fr33dan/GPSaveConverter/issues/359)).
- **Adding a blob to a container that exists.** The blob is added with no cloud copy. The container's state is left as it was.
- **Replacing a blob.** The blob's file is overwritten in place, and the states are left as they were. The game finds the new content. Because the container still says it is synced, the Xbox app has no reason to upload it yet. That is on purpose: a save that was only just copied in has not been loaded by the game, and one that turns out not to work should not go to the cloud. Once the game loads it and saves, the container is marked and uploaded in the usual way.
- **Deleting.** The tool never deletes a container or a blob. Restoring a backup from **File ▸ Backups** puts the whole profile folder back as it was.

# What is not known

- The two unknown fields, and what the ID in the header identifies.
- Sync states 0 and 4.
- A container the index lists that has no folder on the PC. Forza Horizon 5 saves have them, with container file number 0 ([#19](https://github.com/Fr33dan/GPSaveConverter/issues/19), [#50](https://github.com/Fr33dan/GPSaveConverter/issues/50)). They are probably containers the cloud has that were never downloaded. Their state was not recorded.
- What the Xbox services do with an entry that is marked wrongly, for example a new container marked as synced.
- Whether any of this differs between games. The files are written by the Xbox services, which are the same for every game, so it should not. Only one game was recorded.

# Where this comes from

- The layout was worked out for this tool from real saves. The code is in [GPSaveConverter/Xbox](https://github.com/Fr33dan/GPSaveConverter/tree/master/GPSaveConverter/Xbox).
- The names of the sync states, and the idea that these fields are sync states at all, come from [libNOM.io](https://github.com/zencq/libNOM.io), which reads and writes this format for No Man's Sky.
- The values and the order of events come from a recording: a script kept a copy of `containers.index` and of each `container.N` every time one changed, while the game made a save slot, saved into it, was closed, and later deleted the slot.

If you have seen something that does not fit, or can fill one of the gaps, please open an issue.
