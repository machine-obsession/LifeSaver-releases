# LifeSaver user guide

[中文](USER_GUIDE.md) · **English** · [日本語](USER_GUIDE.ja.md)

> This English guide is an AI-assisted translation of the Chinese original. Where the two differ, the Chinese version is the reference.

Applies to version 0.4.0-beta.

This guide follows the order in which you'd use LifeSaver for the first time. Each section starts with the most common way to do something and what happens when you do; the finer points sit in a "**Details**" block at the end of the section, which stays folded until you click it. Most people never need to open them.

**Contents**

- [What it is](#what-it-is)
- [A few terms first](#a-few-terms-first)
- [Get started in 5 minutes](#get-started-in-5-minutes)
- [Everyday use](#everyday-use): [backing up](#backing-up), [the global hotkey](#backing-up-from-inside-a-game-the-global-hotkey), [restoring](#restoring), [Manage branches](#manage-branches-the-save-tree), [auto-trim](#auto-trim-when-snapshots-pile-up), [folders](#folders-hiding-and-the-recycle-bin)
- [Moving to another machine, and using two machines](#moving-to-another-machine-and-using-two-machines): [exporting and importing packages](#exporting-and-importing-packages), [a new machine, or a reinstalled Windows](#a-new-machine-or-a-reinstalled-windows), [two machines sharing one library](#two-machines-sharing-one-library)
- [Extra safety](#extra-safety): [automatic export](#automatic-export-copy-the-whole-library-somewhere-else-on-a-schedule), [extracting saves](#extracting-saves-as-ordinary-files), [moving the library](#moving-the-library-move-elsewhere), [library maintenance](#library-maintenance)
- [Advanced](#advanced): [custom backup rules](#custom-backup-rules), [interface language](#interface-language), [updates](#updates), [advanced settings](#advanced-settings-edit-the-config-file-by-hand)
- [When something goes wrong](#when-something-goes-wrong): [known issues](#known-issues), [FAQ](#faq), [diagnostics and feedback](#diagnostics-and-feedback-getting-material-to-the-author)
- [Privacy, feedback and license](#privacy-feedback-and-license): [privacy](#privacy-and-data-safety), [feedback](#feedback), [license](#license)

---

## What it is

LifeSaver is a free tool for Windows that backs up your game saves:

- **Launch a game from LifeSaver, and it backs up your saves once when you quit.**
- **If a save gets overwritten or you've played yourself into a corner**, pick an earlier backup and restore it. Before restoring, LifeSaver backs up the saves that are on disk right now, so a wrong click can be undone.
- **Lots of games, installed all over the place**: scan a whole games drive or import your Steam library in one go. LifeSaver recognizes the game engine by itself (RPG Maker 2000 to MZ, Ren'Py, Wolf RPG, KiriKiri, Unity, Unreal, GameMaker, Godot, HSP).
- **A new machine, or a reinstalled Windows**: export the whole library as one file (optionally encrypted), import it on the new machine, and every save goes back to the right place for that machine's paths. A desktop and a laptop can also pass packages back and forth and share one set of saves.

It pays special attention to games that public save databases often don't cover: visual novels, RPG Maker games and indie games. Big Steam titles work too.

---

## A few terms first

The rest of this guide uses these terms:

- **Library**: the folder where LifeSaver keeps all your backups (and a cache of game icons). By default it is `%LocalAppData%\LifeSaver\Repo`.
- **Snapshot**: every time LifeSaver backs up, it records the saves exactly as they were at that moment. That record is a snapshot. If the saves haven't changed, no new snapshot is added.
- **Save tree**: all the snapshots of one game are linked into a tree, which you look at in the "**Manage branches**" window (select the game, then click "Manage branches" in the details panel on the right of the main window). Normal play gives you one line that keeps growing downward. If you restore an older snapshot and keep playing, a new line (a branch) forks off from there, and both the old and the new line are kept.
- **Active snapshot (⭐)**: the snapshot the library treats as the latest one. With a single machine, that is normally the snapshot you last backed up or restored to (if you delete it, the mark moves to its parent snapshot, the one it hangs from in the tree).
- **This machine's current snapshot**: the snapshot that the saves on this machine's disk came from; the next backup is attached after it. With a single machine it is the same snapshot as the active snapshot and you can ignore it. The two only differ when two machines share one library (see "Two machines sharing one library").
- **Pre-restore backup**: before every restore, LifeSaver first makes sure the saves that are on disk right now are fully stored in a snapshot (normally it backs up once, and that new snapshot is labeled "Pre-restore backup"; if the saves on disk are identical to this machine's current snapshot, it simply uses that snapshot). If the restore turns out to be a mistake, you can go back to it.

**An example.** On Monday you finish chapter 3, and LifeSaver backs up when you quit (snapshot A). On Wednesday you finish chapter 5 and it backs up again (snapshot B). The save tree is A → B, and the ⭐ is on B.

On Thursday you want to replay chapter 4, so you restore A in Manage branches: the saves on disk go back to how they were right after chapter 3. Before restoring, LifeSaver makes sure the current saves are already in the library. Here they are identical to B, so it simply uses B and doesn't back up again. Keep playing and back up again, and a new line forks off from A: both A → B and A → C are kept, and you can go back to either.

---

## Get started in 5 minutes

### Step 1: Install

Download `LifeSaverApp-win-Setup.exe` from the [Releases page](https://github.com/machine-obsession/LifeSaver-releases/releases) and double-click it. It installs to `%LocalAppData%\LifeSaverApp\` and doesn't need administrator rights; later versions are installed automatically (see "Updates").

> ⚠️ **When you double-click the installer, Windows may show a SmartScreen warning**, "Windows protected your PC". The reason is that LifeSaver doesn't have a code-signing certificate yet. Click "**More info**" → "**Run anyway**".

> ⚠️ **While Windows 11's "Smart App Control" is on, LifeSaver can't be installed, can't be opened, and can't be uninstalled**, and there is no way to allow just this one app. To use LifeSaver you have to turn it off first: "Windows Security" → "App & browser control" → "Smart App Control settings" → choose "Off", and then install. If you already ran the installer once with it on (leaving a half-finished install), run the installer again and, when it says LifeSaver is already installed, choose the **repair** option. Please read the details below before turning it off.

<details>
<summary>Details: what Smart App Control shows, and what turning it off means</summary>

- With Smart App Control on, the installer reports that an application control policy blocked a file and that the installation only partly succeeded, and a notification in the lower right says part of the app was blocked. After that, opening LifeSaver, or uninstalling it from "Settings → Apps", brings up a message saying Smart App Control blocked an app that may be unsafe.
- The cause is again the missing code signature: Smart App Control only lets through apps that Microsoft's cloud service considers safe and apps that are signed. There is no "Run anyway" to click, and you can't allow one particular app.
- To use LifeSaver, the only way is to turn it off: "Windows Security" → "App & browser control" → "Smart App Control settings" → choose "Off". Then run the installer once more and, when it says LifeSaver is already installed, choose the **repair** option. After that it opens normally.
- If you no longer want it and need to remove the half-finished install, you also have to turn Smart App Control off first, and then uninstall from "Settings → Apps".
- Before you turn it off, be aware that this is a setting for the whole computer: once it is off, Windows no longer blocks this kind of app for you. On Windows 11 with the April 2026 update or later, you can turn it back on from the same page; on earlier versions, once it is off you have to reinstall Windows to turn it on again.

</details>

**The first time you open LifeSaver, it shows "Before you start"** (once only), listing 7 things worth knowing: this is a test version; don't treat LifeSaver as the only backup of your saves; where your data is kept and whether uninstalling deletes it; it updates automatically by default; logs contain game names and paths; where the user guide is; and using it means you accept the license (the English and Japanese interfaces add one more: the interface is an AI-translated first draft). Click "Got it" (Enter or Esc also work) to close it.

<details>
<summary>Details: the 7 points in "Before you start", and when it appears</summary>

- This is a test version (beta) and may still have problems nobody has found yet;
- Don't treat LifeSaver as the only backup of your saves. "Automatic export" under "Backup & migration" in Settings can export the whole library to another drive on a schedule (see "Automatic export");
- Your data lives in two places: the **library** (by default `%LocalAppData%\LifeSaver\Repo`) and the **settings for this machine** (`%LocalAppData%\LifeSaver\`, where `config.json` is). The dialog shows the actual paths on your machine.
  **Uninstalling LifeSaver does not delete them** (with one exception: a library placed inside the install folder `%LocalAppData%\LifeSaverApp\` is deleted along with it. Settings doesn't allow putting it there; see step 2);
- By default LifeSaver checks for updates and installs them automatically: a new version is downloaded in the background and installed the next time LifeSaver starts; a notice appears at the top of the main window, and to install it right away, click "Restart and update now" in the notice. To be asked before anything is installed, or to turn the automatic check off, change "Updates" under "About LifeSaver" in Settings (see "Updates");
- Logs (in the library's `Logs` folder) record game names and full paths, and the paths may contain your Windows user name; a diagnostic bundle also includes the full logs. If that matters to you, don't post them publicly (see "Diagnostics and feedback");
- The user guide is online: click "Open user guide" in the dialog (the dialog stays open). Later you can also open it with "User guide" under "About LifeSaver" in Settings;
- Using LifeSaver means you accept its license: free for personal and non-profit use; for-profit use needs a separate commercial license; no reselling, charging for it or wrapping it for distribution. The full text is under "LifeSaver license" in "About LifeSaver" in Settings (see "License").

In the English and Japanese interfaces, "Before you start" has one more point: the interface is a first draft translated from the Chinese original with AI.

It doesn't appear on a start with Windows where LifeSaver goes quietly to the tray; it waits until you open the window from the tray.
It also waits if the config file couldn't be read this time, or the library couldn't be reached this time (for example the drive holding the library isn't connected and the default library is being used temporarily); it appears on the next normal start.

</details>

### Step 2: Where the library lives

On first start, LifeSaver creates the library for you (by default at `%LocalAppData%\LifeSaver\Repo`). **The default location is fine.** The library grows as you back up (how fast depends on how big your games' saves are).

- **To put it on a drive with more space**: Settings → "Library" → "**Move elsewhere…**", and pick an empty folder. LifeSaver moves the whole library there and checks every file, so not a single backup is lost (see "Moving the library"). Don't copy the library folder by hand.
- **Four kinds of places can't hold the library**: a cloud sync folder (such as OneDrive or Baidu Netdisk), a network location (a NAS, a shared folder, a mapped network drive), LifeSaver's install folder, and an external drive (a USB flash drive, an external hard drive, an SD card). The ones LifeSaver can recognize are refused on the spot. Cloud clients that don't register their sync folder with Windows, such as Baidu Netdisk and Aliyun Drive, and Thunderbolt / eSATA enclosures can't be recognized and so can't be blocked; please keep the library out of them yourself. An ordinary folder on an internal drive of this machine is what you want.
- **To also keep a copy on a cloud drive, a USB drive or a NAS**: use "Automatic export" under "Backup & migration", which exports the whole library as one file to that place on a schedule (see "Automatic export").

<details>
<summary>Details: "Move elsewhere…", "Switch to another library…" and "New library…", what to do when LifeSaver says the library is missing at startup, why those four kinds of places are off limits, and what to do if the library is already there</summary>

At the top of the "Library" card in Settings, a line reads "Your library is at" followed by its current path. Below it are three buttons:

- **"Move elsewhere…"**: **moves the whole** current library into another, empty folder and uses the library there from then on; not a single backup is lost. Use it to put the library on a drive with more space, or to get it out of one of the places listed below where it shouldn't be. It works the same when you've only just installed and haven't backed up anything yet. How the move works and what happens during it is covered in "Moving the library" below.
- **"Switch to another library…"**: opens the library in a different folder instead and **moves nothing**. The old library stays where it is, untouched and not deleted; to go back, use the same button and pick it again. It is meant for when you already have another library.
- **"New library…"**: **creates a new, empty library** in an empty folder and uses it after you save and restart. The old library stays where it is, untouched and not deleted; to go back, pick it with "Switch to another library…". It is meant for when you want to start a separate library from scratch.

When you want the library somewhere else, don't copy the library folder by hand; use "Move elsewhere…". It checks every file, and no backup can slip into the old library between the end of the copy and the switch.

**How to use "Switch to another library…"**:

1. Pick a folder. If it is one of the places below that can't hold a library, is inside a game's install folder, is inside the `Admin` folder (or another of LifeSaver's own folders) of the library you are using (LifeSaver moves, replaces or cleans up what's in them when importing or moving the library, so a library placed there could be lost along with it), or is inside the system temp folder `%TEMP%`, the Recycle Bin or a Windows system folder, it is refused **on the spot** and nothing is saved.
2. **Only LifeSaver libraries are accepted.** If there is already a library there (the folder directly contains an `Admin` folder that LifeSaver created): the card gains a line "After you save, LifeSaver will switch to: … (takes effect after a restart)" and a notice bar. It only takes effect when you click "Save" at the bottom of the window, after which LifeSaver asks whether to restart now. Click "Don't switch" next to that line to undo it. When you click "Save", LifeSaver looks at the folder once more: if it has been changed since you picked it and is no longer a library, nothing is saved, and a dialog says so.
3. If the folder is empty: a dialog titled "This folder is empty; it isn't a library" appears. The buttons are "Move there…" (it takes you straight to "Move elsewhere…" with this folder as the new location) / "Create a new library here" (the same as "New library…" below) / "Cancel". In this dialog, pressing Enter doesn't choose for you; click with the mouse (or Tab to a button and press Enter / Space). Esc cancels.
4. If the folder has other things in it and isn't a library: it is refused on the spot. A library has to be one that LifeSaver created; to start a separate, empty library, pick an empty folder or use "New library…". If you meant to switch to an existing library, you have most likely picked a folder one level off: pick the folder that directly contains the `Admin` folder (the dialog reminds you of this too). If you picked the `Admin` folder inside a library, the dialog gives the location of that library, one level up.
5. If LifeSaver can't tell at that moment whether the folder is a library (it can't be read, for example because another program is using the library ID file in it): it is refused, and the dialog gives the reason. Try again in a moment.
6. If you have switched but not restarted yet, and you use the button to pick the library that is open right now and save: no restart is needed, and you aren't asked again.
7. It can't be used while an earlier library move hasn't been tidied up; the dialog says why and what to do (see "Moving the library").

**How to use "New library…"**:

1. Pick an **empty folder**. The folder picker opens one level above the current library, and you can make a new folder in it and pick that. The places below that can't hold a library, folders inside a game's install folder, folders inside the `Admin` folder (or another of LifeSaver's own folders) of the library you are using, and folders inside the system temp folder `%TEMP%`, the Recycle Bin or a Windows system folder are refused on the spot here too. This also applies when the folder of the library in your settings has become empty and you create the new library right there.
2. The card gains a line "After you save, LifeSaver will create a new library at: … (used after a restart)"; "Don't create" next to it undoes it. An info bar below it says this creates a new, empty library rather than moving yours, and that your original library stays where it is. Nothing has been created yet at this point.
3. The library is only created when you click "Save": LifeSaver checks once more that the folder is still empty, creates the `Admin` folder with the library ID `library.json` in it, records it in your settings, and asks whether to restart now (the dialog says where the new library is and where the original one stays). After the restart, LifeSaver uses the new library: the game list is empty, and none of your current backups are there. The original library stays where it is; pick it with "Switch to another library…" to go back.
4. If the folder isn't empty, it is refused (you can make a new folder in the folder picker). If there is already a library there, LifeSaver asks whether to switch to it (the button is "Switch to this library"): the same as "Switch to another library…", it just switches and moves nothing. Picking the `Admin` folder inside a library, or a folder LifeSaver can't tell about, is handled as in "Switch to another library…".
5. If something was put in the folder between picking it and saving: no library is created, nothing is saved, and a dialog says so. Pick an empty folder again.
6. If the library was created but couldn't be written to your settings (rare): the new, empty library can stay where it is. The line on the card changes to "After you save, LifeSaver will switch to: …"; click "Save" again to switch to it, or "Don't switch" if you don't want it.
7. It can't be used either while an earlier library move hasn't been tidied up.

**When LifeSaver asks "Library not found" or "Not the library from last time" at startup**:

LifeSaver remembers which library this machine used last time (by the library ID in `Admin\library.json`, not by its path). If the library location in your settings doesn't hold that library at startup, LifeSaver asks first, and it creates or changes nothing until you answer. The dialog appears before the main window and has its own taskbar button; it also appears when LifeSaver starts with Windows or in the tray. There are three of them:

- **"Library not found"**: the folder is gone, or the library data in it is gone (deleted, renamed, or moved somewhere else). The buttons are "Find it…" / "Create an empty library here" / "Exit". "Create an empty library here" starts over at the original location with an empty library; none of your earlier backups will be in it. If the original library was only moved, you can still switch back to it later with "Switch to another library…".
- **"Not the library from last time"**: there is a library there, but it isn't the one this machine used last time: it may have been replaced with another library, an older copy may have been copied in from somewhere else, or its library ID file may be damaged. The buttons are "Use this one" / "Find the original…" / "Exit". "Use this one" records it, and you won't be asked again.
- **"Not a library"**: the location has something else in it and isn't a LifeSaver library. The buttons are "Find it…" / "Exit", and LifeSaver won't write anything into it. To start over at that location: exit, rename or move that folder, then open LifeSaver again (if it asks, click "Create an empty library here").

The buttons:

- **"Find it…" / "Find the original…"**: pick the folder the library is in now (the folder picker opens one level above the original location). If you pick a LifeSaver library, LifeSaver records it in your settings and reopens itself with it. If you pick something that isn't a library (an empty folder, a folder with other things in it, the `Admin` folder inside a library), one of the four kinds of places below, somewhere inside the system temp folder `%TEMP%`, the Recycle Bin or a Windows system folder, or a library that a newer LifeSaver has upgraded (this version can't open it), or if an earlier library move hasn't been tidied up, a dialog gives the reason, and you go back to the dialog you came from.
- **"Exit"** (Esc or closing the dialog does the same): nothing is created or changed, and LifeSaver exits. For example, put the moved library back where it was, then open LifeSaver again.
- Pressing Enter in these dialogs doesn't choose for you.
- When you click "Use this one" or "Create an empty library here", LifeSaver looks at the location once more: if the library was put back while the dialog was open, it opens it without asking; if the location has changed in some other way, it shows the matching dialog instead; if it can't tell what's there now (for example, the location can't be read), a dialog gives the reason, and you go back to the dialog you came from.

LifeSaver doesn't ask:

- on the very first start (nothing recorded yet), or on the first start after upgrading to this version (an existing library gets its library ID written and recorded, without asking);
- after you moved the library with "Move elsewhere…", switched with "Switch to another library…" or "New library…", or imported a package: LifeSaver records the change;
- when the drive of the library location isn't there this time: as before, it uses the library at the default location for now and says the library location is unavailable;
- when the last import didn't finish: it tidies up first and checks again on the next start;
- when the config file couldn't be read this time (the start where it says the config file is damaged).

**The four kinds of places that can't hold the library** ("Switch to another library…", "New library…" and "Move elsewhere…" all refuse them on the spot, and nothing is saved):

- **A cloud sync folder**: OneDrive, and any other cloud client that registers its sync folder with Windows. A sync client may upload a file while LifeSaver is halfway through writing it, create conflict copies, or replace files with online-only placeholders; and two machines opening the same library at once will overwrite each other. Any of these can damage the library. **To sync your backups to a cloud drive, use automatic export under "Backup & migration"** (see "Automatic export"). Some cloud clients don't register their sync folder with Windows; LifeSaver can't recognize those, doesn't block them and doesn't warn you (see "Known issues"). Please don't put the library into any cloud sync folder yourself.
- **A network location**: a NAS, a shared folder, a mapped network drive.
- **LifeSaver's install folder** `%LocalAppData%\LifeSaverApp\`: the whole folder is deleted on uninstall, and the program folder inside it is replaced wholesale when an update is installed.
- **An external drive**: a USB flash drive, an external hard drive, an SD card. Unplug the drive, or let its drive letter change, and the library is gone; a disconnect in the middle of a write (unplugging, a loose contact, power loss during sleep) is the easiest way to corrupt the backup being written. What LifeSaver recognizes: drives whose type is "removable", and drives on a USB / 1394 interface; a drive on an SD / MMC interface counts only if the media can be removed (an eMMC soldered to the motherboard doesn't count); the partition that holds Windows (the system volume) never counts, however it is connected. Thunderbolt / eSATA enclosures can't be recognized and aren't blocked; please don't use them either. **To also keep a copy on an external drive, use automatic export under "Backup & migration"** (a USB flash drive or external hard drive is still fine as an export destination).

An ordinary folder on an internal drive of this machine is what you want.

**A library that is already in one of these places** (for example in "Documents", which OneDrive later took over) still opens as usual, but a reminder stays at the top of the main window: "Your save library is in a cloud sync folder (OneDrive)" / "Your save library is on a network location" / "Your save library is inside LifeSaver's install folder" / "Your save library is on an external drive". It explains why that is a problem and how to move, and has an "Open settings" button next to it (which opens Settings with the "Library" card expanded):

- How to move: Settings → "Library" → "Move elsewhere…", and pick an empty folder on an internal drive. LifeSaver restarts and moves the library: when the move is to a different drive it copies first, checks every file, and then deletes the original (see "Moving the library"). Moving out of these places works as usual.
- Clicking the ✕ on the reminder only puts it away for now. It is still under "Issues that need attention" on the toolbar, and it comes back on the next start; once the library has been moved, it is gone.
- While the library is in a cloud sync folder, on a network location or on an external drive, you can't import (see "Exporting and importing packages").
- **While the library is inside the install folder, LifeSaver won't install updates until it has been moved** (installing an update could delete the library with it). After you move it out with "Move elsewhere…", updates install as usual; if the move was to a different drive, that waits until the original has been deleted in the background, and the update is installed on the next start.

</details>

### Step 3: Add games

Click "**Import games**" on the main window's toolbar and choose any of three ways:

- **Scan a folder**: "Scan folders for batch import…" → pick the folder your games are in (for example `D:\Games`) → LifeSaver finds the games inside it (it looks at most 3 levels of subfolders down, so pick the folder where the games actually sit).
- **Import from Steam**: "Import from Steam…" → check the games you want LifeSaver to manage → confirm.
- **Add one by hand**: "Add a single game manually…" → pick the game folder and the EXE. You can also just drag a game folder into the main window.

After adding, for any game whose save location isn't settled yet, **the surest thing is to launch it from LifeSaver and play once**: when you quit, LifeSaver works out where the saves are and makes the first backup (see step 5).

<details>
<summary>Details: games that look like online games, "launcher only", the prompts after importing, and the dialog that guesses a save folder</summary>

When you import from Steam (including a re-import), if some of the imported games **look like online games** (Steam lists them as multiplayer / online without single-player, or as MMO, and they don't use Steam Cloud), a window lists them first and suggests checking "Skip backup/restore for this game (launcher only)". **None is checked by default**; it is only set for the ones you check yourself, and "Change none" changes nothing. An online game's progress is normally kept on the server, and what is on this machine is mostly cache and login data. But some online-only games do keep progress locally, so LifeSaver only suggests and never checks the box for you.

For a game with this option checked, LifeSaver only launches it and **stays out of the way otherwise**: it doesn't look for the save location when you launch from LifeSaver, and on exit it neither backs up nor shows any notification. The game isn't counted as "a game still running" when you quit LifeSaver, export the library or restart to update (clicking "Restart and update now" in the update notice, or "Yes" after "Check now"); it isn't listed under "Back up the game you're playing" in the tray; and the startup reminder "Backup rule paths are broken" doesn't check it. A few things still wait while it is running: automatic export (including "Export now") waits until it exits; and importing a library requires closing it first. You can uncheck the option in the details panel at any time, and everything goes back to normal.

When an import finishes, LifeSaver suggests the next step. After a scan or a Steam import it offers "Back up all" (also when you cancelled partway: it still offers this for what was imported), and tells you how many new games don't have a settled save location yet. After adding a game by hand, it only asks whether to back up that game right away when the rules are already settled and save files can be found with them. **For a game whose save location isn't settled yet, the surest thing is to launch it from LifeSaver and play once**: when you quit, LifeSaver works out where the saves are and makes the first backup (step 5).

When LifeSaver recognizes the game engine but isn't fully sure, a dialog shows the save folder it has guessed. If it is right, click "Use this folder"; if not, click "Not this folder". From then on, backups won't guess from that folder again, and the first time you launch from LifeSaver and finish playing, it will look for the save location (to look again later, click "Re-detect save folder" under "More actions" in the details panel; that doesn't undo your "Not this folder"). A folder found from the game's name (the dialog says so) only takes effect if you click "Use this folder".

</details>

### Step 4: Launch games from LifeSaver

**For automatic backup to work, you have to launch the game from LifeSaver.** Don't double-click the EXE directly or launch it from Steam.

Select the game and click "Launch game" in the details panel on the right (or right-click the game → "Launch game", or simply double-click the game) → the game runs as usual → close it when you're done. Steam games can be launched this way too; LifeSaver hands them to Steam to start.

### Step 5: The first automatic backup

The first time you finish playing and quit, if LifeSaver doesn't know yet where the saves are, it shows the "**Auto-detection - GameName**" dialog, listing the folders that had file activity during this session (sorted by likelihood, with the first one already checked):

- Check the right one → click "Use this folder". Some games write saves to two places at once; just check both (the button changes to "Use these N folders").
- Not in the list → click "Browse" and pick it yourself.
- The game has no saves, or you already know where they are and don't want to be asked → check "Don't auto-detect saves for this game anymore", then click "None of these — skip".

Once you confirm, LifeSaver makes the first backup right away. **From then on it backs up automatically every time you finish playing, without asking again.** For games whose engine was recognized and whose save location is already known, this dialog doesn't appear; they are simply backed up on exit.

✅ Done. Day to day, it is just "launch → play → quit → automatic backup".

<details>
<summary>Details: which games don't get this dialog, "Re-detect save folder", and how to take back a rule change</summary>

Games that are already backed up with the "🔵 Engine default" rules (the engine was recognized) don't get this dialog: on exit they are backed up with the engine default rules, and those rules improve along with LifeSaver's algorithm. Only when a session writes likely saves outside the engine's default location does "Backup rules may be missing save locations" appear (see "Mismatched-save protection"). To pick the save folder again yourself: right-click the game → "More actions" → "Re-detect save folder".

**Clicking "Re-detect save folder"**: nothing changes right now. The rules stay in use and backups go on as before, and a checked "Don't auto-detect saves for this game anymore" or an earlier "Not this folder" also stay as they are. A line "Re-detection registered" is added under "Status" in the details panel ("Cancel" next to it undoes this, leaving things exactly as if you had never clicked). A game with "Skip backup/restore for this game" checked isn't detected when launched from LifeSaver; clicking tells you so and registers nothing.
The next time you launch from LifeSaver and quit the game, the dialog is guaranteed to appear (also for a game with "Don't auto-detect saves for this game anymore" checked; that option stays checked in the dialog as it was, and unchecking it there turns detection back on).
If you click after the game has already started, the registration doesn't apply to this session (the confirmation dialog says so) and is kept for the next launch from LifeSaver; clicking again while it is already registered just tells you it is registered.
Clicking "Cancel" during a session that is already being detected cancels that session too: the detection status bar at the top closes at once, and on exit there is no dialog and no rule replacement, just the usual backup.
If you clicked "Finish now / pick folder" on the status bar at the top and the dialog has already appeared, the registration counts as used.
Clicking "None of these — skip" or closing the dialog changes nothing.
**For a game that already has backup rules**, the top of the dialog says which rules will be replaced on confirmation: only clicking "Use this folder" **replaces the old rules entirely** with the new location (this session's exit backup then uses the new location);
clicking "None of these — keep current rules" or closing the dialog changes nothing. Never launching from LifeSaver likewise leaves backups running with the existing rules.
After a replacement, "Restore previous rules" appears in the details panel: if you picked wrong, one click switches back (it asks you to confirm first, showing the current and the previous rules side by side).

"It backs up automatically every time you finish playing" depends on one thing: "Back up automatically when a game exits" under "General" in Settings is on (it is on by default). With it off, the save location is still worked out, but you have to click "Back up now" yourself.

</details>

---

## Everyday use

### Backing up

**When backups happen**

- A game launched from LifeSaver is **backed up automatically when it exits** ("Back up automatically when a game exits" under "General" in Settings; on by default).
- You can click "**Back up now**" in the details panel at any time.
- To back up in the middle of a session without leaving the game, set a global hotkey (see the next section, "Backing up from inside a game").
- If the saves haven't changed, no new snapshot is added: LifeSaver just confirms them, and the snapshot is marked "(no-change refresh)".

**The four backup strategy colors**: every game's details panel has a colored "Backup strategy" label that tells you how LifeSaver intends to back it up:

| Color | Meaning | Notes |
|------|------|------|
| 🟢 Custom rules | The game has its own backup rules | Rules you set, or rules that were generated automatically. Backups follow them exactly, and software updates never rewrite them (exceptions: logs / temp files are never backed up; Unity's own analytics files and login and web data (cookies etc.) are skipped by default, see the details below) |
| 🔵 Engine default | The engine was recognized and rules are generated automatically | Backup rules are generated from the engine's save conventions (not written into your rules; they improve as the algorithm is updated). To lock or edit them, save in the rule editor and they become "Custom rules". A folder guessed from the game's name never takes effect on its own. If the engine's usual location has no saves but the game folder does, LifeSaver backs up from the game folder instead (🟡) |
| 🟡 Auto-detect | LifeSaver's guess; not guaranteed to be complete | A guess based on common save folder names and file types. Use "Preview backup / lock in rules" under "More actions" in the details panel to see the actual scope; you can also lock that scope in as explicit rules there |
| 🔴 No saves found | **No saves were found; backup is paused** | See below |

**The red "No saves found" label isn't bad news; it is honest.** Automatic detection found nothing that looks like a save in this game. Rather than back up a pile of game data and give the illusion of "backed up ✓" (while not one real save is protected), LifeSaver says so and pauses.
**What to do about a red label? The simplest way: launch the game from LifeSaver and play once.** The save location is detected when you quit, and backups resume from then on. You can also click "Re-detect save folder" under "More actions" in the details panel, or edit the backup rules by hand.

The "Status" drop-down on the toolbar filters by color (for example, to list every red-label game at once and deal with them together).

You can see it without opening the details panel, too: when the list is shown as "Single-column detail rows" or "Two-column cards", the engine line of every game starts with a small dot in the same color; hover over the line for an explanation. The "Icon + name" and "Icons only" views have no such line, so they don't show it.

Each time LifeSaver opens, it checks again which games can use the engine default rules (🔵). Until that check is done, the dots and labels show what this machine found the last time, and anything that has changed is corrected once the check is done. A game this machine hasn't checked yet (one added since LifeSaver was last opened, or every game the first time the library is opened on this machine) shows a grey "Checking…" until its result is in. The first time LifeSaver opens after Windows starts, the check can take about half a minute. Backups work as usual meanwhile: each backup decides on the spot.

<details>
<summary>Details: what a faded or grey label means, the default rules for a few engines, and which files are skipped by default</summary>

A game with "Skip backup/restore for this game (launcher only)" checked still shows one of the four labels above (the one it would be backed up with if you unchecked the option), but the whole label is faded: that method isn't in use right now. Hover over the label and the tooltip explains this and how to turn it back on. The small dot in the list is faded in the same way.

A game showing "Checking…" doesn't belong to any of the four yet: the "Status" filter on the toolbar lists it only under "All statuses", and it moves to the right one when the check is done. Games with custom rules (🟢) don't wait for the check and stay green. The result of the last check is kept only on this machine (`engine-template-hints.json` in the config folder). It isn't stored in the library and isn't exported, so the first time the same library is opened on another machine, the dots there start out grey until the check is done.

**Engine default rules for RPG Maker 2000/2003 / XP / VX / VX Ace**: back up every `.lsd / .rxdata / .rvdata / .rvdata2` in the game's root folder, files in the root folder whose names start with Save, and everything in folders whose names start with Save (`Save\` / `Saves\`), with the default exclusions applied on top. Game data with the same extensions under `Data\` is not picked up.

**Engine default rules for Ren'Py**: every time Ren'Py saves, it writes to two places, `game\saves` in the game folder and `%APPDATA%\RenPy\<folder name chosen by the game>`; when loading, it takes the newer copy of each save slot.
LifeSaver reads that folder name from the game's own scripts (it only reads data; it doesn't run the game's code) and backs up both places: `%root%/game/saves/**` + `%roaming%/RenPy/<name>/**`. Rules set directly during a scan or a manual add also cover both. If the name can't be read (the scripts are packed, or the name is put together at run time), only `game\saves` is backed up.
Your own rules (🟢) are never changed: for a Ren'Py game whose rules only list `game\saves`, you can add a line `%roaming%/RenPy/<name>/**` in the rule editor (the name is that game's folder under `%APPDATA%\RenPy`).

**Default exclusions and save images**: automatic detection (🟡) and `%defaults%` in rules use the same default exclusions. Programs, resource packs, images, audio and video, logs / caches and other non-save files aren't backed up, but **save thumbnails and saves hidden inside images are still backed up**. An image counts if it is in the same folder as save files such as `.sav / .ksd / .rvdata2` (the game's root folder itself excepted), if it has the same name as a save apart from the extension, or if it is in a save folder and its name contains save / slot / 存档 (the Chinese word for "save"). `savedata\data0.bmp` in KiriKiri (KAG) games is one of these: the thumbnail is followed by the complete save data.
`%defaults%` only applies to files in the game's install folder; save locations such as `%roaming%` / `%local%` aren't affected by it.

**Unity's own analytics files aren't backed up**: Unity games write analytics data to `Unity\<project ID>\Analytics\` inside the save folder (`values`, `config`, and `ArchivedEvents\…`, which gets a new batch on every launch). They aren't saves. Whether the rules are engine default (🔵) or your own (🟢), these files are skipped by default. If they were backed up, a game where "only analytics files were found" would look successfully backed up, and every session would add a snapshot.
- For a game whose rules only match analytics files, every backup warns "Only Unity analytics files (not saves) matched, so no saves were backed up": click "Re-detect save folder" under "More actions" in the details panel, or edit the backup rules by hand. If the real saves are in the game folder (for example `…_Data\SaveFiles\` in The Scroll of Taiwu Alpha), you need to write the rules yourself.
- "Preview backup contents" shows a line "N Unity analytics file(s) skipped (not saves)".
- If you really do want them backed up: add a line to the rules' include section whose path contains the `Analytics` segment (for example `%locallow%/Company/Product/Unity/*/Analytics/**`), and those rules stop excluding them.

**Login and web data isn't backed up**: games with embedded web pages, online games and their launchers leave a browser engine's login and web data in the save folder or the game folder: folders and files such as `Cookies`, `Local Storage`, `Session Storage`, `IndexedDB`, `Login Data` and `Web Data` (for online Unity games, typically `Cookies\Library`).
These are login state and data the web pages store for themselves, not saves. Like registry values that look like login credentials, they are kept out of the library by default; this is the same for engine default rules (🔵), your own rules (🟢) and automatic detection (🟡).
Caches (`HTTPCache`, `Cache` and the like) aren't in this group and are backed up as usual.
- "Preview backup contents" shows a line "N login and web data file(s) skipped (cookies etc., not backed up)".
- If you really do want them backed up (for example an HTML5 game that keeps its saves in `Local Storage`): add a line to the rules' include section whose path contains that folder name (for example `%local%/GameName/User Data/Default/Local Storage/**`), and those rules stop excluding them. **Note**: newer browser engines store Local Storage / IndexedDB as a LevelDB database, the most recently written content sits in `*.log` files inside it, and `*.log` is never backed up however the rules are written. A backup made this way may lack the most recent progress, and after a restore it may be overwritten again by a newer `*.log` on disk. For these games, prefer the game's own export or Steam Cloud.
- When the rules match only files like these and not a single save file (common with online games, where the save folder holds nothing but the networking library's `Cookies\Library`), the backup result doesn't just say "The backup rules matched 0 files (broken paths or a rule mistake?)". It says "Only cookies/web data matched, so no saves. Online-only game? Tick "Skip backup/restore for this game (launcher only)"".
- If a snapshot already contains files like these (for example because earlier rules deliberately included them), a restore writes them back as usual; the pre-restore backup also stores the copy that is on disk at that moment first (so you can go back).

</details>

#### Mismatched-save protection: you're warned when the rules miss saves

A game's saves are often more than one file (save slots, global unlocks, settings…). If the backup rules only cover some of them, restoring an older save leaves you "half old, half new", and the progress no longer matches. So LifeSaver warns you at three moments: **when backing up**, **when you quit after playing**, and **before a restore**. When you see a warning such as "Backup rules may be missing save locations", add the locations that really are saves to the rules, and the save set is complete.

<details>
<summary>Details: what each of the three warnings looks like</summary>

1. **When backing up**: the rules miss save-like files in the save folder → the backup-finished notification names them (once per batch)
2. **After playing**: the game wrote likely saves to a location the rules don't cover → a dialog "Backup rules may be missing save locations" appears. Each location has a checkbox in front (all checked by default), and the buttons "Add N checked locations" / "Not now" / "Always ignore checked locations" act only on the checked ones, so you can add one and ignore another; unchecked ones are left alone this time and asked about again after the next exit. If both a folder and its parent are checked, only the rule for the parent is written (the dialog says so). Games on "🔵 Engine default" get this warning too: when you add the checked locations to the rules, the engine default rules as they are now are saved together with the new locations as this game's custom rules (🟢), and they no longer improve with algorithm updates; the other two buttons keep the game on engine default
3. **Before a restore**: the folders that hold the snapshot's files contain files that are neither in the snapshot being restored nor covered by the backup rules (miscellaneous files don't count) → after the automatic backup and before anything is written, a separate "Before you restore" dialog lists them; choose "No" and nothing is restored (only checked for games with backup rules you set yourself)

</details>

### Backing up from inside a game: the global hotkey

Just made an important save in the middle of a session and don't want to wait until you quit? Set a hotkey, press it in the game, and LifeSaver backs up without you having to switch out.

- **How to set it**: Settings → "General" → "Hotkey: back up the game you're playing". Click in the box, press the combination you want, then click "Save". **It is off by default.**
  The combination has to hold down **at least two** of Ctrl, Alt and Shift, plus a letter, a digit on the main keyboard, or F1–F24 (except F12), for example `Ctrl + Alt + B`.
- **What it backs up**: only games that were **launched from LifeSaver and are still running**. Games opened directly from Steam or the desktop don't count.
- **How you know whether it worked**: no window pops up (so you aren't pulled out of a full-screen game). A sound tells you: **two rising tones** = a new backup was made, **one short tone** = the saves haven't changed, **two falling tones** = the backup didn't happen (the reason is in the Windows notification center).

<details>
<summary>Details: which combinations are rejected, several games running at once, key conflicts, anti-cheat</summary>

- **How to set it**: "Settings" → "General" → "Hotkey: back up the game you're playing". Click in the box, press the combination you want, then click "Save".
  **It is off by default** and has no preset combination. The combination has to hold down **at least two** of Ctrl, Alt and Shift, plus a letter, a digit on the main keyboard,
  or F1–F24 (except F12), for example `Ctrl + Alt + B`. The Win key, Space, arrow keys, the numeric keypad and the like aren't accepted (red text under the box says why).
  While recording, Backspace clears the box (= turns the hotkey off) and Esc cancels the change.
- **What it backs up**: **only games launched from LifeSaver that are still running** (the same list as "Back up the game you're playing" in the tray).
  If one is running, it is backed up; if several are running, each is backed up in turn. Games opened directly from Steam or the desktop **don't count**: pressing the hotkey then backs up nothing
  and only tells you "No game started from LifeSaver is running". A game with "Skip backup/restore for this game (launcher only)" checked **doesn't count** either:
  if it is running together with other games, the hotkey backs up only the others; if it is the only one running, you're told it is set to skip backup.
- **How you know whether it worked**: no window of any kind pops up (so you aren't pulled out of a full-screen game). The result is reported with a short sound:
  **two rising tones** = a new backup was made, **one short tone** = the saves haven't changed, **two falling tones** = the backup didn't happen (the reason is in the Windows notification center;
  while you play full-screen, "Do Not Disturb" files notifications away there). If you don't want the sound, uncheck "Play a sound to tell me how it went" below the hotkey.
  If the game is writing its saves right then and the save file is locked and can't be read, you also get **two falling tones**: the library still holds the previous version; wait for the game to finish writing and press again.
  If you press again while the previous backup is still running, that press is ignored (it isn't queued).
- **Key conflicts**:
  - If the combination you choose **is already taken by another program**, red text appears under the box right away while recording, saying it is already taken by another program and to pick a different combination.
    If another program grabbed it first at startup, no dialog interrupts you; the next time you open "Settings → General" you'll see "The hotkey isn't working: …".
  - While LifeSaver is open, the combination **stops doing what it used to do in other programs** (for example, if you choose the browser's "Reopen closed tab" keys, they stop working in the browser).
  - **The game itself may receive the keys too**, so choose a combination the game doesn't use. Also avoid combinations that type a character in your keyboard layout
    (in German, French and similar layouts, Ctrl+Alt+letter is often used to type @, € and the like; LifeSaver refuses such combinations).
- **Anti-cheat**: the hotkey uses Windows' standard "register a global hotkey" feature (Discord and OBS use it too). It installs no keyboard hook,
  doesn't read or touch the game's process, injects nothing into the game, and overlays nothing on the game's screen.
- The hotkey is **per machine**: it is stored in this machine's program settings, doesn't travel with the library, and isn't included in an exported `.lsbak` package (keyboard habits differ from machine to machine).
- A snapshot taken while the game is running (with the hotkey, or with "Back up the game you're playing" in the tray) is restored write-back-only, with nothing moved away (see the details under "Restoring").

</details>

### Restoring

**How**: close the game first (LifeSaver won't restore while the game is running), then:

- **To go back to the active snapshot**: select the game and click "**Restore active**" in the details panel (the right-click menu calls it "Restore to active snapshot…").
- **To go back to an earlier point**: click "**Manage branches**", select that snapshot in the save tree, and click "**Restore snapshot**".

The confirmation dialog lists the files this restore will move away; look it over, then click "Restore". In a dialog with two or more choices, pressing Enter doesn't choose for you (so that a stray Enter can't touch your saves); click with the mouse (or Tab to a button and press Enter / Space). Esc cancels. In small dialogs where you type something (renaming a snapshot, creating a folder, entering a password, an automatic export destination), pressing Enter after typing still confirms.

**The result**: the saves on disk go back to how they were in that snapshot. Files that are in the snapshot are written back; saves that only appeared after that snapshot are "**moved away**", that is, taken out of the game's save folder, so the game's load screen no longer shows them.

**An example** (assuming the game has backup rules, that is, "Backup strategy" in the details panel isn't "Auto-detect"). On Monday you backed up once, when the game had saves 1, 2 and 3. On Wednesday you launched the game from LifeSaver and played some more, made a new save 4 and overwrote save 2; on exit LifeSaver backed up again automatically (that is Wednesday's snapshot). Now you restore Monday's snapshot:

- Saves 1, 2 and 3 go back to Monday's content (save 2 returns to Monday's progress);
- Save 4 only exists since Monday, so it is moved away and the game no longer shows it.

If LifeSaver only wrote files back and left save 4 in place, the game would show "Monday's saves 1–3 + Wednesday's save 4", which isn't how things were on Monday.

**Moving away is not deleting.** Before it does anything, LifeSaver makes sure your current saves (Wednesday's saves 1–4) are fully stored in a snapshot. Normally it backs up once, and a "**Pre-restore backup**" appears in Manage branches. If the current saves are identical to this machine's current snapshot (as in the example: Wednesday's session was backed up automatically and nothing changed afterwards), it simply uses that snapshot and doesn't back up again. Save 4, which was taken out, and Wednesday's version of save 2, which was overwritten, are both in that snapshot (the confirmation dialog calls it the "Pre-restore backup" whichever snapshot it is, and the message after the restore tells you which one). That snapshot gets locked (🔒) and isn't auto-trimmed. Files that are moved away don't go to the Windows Recycle Bin, so there's no point looking there.

**To get moved-away files back**:

- **To go all the way back to before the restore**: in Manage branches, select the snapshot that holds them (Wednesday's, in the example) and click "Restore snapshot".
- **If you can't remember which snapshot it was**: click "Files moved away by restores…" on the right in Manage branches, select the record for this restore, and click "Find it in the save tree"; the tree selects it for you.
- **If you only want save 4 back** (keeping saves 1–3 as of Monday): under "Files moved away by restores…", select the record for this restore, click "Extract to folder…" and pick a folder. LifeSaver creates a subfolder there and puts save 4 in it (with its original modified time; `_moved_manifest.json` in the same subfolder says where it used to be). You then put it back into the game's save folder yourself.

**If you don't want anything moved away**:

- Just this once: check "**Don't move them away this time — keep them**" in the confirmation dialog. Saves 1, 2 and 3 still go back to Monday, and save 4 stays as it is. This is called "write back only, move nothing away".
- Never: check "**Never move anything away when restoring**" under "General" in Settings, and save.

**Only files LifeSaver manages are touched.** The only files that can be moved away are ones covered by this game's backup rules (in other words, the files LifeSaver normally backs up for it) that appeared after the snapshot. Nothing else is touched, and no folder is ever deleted. Even within the rules, a few kinds are never moved away: screenshots, files synced by Steam Cloud, and files shared with another game in the library; the confirmation dialog lists them separately and says why. Games whose "Backup strategy" in the details panel is "Auto-detect" or "No saves found" have no backup rules, so LifeSaver can't tell which files are saves and **never moves anything away** for them. In addition, snapshots taken while the game was running (for example with the hotkey) and snapshots taken on another machine are also restored write-back-only (see the details below).

<details>
<summary>Details: how the confirmation dialog lists things, when nothing at all is moved away, where to find moved-away files, what if not everything was written back, low disk space, Steam Cloud saves</summary>

**You are always asked first.** The confirmation dialog before a restore lists the files that will be moved away (when there are many, they are counted per folder, and beyond that the dialog just says how many more there are; those are included too).
New files that only show up after you confirm aren't on the list, and none of them is moved away.

- If you don't want anything moved away this time, check "Don't move them away this time — keep them": saves 1, 2 and 3 still go back to Monday, and save 4 stays as it is.
  This is called "**write back only, move nothing away**": only the files in the snapshot are written back, and extra files are left alone.
- If you never want anything moved away: check "Never move anything away when restoring" under "General" in Settings, and save.

"Restore active" in the details panel (going back to the ⭐ active snapshot) works the same as "Restore snapshot" in Manage branches: saves that appeared after that snapshot are moved away, and the confirmation dialog lists them just the same.

**Only files LifeSaver manages are touched.** The only files that can be moved away are ones covered by this game's backup rules (in other words, the files LifeSaver normally backs up for it) that appeared after the snapshot;
nothing else is touched, and no folder is ever deleted. Even within the rules, a few kinds are never moved away: screenshots, files synced by Steam Cloud, and files shared with another game in the library. The confirmation dialog lists them separately and says why,
and they are still in the save folder after the restore (for example Bloodstained: Ritual of the Night: each save slot is its own file and is synced by Steam Cloud, so a slot started after the snapshot is still there after the restore).
The same goes for what Unity games keep in the registry (such as CG unlocks): values that appeared after the backup are moved away. If you don't want that, see "Registry data" below.

**In these cases no file is moved away (files are only written back, nothing is taken out):**

- Games whose "Backup strategy" in the details panel is "Auto-detect" or "No saves found": they have no backup rules, so LifeSaver can't tell which files are saves and never moves anything away. When you restore a single game, the confirmation dialog mentions that this game has no backup rules, so this restore only writes files back and moves nothing away, and everything will still be there afterwards (this isn't mentioned in a restore-all).
- Snapshots that were backed up on another machine (which you only run into when two machines share one library).
- Snapshots taken while the game was running (for example with the in-game hotkey, see "Backing up from inside a game"), and snapshots taken when the game didn't have backup rules yet.
- A few rarer cases, described below. When one applies, the confirmation dialog or the message after the restore says why nothing was moved away this time.

**The finer rules:**

- **How the confirmation dialog lists things**: what will be moved away is shown per category (Saves etc. / Cache / Crash reports), with at most 8 names per category; beyond that they are counted per folder, and beyond that the dialog just says how many more there are.
  What won't be moved away is listed too, with the reason: stand-alone screenshots, other images and login and web data are only listed, not moved away; so are files managed by Steam Cloud, files that also belong to another game in the library,
  files affected by a rule change (not counted as saves under the rules of that time), and so on.
- **How images are sorted**: content comes first. Some games write saves inside images (KiriKiri's `.bmp`); those are saves.
  Images that go with a save (they count as part of the save and are listed under "Saves etc." and moved away with it) are: load-screen thumbnails with the same name or number as a save;
  images in the same folder as obvious save files such as `.sav` (the game's root folder excepted); and images in a save folder whose names contain words like save, slot or 存档 (the same folder must also contain other save files).
  Images whose name or folder contains words like "screenshot / スクショ / 截图 / 截屏 / Photo Mode" are screenshots; they only count as thumbnails if their name is exactly the same as another file in the same folder apart from the extension.
  The remaining images (the game's own interface art and the like) are "Other images". Screenshots and other images are never moved away; but images inside cache or crash report folders are moved away along with the cache or crash reports as usual.
  Images whose content can't be looked at for the moment (locked by another program, or OneDrive "online-only" files, which aren't downloaded just to look at them) are sorted by name;
  if the name looks like a screenshot / other image, the file is only listed and not moved away (even if it is in fact an image holding a save, it is kept, not moved away).
- **One more checkbox when at least as many saves would be moved away as would remain**: when the number of saves to be moved away is not smaller than the number left after the restore (only the "Saves etc." category is counted, including thumbnails that go with saves;
  the Steam Cloud marker `steam_autocloud.vdf`, whether in the snapshot or on disk, isn't a save and isn't counted (for what it is, see the item "`steam_autocloud.vdf` in Steam Cloud save folders" below);
  caches, crash reports, stand-alone screenshots and other images aren't counted; an example is restoring to a snapshot taken before you started playing), or when all of this game's registry values would be moved away, the dialog has an extra checkbox,
  such as "I understand this moves away all N save file(s) — this snapshot may be from before you started playing" (when a few remain, it reads "I understand this moves away N save file(s), leaving only M — …").
  You can only click "Restore" after checking it; you can also check "Don't move them away this time — keep them" instead, in which case nothing is moved away.
- **Files outside the rules**: if the folders that hold the snapshot's files (deeper subfolders aren't looked at) contain files that are neither in this snapshot nor covered by the backup rules
  (miscellaneous files such as temp files and logs don't count; when a rule covers the game's root folder directly, only files whose names look like saves are considered), the restore shows a separate "Before you restore" dialog listing them.
  It appears after you click "Restore" and after the saves on disk have been backed up automatically; choose "No" and this restore doesn't happen. LifeSaver doesn't touch those files. This check is only made for games with backup rules you set yourself (🟢).
- **"Never move anything away when restoring"**: this is a setting for this machine and is unchecked by default; when two machines share one library, each decides for itself. Once it is checked, every kind of restore on this machine ("Restore active" in the main window, "Restore snapshot" and "Undo catch-up" in Manage branches, and "Restore All") only writes back what is in the snapshot. No file or registry value that appeared after the snapshot is moved away, and the saves on disk are still backed up automatically before the restore:
  - The confirmation dialog with the move-away list no longer appears. You get the plain Yes / No dialog as before, with one more sentence saying that "Never move anything away when restoring" is checked under "General" in Settings, so this restore only writes back and moves nothing away, and everything will still be there after the restore;
  - The plan dialog of a restore-all states that nothing is moved away, that everything will still be there after the restore, and that you won't be asked game by game; and you aren't;
  - While it is checked, "Don't move extra registry values away when restoring" on the registry line in the details panel and "Don't move them away this time — keep them" in the confirmation dialog make no difference whether checked or not;
  - If you agreed to moving files away in the confirmation dialog and only then check the setting and save, while the pre-restore backup is still being taken, it applies to this restore too: the completion message says "Nothing was moved away this time" and why.
    If you check it after the pre-restore backup has finished and the restore has started, it no longer affects this restore;
  - When it is unchecked and the dialog has something to move away, a line at the end of the move-away list reminds you that this setting exists;
  - To have files moved away again, uncheck it and save.
- **When a whole restore is write-back-only, where the reason is given**:
  - Cases where the confirmation dialog lists the files that appeared after the backup, with the reason: "this snapshot didn't record which files the rules covered back then (taken earlier)", meaning it was taken by an earlier version, or the game was still on "Auto-detect" when it was taken;
    "what this snapshot recorded about the rules' coverage doesn't match this machine now", meaning you have imported a package (importing your own package back counts too), switched libraries with "Switch to another library…", copied the library elsewhere by hand, changed Windows user,
    moved the game or its saves, or the snapshot was taken while the game was running (for example with the global hotkey or "Back up the game you're playing" in the tray) and some files couldn't be read;
    "this snapshot was taken on another machine"; the rules cover a folder shared by several games; or Ren'Py's two save locations aren't both covered;
  - Cases where the Yes / No dialog gets an extra sentence: the list couldn't be worked out before the confirmation dialog appeared (it says the list couldn't be worked out in time, so this restore only writes files back and moves nothing away, and everything will still be there afterwards); "Never move anything away when restoring" is checked; or the game is on "Auto-detect" or "No saves found" (it says this game has no backup rules, so LifeSaver can't tell which files are saves, and this restore only writes files back and moves nothing away);
  - Cases where nothing extra is said: catching up to another machine's progress; games without backup rules in a restore-all (you aren't asked game by game either); and, when two machines share one library, "Restore active" first asks whether to catch up or to use this machine's own snapshot, and if you choose this machine's own, a further dialog only appears when there is something to move away;
  - Cases only discovered during the restore, where the completion message says "Nothing was moved away this time: …": after writing back and before moving away, LifeSaver checked once more and found the game running, or couldn't tell whether it was running;
    some files couldn't be written back; or the pre-restore backup failed or was incomplete (if you agreed to moving files away, a further dialog after the confirmation first makes clear that this restore won't move away any file or registry value and will only write back, and that everything that appeared after the snapshot will still be there; in a restore-all, such a game isn't restored this time).
- **How "taken earlier" and "doesn't match" snapshots can get move-away back**: every restore of such a snapshot is write-back-only. There is exactly one way to fill in the missing record: the snapshot happens to be this machine's current snapshot, and the saves on disk happen to be identical to it
  (for example it is the most recent backup and you haven't played since). Back up once with the game closed, and no new snapshot is added. That backup fills in the record for it, and later restores of it move files away as usual.
  An old snapshot that isn't this machine's current snapshot can't be fixed this way and stays write-back-only; neither can a snapshot taken while the game was still on "Auto-detect" (it is recorded differently from a snapshot with rules, and any backup would add a new snapshot).
- **Registry data** (Unity games): values that appeared after the snapshot are moved away as well (the dialog lists the value names). For a game where you don't want that, check
  "Don't move extra registry values away when restoring (e.g. CG unlocks, first-time hints)" on the registry line in the details panel. To avoid ending up with "the saves are there but the unlock keys are gone", the registry as a whole is write-back-only in these cases:
  some of the files that appeared after the snapshot aren't being moved away this time (including screenshots that are only listed, files affected by a rule change, and files in use); the snapshot has no registry data but does have save files;
  or the game's data folder (the one in LocalLow) contains files outside the backup rules. The first two don't count the Steam Cloud marker `steam_autocloud.vdf` (it only records the account and is never moved away). In addition, nothing is moved away when the snapshot didn't record which values were in the registry at the time, when the registry key is shared with another game in the library,
  or when the pre-restore backup didn't store the registry completely. If a value was changed again after the pre-restore backup, not a single registry value is moved away this time, and no file either (the completion message says so).
- **Restore All**: for games that aren't behind, you are asked one game at a time when there is something to move away ("Continue restoring" / "Skip this game"); after checking "Don't move them away this time — keep them" you can also check
  "Don't move anything away for the remaining games either, and stop asking". If the main window is in the tray, nothing is asked and files are only written back; the result lists those games.
- **Getting moved-away files back**: "Files moved away by restores…" on the right in Manage branches (only shown when this game has any), or "Settings → Maintenance and diagnostics → Files moved away by restores…" (the whole library):
  "Find it in the save tree" selects the pre-restore backup of that restore; "Extract to folder…" creates a subfolder in the folder you pick and puts the moved-away files there in their original folder structure (keeping their original modified times), plus a `_moved_manifest.json` stating where each file used to be and its original modified time
  (this still works after the lock was removed and the snapshot was auto-trimmed; if you delete that snapshot yourself, the record is deleted with it, and the dialog warns you first);
  "Release…" deletes the record and stops keeping the files specially: the lock this restore put on that snapshot is removed (a lock you set yourself stays), after which the snapshot may be auto-trimmed, and the moved-away files go with it.
- **You're told when you're about to delete a pre-restore backup**: when deleting a snapshot that holds moved-away files, deleting a branch, clearing the history, permanently deleting a game, emptying LifeSaver's recycle bin (deleted games), unlocking that snapshot, or importing a package,
  the dialog has an extra line explaining this and asks you to check a box.
- **If not everything was written back, you're asked before the next launch**: during a restore / catch-up, some saves may be held by another program (the game didn't fully close, antivirus software, a cloud client syncing…), may not be writable for lack of permission, or may not fit because the disk is short of space (see the next item). The rest is written back as usual, and this machine's current snapshot still changes to that snapshot, so the disk holds a mix of both.
  Files you approved for moving away in a mirror restore that weren't moved away because they were in use or the like count too; so does cancelling a restore halfway through writing (this machine's current snapshot is still the old one, but part has already been written to disk).
  After that, launching this game from LifeSaver first asks "Launch the game anyway?": if you don't want to play like this, click "No", deal with the cause (for example close the program holding the file, or free up disk space), then click "Restore active" to write everything again.
  For a restore cancelled halfway: to go back to before the restore, restore that "Pre-restore backup" in Manage branches; if you want the version you had chosen, restore it again.
  Once everything is written, or the game gets a new backup with changes (this machine's current snapshot moves to a new one), or a backup finds the saves on disk identical to this machine's current snapshot, you're no longer asked. If the game is behind and you choose "Launch as is, just this once" or "Launch with this machine's saves and set them as the active snapshot", you're also asked this question next (for the latter it is asked first, and the snapshot is only set after you click "Yes").
  Causes that can't be fixed on this machine, such as missing data blocks or a location that can't be found, don't trigger this reminder.
- **When disk space runs short**: before writing each file, a restore first reserves space on that disk according to the size recorded in the snapshot. The new temporary file and the old file exist side by side for a moment, and at that moment the disk must not fill up;
  for the part by which files grow (new files, and files larger than before), at least 64 MB must remain free on that disk once they are written. Replacing a save with one of the same size, or with a smaller one, still works when the disk already has less than 64 MB free. When several files are written at once, they are counted together.
  Files for which space can't be reserved aren't written this time, and the completion message lists them separately as "N not written for lack of disk space"; the same is recorded if the disk really fills up while writing (it is no longer reported as "in use"). Free up space and restore once more to complete it.
  Extracting saves (the whole library, one snapshot, or moved-away files) checks the output disk in the same way: on the system disk, 64 MB must likewise stay free; on another disk (such as a USB flash drive) it writes until the disk is full. Files that don't fit count as "Failed files".
  Unpacking an old-format zip backup package (it is unpacked to the system's temp folder before extraction) checks space as well; if it doesn't fit, you're told there is not enough disk space to unpack the backup package, and the package isn't used at all.
  In addition, each file is written up to at most "the size recorded in the snapshot × 2 + 1 MB" (old entries that recorded 0 get at most 256 MB): if the data blocks unpack to more than that (a hand-made package; or an old backup taken at the very moment the game was writing to the save, where the file grew to more than twice its size while being read),
  the file is treated as "corrupted" and not written. "Verify integrity" can't detect this (the blocks themselves are fine); it is the snapshot and the data that don't match.
- **Power loss / crash halfway through moving files away**: the next start tells you once that the "Last restore didn't finish"; you can look under "Files moved away by restores".
- **Places that are never written to**: the Startup folder, the Windows folder, LifeSaver's own program and data, the library, and locations Office loads automatically on startup (Templates, Word's STARTUP, Excel's XLSTART and AddIns under `%APPDATA%\Microsoft`, and Microsoft Office under Program Files). If a snapshot has files that land in these places (most likely from a package someone gave you), the restore skips them and records them in the result as "rejected (sensitive location)"; attempts to get there through folder junctions, mapped drives or network shares pointing back at this machine are recognized by their real location just the same.
- **A Steam Cloud game shows Steam's "Cloud Sync Conflict" after a restore**: Steam treats the saves written back by a restore as changes you made on this machine, and uploads them as usual the next time you finish playing from Steam, normally without asking anything.
  Normally Steam only shows a dialog asking which side to keep if, before the restore, you played and saved this game on another machine or a Steam Deck. To keep what you just restored, choose the **local** side (the one on this machine),
  even if the date it shows is earlier (a restore also puts each file's modified time back to what it was then). If you choose the cloud side, the saves on this machine are replaced by the cloud copy, which amounts to the restore not having happened; the snapshot you wanted is still in the save tree, so just restore it again.
- **`steam_autocloud.vdf` in Steam Cloud save folders**: Steam puts this small file in every cloud save folder; it states which Steam account the saves belong to.
  Steam checks this file from time to time (moments that have been observed: the first run of the game after Steam starts, and when Steam updates the game; and when an account logs in on this machine for the first time, every installed game that account owns is checked this way at the moment of login). If the logged-in account isn't the one written in it,
  Steam moves those saves to `<Steam install folder>\userdata\<that account's number>\<AppID>\ac\<location name>\…`, brings back the logged-in account's own copy, and rewrites the file to the logged-in account.
  So when LifeSaver restores, it only writes this file back when the copy in the snapshot names exactly the Steam account that is logged in now (it isn't written when Steam isn't running or nobody is logged in either). That way, a snapshot taken under another account, or one someone gave you, doesn't get moved away by Steam after the restore because of the copy in the snapshot.
  One known exception: the last one to play this game on this machine was a different Steam account (not the one that will play next; the file on disk names it), and this restore didn't write back the copy in the snapshot. When the game is then launched from Steam, Steam still moves the restored saves under that other account.
  So before restoring, it is best to have Steam running and logged in with the account that will play (if the copy in the snapshot names exactly that account, it is written back), and to launch the game once from Steam and quit (if the file on disk names another account, this is normally when Steam rewrites it to this account); then restore.
  If the save folder never had this file (for example Windows was reinstalled and the game hasn't been launched from Steam yet) and this restore didn't write it back, that is normally fine: Steam doesn't move those saves, and adds the file itself the next time the game is launched from Steam, naming the account logged in at that time.
  - After a restore, you launch the game from Steam and the progress has reverted: most likely the exception above. By now Steam has rewritten the file to the logged-in account, so restoring that snapshot once more in LifeSaver will stick (the snapshot is still in the save tree).
    When that other account later launches the game from Steam on this machine, Steam hands these restored saves back to it as its own; its original saves are in this restore's pre-restore backup.
  - After switching Steam accounts, the saves seem to have vanished: log in with the original account and launch the game once from Steam, and Steam moves them back. In the meantime they are in `<Steam install folder>\userdata\<number>\<AppID>\ac\<location name>\…`:
    each numbered folder under `userdata` is one account (the number in this file has by now been changed to the logged-in account, so don't go by it); AppID is the number after `/app/` in the game's Steam store URL;
    a location name such as `WinAppDataLocalLow` means `%USERPROFILE%\AppData\LocalLow`, and `GameInstall` means the game's install folder.

</details>

### Manage branches: the save tree

Click "**Manage branches**" in the details panel to open it. The window shows this game's save tree: one card per snapshot, linked by "which one follows which".

- **⭐**: the active snapshot.
- **A blue computer icon**: this machine's current snapshot. It isn't drawn separately when it is the same snapshot as the ⭐, so someone who only uses one machine never sees it; it only appears when two machines share one library and this machine is behind.
- **Two or more lines**: branches that forked off when you restored an older snapshot and kept playing. The endings and routes of both lines coexist, and you can go back to either.

**Common actions** (first click a snapshot in the tree to select it):

- **Restore snapshot** (bottom right): see the previous section, "Restoring".
- **Name / rename** and **Lock / unlock** (bottom left): a snapshot that has a name (🏷) or is locked (🔒) is never auto-trimmed.
- **Extract this snapshot's saves…** (details column on the right): turns the saves in this snapshot into ordinary files in a folder you pick.
- **Delete snapshot** and **Bulk delete** (top right): "Delete snapshot" deletes just this one; "Bulk delete" contains "Delete branch" and "Clear history". **Deleted means gone for good.** If you're only worried about auto-trim, locking or naming is enough.
- **Copy as new root**: start a new playthrough without messing up the old history.
- **Undo catch-up**: for when two machines share one library (see "Two machines sharing one library").
- **History** (star icon): shows when and why the ⭐ active snapshot changed (a restore, deleting a snapshot and clearing the history each add an entry; there are entries with a single machine too).
- **The search box**: find snapshots by name or time.

The line of small text at the top of the window tells you whether the saves on disk are still the same as this machine's current snapshot (it starts with ✓ when they match; when they don't, it starts with ⚠ and says how many differences there are).

<details>
<summary>Details: everything you see in the save tree</summary>

- **Every backup is a snapshot**, attached after the previous one; normal play gives one line growing downward.
  **If the saves haven't changed, no snapshot is added**: for example, when you click "Back up now" and the saves are identical to this machine's current snapshot, LifeSaver just confirms them and the snapshot is marked "(no-change refresh)".
  The time on a snapshot card is when this set of saves was backed up for the **first** time, and it doesn't change afterwards; for the last time it was confirmed, see "Last backup" in the details on the right.
  "Last backup" in the main window's details panel is the time of this game's most recent backup, including ones where the saves hadn't changed.
- **⭐ = the active snapshot**: the snapshot the library treats as the latest; a game has at most one. The card with the ⭐ has a thicker border and a bold name. With a single machine, the saves on your disk came from it and the next backup is attached after it.
  The "Restore active" button in the details panel restores exactly the ⭐ snapshot (a one-click way back when saves were deleted by mistake or wiped out by a cloud sync).
- **The blue computer icon = this machine's current snapshot**: the snapshot the saves on this machine's disk came from, and the one the next backup is attached after. It isn't drawn separately when it is the same snapshot as the ⭐ (someone who only uses one machine never sees this icon);
  when this machine is behind, the two are different snapshots and this machine's current snapshot gets the icon. Other machines aren't drawn normally.
- **View by machine**: when this game has records from two or more machines, a button with a computer icon appears to the right of the search box. Click it and pick a machine: the **snapshots it has been on** (the ones it took, plus the ones it restored or caught up to)
  get a lighter background while the rest are dimmed, and its current snapshot gets a computer icon (solid blue for this machine, an outline for other machines; hover to see which machine). The button shows the machine's name ("This machine" when you picked this one), and the legend gains an entry.
  "Each machine's current snapshot" marks every machine's current snapshot without dimming anything; "No highlight" goes back to normal. One snapshot can be among the snapshots several machines have been on (for example when this machine caught up to one that another machine took),
  whereas "who took it" is always exactly one machine per snapshot. This choice only lasts while the window is open.
- **Restore an older snapshot, then play and back up again → a natural fork**: a second line grows from that point in the tree. The endings and routes of both lines coexist,
  and you can go back to either; this was built for save-scumming. Before restoring, LifeSaver automatically backs up the saves that are on disk as a
  "Pre-restore backup" snapshot, so you can always go back if the restore was a mistake.
- **Quit the game before restoring**: while the game is running, restore / catch-up / undo catch-up are blocked, because the progress in the game's memory would overwrite the files you just restored
  at the next save or on exit. Games opened directly from Steam or the desktop are recognized too (LifeSaver finds a running program with the same exe name, then checks whether it is inside this game's folder;
  if the game folder is a junction / symbolic link, the comparison uses where it really points). The message names the program.
  For a game launched from LifeSaver, LifeSaver still has to finish the exit backup after the game quits, and the game counts as running during that time; come back once it is done.
  When the same game is installed twice and both copies share the same saves (the backed-up save folder is the same, or for Unity games the registry key is the same), one copy running means the other counts as running too:
  both write the same saves. The message names the copy that is open. Deleting this machine's current snapshot and clearing the history aren't affected by the other copy.
  "Restore All / Catch up all" aren't blocked; they skip running games, list them in the result, and carry on with the rest.
- **A game with "Skip backup/restore for this game (launcher only)" checked isn't restored**: restoring to the active snapshot, restoring to a specific snapshot, catching up and undoing a catch-up
  all just show a dialog telling you to uncheck the option in the main window's details panel first. The reason: before a restore, LifeSaver has to back up the saves that are on disk (the "Pre-restore backup"),
  and a game with this option checked is never backed up at all; overwriting directly would make the current saves unrecoverable.
  The existing history snapshots are all still there, and restoring works as usual once you uncheck the option. "Restore All / Catch up all" keep skipping these games: the confirmation dialog before they start has a separate line counting the games with this option checked as skipped, and the result lists them too.
  When such a game is behind the active snapshot, launching it from LifeSaver no longer asks whether to catch up before launching; it just launches. The "N game(s) are behind the active snapshot" line above the list doesn't count them either (they can't catch up, so counting them would mean the line never goes away).
  When one is selected, the details panel doesn't show notices such as "Behind the active snapshot" or "Progress state could not be read"; and when its progress can't be read, "Restore All" doesn't raise it as a warning but only counts it in the skipped line.
- **Click any snapshot** and the column on the right shows its details ("Created", "Last backup", file count / size, note, and various status remarks).
  "Last backup" is the last time LifeSaver confirmed the saves were still this set. A few snapshots left by very early versions didn't record this time; for those the line isn't shown,
  and the first line may read "Time:" instead (backups back then rewrote the snapshot time, so it can't be said for sure that it is the creation time).
- **🏷 Name / rename**: give a snapshot a name ("Before the good ending", "Start of the villainess route"). Named snapshots are **never auto-trimmed**
  and carry a 🏷 badge in the tree (a small tag-shaped icon), so you find them at a glance. A name can't contain ⭐; that symbol is reserved for the active snapshot.
- **🔒 Lock / unlock**: another kind of protection mark; locked snapshots are never auto-trimmed either.
- **🗑 Delete snapshot**: deletes only this snapshot, and its child snapshots are attached to its parent snapshot instead. If you delete the **root** (the topmost one, which has no parent snapshot),
  the snapshots after it each become a new root: if there is only one it takes over, and if there are several the tree splits into separate, unconnected trees; the content of every branch stays the same.
  When the snapshot to delete is **locked or named**, or is a **fork point** (two or more lines branch off after it), the confirmation dialog points this out (a named one is shown by name),
  and you first have to check a box stating that you understand it will be gone for good and can't be brought back before you can click "Yes"; for an ordinary snapshot, one click on "Yes" is enough.
- **🗑 Delete branch**: deletes the selected snapshot and **the whole line** after it (other branches aren't affected). The confirmation dialog lists how many snapshots
  the line contains (and, if it contains named / locked snapshots, how many of each). **A branch containing the ⭐ snapshot or this machine's current snapshot can be deleted too**; they automatically move to
  the parent snapshot outside the branch (see "Delete buttons are at the top right" below).
- **Never auto-trim this game's history**: a switch at the top of the window. When it is on, auto-trim skips this game entirely and every snapshot is kept forever.
  You can turn it on and off at any time.
- **Dashed lines**: history left by very early versions (before 0.2.0) didn't record "which snapshot is whose parent", so LifeSaver fills it in by inferring from the time order. Inferred
  links are drawn dashed, and the hover text / side column say so as well.
- **🔍 Finding snapshots**: the search box above the tree searches by name or time. As you type, matching snapshots get an amber outline and the rest are dimmed,
  and a list of matches drops down below the box. Click an item, or pick one with ↑ / ↓, and the tree scrolls to that snapshot and its details appear on the right;
  Enter closes the list. Clicking elsewhere closes the list too, but the highlighting stays until you clear the box (click the × at the right of the box; or press Esc with the cursor in the box:
  with the list open, the first press closes the list and the next one clears the box; pressing Esc when the box is already empty closes the window).
  - Names are matched against the title line on the card: the name for named snapshots, and the backup reason for unnamed ones (such as an automatic backup or a pre-restore backup).
  - Times can be written like `09-22`, `9-2`, `9/22`, `2026-09-22` or `22:56`, or the way they are shown on the cards.
  - Several words separated by spaces must all match: `ending 08-23` finds only snapshots from August 23 whose name contains "ending".
  - Full-width characters typed with a Chinese / Japanese input method (`22：56`, `０９ー２２`) are recognized just the same; while pinyin / kana is still being composed, the raw letters aren't searched.
  - **Order of the list: matches in the name come first.** Search for `22` and snapshots with 22 in their name (such as "Level 22" or "Save no. 22") come first, while those that only have 22 in their time
    (September 22, or 22 o'clock) come after; with several words, the more of them match in the name, the higher the snapshot ranks. Within the same rank, they are sorted by time.
- **Scrolling into place on open**: once the tree has grown, the latest snapshot is often in the bottom row. Opening the window scrolls to **this machine's current snapshot** (normally the ⭐ one) and puts it in the middle;
  if it is in the deepest row, it sits at the bottom edge with its ancestry above it; if the whole tree fits on one screen, nothing scrolls. If this machine has no current snapshot yet, it scrolls to the ⭐, and failing that it stops at the most recent snapshot. It only scrolls there; it **does not select it for you**
  (so that "Restore snapshot" and "Delete snapshot" at the bottom don't point at it by default). Right after the window opens, as long as you haven't scrolled or clicked a snapshot, it keeps following when the tree is redrawn (after the background tidy-up the first time an old library is opened);
  once you have scrolled or clicked, it no longer moves by itself. When a restore, an undo catch-up or a deletion changes this machine's current snapshot, it only follows if that snapshot isn't in view.
  The **gold star button** to the right of the search box ("Go to ⭐") scrolls the view to the ⭐ active snapshot at any time without changing your selection; it is grayed out when the tree has no ⭐.
- **↔ Changing the left-to-right order**: the children of one snapshot (siblings), or the roots when there are several, are arranged by time from left to right by default.
  **Drag a card left or right** to change its place (a drag shadow follows the mouse and a vertical line marks the insertion point; you can only move it among siblings under the same snapshot (or among the roots), and dragging to the edge of the tree scrolls sideways automatically;
  Esc cancels). With a card selected, **Alt+← / Alt+→** also swaps it with the sibling next to it.
  - **Display only**: which snapshot comes after which doesn't change at all, and restores, auto-trim and everything else work as before. A parent snapshot always sits between its leftmost and rightmost child,
    so after you reorder the children the parent itself may shift a little.
  - **It travels with the library**: the order is stored in this game's progress file in the library, so two machines sharing one library see the same order, and it is carried along by export / import (on import, the package's order wins).
    If you drag during the few seconds an automatic backup is writing to the library, you're told the order wasn't saved and to try again in a moment; while the progress file can't be read, dragging isn't possible.
  - A snapshot from a later backup goes to the far right among its siblings (it is the newest). **When a snapshot is deleted, its children take its place where it was**;
    deleting a whole branch simply removes one slot; clearing the history clears the order too (if some snapshots couldn't be deleted, the order of those is kept).
  - When the tree has groups that aren't in time order (you dragged them, or a deleted snapshot's children took its place), "**Sort by time**" appears to the right of the search box;
    click it (it asks for confirmation first) to go back to time order. When the window is very narrow, only its icon is shown.

A library left by a very early version (before 0.2.0) needs nothing from you: at the first backup, or the first time you open a game's Manage branches, LifeSaver automatically links that game's old snapshots into one line by time,
and every fork after that is on record.

</details>

<details>
<summary>Details: the "match / differences" line at the top, Copy as new root, deleting, restores also restore file times, Undo catch-up and History</summary>

**1. The small text at the top: whether the saves on disk are still the same as this machine's current snapshot**

In the middle of the row at the top of the window (the row with the "Never auto-trim this game's history" switch) there is a status you can glance at any time:

- When they match it reads "**✓ Saves on disk match this machine's current snapshot (date time)**"; when they don't, it reads
  "**⚠ N difference(s) from this machine's current snapshot (date time) — X modified · Y missing**". It is small gray text and **never turns red**;
  only the sentence itself changes.
- **It always compares against this machine's current snapshot (the ⭐ one when you only use one machine), regardless of which snapshot you clicked in the tree.** Clicking another snapshot only changes the details column on the right; this line doesn't follow.
- **Hover for details**: when they match, it tells you how many files were checked; when there are differences, it lists up to 8 differing files as a sample.
  Differences commonly come from a cloud sync writing files back, another entry sharing the same save location, or you changing something by hand.
- **This is a quick check, not a byte-by-byte verification**: it only looks at file size and last-modified time and doesn't read file contents. A change copied in with a tool that preserves timestamps,
  where the size also happens to be unchanged, goes unnoticed (the hover text says this plainly too).
- **Only the files recorded in that snapshot are checked.** Extra new files in the save folder don't count as differences; that is the business of "Mismatched-save protection",
  which is a separate matter.
- `steam_autocloud.vdf` in a Steam Cloud save folder isn't checked and isn't included in the number of files checked: Steam may rewrite it when it launches the game,
  and after restoring a snapshot taken under another account it differs from the copy in the snapshot anyway (see the details under "Restoring"), so reporting it as a difference would be meaningless. This is why the number of files checked in the hover text can be smaller than the file count shown on the snapshot.
- The few files that can't be checked (the save location can't be resolved, or reading fails) count neither as matching nor as different; the hover text just adds at the end
  that N more file(s) could not be checked. So it is safer to hover and have a look.
- **It doesn't refresh in real time**: if you switch away with the window open, play a session and switch back, the numbers don't change by themselves; they are only recalculated when the tree is redrawn
  (after opening the window, restoring, deleting, naming, locking, or copying as a new root). To see the latest result, close the window and open it again.
- It is also normal for this line to be completely empty: the game isn't located on this machine, this machine has no current snapshot yet, that snapshot's file list is empty, or it contains only `steam_autocloud.vdf`, which isn't checked.

**2. "Copy as new root": start a new playthrough without cluttering the old history**

The button is at the bottom left of the window (fork icon), next to "Name / rename" and "Lock / unlock", and like them it **acts on the snapshot you have selected in the tree**
(if nothing is selected, clicking it tells you to select one first).

- It copies the selected snapshot as it is into **the root of a new tree**. **Only that one snapshot is copied**; the snapshots attached after it aren't brought along.
  **Nothing else changes**: not one snapshot of the existing history is touched, neither the ⭐ active snapshot nor this machine's current snapshot moves, and the saves on disk aren't touched. The same goes if the selected snapshot is the ⭐ one: the ⭐ stays where it is.
  The copy shares its underlying data with the original, so it takes almost no extra space. After copying, the new root appears in the top row of the tree (at the far right), is selected automatically, and is scrolled into view.
- **To continue playing from it**: click "Restore snapshot" on the new root. Only then does this machine's current snapshot change to it (and if this machine is on the active snapshot, the ⭐ follows); later backups are attached after the new root. The restore works the usual way
  (the saves on disk are backed up automatically first, and so on). If the new root's content is the same as what is on disk (you copied this machine's current snapshot and haven't changed anything on disk), the restore just writes the same content back:
  the saves don't actually change, and only this machine's current snapshot moves to the new root.
- The record of "which version of the rules it was captured with" on the new root comes from the original snapshot: when you restore the new root later and the rules have changed, you are warned as usual.
- The new root isn't any machine's current snapshot, but it is the end of a line, so auto-trim doesn't delete it.

**3. Delete buttons are at the top right**

- **"Delete snapshot" and "Bulk delete" are at the top right of the window**, not in the row at the bottom.
  At the bottom left are "Name / rename", "Lock / unlock", "Undo catch-up", "History" (star icon) and "Copy as new root" (for the middle two, see 5);
  at the bottom right are "Close" and "Restore snapshot". The snapshot details column on the right also has "Extract this snapshot's saves…" (the extracted files keep their original modified times).
- "**Bulk delete**" opens a drop-down containing the two dangerous actions "Delete branch" and "Clear history". They are tucked into the drop-down to prevent mis-clicks,
  and **"Delete branch" always asks for confirmation twice**.
- **The ⭐ snapshot and this machine's current snapshot, and the branches they are in, can all be deleted.** The confirmation dialog tells you which snapshot takes over after the deletion (the parent snapshot; if there is no parent snapshot,
  it stays empty for now and lands on the new snapshot at the next backup). If the deleted snapshot is **another machine's** current snapshot, that likewise moves to the parent snapshot;
  if it is also the active snapshot, the confirmation dialog adds that this snapshot is the active snapshot (also X's current snapshot) and says where things go after the deletion.
- **This machine's current snapshot can't be touched while the game is running**: deleting it, deleting a branch that contains it, or clearing the history while this machine has a current snapshot all require quitting the game first
  (the same applies when the progress file can't be read at that moment and it can't be told whether the snapshot is in there). Otherwise the backups after this session would be attached in the wrong place. Other snapshots can still be deleted.
- "**Clear history**" = **delete every** history snapshot of this game. Named ones, locked ones and the ⭐ one are not spared, and it also asks for confirmation twice.
  It suits clearing leftover history for a pure launcher entry, or a game you don't intend to back up any more. Two things to note: it **only clears the history records and doesn't touch the saves on disk**;
  and the disk space is only really freed after you run Settings → "Maintenance and diagnostics" → "Garbage collection" once.

**4. A restore also restores file times**

- When a snapshot is restored, each file's **last-modified time** is also written back to the time recorded in the snapshot. Games that sort save slots by time
  get the right order of that moment back. If a few files' times can't be written back, the restore still succeeds.
- For the same reason, the line at the top normally shows a ✓ match right after a restore. Old snapshots taken by very early internal versions (before May 2026) didn't record this time;
  such files get the current time when restored, and the consistency line only compares their size, not their time, so it **doesn't report false differences because of that**.

**5. "Undo catch-up" and "History"**

- "**Undo catch-up**": before catching up to another machine's progress, the saves on this machine's disk are first kept in the library. If they are the same as this machine's last backup, that snapshot is used directly;
  only if they differ is a separate "Pre-catch-up backup" stored. If you regret it, click this button to undo in one step, without searching the tree. The button is only enabled when there is a catch-up that can be undone, that snapshot still exists, and this machine isn't on that snapshot right now.
  If, at the time of the catch-up, this machine's disk had no saves that would be overwritten (for example the save folder was empty), or everything apart from a few files that couldn't be read was identical to this machine's current snapshot, or the pre-restore backup failed and you chose to continue anyway,
  then that catch-up can't keep a copy from before it and can't be undone, and the button is grayed out.
  When you delete that snapshot (or the branch it is in), the confirmation dialog points out that this catch-up can no longer be undone after the deletion. The same applies when deleting on another machine; the dialog says which machine's it is.
- "**History**" (the button with the star icon, which opens the "Active snapshot history" window): every time the active snapshot (⭐) changes to another snapshot, or to another machine, an entry is added: when, on which machine, and what was done
  (a backup, a restore, an undo catch-up, setting the active snapshot, deleting a snapshot, an automatic repair, importing a package, merging games, claiming an old machine identity, clearing the history), and from which machine's which snapshot to which machine's which snapshot (snapshots are shown by the time they were taken, and by name if they have one).
  When the same machine simply backs up again and the ⭐ moves down with it, nothing is recorded; you can see that at a glance in the save tree. To see which snapshots each machine has been on, use "View by machine".
  This record travels with the library: when a package is imported or games are merged, the records of both sides are combined. If an import changes the active snapshot and the package's records don't make clear how (for example a change on this machine was overwritten by the package),
  an entry is added as well; a change that another machine has already recorded isn't recorded again on import. Clearing the history clears the earlier records too, leaving only one entry for clearing the history;
  if another machine's library still has earlier records, they are merged back in after the two import from each other and are placed before that entry. Changes made before this version weren't recorded.
  This is a read-only record, and clicking an entry does nothing. To go back to a snapshot, select it in the save tree and click "Restore snapshot".

</details>

### Auto-trim: when snapshots pile up

Back up for long enough and snapshots pile up (many engines rewrite a config file on every launch, which produces "trivial snapshots"). LifeSaver can automatically trim some of the older snapshots according to the policy you choose (**by default it trims nothing**); whichever policy you use, **the skeleton is always kept**.

There are two policies, chosen on the "Library" card in Settings:

- **Max snapshots to keep (per game)** (this is the one used by default): for each game, only the most recent N trimmable older snapshots are kept. N is 0 by default (`0 = unlimited`), which means **nothing is auto-trimmed by default**. To have it trim, enter a number, or use the time-gradient retention below instead.
- **Time-gradient retention** (check "Use time-gradient retention instead (GFS: dense recent, sparse old)"): everything from the last 24 hours is kept; then 1 per day for the next 7 days; then 1 per week for the 5 weeks before that; then 1 per month for the 12 months before that; of anything older, only the very oldest snapshot is kept (the skeleton is still never deleted). This keeps more than a year of history in very little space (identical content is stored only once, so old snapshots take almost no extra space).

Whichever policy you use, these are **never deleted automatically**:

- 🏷 **Named** snapshots and 🔒 **locked** snapshots;
- **Fork points** (snapshots from which several lines grow in the tree) and **the end of every line** (except ends that are a "Pre-restore backup": unlocked ones are trimmed as usual, see the details below);
- **The first snapshot of each line after a fork**, and **every root** when there are several;
- The ⭐ **active snapshot**, and **every machine's current snapshot**;
- 🔙 **The snapshot that Undo catch-up needs**: the "Pre-catch-up backup" kept before catching up to another machine's progress (or, when the saves on disk were the same as this machine's last backup, that snapshot).

In other words, auto-trim only deletes, according to the policy, some of the unnamed snapshots in the **middle** of each line, plus unlocked "Pre-restore backup" ends; your fork structure and your named and locked snapshots are always there. The top of the Manage branches window shows when the last auto-trim ran and how many snapshots it removed.

To keep a particular game from being auto-trimmed, turn on "Never auto-trim this game's history" at the top of the Manage branches window.

<details>
<summary>Details: the settings travel with the library, and the fine print of what is kept</summary>

- The settings for these two policies **travel with the library**: they are stored in `settings.json` in the library's root, so two machines sharing one library agree automatically, and importing a package replaces them wholesale with the package's.
- **The first snapshot of each line after a fork** and **every root when there are several** aren't trimmed because their left-to-right order can be changed by dragging (see "Manage branches"): if auto-trim pulled one out, the snapshot after it would take its place and that line would jump to the far right among its siblings.
- Ends that are a "Pre-restore backup" are trimmed as usual (when the restore really did move files away, the snapshot gets locked and is then not trimmed). If a fork is only held up by one such "Pre-restore backup", it stops being a fork once that snapshot is trimmed, and the first snapshot of the other line may then be trimmed next time as well.

</details>

### Folders, hiding and the recycle bin

In the sidebar you can create folders to group games (a game can be in several folders at once). A game you don't want to see in the list can be hidden, and it is still backed up. A deleted game first goes to LifeSaver's own recycle bin (at the bottom of the sidebar; not the Windows Recycle Bin): it is merely put away from the list, the game's own files and its backups aren't touched, and you can bring it back at any time.

<details>
<summary>Details: folders, smart folders, hiding, the recycle bin</summary>

- **Your own folders**: the "Folders" button at the far left of the search row opens the sidebar on the left. The first button in the sidebar header (a folder with a plus sign) creates a folder. A game can belong
  to several folders at once (like Steam collections): right-click the game → "Folders" → check where it belongs. **Folders can be reordered by dragging**
  (a drag shadow follows the mouse and a line shows where it will land; on release it slides into place). Right-clicking a folder lets you:
  - **Pin**: pin it to the top of the list (a pin icon appears to the right of the name). Pinned folders are only sorted within the pinned group, and dragging doesn't unpin them.
  - **Lock (disable dragging)**: a locked folder **can't be dragged** (a lock icon appears to the right of the name), which keeps a slip of the hand from messing up the order;
    right-click again and choose "Unlock (allow dragging)" to undo it.
    **Right-clicking** the lock button in the sidebar header gives you a master switch, "Lock all (disable dragging for all folders)": one click stops all folders from being dragged (it doesn't change each folder's
    own lock setting; while it is on, every folder shows the lock icon). Leave it on once the order is right and you never have to worry about dragging by accident.
  - **Edit**: change the name and the grouping rule (see below) in one dialog.
- **Smart folders (grouping by directory)**: when creating a folder, just **fill in a grouping rule** in the dialog (left empty = an ordinary folder).
  Write a few **parent directories** (one per line, such as `D:\Galgame`; lines starting with `#` are comments), and every game installed under those directories is added
  in one go; a circular-arrow icon appears to the right of the name.
  The rule is stored on the folder: after adding new games later, select the folder and click the circular-arrow button in the sidebar header (or right-click → "Re-run grouping rule") to run it again, and
  newly matching games are added (saving the folder after editing its rule runs it once too). Games you removed by hand (right-click the game → "Folders" → untick the folder) are not added back by a re-run;
  tick them again by hand if you want them back. If you have removed many and want a fresh start, create a new smart folder with the same rule, then delete the old one and rename the new one to the old name.
  If a game the rule added is no longer under the rule's folders (the game moved, or you changed the rule), the re-run lists it and asks whether to "Remove" or "Keep" it; games you keep are not asked about
  again (closing the question with Esc means "not now": you'll be asked again on the next re-run). Games you added by hand that were never under those folders are left alone. After moving to another machine, the rule still recognizes the same set of
  games (it matches against each machine's install paths recorded in the library); if the path really has to change, add a new line to the rule and comment out the old one.
  An ordinary folder can also be turned into a smart folder: select it and click the pencil button in the sidebar header (or right-click → "Edit folder (name / grouping rule)…") and fill in a grouping rule.
- **Hiding**: right-click → "Hide this game". The game disappears from "All games / Uncategorized" but is still visible in the folders it belongs to and in the sidebar's "Hidden" view,
  and it is still backed up. This suits games you have finished and don't want to see, but still want backed up.
- **The recycle bin**: deleting a game sends it to the recycle bin by default (its backup data is intact and it can be brought back at any time); only checking "Delete permanently" in the dialog really
  removes its snapshots. Games in the recycle bin take no part in backup / restore and don't show up in any folder.

</details>

---

## Moving to another machine, and using two machines

### Exporting and importing packages

**Export**: Settings → "Backup & migration" → "**Export package...**" → pick where to save → optionally set a password (you type it twice) → you get a `.lsbak` file that contains the whole library.

- After the export is written, the whole file is read back and checked, and the export only counts as successful if that passes, so only complete packages ever appear at the destination.
- **If you forget the password, the file can never be opened again**: LifeSaver keeps nothing that could recover a password. Write the password down somewhere other than this machine.

**Import**: Settings → "Backup & migration" → "**Import package...**" → pick the `.lsbak` → (enter the password if it is encrypted) → confirm.

- **An import replaces everything; it does not merge**: the library is replaced entirely by the one in the package. Games and snapshots that this machine has and the package doesn't are gone after the import. The confirmation dialog lists one by one what would be lost, and you have to check a box before you can click "Import and replace".
- **A backup is made automatically before importing**: LifeSaver first exports this machine's current library as a "pre-import backup" into `.ls-import-backups\` inside the library folder (next to `Admin`; clicking "here" in the confirmation dialog opens it), and keeps the most recent 5. If you imported the wrong thing, import that backup and everything is back.
- After the import, LifeSaver restarts automatically; the new library only takes effect then. You can't import while a game launched from LifeSaver is still running; close the game first.
- Each game's install location on this machine is kept. This machine's current snapshot is kept too, as long as it is still in the package (if it isn't, it is removed together with the other snapshots that exist only on this machine; the confirmation dialog lists them). Paths such as `%roaming%` in the backup rules switch to this machine's automatically.

**Only import packages you exported yourself or got from someone you trust** (the confirmation dialog gives the same advice).

<details>
<summary>Details: the read-back check, every step of an import, how packages from elsewhere are vetted, when you can't import, importing and restoring</summary>

**Export**: Settings → "Backup & migration" → "Export package..." → pick where to save → optionally set a password (you have to **type it twice** to confirm, to guard against slips: an encrypted package with a mistyped password can never be decrypted) → a `.lsbak` file is produced (encrypted with AES-256-CBC + HMAC). The export writes a temporary file first and only renames it to the final name once everything has succeeded, so only **complete packages** can ever appear at the destination; a power cut or a full disk partway through doesn't leave half a package behind.

- **The whole file is read back and verified after writing** (the same mechanism as automatic export): once written, the package is flushed to disk and then read from start to finish and checked (an encrypted package is checked with the password); only if that passes is it renamed to its final name.
  The progress dialog gains a stage "Reading back the package just written to verify it… N%", which takes a few seconds to a few dozen seconds longer for a big library. If it fails, the export is reported as failed: the package isn't kept (it has been deleted; if it can't be deleted, the message names it,
  so delete it by hand and don't use it as a backup), and an existing file with the same name isn't touched. The message says the package was read back in full after it was written and failed verification, and lists the possible causes (a problem with the destination drive, the drive was just unplugged, it can't be read right now,
  or the data read from the library while packing was bad); the exact cause is in the log. Try exporting to a different location; if that fails too, check that drive, and run "Verify integrity" in Settings.
- **What if you forget the password**: nothing can be done. As with automatic export, **the password can't be recovered**. If you forget it, the exported file can never be opened again; LifeSaver keeps nothing that could recover a password
  (the dialog where you set the password says so too). Write the password down somewhere other than this machine.

**Import**: Settings → "Backup & migration" → "Import package..." → pick the `.lsbak` → (enter the password if it is encrypted) → after you confirm, LifeSaver:

1. First **exports this machine's current library as an automatic pre-import backup** (into `.ls-import-backups\` inside the library folder, next to `Admin`; the most recent 5 are kept automatically). If you imported the wrong thing you can always undo it: just import the backup from there.
   In the confirmation dialog you first have to check "I understand my current library will be replaced entirely by the package's; the backup from before the import is here — import it back to restore it" (when something would be lost, the first half reads "I understand the games and snapshots listed above will be removed") before you can click "Import and replace";
   clicking "here" opens that folder. When this machine's library is empty there is no such checkbox (there is nothing to replace, and no backup is made).
   This backup is also read back in full and verified after it is written: **if it fails, nothing is imported this time** and the library stays as it is (replacing the whole library at such a moment is too risky, since the backup is on the same drive as the library),
   and the message suggests running "Verify integrity" in Settings and checking that drive before importing again. If the backup itself couldn't be made (for example the disk is full), you are asked whether to import anyway, and you first have to check "I understand my current library will be replaced entirely, and there is no backup this time" before you can click "Yes" (in this dialog, pressing Enter doesn't choose for you; click "No" or press Esc and nothing is imported).
2. Replaces this machine's library wholesale with the one in the package. Each game's install location on this machine is kept (see below), and if the package carries no folder information, the folder structure you built on this machine is kept in place too; the library-level settings `settings.json` are replaced wholesale with the package's, and the machine roster `machines.json` is merged with this machine's (the union of both). The library's ID, `library.json`, is replaced with the package's too (packages exported by older versions don't have one, so a new ID is generated during the import).
   Every file of the new library is flushed to disk before the old, pre-import library is deleted, so a power cut during the replacement can't leave you with "the new library never reached the disk, but the old one is already deleted".
   When the library is on a FAT32 / exFAT drive, this only lowers the risk; and the old library is kept until the next start before it is deleted (the first start after the import takes a little longer, with no progress shown during that time)
3. **Restarts LifeSaver, without an option to postpone** (there is no "restart later"; the new library only takes effect after a restart)

If a game launched from LifeSaver is still running, the import is refused; close the game first and then import.

**See clearly what would be lost before importing**: an import replaces the whole library. After you pick a package, LifeSaver first reads the list of games in it (without unpacking; a few seconds),
and the confirmation dialog **names them one by one**: games that exist only on this machine and not in the package (removed together with their snapshots); for games on both sides, snapshots that exist only on this machine and not in the package
(for example backups made on this machine after the package was exported); and whether folders and library-level settings will be replaced by the package's or this machine's will be kept. When something would be lost, you have to check a box before you can click "Import and replace".
If the package is incomplete or damaged, or needs a newer version of LifeSaver to be written, you are told at this step that it can't be imported, before a full-library backup is made for nothing.

**The confirmation dialog first says what the package is**: the first line says which machine exported it and when (shown in this machine's time zone), what kind of export it is (manual export / automatic export / pre-import backup), how many games and snapshots it contains, how big it is, and whether it was exported from this library; the second line says how many games and snapshots this machine has now. If this machine exported it, it says "this machine"; for another machine it uses the name in the library's machine roster, or else the name recorded in the package. Packages exported by an older version didn't record any of this, and the line says so.

**When importing a package from the same library would lose something, the dialog first says which case it is.** LifeSaver compares the export time and the exporting machine recorded in the package with when, and on which machine, each snapshot that would be lost was taken:

- **The package is behind**: everything that would be lost appeared on this machine after the package was exported (for example, you played a few more times after exporting).
- **Each side has something new**: the package has snapshots this machine doesn't, or some of what would be lost was taken on another machine and may not have reached the machine that exported the package yet. If this machine exported the package, this case doesn't apply: whatever wasn't in the package then only reached this machine later, so it counts as "the package is behind".
- **The package is missing something**: some snapshots were on the exporting machine before the export, yet the package doesn't have them (they may have been deleted on that machine, or cleaned up by its retention policy). Those games and snapshots are marked "(should be in the package)" in the list. For example, machine A cleaned up 5 old October snapshots of "Game A" under its retention policy and then exported, while machine B still has those 5: when B imports, the dialog says the package is missing something and lists "Game A: 5 (should be in the package)".

When it can't tell (a package exported by an older version, the records of those snapshots on this machine can't be read, or a snapshot that would be lost is under another game in the package, for example after games were merged), the list is shown the way it always was. Snapshot times follow the clock of the machine that took them; if two machines' clocks are far apart, snapshots taken right around the export time may be put in the wrong case. That only changes the opening sentence; the list of what would be lost is not affected.

**Keep the newest automatically exported package from before the import**: when importing a package from the same library would lose something and this machine has automatically exported this library, the dialog has an extra checkbox (checked by default). If it is checked when you import, in each automatic export destination the newest package this machine wrote for this library is kept: it is not cleaned up automatically and doesn't count toward "Keep". If you find saves missing after the import, you can import it back. When you no longer need it: Settings → "Backup & migration" → "Automatic export"; under that destination it says "N old package(s) kept from before an import", and you click "Let these be cleaned up…" (see "What is and isn't deleted" under "Automatic export"). The pre-import backup (`.ls-import-backups\`) is still made as before; the checkbox keeps the copy in the automatic export destination (a cloud folder, for example).

**Importing and automatic export**: if the package was exported from the library you have now (judged by the library ID in the package; manual and automatic exports both count, and so does a library that was moved or that had its own packages imported in between), automatic export stays in the same group after the import, and old packages are cleaned up according to "Keep" as usual (except when the package has no games at all, or LifeSaver can't be sure which library this is right now: then automatic export starts a new group after the import, and the earlier packages are no longer cleaned up automatically). A package from a different library, a package exported by an older version (it has no library ID), a package whose library ID is damaged, or a library on this machine that has no usable library ID right now: all of these are treated as a different library. Automatic export then starts a new group after the import, and the packages this machine automatically exported for this library before are no longer cleaned up automatically (you can see them under Settings → "Backup & migration" → "Automatic export"; delete them yourself if you don't need them). For example, when two machines import each other's packages back and forth, the first import is treated as a different library; after it, both sides have the same library, and every later import either way counts as the same one. When this machine has automatically exported this library (and still has packages on record), the last sentence of the confirmation dialog says which case it is: for a package treated as a different library, it gives the reason; for the same library with nothing to lose, it says automatic export keeps cleaning up old packages as usual (not in the two exceptions above).

**Only import packages you exported yourself or got from someone you trust** (the confirmation dialog gives the same advice). LifeSaver can't check the save data inside a package for you. What it can vet for you is what the package records **under this machine's name**: this machine's ID is no secret (every package you share contains it), and someone else can write it into a package.

The first step of an import consults this machine's export ledger; only when the ledger has a package of this size is the SHA-256 of the whole package computed (a big package has to be read one more time; the progress dialog shows the progress). The ledger is in the config folder (`own-packages.json`): a manual export, a pre-import backup and an automatic export are each entered only after the read-back verification has passed.

- **On the ledger** (exported by this very machine and not one byte changed): imported as is.
- **Not on the ledger** (given to you by someone else, exported on another machine, exported before upgrading to this version, or changed after export), or **located on a network location** (a NAS, a shared folder, a mapped drive: the server side can swap the content, so what is hashed and what is unpacked aren't necessarily the same data, and the ledger isn't consulted; to import it as your own package, copy it to a local disk first): what the package records under this machine's name is treated as coming from elsewhere, and the completion dialog spells out what was changed about install locations and snapshots:
  - **Install locations**: vetted one by one, the same way as when claiming a machine identity. Ones that look like a game folder are accepted; network shares, system / user folders, whole drives and forms that can't be recognized are not, and those games show "Not located on this machine" after the import. The completion dialog names them (at most 8); for one that really is installed there, right-click → "Locate on this machine…".
    Only an .exe inside the game folder is carried over as the launch program (at launch, the main program is looked for inside the game folder; if it is wrong, choose it again under "Paths / rules").
  - **Snapshots**: ones marked as "taken on this machine" for which this machine has no identical snapshot (this machine's snapshot must also be marked as this machine's, be in the same game, come from the same backup, and write the same files on restore; differences in note, name, lock or no-change refresh don't matter) are changed to unknown origin and are restored like snapshots taken on another machine (see the confirmation dialog below).
  - The previous versions a loader would fall back to when a file is damaged (`meta.json.bak`, `.tree-state.lsdb.bak`) are deleted: a normally exported package doesn't contain them (this is only noted in the log).
  - **Data blocks**: each block is read, and blocks whose content doesn't match their name aren't imported (the package is damaged or has been altered). If this machine's library has a good copy of the same block, it is filled in from there (the completion dialog says separately how many were filled in, and suggests running "Verify integrity" on the machine that exported the package); for those that can't be filled in, the completion dialog says how many were lost, the files that use them will be missing when restored, and everything else is unaffected.
    For a big package this step takes a while; the progress dialog shows the progress. If the total unpacked size of the data blocks is abnormally large (more than the larger of 64 GB and "the compressed size of the data blocks in the package × 64"), the import is refused and the original library is untouched.

Whatever kind of package it is, install locations that this machine has on record and can find right now are kept as this machine's (along with the launch program). So importing your own package back changes nothing; and when two machines pass packages back and forth (to this machine, a package exported by the other one comes from elsewhere), what was located here isn't affected either.
Only locations that can't be found right now (an external drive that isn't plugged in, a NAS that is off) are vetted as described above, and ones on a network share have to be located again; snapshots taken here that are no longer here (for example because they were auto-trimmed) count as unknown origin.
For a game whose current snapshot on this machine wasn't taken by this machine (taken on another machine, or stripped of its mark on import), every file is really read during a backup (the hashes in that snapshot's list aren't reused: the package wrote them), which is a little slower for big saves. A file held by another program at that moment is carried over from the previous version if its size and modified time are both the same as in the previous version (this isn't counted as a read failure; exceptions that are still really read: strict hash mode is on, the saves are on a network location, the modified time is less than 2 seconds from that snapshot, or the previous version's data blocks are no longer in the library); if they don't match, a read failure is reported and the previous version is kept. In both cases the new snapshot doesn't count as taken on this machine. Once this game's saves change and can be read, and a new snapshot is made, things are back to normal.

The ledger exists only in this machine's config folder; it doesn't go into the library or into packages (automatic export packages included). Its job is to prove "this package was made by this machine"; if it were inside the package, whoever built the package could write anything they liked. Each entry is recorded together with this machine's ID at the time of export: after you claim an old machine identity, packages exported before the claim are treated as coming from elsewhere. If you want to keep the ledger across a Windows reinstall, see "A new machine, or a reinstalled Windows". If the ledger is lost or can't be read at that moment, every package is treated as coming from elsewhere, and importing works as usual.
Opening a library folder someone gave you directly with "Switch to another library…" **skips this vetting** (there is no import step). For someone else's library, please use import.

After importing a package someone gave you, restoring a snapshot in it that was taken on another machine brings up a "Confirm external write" dialog: locations to be written outside the game folder and your user folder, and any **program files** to be written
(`.exe`, `.dll`, scripts, shortcuts, installers, Office documents with macros… wherever they would be written; ones identical to what is already on this machine's disk aren't listed), are listed first, and clicking "No" writes nothing.
This dialog comes **before** the "Pre-restore backup" is taken: if you click "No", not even the pre-restore backup is taken (so the locations named by the package aren't read into the library first); after you click "Yes", it is worked out once more just before the actual write, and anything new is asked about again.
At most 8 program files are listed, the most important first; beyond that the dialog says how many more there are and of what kinds. Saves are almost never files of this kind. If you see program files listed in the dialog, click "No" unless you know exactly what they are and trust where the package came from.

When restoring a snapshot **taken on this machine**, if the content to be written really is a runnable file such as a program or a script, and it differs from what is on disk now (or isn't on disk), you are asked first as well ("Confirm writing runnable files"). If your backup rules include such files anyway (for example you back up the whole game folder), just continue. If you have imported a package someone gave you and can't explain why they differ, don't write them: data blocks are stored by hash, and the content in a snapshot may have been swapped. If you don't write them, this restore is cancelled entirely and no saves are written either.
Saves whose extension merely happens to be `.sys`, `.pps` or the like (the content isn't a program) aren't asked about, and neither are `.inf` and `.reg`. If the main window is put away in the tray during a restore-all, the question can't be asked; games that would need it are skipped and named in the summary.

**You can't import while the library is on a network location**: when the library is on a NAS, a shared folder or a mapped network drive, clicking "Import" explains this on the spot and changes nothing
(an import replaces the whole library, and if the network drops partway through, there is no guarantee the original library can be put back complete). To import, first move the library (Settings → "Library" → "Move elsewhere…") or switch ("Switch to another library…") to a folder on an internal drive of this machine,
then import; if you use "Switch to another library…", the current library on the network location stays there as it is.
**You can't import while the library is in a cloud sync folder either**: an import replaces the whole library, and the sync client may lock files partway through, upload half-written files, or replace files with online-only placeholders,
so there is no guarantee the original library can be put back complete if something goes wrong. Clicking "Import" explains this on the spot and changes nothing. To import, first follow the reminder in the main window and move the library to an ordinary folder on an internal drive ("Move elsewhere…", see step 2), then import.
**You can't import while the library is on an external drive either**: if the drive is unplugged or disconnects partway through, there is no guarantee the original library can be put back complete; again, move it to an internal drive first and then import.
(A library inside LifeSaver's install folder doesn't block importing, but please move it away soon all the same.)

After an import, **all path variables in the backup rules are resolved again automatically** to the new machine's paths (for example `%roaming%` switches by itself from `C:\Users\OldName\AppData\Roaming` to `C:\Users\NewName\AppData\Roaming`).

Importing and restoring (see "Restoring"):

- Files moved away by a restore are stored in snapshots and travel with the library: if the imported package contains those snapshots (for example the same library was exported and then imported back), they are still there after the import; if not, then like everything else in the library they only exist in the pre-import backup, and to get them back you import that backup.
- After an import, the rule coverage recorded by every snapshot in the package no longer counts as this machine's (the same goes for importing your own package back): restoring them only writes files back and moves nothing away. Only a snapshot that has become this machine's current snapshot, and was then backed up once with the game closed without a new snapshot being added, gets it back; the rest stay write-back-only (see the details under "Restoring").

</details>

### A new machine, or a reinstalled Windows

When you **move to another machine** (or have reinstalled Windows):

1. Export a package on the old machine (see the previous section; a package left by "Automatic export" works too);
2. Install LifeSaver on the new machine and import that package;
3. After the import, LifeSaver restarts automatically. If this machine hasn't located any game in the library yet, the "**Claim old machine identity**" dialog appears and asks which machine in the library this one is. If you reinstalled Windows, select the original machine and click "**Claim this one**", and the game locations it recorded are taken over in one go. If this really is a new machine, click "**None of these — this is a new machine**" (never claim an old machine that is still in use; a wrong claim can't be undone). If you click "Not now", nothing is backed up or restored until you answer.
4. Locate the games on this machine once: on a new machine where you clicked "None of these", every game in the library is "Not located on this machine" and hidden by default ("Playable on this machine" on the toolbar is checked by default), and a notice at the top of the main window says "N game(s) not yet located on this machine". The easiest way is "Import games" → "Scan folders for batch import…" over the folders where this machine keeps its games; whatever matches is paired up automatically. For the rest, click "**Show them**" on that notice to make them visible, then right-click each one → "**Locate on this machine…**" and pick its install folder on this machine (if it is installed at the same location the library has on record, the dialog is already filled in for you). On a machine that claimed an identity, only games that have moved need a right-click → "Relocate on this machine…".

Paths in the backup rules (such as `%roaming%`) switch automatically to the new machine and the new Windows user, and the saves still end up where they belong.

If the library is on another drive and survived the Windows reinstall, there is no need to import: Settings → "Library" → "Switch to another library…", pick it, save, and after the restart you are likewise asked which machine in the library this one is.

<details>
<summary>Details: how to choose in the claim dialog, "Not now", how a claim is vetted, and the two files to keep before reinstalling</summary>

LifeSaver **doesn't block backups by computer name / Windows user**. When you bring a library to a new machine and open it, what you see is the "Claim old machine identity" dialog at startup, asking which machine in the library this one is.

- **Windows was reinstalled / the config was lost**: LifeSaver treats this machine as a "new machine". When it opens the old library, **the "Claim old machine identity" dialog appears at startup** and asks which machine in the library this one is. The candidates are listed by machine name, each with the number of its paths that exist on this machine. Select one and click "Claim this one" → the locations it recorded for this machine are taken over in one go. Only "None of these — this is a new machine" is remembered so that you aren't asked again; "Not now" (or Esc) just skips it this time.
  **Until you answer, nothing is backed up or restored, and no snapshot is deleted in Manage branches**: after clicking "Not now" (also after a restart), clicking back up, restore, catch up or "Set as the active snapshot", or restore / undo catch-up / delete snapshot in Manage branches, brings the dialog up again. Once you answer (claim, or "None of these"), the action goes ahead; with "Not now" it isn't done this time.
  Launching a game also asks first (not for games with "Launcher only" checked). With "Not now" the game still launches, but you aren't asked about being behind and nothing catches up. The automatic backup on exit, the global hotkey and the quick backup in the tray are skipped during this time (each tells you so). Browsing, locating games, importing and exporting work as usual.
  The reason: until you confirm, this machine is using a new identity, and backups and exported packages made during this time (automatic exports included) are recorded under it; after a claim, what is inside those packages can't be changed.
  If the library has no other machine to claim (for example you switched to a different library), backups and restores work as usual for now, and you are asked again after switching back to a library that has other machines. If some games can't be read right now and weren't loaded (a notice at the top says so), the question is held back and you are told to restart.
  **A candidate is only pre-selected for you when the machine name recorded in the library is the same as this machine's** ("Claim this one" is emphasized). If the machine name has changed and some paths can be found on this machine, neither button is emphasized; look at the paths listed under that candidate, select it yourself and then claim. If not a single path can be found, "None of these — this is a new machine" is emphasized (after clicking "None of these" you can still claim with "This is the original machine…" described below). When selecting a candidate shows "This candidate is probably not this machine", that refers to the paths this machine checked and found gone; if you know for certain it is this machine from before the reinstall, claim it anyway.
  A claim is vetted entry by entry: locations recorded as system / user folders (Windows, Program Files itself, the user folder itself, Documents, Desktop…), whole drives, or forms that can't be recognized aren't taken over, and those games stay "Not located on this machine" after the claim; for one that really is installed there, right-click → "Locate on this machine…". A game installed directly one level below the root of the system drive (`C:\SomeGame`) falls into this group too. Only an .exe inside the game folder is carried over as the launch program, nothing else (at launch, the main program is looked for inside the game folder; if it is wrong, choose it again under "Paths / rules"). The message after a claim goes through it item by item: how many were recovered, how many can't be found on this machine right now (they work once the external drive is connected), how many weren't taken over, and how many lost their launch program. If you located a game on this machine before the claim, the drive wasn't plugged in at the time of the claim, and that machine's record isn't taken over, the location you set on this machine is kept.
  The identity is switched only at the very end of a claim: the vetted locations are first written into the library and read back from it to check, and only if they match does this machine become that machine. If they can't be written or don't match when read back (the library has damage, can't be read right now, two directories record the same game, or the library hasn't finished converting from the old format, which one restart completes), nothing at all is done, the identity doesn't change, and you are told it didn't work (if a file is held by another program, try again in a moment). If some games can't be read right now and weren't loaded (held by another program, or no permission; a notice at the top says so), you can't claim; restart first. Files that are merely damaged and can't be loaded don't block it.
  Snapshots backed up on this machine before the claim (under the new machine's identity at the time) also count as taken on this machine after the claim and are treated like the ones taken afterwards (if a few happened not to be changeable at the time, they are fixed at the next start; not if you imported in between). In a package exported before the claim (or exported by another machine after importing from it), those snapshots still carry the new machine's identity: on import, the ones this machine also has still count as taken on this machine; the ones it doesn't have count as taken on another machine. In such a package, the active snapshot and current snapshots recorded under the new machine's identity also count as this machine's on import (you aren't asked to "catch up" to your pre-claim self); game install locations recorded under it are dropped on import (so the claim dialog doesn't gain an extra machine whose "paths are all on this disk"). Only if that identity is still in use somewhere else after the claim (for example the pre-claim config was copied to another machine), and the package shows it, does it still count as that other machine.
  Games installed on a NAS / shared folder (`\\…`): when listing candidates, LifeSaver doesn't go and check whether those locations exist; the line says there are N more on network shares (not checked), or that every path is on a network share (not checked). When you select that candidate, the dialog has an extra item "These are all my own NAS / machines, OK to connect to after claiming: \\NAS (N game(s))". Make sure it names your own NAS; only after checking it can you click "Claim this one" (after the claim LifeSaver will connect to those machines, and when Windows connects to a share it sends a hash of this machine's login credentials, which is why you are asked to agree by name). At most 3 are listed (by number of games); games on machines that aren't listed aren't taken over and have to be located one by one after the claim. A NAS with non-ASCII characters in its name isn't listed or taken over. Ones mapped to a drive letter (`Z:`) are checked and taken over as usual; one that isn't responding right now (a NAS just waking up) counts as "not checked", rather than being reported as having no existing paths.
  You can also do this at any later time: click "**This is the original machine…**" on the "N game(s) not yet located on this machine" notice, or the button of the same name in the pop-up of the ⚠ button on the toolbar (Issues that need attention); there is no entry for it in Settings. ⚠ Only claim when the old machine is no longer in use. With a cloned disk, or while the old machine is still in use, don't claim: two machines would collide on the same identity. The machine identity is stored in `%LocalAppData%\LifeSaver\config.json`, and the ledger of packages this machine has exported is in `own-packages.json` next to it (see "Exporting and importing packages"). Back up these two files before reinstalling Windows and put them back in place afterwards, and you can skip this step entirely; packages you exported earlier are also still recognized when imported back.
- **Games not located on this machine are grayed out** (the launch / back up / restore buttons are disabled), and a notice appears at the top. The "**Playable on this machine**" switch on the toolbar (on by default) hides them all. **If it feels like "games have gone missing" after an import, look at this switch first.**
- Once a game is installed on this machine: right-click → "**Locate on this machine…**" → pick the install folder on this machine, and it is usable again at once. If the location on record in the library also exists on this machine and looks like a game folder, the dialog is already filled in for you, with a note under the folder box saying that the folder above is the location recorded in the library and may not be the one on this machine; check it before you click "Locate" (the note goes away once you change the folder). System / user folders (Windows, Program Files itself, the user folder itself, Documents, Desktop…) and whole drives are never filled in for you.
- In a library written, or a package exported, by a very early version (before July 2, 2026), games don't have install locations recorded per machine: after opening, they all count as "Not located on this machine" at first. Locate them one by one with "Locate on this machine" (mostly already filled in; one click), or run "Import games" → "Scan folders for batch import…" once: Steam games are paired up automatically by AppId, and the rest are confirmed one by one in a picker (the reason shown is "Same as the install path recorded in the library").
- **Even easier: just scan.** If a game found by "Import games" → "Scan folders for batch import…" matches an existing entry in the library (same Steam AppId / very similar folder content), it is **linked automatically** to that entry; when LifeSaver isn't sure, a **picker** lists all candidates (sorted by similarity, searchable), and you can also choose "None of these — add as new game".
- `%variable%` paths in rules are resolved again for the current Windows user (`%roaming%` lands in the current user's folder by itself), so the saves still end up where they belong after a change of user.

</details>

### Two machines sharing one library

**A desktop and a laptop can share one library**: machine A exports a package and machine B imports it, and after playing it goes the other way. **A exports to B after playing, and B exports to A after playing.** There is no automatic sync; it works by exporting and importing back and forth. Each machine has its own machine identity, and the install locations of the same game on the two machines are recorded separately and don't overwrite each other.

**The first time B imports A's package**: if B hasn't located any game in the library yet, B also shows the "Claim old machine identity" dialog after the restart, listing A. B is not A, so click "**None of these — this is a new machine**" and then locate B's games once (see step 4 of the previous section). **A is still in use, so never claim A on B**: the two would collide on the same identity, and a wrong claim can't be undone.

**A few terms**: each game has one **active snapshot (⭐)**, the one the library treats as the latest; each machine also has its own **current snapshot**, which says which snapshot the saves on its disk came from. When a game has been located on this machine and the active snapshot isn't this machine's current snapshot (and that snapshot is in the library and usable), this machine is said to be "**behind**" on that game.

**What happens when a machine is behind**: "N game(s) are behind the active snapshot" appears at the top of the list, and the game's details panel shows a "Behind the active snapshot" card (with "XX's current snapshot · …" below it) and a "**Catch up to XX**" button. Launching or backing up the game also asks you once first, with three choices (a restore only asks about two: restore to the active snapshot, or restore this machine's current snapshot):

- **Catch up**: replace the saves on this machine's disk with the active snapshot (the other machine's latest progress). Before catching up, the saves on this machine's disk are first kept in the library (if they can't be kept, you are asked whether to catch up anyway); to switch back, click "**Undo catch-up**" in Manage branches.
- **Use this machine's saves and set them as the active snapshot**: for when you don't want to catch up and want this machine's saves to count. The saves on this machine's disk are backed up first and then set as the active snapshot; the other machine is told it is behind after its next import.
- **Just this once** (launch as is / back up only): don't decide yet. The active snapshot doesn't change, this backup is stored on this machine's own branch, and you are asked again next time.

**An example**: on Friday you launch the game from LifeSaver on desktop A, play up to chapter 5 (backed up automatically on exit) and export a package. On Saturday laptop B imports that package (the game is already located on B), and the game is now behind on B. Click "Catch up to A": the saves that were on B's disk are stored in the library first and then replaced with A's chapter 5. B plays up to chapter 6 (again launched from LifeSaver) and exports; on Sunday A imports, is behind, catches up, and continues from chapter 6.

It is fine if both machines have changed the same game's saves: before catching up, the saves on this machine's disk are stored in the library first, and both lines are in the save tree. But an import removes the snapshots that this machine has and the package doesn't (the confirmation dialog lists them), so **export to the other machine as soon as you finish playing**.

<details>
<summary>Details: the three choices when behind, when a catch-up doesn't write everything, the states shown on the card, Restore All / Back up all, settings that travel with the library</summary>

**What you are asked when you change machine / Windows user**: the thing that really stops you for a moment is **progress**. When this machine is behind the active snapshot, launching the game, clicking "Back up now" and clicking "Restore active" each ask once first. At launch the choices are "Catch up to XX, then launch / Launch with this machine's saves and set them as the active snapshot / Launch as is, just this once"; when backing up they are "Catch up to XX instead / Back up and set as the active snapshot / Back up only". When this machine's disk has no saves yet, the last two don't appear and only "Catch up / Cancel" remain, because there is nothing to continue from. For a restore the choices are "Restore to the active snapshot (XX, time) / Restore this machine's current snapshot (time)": the first is catching up; the second writes this machine's current snapshot back to disk, and it is offered even when the disk has no saves (that is exactly when you need it, because the saves were lost); it is only missing when this machine has no current snapshot yet or that snapshot can't be read.

If you chose "Catch up to XX, then launch" and the catch-up didn't write everything back (for example a file was held by another program), the game doesn't launch right away: you are first asked "Launch the game anyway?", with the reasons and the number of files that weren't written back.
If part was written back, the disk holds a mix of both sides' saves, and the game no longer counts as behind (the banner no longer offers to catch up, and the next launch doesn't ask about catching up either; if files weren't written back because they were in use, permission was missing, the disk was short of space or the like, you are still reminded before later launches, see the details under "Restoring"). If you don't want to play like that, click "No",
deal with the cause (for example close the program holding the file, or free up disk space), click "Restore active" to write what was missing, and then launch. If nothing at all was written back, nothing on disk has changed and the game is still behind; launching now is the same as not having caught up.

If you chose "Launch as is, just this once" / "Back up only": this backup is stored on this machine's own branch (if this machine has never backed up this game before, the snapshot is labeled "Local original saves"), and the active snapshot **doesn't move**; it is still the other machine's current snapshot, and you are asked again at the next launch. To make this machine's saves the active snapshot, choose the option that sets them as the active snapshot: the saves are backed up first, the resulting snapshot is set as the active snapshot, and the other machine is told it is behind after its next import.

None of these choices overwrites any existing snapshot.

**The active snapshot and each machine's current snapshot**

- Each game has one **active snapshot** (⭐): the one the library treats as the latest. Each machine also has its own **current snapshot**: the snapshot the saves on its disk came from, and the one its next backup is attached after. The library records which machine's current snapshot the active snapshot is. For a given game, a machine is in one of only two states: **on the active snapshot** (the active snapshot is its current snapshot, either because it played its way there itself or because it just caught up), or **not on it**. If it is on it: when it backs up a new snapshot, or restores another snapshot in "Manage branches", the active snapshot goes with it. If it isn't: nothing it does moves the active snapshot, and its backups are stored on its own branch; there are only two ways back onto the active snapshot, "catch up", or explicitly setting this machine's saves as the active snapshot. With a single machine you are always "on it". When this machine is behind (not on the active snapshot, and the library has a snapshot it can catch up to): a guide bar "N game(s) are behind the active snapshot" appears at the top of the list (its icon is a computer with a down arrow; it has "Catch up all" and "View"; "View" lists only the games that are behind, including hidden ones, and "Back" returns to the previous view), and the details panel shows the "Behind the active snapshot" card (with a line "XX's current snapshot · …" below it) and the "Catch up to XX" button; launching, backing up or restoring the game also asks once.
  Below the banner, one more sentence explains how the active snapshot and this machine's current snapshot relate: **the active snapshot was played on from this machine's** (catching up just moves you forward),
  **they have branched apart** (each side has a stretch the other doesn't; after catching up, this machine's line is still in the save tree), or **this machine's is actually newer** (catching up would take you back to earlier saves). When that can't be determined, nothing is written
  (it also counts as undetermined when a link between the two snapshots was only inferred from timestamps rather than formed by one backup following another).
  In "Manage branches": the ⭐ is drawn on the active snapshot; when this machine is behind, this machine's current snapshot also gets a blue computer icon; to see other machines, use "View by machine" to the right of the search box (see "Manage branches").
- **Before catching up, the saves on this machine's disk are first kept in the library**: if they are the same as this machine's last backup, that snapshot is used directly; only if they differ is a separate "Pre-catch-up backup" stored. To switch back, just click "Undo catch-up" in "Manage branches"; this copy is never auto-trimmed. It is fine if both machines have changed the same game's saves: both lines are in the save tree, and either can be restored at any time.
  (If this machine's disk has no saves that would be overwritten at the time of the catch-up, or this copy can't be kept, that catch-up can't be undone; see the details under "Manage branches".)
- **If you don't want to catch up and want this machine's saves to count**: click "Set this machine's saves as the active snapshot". In the prompt it is "Launch with this machine's saves and set them as the active snapshot" / "Back up and set as the active snapshot", and the card in the details panel has it too (the one on the card asks for confirmation first). It first backs up the saves that are on disk, then sets the resulting snapshot as the active snapshot; the other machine's snapshot stays in the save tree, and that machine is told it is behind after its next import. If the disk has no saves, or not a single save was captured (the backup came out as an empty snapshot), it can't be set, and you are told why.
- **If you just want to play once without deciding**: choose "Launch as is, just this once" / "Back up only". The active snapshot doesn't change, this backup is stored on this machine's own branch, and you are asked again at the next launch. (In earlier versions, playing on like this once or twice would quietly switch the active snapshot to this machine's; that no longer happens.)
- **The card says "The active snapshot can't be used right now" and there is no "Catch up"**: the active snapshot is no longer in the library, or it is an empty snapshot. It used to be XX's current snapshot; it usually disappears from the library because you imported a package that doesn't contain it, because it was deleted and had no parent snapshot to take over, or because its list file is damaged. Deleting a snapshot in the library doesn't touch XX's disk, so those saves are still on XX's disk: back up and export on XX, then import on this machine, and you can catch up. If XX is no longer used, set this machine's saves as the active snapshot. Another machine's backups don't take over automatically.
- **The card says "No active snapshot right now"**: the active snapshot is no longer in the library, and it used to be this machine's current snapshot, so the latest saves are the ones on this machine's disk right now. For example: you exported a package, then played and got new snapshots, and then imported that package back (the whole library is replaced by the package's content, and the new snapshots aren't in the package; an import doesn't touch the game's save files); or you deleted that snapshot and it had no parent snapshot. Back up once and that becomes the new active snapshot. Clicking "Restore active" at this point doesn't restore anything: LifeSaver won't overwrite what is on disk with an older snapshot from the library; to switch to an older snapshot in the library, pick it in "Manage branches". If the disk has no saves either, the card offers "Restore from this machine's most recent backup" (if this machine has never backed up this game, the latest snapshot in the library is used).
- **"Restore All" = bring the disk back to the active snapshot**: it scans first, then one dialog lists the games that are behind / already on the active snapshot / skipped, with only "Catch up / Cancel". **"Back up all" asks first when it meets games that are behind**: "Back up only the other N" or "Back up these N too…" (if the window is in the tray and no dialog can be shown, only the others are backed up). Backing up a game that is behind doesn't make this machine catch up and doesn't change the active snapshot; it just stores this machine's existing saves on its own branch. Games whose active snapshot can't be used right now, and games with no active snapshot right now, are left alone by "Restore All" and listed in the dialog; for the latter the dialog has a separate option, unchecked by default, that also restores them to this machine's most recently backed-up snapshot (for when you imported an old package and want to go back as a whole); if only games of that kind remain and you click start without checking it, you are told nothing was restored this time.
- **The "backup rules have changed" reminder before a restore**: when the rules used the last time a snapshot was checked differ from the current ones, the differing lines of the two versions are listed before the restore and you are asked once more.
  As long as its check records still contain a check made with exactly the current version of the rules (at most 8 records are kept, and the one from when it was taken always stays), and everything captured at that check was covered by this version of the rules
  (not files outside the rules that a pre-restore backup picked up along the way), you aren't reminded again.
- **Three settings travel with the library: the default-exclusion filter, the snapshot limit and time-gradient retention** (stored in `settings.json` in the library's root), so two machines agree automatically; importing a package replaces them wholesale.
- **The banner says "Progress state could not be read"** (with a warning icon in front): this game's progress file is being held by another program (common on synced drives), so LifeSaver can't tell whether this machine is behind. Batch operations skip the game and name it in the summary; deal with it separately once the file can be read again.

</details>

---

## Extra safety

### Automatic export: copy the whole library somewhere else on a schedule

The library only lives on this machine's drive; if that drive fails, the library goes with it. Automatic export **exports the whole library as one package on a schedule** into a folder you choose: another internal drive, an external hard drive, a USB flash drive, a shared folder on a NAS, or a cloud sync folder all work. This feature is new in this version and still **experimental**; feedback is welcome (for the environments that haven't been tested on real machines yet, see "Known issues").

**How to set it up**: Settings → "Backup & migration" → scroll down to "Automatic export" → "**Add destination…**":

- **Pick a folder**: a dedicated new subfolder is recommended, for example `E:\LifeSaver backups`. If it is on the same drive as the library, you are warned that such a copy only protects against accidental deletion, not against the drive failing.
- **How often**: Daily / Every 3 days / Weekly (the default) / Every 2 weeks / Every 30 days.
- **Keep**: 3 by default; older packages beyond that are deleted automatically (only packages LifeSaver wrote automatically for this library on this machine are deleted; ones you put there by hand or renamed are left alone; 0 = never delete).
- **Encryption**: off by default. If you encrypt, **the password can't be recovered**; forget it, and the packages in this destination can never be opened again.

It takes effect when you click "Save", and the first export runs a minute later. After that, while LifeSaver is open (in the tray is fine), it exports automatically at the interval you chose. If the library hasn't changed, nothing is exported; while a game is running it waits; it never gets in the way of your backups or your games. **A missed export is only made up once** (for example, after two weeks away, one package is exported a minute or two after you start up, not a dozen).

**To restore**: use "Import package..." and pick `LifeSaver_auto_….lsbak` in the destination, just like a manually exported package (see "Exporting and importing packages").

<details>
<summary>Details: which folders you can pick, when exports run, how much space to leave, staging, what is and isn't deleted, what to do when something goes wrong, cloud drives</summary>

A manual export is something you have to remember to do; automatic export does it for you on a schedule. This feature is new in this version and still **experimental**; feedback is welcome. For the environments that haven't been tested on real machines yet, see "Known issues".
Settings → "Backup & migration" → scroll down to "Automatic export" → "Add destination…":

- **Pick a folder.** Another internal drive, an external hard drive, a shared folder on a NAS (`\\nas\backup`; a mapped `Z:` works too and is stored as `\\nas\…`),
  or a cloud sync folder (the local sync folder of OneDrive, Baidu Netdisk, Nutstore (Jianguoyun)…) all work. **A dedicated new subfolder** is recommended, for example `E:\LifeSaver backups`.
  - **If you pick a whole drive** (for example `H:\` of a USB flash drive), packages go into a `LifeSaver_Backup` folder on that drive (the dialog shows `H:\LifeSaver_Backup` directly; if it doesn't exist, it is created when you click "Save").
    That way, when a different USB drive gets the same drive letter, it doesn't have this folder, and automatic export only reports that the drive is there but the folder isn't; it doesn't write packages onto that drive.
  - After you pick, the dialog says what kind of place it is: an internal drive / an external drive / a network location / a cloud sync folder. If it is **on the same drive** as the library, it warns that if the drive fails, both are lost; a copy like that protects against accidental deletion, not against the drive failing.
  - You can't pick a folder inside the library (the package would be swept into the next export), and you shouldn't pick a game's save folder either.
    Backups never collect automatic export packages (`LifeSaver_auto_….lsbak` and the half-written `.partial`, whether through backup rules or automatic detection), so even there they wouldn't be pulled into the library by that game's backup;
    but it still isn't recommended, and a dedicated folder is the safest. A manually exported package (`LifeSaver_export_…`) placed in a save folder is backed up like any other file.
- **How often**: Daily / Every 3 days / Weekly (the default) / Every 2 weeks / Every 30 days.
- **Keep**: 3 by default; 0 = never delete old packages; 1 is treated as 2 (at least one previous version is kept).
- **Encryption**: off by default. If you turn it on, you type the password twice and also have to check "I've written the password down somewhere other than this machine" before you can save. **The password can't be recovered**: forget it, and the packages in this destination can never be opened again.
  This machine remembers the password in Windows' encrypted storage, for automatic export only; when restoring on another machine, the password you wrote down is all you have. An encrypted destination has "Check password…": type the one you wrote down once, and it is compared with the one stored on this machine.

It takes effect when you click "Save", and the first export runs a minute later. After that, each destination exports at its own interval. **A missed export is only made up once** (for example, after two weeks away, one package is exported a minute or two after you start up, not a dozen).

**When exports run**: LifeSaver has to be open (in the tray is fine). It checks 5 minutes after startup (brought forward to 1 minute when a destination is more than two intervals, and at least two days, behind), then every hour, and 3 minutes after the exit backup of each game session (30 seconds when overdue). It exports only when a destination is due and the library has changed; if the library hasn't changed, nothing is exported (the status line reads "Up to date: the library hasn't changed since …; checked …"), so the same package isn't uploaded pointlessly every day. A library with no games yet (a newly created library, or a fresh install before you add a game) isn't exported either: the status line reads "Nothing to export yet: the library has no games; checked …", and this doesn't count as a failure. Once you add a game, the next check exports as usual. Switching libraries is the exception: if the library has games, the next check that can go ahead exports whether or not the destination is due and whether or not the library has changed (see "Automatic export" under "Known issues").
While a game is running (including ones not launched from LifeSaver, and full-screen programs), or a back-up-all / restore is in progress, it waits for the next check; on a laptop running on battery it also waits (an overdue export still runs).
If you need the library during an export (to back up, restore…) or start launching a game, the export stops on the spot to make way; it **never gets in the way of your backups or your games**, and tries again later by itself.
(Making way only works for operations within the same LifeSaver; if two Windows accounts have LifeSaver open on the same library at the same time, it doesn't make way, see "Known issues".)
While an export is running, the destination's row in Settings has "Stop": this export is abandoned (the status line reads "You clicked "Stop" at …, so nothing was exported this time; it will export again when it's next due", and this doesn't count as a failure), and the next check (every hour, after a game session, after changing the settings) exports as usual. To export right away, click "Export now".

**How much space to leave on the drive**: after the package is written, the drive must still have at least the amount below free; if not, nothing is exported this time and no old package is deleted, and the status line states how big the package is and how much must stay free afterwards.
Before writing, there has to be "the package size + a 5% margin + this floor" of free space.

- A drive that holds the system, the library or the staging folder (see below): 5% of the volume's capacity, at least 10 GB and at most 30 GB (so that game saves can still be written);
- Other drives (another internal drive, an external hard drive, a NAS, a cloud sync folder): the larger of 2% of the volume's capacity and 2 GB, at most 30 GB (so that other programs, such as game updates, can still write);
- External drives / USB flash drives of 40 GB or less: 5% of the volume's capacity (about 410 MB on an 8 GB flash drive), so that a small flash drive dedicated to backups can keep rotating indefinitely.

**Packages for a network location are staged on this machine first**: when exporting to a NAS / shared folder, the package is first written into a staging folder on this machine (under the config folder `%LocalAppData%\LifeSaver\`, usually on C:),
verified, and then copied over, so that drive needs space too, calculated as in the first item above. If it doesn't fit, the status line states which drive the staging folder is on, how big the package is, how much must stay free afterwards, and therefore how much free space is needed first.
Packages for external drives and for cloud sync folders that LifeSaver can recognize (see step 2) are also staged on this machine first and only put in place once written and verified; if this machine doesn't have room, they are written straight to the destination instead.
When a package is put in place and the destination is on the same drive as the staging folder (for example a OneDrive folder on C:), it is simply renamed into place, so the cloud client only ever sees a complete package; on a different drive, it is first copied as `….partial`, checked, and then renamed to its final name.
A cloud sync folder that can't be recognized (such as Baidu Netdisk) is treated as an ordinary internal drive: when it isn't on the same drive as the staging folder, there is no staging, and the package is written directly as `….partial` and renamed when finished.
So whenever it isn't a rename on the same drive, a cloud sync client may see and upload this unfinished `.partial` first.

**"A copy of this destination's package is still in the local staging folder"**: the last copy to the destination didn't finish (the network dropped, the external hard drive was unplugged, or you started a game and the export made way),
so the package that was already written and verified stays in the staging folder on this machine, waiting for the copy to resume. If the library hasn't changed, next time only the copy is redone and the package isn't rewritten; if the library has changed, the next export deletes it first.
It isn't deleted automatically (it has to stay for the copy to resume), but it takes up space on this machine, so the destination's row states how big it is and its full path, and "Show in File Explorer" next to it opens the staging folder with the file selected (to look at, not to delete).
This item isn't shown while an export is running.

**To restore**: use "Import package..." above and pick `LifeSaver_auto_….lsbak` in the destination, just like a manually exported package. If the destination is on a network location (a NAS, a shared folder), copy the package to a local disk first and then import: a package on a network location isn't checked against this machine's export ledger and is treated as coming from elsewhere (see "Exporting and importing packages").

**What is and isn't deleted**: automatic export deletes files in exactly one situation: when the number of packages exceeds "Keep", it deletes the **oldest** ones. Each one is checked again before deletion, and none of the following is ever deleted:

- Manually exported packages (`LifeSaver_export_…`), other software's files, packages written by other machines, packages written for another library (after switching libraries, or after importing a package from a different library; see "Importing and automatic export" under "Exporting and importing packages"): only packages that "this machine wrote automatically for this library and has on record" are deleted.
  After you "claim" an earlier machine identity, the automatic packages written before the claim are also filed under packages written earlier (Settings lists them, and automatic cleanup leaves them alone); later packages start a new group and are cleaned up as usual;
- **Packages you renamed** and **packages you set read-only**: these are taken to mean you want to keep them forever (to keep one forever, just rename it, or right-click → Properties → Read-only);
- Packages kept because "Keep the newest automatically exported package from before the import" was checked during an import (see "Exporting and importing packages"): the destination's row says "N old package(s) kept from before an import". When you no longer need them, click "Let these be cleaned up…": a dialog first says how many there are and their total size, you have to check "I understand these old packages will be cleaned up automatically from now on", and right after that a cleanup runs according to "Keep";
- Packages that no longer match what was written (replaced or truncated);
- Until the new package has been fully written and has passed the read-back verification, no old package is deleted; and if the destination folder couldn't be listed completely this time, nothing is deleted either;
- When the library suddenly gets much smaller (more than 20% fewer snapshots, more than 10% fewer games, or a package more than 30% smaller), the old packages larger than it are kept for now, and a notice "The library is much smaller than at the last automatic export; old packages weren't cleaned up" stays at the top of the main window.
  Clicking "I cleaned it up myself, go ahead" first shows a dialog stating which old packages would be released (how many, and their total size), and only continues after you check the box confirming that you shrank the library yourself; if it wasn't you, don't release them.
  When the check before an export finds a **new** problem in the library (for example missing data blocks), old packages are kept as well: they may be the only packages that still hold intact data.
  When there are too many problems to list in full (more than 256, for example a big save split into over a thousand blocks that lost blocks), the whole set of problems is compared: exactly the same as the previous package = no new problem, and cleanup goes ahead as usual; any difference (more or fewer) counts as a change, and old packages are kept.
  If the kept old packages can't list their problems in full either, the notice at the top says the library's problems changed (it can't be told whether there are more); if the old packages could list them in full and only this time there are too many, the problems have certainly increased, and the notice says a new problem was found.
  After upgrading from an older version, a destination already in this situation shows the "changed" notice once on its first export (the old packages didn't record this set of problems, so there is nothing to compare with); after you release them, cleanup goes back to normal;
- If old packages can't be deleted (permissions, or the cloud drive won't allow it), the destination switches to "write only, never delete"; please manage old packages on the destination side yourself, and Settings has "Try cleaning up again". If the network happens to be down at that moment, a file is in use, or the external hard drive was just unplugged, deletion is merely skipped this once and tried again next time.
  The destination's row says which it is: that an old package couldn't be deleted just now because another program, such as an antivirus or sync client, had it open, and it will try again next time; or that an old package couldn't be deleted just now because the destination was disconnected or unplugged, and it will try again once it's connected. For other causes it shows the error code;
- When LifeSaver can't be sure which library this is (the file ID of the library's `games` folder can't be read), the destination is temporarily write-only so that another library's packages aren't deleted by mistake. The destination's row has a note in the warning color:
  once it can be read again, newly written packages are cleaned up as usual; **packages written during this time won't be cleaned up automatically**, so please delete them on the destination side yourself.

**When something goes wrong**: each destination has a status row in Settings (the time, size and file name of the last success, and the reason for the last failure). Things that fix themselves, such as an unreachable NAS or an external hard drive that isn't connected, are made up automatically once the connection is back.
**How long until a retry after a failure**: a failure before anything was written (the NAS is off, the external hard drive isn't connected, there isn't enough space, or creating the file was refused right at the start) is checked again every hour, so an export happens at most an hour after you plug the drive in.
A failure after the package had started to be written (disconnected halfway, the file was held by another program while copying to the destination, the read-back verification failed…) costs a whole package to write or copy on every attempt, so with repeated failures the interval gets longer each time: 1, 2, 4, 8, 16 hours, at most one day.
The count starts over after a successful export, after confirming the library hasn't changed, after editing the destination, or after switching it to a new drive letter. **"Export now" can be clicked at any time** and isn't bound by this interval (the button on the banner is called "Retry now").
When an export hasn't succeeded for more than two intervals (at least two days) and the library really has changed, a reminder stays at the top of the main window (no dialog, no balloon; clicking ✕ files it under "Issues", it doesn't come back after a restart, and it only reminds you again when the situation changes).
For things that need you to act, the reminder comes after two failures in a row (about two hours): the saved password **can't be read** on this machine any more (the Windows account's key changed, so the password has to be entered again), there is no write permission, the NAS refuses the login,
the share name is wrong, guest access is blocked by newer versions of Windows, or **the drive is there but the folder is gone** (deleted, renamed, or a different drive is plugged in this time; LifeSaver doesn't create the folder by itself).
Two external hard drives taking turns on the same drive letter are no problem: each is tracked and cleaned up separately. If an external hard drive got a different drive letter this time, the status line says "This drive is F: this time."; just click "Switch to F:"
(after the letter changed, clicking "Export now" on that destination brings this message up at once; if you don't, it is only noticed when the destination is due and LifeSaver goes to export by itself; if the library never changes, it looks once a day after the due time).

**Cloud drives**: LifeSaver doesn't go online. It only writes the package into the sync folder, and uploading is the cloud client's job. **Keep an eye on your cloud storage space yourself** (keeping 3 packages of 700 MB each takes about 2.8 GB, and the cloud drive's recycle bin may count toward your space as well).

</details>

### Extracting saves as ordinary files

To take saves out so you can look at them yourself, put them somewhere else, or use them without LifeSaver: Settings → "Backup & migration" → "**Extract saves (flattened)...**" (for the current library) or "**Extract from .lsbak...**" (for an exported package) → pick an output folder. It only reads; it doesn't change the library and doesn't write into any game folder. Each game gets a subfolder, and the `_save_manifest.json` inside says where each file originally was.

Before it starts, it asks which snapshots of each game to extract (one of three):

- **All versions (flat)**: every snapshot is extracted into one folder, and a file that never changed is written only once; file names with a time appended are other versions.
- **Folder per snapshot**: one subfolder per snapshot. The easiest to find things in, but it takes the most space.
- **Active snapshot only**: just one snapshot per game.

If you only want one particular snapshot: select it in Manage branches and click "Extract this snapshot's saves…" in the details column on the right.

<details>
<summary>Details: how each of the three ways lays out the files, _tree.json, disk space, snapshots that can't be read</summary>

Settings → "Backup & migration" → "Extract saves (flattened)..." (for the current library) or "Extract from .lsbak..." (for an exported package: it is first unpacked to the system's temp folder and deleted once extraction is done) → pick an output folder.
Read-only: it doesn't change the library and doesn't write into any game folder. Each game gets a subfolder in the output folder; `_save_manifest.json` says where each file originally was, along with the game's settings and backup rules.

Before it starts, it takes a count and then asks which snapshots of each game to extract (one of three):

- **All versions (flat)**: every snapshot of each game is extracted into the same folder (the original subfolders aren't kept; files with the same name get `_2` appended), and a file that never changed is written only once.
  - Files without a time in their name belong to the active snapshot; they are identical to what "Active snapshot only" extracts (and so is `_save_manifest.json`);
  - Files with a time appended to their name are other versions of that file; the time is that of the snapshot in which this version first appeared, for example `Story_Slot0 (2026-07-14 03-33).sav` (seconds are added when there are two versions within the same minute);
  - With `_tree.json` (see below) you can put any snapshot back by hand (rename files with a time back to their original name when you do).
- **Folder per snapshot**: one subfolder per snapshot, named after the snapshot's time (for example `2026-07-14 03-33`; if the snapshot has a name it is appended, and the folder of the active snapshot has ⭐ after its name),
  containing all of that snapshot's saves under their original names, flat, plus that snapshot's `_save_manifest.json`. This is the same as what "Extract this snapshot's saves…" in Manage branches produces.
  The easiest to find things in: open the folder of the snapshot you want and put the files back at the original location given in its `_save_manifest.json` (`originalLocation`). The folder is flat,
  so saves that were originally spread over several subfolders or locations can't be copied back to one place in one go. No files are merged at all, so of the three this takes the most space.
- **Active snapshot only**: one snapshot per game (if there is no active snapshot yet, the latest one is taken, with a "Pre-restore backup" ranked last), the same as before.

Both "all versions" ways put a `_tree.json` into each game's folder, listing every snapshot from oldest to newest: which files each one consists of (`output` is the file's location inside this game's folder,
`originalLocation` is where it originally was), which snapshot is its parent, which one is the active snapshot, and which one is each machine's current snapshot; with a folder per snapshot it also gives each snapshot's subfolder (`folder`).

The dialog states how much each of the three ways would write and how much space is left on the output drive. The ways that may not fit are shown in bold as a warning (if the output is on the system disk, 64 MB must likewise stay free), but you can still choose them: files that don't fit count as "Failed files" and the rest are extracted as usual.
When every game has only one snapshot, all ways produce the same saves, so nothing is asked and extraction goes ahead as all versions (flat).

- Files larger than 4 MB are stored in the library in blocks, and each backup stores only the blocks that changed, but what you extract are complete files. For a big save that changes only slightly each time and has many versions, both "all versions" ways come out much larger than the library itself
  (a folder per snapshot even more so). For a complete backup that also saves space, use "Export package...".
- Apart from the active snapshot, snapshots that can't be read at that moment (held by a sync client / antivirus software) or whose list is damaged aren't extracted this time, and the completion dialog names the games concerned (for ones that merely couldn't be read, extracting again a little later gets them);
  in `_tree.json` their `status` is `unreadable` / `corrupt`, and they have no files.
- When the active snapshot is empty (not a single file), "Active snapshot only" still skips that game, while both "all versions" ways extract its earlier versions as usual.
- If you only want one particular snapshot: select it in Manage branches and use "Extract this snapshot's saves…" in the details column on the right.

</details>

### Moving the library: "Move elsewhere…"

This moves the whole library to another folder (on another drive, or elsewhere on the same drive), and from then on LifeSaver uses the library there. Games, snapshots, branches, rules and settings all come along, and **not a single backup is lost**.

**How to move**: Settings → "Library" → "**Move elsewhere…**" → pick an **empty folder** (you can create one in File Explorer first, for example `D:\LifeSaver`) → look over the confirmation dialog → click "Move". LifeSaver restarts by itself and does the move before it opens the library:

- **On the same drive**: the folders are simply moved over, which takes a moment; no files are copied or deleted.
- **To a different drive**: it copies first, then reads every file back from the new location and checks it, and only switches over when everything matches. **After the switch, the original copy is deleted, and it doesn't go to the Recycle Bin** (you have to check a box in the confirmation dialog first). You can cancel during copying and checking, and the library stays exactly as it was.

If the power fails or the program is ended halfway through a move: **do nothing, and don't move or delete those folders by hand**; just start LifeSaver again. If it hadn't switched to the new location yet, it rolls back and uses the original library; if it had started switching, it carries on and finishes.

<details>
<summary>Details: every step of a move, when the original copy is deleted, what happens after a power cut, the move cards in the issue center, which locations can't be chosen, several machines, and how it relates to updates</summary>

This moves the whole library to another folder (on another drive, or elsewhere on the same drive), and from then on LifeSaver uses the library there. Games, snapshots, branches, the ⭐ active snapshot and each machine's current snapshot, rules, library-level settings, icons, pre-import backups and logs all come along,
and **not a single backup is lost**; this machine's identity and the old automatic export packages carry over too (see the end of this section).

**How to move**

1. Settings → "Library" → "Move elsewhere…".
2. Pick an **empty folder** (the folder picker starts at "Documents"; hidden items also count as not empty). You can create one in File Explorer first, for example `D:\LifeSaver`.
3. LifeSaver first checks whether this location can be used (see "Which locations can't be chosen" below) and then takes stock of the library (a progress dialog "Taking stock of the library…", which you can cancel).
4. A confirmation dialog says what will be done this time:
   - **On the same drive**: it says the folders are simply moved over, which takes a moment, and that no files are copied or deleted. If the original folder ends up empty and can be deleted, it is removed as well, and the dialog names it. There is no checkbox.
   - **To a different drive**: how many files will be copied and their total size (the library, pre-import backups and logs are given separately), and how much space is left on the drive of the new location; after copying, every file is read back from the new location and checked, and only when everything matches does it switch over;
     **after the switch, the original copy is deleted, and it doesn't go to the Recycle Bin** (this line is in bold). You have to check "I understand that once everything checks out, the original copy will be deleted" before you can click "Move".
   - Lines that are added when they apply: the original folder also contains things that aren't LifeSaver's (not moved, not deleted); the library also has other machines on record (see "Several machines" below); the new location is an exFAT / FAT32 drive, a drive whose file system can't be recognized, or a virtual disk (deletion is deferred, see below);
     the original copy is in a sync folder such as OneDrive (deleting it syncs to the cloud drive and to other machines, and it normally goes to the cloud drive's own recycle bin) or on a network location (another machine that has this library open at that moment will get errors);
     the free space at the new location can't be determined (if there isn't enough space, copying stops partway and the library stays exactly as it was); and there are unsaved changes in the Settings window (they won't be saved).
   - In this dialog, pressing Enter doesn't choose for you (it neither moves nor cancels); click "Move" with the mouse (or Tab to it and press Enter / Space). Esc cancels.
5. Click "Move": LifeSaver closes normally, as with "Exit" from the tray (if something is in progress it asks first, and clicking "No" means no move), reopens by itself a second or two later, does the move **before opening the library**, and then opens the library at the new location directly. Other changes in the Settings window aren't saved.

**During the move**

- On the same drive it normally takes just a moment, without even a window appearing. A move to a different drive shows a "Moving the library" window (it is on the taskbar), with the stages Checking… → Counting the files… → Copying… → Verifying… → Switching to the new location…;
  during copying and verifying it shows the number of files, the size and the speed, and gives the time left once 10% is done. How long it takes depends on the speed of the drives.
- **Can be cancelled**: during checking, counting, copying and verifying, click "Cancel" (or the window's ✕); it rolls back and then closes the window. The library stays exactly as it was, the partial copy at the new location is deleted in the background, and the main window says "The move was cancelled; the library is where it was, untouched."
  If a large file happens to be in the middle of being written to disk, it only stops once that file is finished (which may take a few seconds).
- **Can't be cancelled**: once verifying is done and "Switching to the new location…" begins, the button is grayed out and reads "This step can't be cancelled — it'll be done shortly."; all that is left is renaming and a few small files.
- The computer doesn't go to sleep from idleness during a move. Shutting down during copying or verifying is blocked, and the shutdown screen says "LifeSaver is copying your library. Shutting down now will call off this move."; if you insist on shutting down, that is fine too: the next start rolls back, and the library is untouched.
- If you double-click LifeSaver again during this time, it says "LifeSaver is restarting to move your library. Please wait — the window will open by itself when it's done."; just wait.
- After the restart, LifeSaver checks once more whether the move is possible (a restart has happened in between). If a condition is no longer met (for example something was put into the new location, or another LifeSaver was opened), or something goes wrong during copying or verifying
  (space runs out, a drive disconnects, a file read back doesn't match…), there is no move this time: a dialog "The library wasn't moved this time: …" says which condition it was, and the library is where it was with nothing changed.
- After the move, a banner appears at the top of the main window: on the same drive, "Your library has been moved to "…"."; to a different drive, "Your library has been moved to "…" and checked file by file; the original copy is being deleted in the background."
- If an update has already been downloaded in the background: the start that completes the move goes on to install the update and restarts once more automatically, and in that case **you won't see** the banner above (the library has been moved, so there is no need to move it again; for a move to a different drive, "The original copy has been deleted." still appears once the original is gone).

**When the original copy is deleted**

- On the same drive: there is no "original copy"; the folders were moved over as a whole.
- To a different drive: it is deleted in the background after the new library has been opened and the main window is up (paused while a game launched from LifeSaver is running), and once that is done the banner changes to "The original copy has been deleted."
  - **It is deleted permanently and doesn't go to the Recycle Bin** (the new copy was checked byte by byte). If the original copy is in a cloud sync folder, the deletion syncs to the cloud drive, where it normally goes to the cloud drive's own recycle bin.
  - Before deletion, the original `Admin` and the other folders have already been renamed into a `.ls-moved-away-<time>-…` folder under the original location: if LifeSaver is closed halfway through deleting, that doesn't matter, and the next start carries on; and nobody will open it as a library by mistake.
  - Only files that were on the inventory taken at the time of the move and haven't changed since are deleted. Anything written afterwards, anything that doesn't match, and any links are **left behind**, and the main window names what is left and where. Please look at what it is before deciding whether to delete it yourself.
    You keep being reminded about leftovers of these kinds (see "Move cards in the issue center" below).
  - If the original copy was changed by another program after the move: **both copies are kept**, and the banner states both locations and when each was last changed; please make sure which one you want before deleting the other.
  - Once the original folder has been emptied, it is deleted as well, unless it is a drive root, a system folder such as "Documents", "Desktop" or "Downloads", or LifeSaver's config folder.
- **Deferred deletion**: when the new location is an exFAT / FAT32 drive, a drive whose file system can't be recognized, or a virtual disk (a mounted VHD), or when the read-back check this time couldn't bypass the system cache, the original copy is renamed and kept for now.
  It is only deleted **at least 10 minutes later**, after the new copy has been checked once more from the disk (LifeSaver does this in the background while it is open; if it is closed before 10 minutes are up, the next start carries on). Using the library normally after the move doesn't affect this check (files rewritten or deleted since then are skipped).
  - On a drive where the check still can't bypass the cache, it waits until **the computer has been restarted once** before checking again and deleting.
  - If the new copy doesn't check out: **the original copy isn't deleted**; you are told not to delete it for now, and the files that don't match are named.

**What if the power fails, the program is ended, or Windows crashes halfway through a move**

- Do nothing, **and don't move or delete those folders by hand**: start LifeSaver again, and before it opens a library it carries on tidying up according to the move record in the config folder.
  - If it hadn't switched to the new location yet (during copying or verifying): it rolls back and uses the original library, and the main window says the last library move didn't finish and the library wasn't touched; the partial copy at the new location is deleted in the background, or, if that drive isn't connected this time, once it is connected.
  - If it had started switching to the new location: it carries on to the end and uses the new library.
- If the last few steps were blocked by another program (most likely antivirus software): **no library is opened** this time, and a dialog has two buttons: "Exit, start again later" (open it again in a little while and it finishes the job) /
  "Abandon this move and use the original library" (only offered when the original library is intact and the setting hasn't been switched yet; the copy made at the new location is cleaned up in the background if it was never used).
- If the drive of the new location isn't connected this time: when the setting hasn't been switched yet, it is the same as above ("Exit, reconnect that drive and start again" / "Abandon this move and use the original library"); when it has been switched, please connect that drive and start again.
  If the original library happens to be at the default location, no library is opened this time; otherwise the library at the default location is used temporarily. The dialog spells this out in either case.
- When something is wrong with the move record, so as not to open a library in the wrong place:
  - It can't be read at that moment (for example it is held by another program): no library is opened this time, the dialog says where the move record is, and you are asked to start again later.
  - It was written by a newer version of LifeSaver: no library is opened this time, the dialog gives both locations, and you are asked to open it once with the newer version. One exception: when all that is left is cleaning up what was copied to the new location, and the library in the settings is still the original one (and there is a library there), it opens as usual and a banner mentions it.
  - It is damaged: if there is a library at the location in the settings, it opens as usual, the damaged record is set aside (`library-move.json.corrupt-…`), and a banner warns at which two locations partial copies may have been left; if there is no library there, nothing is opened, and the dialog gives the two locations (as far as they can be made out from the damaged record).
- If the config file `config.json` couldn't be read properly this time and a move hasn't been tidied up: the "Config load warning" dialog (which begins by saying the config file config.json is corrupted) says where the move was from and to and that your saves aren't lost; please exit LifeSaver, fix `RepoPath` in `config.json` as the dialog says, and start again.
- The log for the move itself is in the config folder (`%LocalAppData%\LifeSaver\library-move.log`), and a diagnostic bundle includes it.

**Move cards in the issue center** (⚠ "Issues that need attention" on the toolbar; the ✕ on a banner only puts the banner away, and the card stays)

- **Reminders left by a move**: both copies kept, something left undeleted, the last move didn't finish and the like, with the same text as the banner. If the library in the settings has been changed to somewhere else (neither the original copy nor the new one), the card has "Use the new copy" / "Use the original copy":
  clicking one first shows a dialog saying plainly what will happen after a restart ("Use the original copy" = abandoning this move); clicking "Yes" only changes the setting, and it takes effect after you right-click the tray icon → "Exit" and open LifeSaver again.
- **"Left over from the library move from … to …"**: for leftovers that couldn't be deleted completely, a check that didn't match, or an inventory that can't be read, you are reminded at every start until you click "Got it, don't remind me again". That only turns the reminder off; what was left stays exactly where it is.
- **The original drive isn't connected this time** (you moved to a different drive and unplugged the original drive before its copy had been fully deleted): after you connect that drive and **restart LifeSaver**, it carries on checking and then deleting (if you connect it while LifeSaver is open, it doesn't carry on by itself). Until then, neither "Move elsewhere…" nor "Switch to another library…" can be used.
  If that drive is never coming back (lost, broken, given away), you can click "**Stop waiting for that drive**":
  - A dialog spells out the consequences, and you can only click after checking "I understand the original copy will stay on that drive and LifeSaver won't delete it";
  - After that, LifeSaver no longer touches the original copy, and "Move elsewhere…" and "Switch to another library…" work again at once;
  - If that drive is connected again some day, the `Admin` and other folders on it (or the `.ls-moved-away-…` they were already moved into) are an **old copy** from before the move: don't open it with LifeSaver again, and delete it yourself once you are sure you don't need it;
  - The issue center keeps a reminder card saying all this until you click "Got it, don't remind me again".
  - In the deferred-deletion case, this button only appears after the new copy has been checked (done in the background once 10 minutes have passed); if another move reminder hasn't been acknowledged yet, please read and dismiss that one first.
- **The partial copy is still on the drive of the new location** (rolled back and waiting to be deleted; what an abandoned move leaves behind is in fact a complete, verified copy, and the card calls it that): it is deleted in the background when that drive is connected. If you don't want to wait, click "**Stop cleaning up**": LifeSaver stops looking after it and it stays on that drive
  (usually `.lsmove-…` or `.ls-moved-away-…`; if the drive of the new location wasn't connected when the move was abandoned, it is the `Admin` and other folders directly under the new location. The card gives the exact location.
  It contains what that move copied; the library you are using now isn't there), and you can delete it yourself.

**Which locations can't be chosen (and why)**

- The same location as now (or one pointing at the same folder); inside the library itself; a parent folder of the library; the root of a whole drive (create a folder inside it instead).
- **A folder that isn't empty** (hidden items count; a folder whose contents can't be listed is treated as not empty): a move only goes into an empty folder, so that nothing gets mixed up with what was there.
  If there is already a library there → to open it, use "Switch to another library…"; if it is an empty library LifeSaver created earlier → delete it first, or pick another folder.
- The four kinds of places that can't hold the library, described in step 2: **cloud sync folders, network locations, LifeSaver's install folder, external drives**.
- Inside **a game's install folder**: that game's later backups would either miss the part where the library is or sweep the library in as well; and the library could be deleted along with the game when it is uninstalled or repaired.
- **The system temp folder `%TEMP%`** (cleanup tools such as Storage Sense delete its contents automatically), the Recycle Bin, and Windows system folders.
- A folder that is itself a link (a junction or a mount point); a folder with Windows file encryption (EFS) turned on (files put there would be silently encrypted); one that can't be written to (read-only, or no permission);
  one that overlaps the automatic export staging folder, or that would put an automatic export destination inside the library.
- One where, after the move, the longest path in the library would exceed 259 characters and be longer than it is now (File Explorer and many tools can't handle that; for a move to a different drive, the path inside the staging area during copying is what counts, which is longer than the final path by the 17 characters of `.lsmove-xxxxxxxx\`, and the character count in the dialog includes that part); a new location that is FAT32 when the library has files of 4 GB or more; a new location without enough space;
  or when LifeSaver's config folder isn't on an NTFS / ReFS drive (the records for the whole move are written there, and a power cut could lose them).
- The move also doesn't happen when the library itself has any of the following, and the dialog lists the first few: files that can't be read (held by another program, no permission, read errors on the drive; what can't be read can't be checked), links, files encrypted with EFS (the copies would come out unencrypted),
  files that are only in the cloud and haven't been downloaded yet (in File Explorer, choose "Always keep on this device" for the library folder first, and move once the download is finished), items whose names differ only in letter case, and leftovers from an import that hasn't been tidied up (restart LifeSaver once first).
- Cases where **a move isn't possible right now** (you are told as soon as you click the button): the library at the default location is being used temporarily this time (the library in the settings couldn't be reached); the library in the settings has been changed and LifeSaver hasn't been restarted yet; an import is in progress; a game is running, an exit backup is in progress, an operation is showing on the progress bar, or anything else
  that means "LifeSaver can't be closed right now" (the same list as in the "Can't restart to update right now" dialog); the config file couldn't be read this time; another LifeSaver is open; or the last move hasn't been tidied up yet.

**How "Move elsewhere…", "Switch to another library…" and "New library…" differ**

| | Move elsewhere… | Switch to another library… | New library… |
|---|---|---|---|
| The current library | Moved over as a whole (to a different drive: copied and checked first, then the original copy is deleted) | Stays where it is, untouched | Stays where it is, untouched |
| The new location | Must be an empty folder | Must be a LifeSaver library (if you pick an empty folder, you are asked whether to move there or create a new library there) | Must be an empty folder; an empty library is created there |
| When it takes effect | Clicking "Move" restarts LifeSaver, and the move is done before the library is opened | After you click "Save" and restart | Created when you click "Save"; used after the restart |
| This machine's identity, automatic export | Both carry over (same group; old packages are cleaned up as usual) | A new identity code is issued (automatic export starts a new group, so fewer old packages get deleted, never more; switching back doesn't rejoin the original group either) | Same as "Switch to another library…" |

**Several machines, and the "moved away" note**

- Each machine's settings record its own library location: when this machine moves, the other machine's settings don't change.
- When the library also has other machines on record, the confirmation dialog lists them (ones seen in the last 7 days are in bold): if that machine also opens this folder directly (a USB drive plugged in by turns, a network share, a sync folder), what it sees after the move is that the library has been moved away.
- After a move to a different drive, if the roster has other machines, or the original location is on an external drive / a network location / a cloud sync folder, a note file `.ls-moved-away.json` saying the library has moved (where to, by which machine, and when) is left in the original folder, and it isn't deleted when the original copy is.
  A move on the same drive leaves no note.
- When LifeSaver on that other machine opens the folder and sees the note, it doesn't create an empty library there: it tells you the library has been moved away and where to (if another machine did the move, it says the path is on that machine),
  and uses the library at the default location temporarily this time (to use the moved copy instead, pick it with "Switch to another library…"). If that folder is the default location itself, no library is opened this time; and if the new location is on this machine and holds a library, the dialog has "Use that one".

**How it relates to updates**

- While a move hasn't finished (waiting to run, stopped in the last few steps, abandoned halfway, or the move record can't be read), a downloaded update isn't installed at startup, and no update notice appears at the top of the main window; after "Check now" in Settings downloads one, LifeSaver doesn't ask about restarting but shows the "Can't restart to update right now" dialog, which says the last library move hasn't been finished up yet. The start that finishes the tidying installs it as usual.
- When all that remains is deleting the original copy in the background, updates aren't blocked, unless the original copy is inside LifeSaver's install folder (then it waits until the deletion is done).
- So the start that completes a move no longer blocks anything: an update that was already downloaded is installed right after the move, followed by one more restart, and that time you don't see the banner saying the library has been moved (see "During the move" above).

**Identity and automatic export**: a move doesn't change this machine's config identity code, so the check records that mirror restore relies on stay valid (restores don't suddenly become write-back-only for saves that appeared after a snapshot just because the library was moved);
and automatic export treats the moved library as the same library: same group, with old packages cleaned up according to "Keep" as usual; importing a package exported from this same library, before or after the move, keeps the group too (see "Importing and automatic export" under "Exporting and importing packages"). Copying the library by hand, importing a package from a different library, and "Switch to another library…" are a different matter (they start a new group, so fewer old packages get deleted, never more).

</details>

### Library maintenance

These are all on the "**Maintenance and diagnostics**" card in Settings, which is collapsed by default:

- **Verify integrity**: checks whether any of the save data in the library is damaged. Run it about once a quarter, or whenever you suspect a problem with the drive.
- **Garbage collection**: clears out save data that no snapshot uses any more, and temporary files, to free up space (for example after deleting snapshots or clearing a history).
- **Check-up: online games and rule scope…**: only runs when you click it, and looks across the whole library for two things: Steam games that look like online games, and games whose backup rules may cover too much. It only lists them and changes nothing by itself.

Identical content is stored only once in the library, on top of compression and block-level deduplication of large files, so backing up the same saves many times doesn't multiply the space used.

<details>
<summary>Details: Verify integrity, Garbage collection, Check-up</summary>

LifeSaver uses Git-like **content-addressed storage** (identical content is stored only once) + zstd compression + block-level deduplication of large files, so backing up the same saves many times doesn't multiply the space used. The maintenance actions are all on the "**Maintenance and diagnostics**" card in Settings, which is collapsed by default:

**Settings → "Maintenance and diagnostics" → Verify integrity**: compares every piece of save data in the library with its hash to make sure nothing is damaged. **Run it about once a quarter**, or whenever you suspect a problem with the drive.
If the same game has two folders in the library (this only happens in a library that was edited by hand: the Ids in the folder names are the same or differ only in letter case), LifeSaver uses just one of them, and the other is normally neither loaded nor used; this check lists it. To get the saves out of it, use "Extract saves (flattened)...": a whole-library extraction extracts it separately from its own folder (the result has a separate line giving "library folder → extracted folder", and the `_save_manifest.json` in each extracted folder also says which library folder it came from).
When this game is deleted permanently or merged, the game data files in the other folder are deleted along with it, and the snapshots are kept.

**Settings → "Maintenance and diagnostics" → Garbage collection**: clears out save data that isn't referenced by any snapshot, temporary files, and archived backup rules that aren't referenced by any snapshot. If even one snapshot can't be read, nothing is deleted in that run, and the games that couldn't be checked this time are reported as such.
Every snapshot records which version of the rules was used when it was taken and at every check since then; all of those versions count as "referenced" and aren't deleted just because you changed the rules later.
Only after every snapshot that used a given version of the rules has been deleted (by hand or by auto-trim) is that version cleaned out, and the report has a separate line "Old rule versions cleaned: N (in X game(s); no snapshot uses them anymore)".

**Settings → "Maintenance and diagnostics" → Check-up: online games and rule scope…**: only runs when you click it, and looks across the whole library for two things. It only lists them and changes nothing by itself:
- **Steam games that look like online games** (the same test as during a Steam import): each has a checkbox, unchecked by default, and they are only set when you check them and click "Set the N checked games to launcher only";
  this is how games that are already in the library (imported long ago) get caught up.
- **Games whose backup rules may cover too much**: the rules cover folders or files such as screenshots, caches, login and web data, or crash reports (for example a UE game's `Saved/**` covering `Screenshots` as well, or
  the Unity engine default rules covering the whole LocalLow product folder when it contains nothing but cache and cookies). The game and the folder are listed (with the number of files); for a single file (for example a file named `screenshot`) the line reads "Screenshots: the file …". **The rules aren't changed.** To narrow them, select the game in the main window and,
  under "Paths / rules" → the "Backup rules" tab, change them to cover only the save folder. Folders that the rules point at explicitly (for example `Local Storage/**` for an HTML5 game) don't count;
  and when a line in the rules names something like `Cookies` or `Local Storage` (so those rules back up login and web data in full), the login and web data category isn't listed either.

</details>

---

## Advanced

### Custom backup rules

When automatic save detection gets a game wrong (for example its saves are spread over several folders), you can write the rules yourself: select the game → "**Paths / rules**" in the details panel → switch to the "Backup rules" tab → write the rules → click "**Save**". Then expand "More actions" in the details panel and click "**Preview backup contents**" to see which files would be backed up; if it isn't right, click "Edit rules" in the preview window to go back and change them.

```
include:
  %roaming%/MyGame/save/**
  %documents%/My Games/MyGame/*.ini
  "D:\Backups\MyGame\**"

exclude:
  %roaming%/MyGame/save/cache/**
  %roaming%/MyGame/save/**/*.log
```

Under `include:` goes what to back up, and under `exclude:` what to leave out (a file matched by both isn't backed up). The editor marks problem lines in red as you type.

<details>
<summary>Details: syntax notes, path variables</summary>

A few syntax notes (the editor marks problem lines in red as you type; after saving, click "Preview backup contents" under "More actions" in the details panel and look it over before backing up):

- Every line starts with a path variable (`%roaming%` and so on) **or** a quoted literal absolute path. **The same goes for exclude lines**: a bare `**/cache/**` matches nothing.
- A literal path has to be an absolute path (`D:\...`); relative paths aren't supported.
- A path can't contain `..` (the parent folder), for variable paths and literal paths alike; such a line is ignored (the editor marks it in red), so write the location it points to directly. The other lines of the same rules still work as usual.
- Don't turn a whole folder shared by several games into a rule (such as `%roaming%/RenPy/**`, `%local%/Temp/**`, or the whole of `%roaming%`): backups would pick up files of other games / programs,
  and a restore would write them back to old versions. Write this game's own subfolder instead (such as `%roaming%/RenPy/GameName-1234567890/**`); the startup check-up calls out rules like this.
- The only wildcards are `*` (any characters within one level) and `**` (across any number of levels); `?` and `[...]` are treated as literal characters, so a folder name with a prefix like `[SomeGroup]` can be written as it is.
- `#` comments aren't supported (the text would be taken as part of the path).
- Exclude always wins: a file matched by both include and exclude → not backed up.

**11 path variables** adapt automatically from machine to machine:
- `%root%` the game's install folder
- `%exepath%` the folder containing the game's EXE
- `%user%` your user folder (C:\Users\xxx)
- `%roaming%` AppData\Roaming
- `%local%` AppData\Local
- `%locallow%` AppData\LocalLow
- `%documents%` Documents
- `%mygames%` Documents\My Games
- `%savedgames%` Saved Games (Win7+)
- `%programdata%` C:\ProgramData
- `%steam%` the Steam install folder

**2 inline variables**:
- `%gamename%` the game's name (as set in LifeSaver)
- `%steamuserid%` your Steam ID number

After saving, click "**Preview backup contents**" under "More actions" in the details panel to see which files would be backed up, and only back up for real once it looks right; if it isn't right, click "Edit rules" in the preview window to go back and change them.

</details>

### Interface language

Settings → the language button at the **bottom left** of the window (the A文 icon) → pick one → click "Save" at the bottom of the window. There are four options: "🌐 Follow system" (the default) / "简体中文" / "English" / "日本語". **A language change only takes effect after a restart**, and after saving you are asked whether to restart now.

"Follow system" only knows Chinese, English and Japanese: when the Windows display language is anything else (French, German, Korean…), English is used. The English and Japanese interfaces are AI-translated first drafts (the Japanese one is of beta quality); if you see anything awkward or mistranslated, feedback is welcome.

<details>
<summary>Details: clicking "No" has already saved, how Follow system decides, date formats, the language of logs and snapshot labels</summary>

The **gear button** at the right of the search row in the main window (to the left of the "Details" button) opens "Settings" → the language button at the **bottom left** of the window
(the A文 icon) → pick one from the menu that pops up above it → click "Save" at the bottom of the window. The four options:

"🌐 Follow system" (the default) / "简体中文" / "English" / "日本語"

- **A language change only takes effect after a restart.** After saving, a dialog asks "The interface language is now "English". LifeSaver needs to restart for it to take effect. Restart now?" (it names the one you chose; when you chose "Follow system" it reads "Follow system (… on this machine)");
  click "Yes" and the program restarts by itself.
- ⚠️ **Clicking "No" doesn't cancel the change**: the language was already saved before this dialog appeared, and the next time you open the program yourself it is in the new language.
  To go back, change it back in Settings and save once more.
- If the same save both switched libraries ("Switch to another library…" or "New library…") and changed the language, only one restart prompt appears: it talks about the library first and adds at the end
  "The interface language is also now "…"; that too takes effect after the restart."; one restart applies both.
- "**Follow system**" looks at Windows' **current display language**, and decides at every start from the display language at that moment.
- **"Follow system" only knows Chinese / English / Japanese**: if the system is one of the three, it follows it; for any other language (French, German, Korean…)
  **it always falls back to English, not Chinese**. Friends overseas seeing English on first launch is by design, not a bug.
  A Traditional Chinese (Taiwan / Hong Kong) system currently gets the Simplified Chinese interface.
- **Only the interface text changes, not the way dates and numbers are written**: dates and numbers still follow Windows' regional settings, so after switching to English
  dates are written as before, which is normal.
- The language is applied before the program creates any window, so even the earliest startup message (the "LifeSaver is already running!
  Please check the tray area." shown when it is started twice) is in the language you chose.
- **You can't get lost after switching to the wrong one**: the last three options read "简体中文", "English" and "日本語" in every language; the first one changes with
  the interface language ("🌐 跟随系统" in Chinese, "🌐 システムに従う" in Japanese), so just look for the 🌐 globe icon.
  The button doesn't move; it is always at the bottom left.

About logs and history records:

- **Most of what is in the logs also follows the interface language** (logs are in "library folder \ Logs \"). A few records about library maintenance / migration
  (garbage collection, export, index upgrades and so on) are currently always in Chinese; seeing Chinese lines there isn't a bug. Tags such as `Game=` and `Path=` in the logs
  are always in English, so logs in different languages can still be compared with each other.
- **Backup reason labels** written by the program (such as "Manual backup" and "Pre-restore backup") are only translated when displayed, so after a language change
  these labels in the save tree change too; **names you gave to snapshots yourself are kept as they are and are never translated**.
- **The language setting doesn't travel with the library**: it is stored in this machine's program settings, and an exported `.lsbak` package **doesn't contain** it.
  If you send a package to a friend, their own setting still applies on their side.

> The English and Japanese interfaces are AI-translated first drafts (the Japanese one is of beta quality): "About LifeSaver" in Settings always says so, the "Before you start" notice shown on first launch in the English / Japanese interface has a point about it,
> and so does the hover text of the language button at the bottom left of Settings. The text in the three languages is maintained as a set, so you won't find a sentence left untranslated or another language suddenly popping up;
> but the Japanese is still waiting for a native speaker's review. If you see anything awkward or mistranslated, please let the author know in one of the ways described under "Feedback".

</details>

### Updates

The installed version of LifeSaver checks GitHub for updates automatically. Under "**Updates**" in "About LifeSaver" in Settings you choose one of three ways:

- **Update automatically** (recommended; the default): a new version is downloaded in the background and installed at the next start; a notice appears at the top of the main window, and to install it right away, click "Restart and update now" in the notice.
- **Ask me first**: it still checks and downloads, but **never installs on its own**: a notice appears at the top of the main window, and it's installed only when you click "Restart and update now".
- **Don't check automatically**: it doesn't go online to check. When you want to, click "Check now" in "About LifeSaver".

While LifeSaver stays open (including in the tray), it checks again every 20 hours. Once a download finishes there is **no dialog and no tray notification** (you may be playing a full-screen game); a notice just waits at the top of the main window, where you see it when you open the main window. While you are playing a game launched from LifeSaver, or a backup or restore is in progress, clicking "Restart and update now" doesn't restart right away; a dialog says which of these things is going on.

<details>
<summary>Details: when each of the three ways checks and installs, how to dismiss the notice, and when it doesn't restart</summary>

Under "Updates" in "About LifeSaver" in Settings you choose one of three ways:

- **Update automatically (recommended; the default)**: LifeSaver checks about half a minute after it starts, and then every 20 hours for as long as it stays open (also when it starts with Windows and stays in the tray the whole time; it doesn't check if the last check was less than 20 hours ago, and a check with "Check now" in Settings counts too). A new version is downloaded in the background and installed at the next start; a "LifeSaver v… is available" notice appears at the top of the main window, and to install it right away, click "Restart and update now" in the notice. Click the ✕ on the right of the notice to dismiss it: the update is still installed at the next start, and you aren't reminded about this version again during this run.
- **Ask me first**: it still checks and downloads, but **never installs on its own**, not at startup either: a notice appears at the top of the main window, and it's installed only when you click "Restart and update now"; if you don't click, it isn't installed. Click ✕ to dismiss it: it isn't installed, you aren't reminded about this version again during this run, and you are reminded again after the next start of LifeSaver.
- **Don't check automatically**: it doesn't go online to check, and no notice appears. When you want to, click "Check now" in "About LifeSaver": if it finds a version, it downloads it and asks whether to restart now; click "No" and it is installed at the next start (since you clicked yourself). At the next start, only **the version you were most recently told would be "applied automatically on the next launch"** is installed: one downloaded with "Check now", or one whose notice saying it would be installed automatically at the next start you dismissed while on "Update automatically". A version you were never told that about (for example one downloaded under "Ask me first") isn't installed after you switch to "Don't check automatically", and the notice at the top of the main window goes away too. Once you have chosen "Ask me first" and saved, all earlier "install at the next start" promises are void; if you later switch to "Don't check automatically", click "Check now" once more to install.

After "Check now" in Settings finds and downloads a version, the same notice appears at the top of the main window; if you then click "No" when asked whether to restart now, the notice goes away too, and you aren't reminded about this version again during this run. The notice's wording follows the update mode in effect at the moment: if you change the update mode in Settings and save, the notice follows once the settings window closes.

If the update source can't be reached (offline, GitHub unreachable), that doesn't count as a check: it tries again 10 minutes later, and the longer it stays unreachable the longer it waits (1, 2, 4, 8, 16 hours, at most 20 hours); once it gets through, it's back to every 20 hours. After the computer has been asleep or hibernating, it catches up within an hour of waking. If "Check now" in Settings can't reach the update source, the status line says "Check failed" and why.

If the old "check for updates at startup" option was checked, you get "Update automatically" after upgrading (the same as before); if it was unchecked, you get "Don't check automatically".

Automatic updates go through Velopack: when a new version is found, a **delta** is downloaded in the background (only the files that changed). The portable version / development builds don't update automatically.

**When an update is installed, and whether it interrupts you** (wherever "installed at the next start" is said below, under "Ask me first" it means "you are reminded again after the next start"; under "Don't check automatically" it only applies to the version you were most recently told would be installed at the next start):

- The notice just waits: it stays up while a game is running or a backup is in progress, without getting in your way. Only when you click "Restart and update now" in the notice, or before you are asked whether to restart now after "Check now", does LifeSaver look at whether it can quit right now (and once more at the moment you click "Yes"). It **doesn't restart** while any of the following is going on: a game launched from LifeSaver is running or starting, the exit backup after a session is still running, a backup / restore / import is in progress (or an import is waiting for its restart), a long operation is on the main window's progress bar or in a progress dialog (back up all, a scan, whole-library extraction, a check-up…), an "Export now" you clicked hasn't finished, or another LifeSaver is open. A "Can't restart to update right now" dialog then says which of these it is; the notice stays up, so click it once they're done; if you don't, the update is installed **the next time LifeSaver starts**.
- When it can quit, it closes normally, just like "Exit" from the tray: any exit confirmation that is due is still asked (click "No" and it doesn't quit), unfinished writes are finished first, and only after that does the updater install the update and reopen LifeSaver automatically.
- If you didn't click, clicked "No", or it couldn't restart this time: at the next start of LifeSaver, it first quits, the updater installs the update, and LifeSaver reopens automatically (a start with Windows still comes up the way a start with Windows does). If another LifeSaver is still open, nothing is installed this time and it starts as usual; the notice still appears during this run, and the update is installed next time.
- If the updater (`Update.exe` in the install folder) can't be found, no notice appears and there is no restart; the Settings route tells you so, and it tries again at the next start.
- **While the library is inside LifeSaver's install folder, updates aren't installed until it has been moved**: installing an update replaces the program folder inside the install folder wholesale, and the library could be deleted with it. Downloading goes on as usual, but nothing is installed at startup, no update notice appears, and there is no restart to update. When you clicked "Check now" in Settings, a dialog explains this (the status line on the "About" card still says the version will be applied automatically on the next launch; go by the dialog), and after an automatic check it is only noted in the log. Once you have moved the library as the "Your save library is inside LifeSaver's install folder" notice at the top of the main window says, the update is installed at the next start (see step 2).
- **Updates aren't installed either while a library move hasn't been tidied up**: while it is waiting to run, stopped in the last few steps, abandoned halfway, or the move record can't be read, nothing is installed at startup and no update notice appears at the top of the main window; "Check now" doesn't restart either once it has downloaded the update (the "Can't restart to update right now" dialog that appears says the last library move hasn't been finished up yet). The start that finishes the tidying installs as usual. When all that remains is deleting the original copy in the background, nothing is blocked (unless the original copy is inside the install folder). See "Moving the library".
- **Nor is anything installed on its own when the config file config.json couldn't be read this time** (the start that tells you the config file is corrupted and starts with the default config): LifeSaver doesn't know which update mode you chose, so nothing is installed at startup; once an update is downloaded, the notice at the top of the main window says it won't be installed on its own, and it is only installed when you click "Restart and update now".

</details>

### Advanced settings (edit the config file by hand)

The settings below aren't in the interface; you have to edit the config file `%LocalAppData%\LifeSaver\config.json` by hand. You will normally never need them.

Before editing, right-click the tray icon → "Exit" first (the × at the top right of the window only sends LifeSaver to the tray by default): LifeSaver reads this file only once, at startup, and while it is open it also writes its own copy back wholesale, overwriting your changes. Key names have to match the examples exactly (they are case-sensitive). It is best to make a copy before editing; if you break the file (for example with an extra comma), the next start tells you the config file is corrupted and starts with the default config, and the broken file is saved separately as `config.json.corrupt-…`.

<details>
<summary>Details: StrictHashMode (strict hash mode), UpdateFeedUrl (overriding the update source)</summary>

**`StrictHashMode`: strict hash mode**

`false` by default. When it is on, LifeSaver **recalculates the hash of every file** on every backup instead of taking
the fast path of "same file size + same modified time = content unchanged".

**When to turn it on**:
- You have written files into a game folder with a tool that **preserves modified times**, such as robocopy `/COPY:DAT` / `cp -p`
- You suspect a game writes its saves several times within the same second (so that size + modified time look unchanged although the content changed)
- You are extremely cautious and would rather be a little slower and 100% correct

**The cost**: batch backups of a big library are 3-10× slower.

```json
{
  "RepoPath": "...",
  "StrictHashMode": true
}
```

**`UpdateFeedUrl`: overriding the update source (normally leave it alone)**

Automatic updates go through Velopack: **the installed version needs no configuration**, and the default update source (GitHub Releases) is built in.
When a new version is found, a **delta** is downloaded in the background (only the files that changed) and installed at the next start; a notice appears at the top of the main window, and to install it right away, click "Restart and update now" in the notice
(this is the default "Update automatically"; for the other two ways, see "Updates").
`UpdateFeedUrl` in `config.json` (or the environment variable `LIFESAVER_UPDATE_FEED`) can override the update source;
it is meant for testing / self-hosted mirrors only. The portable version / development builds don't update automatically.

</details>

---

## When something goes wrong

### Known issues

These are the things that are known and not yet solved in 0.4.0-beta, and what to do when you run into them.

**Where the library is kept**

- Keep the library in **an ordinary folder on an internal drive of this machine**. These kinds of places aren't allowed, and Settings refuses them on the spot (see step 2):
  - **Network locations**: a NAS, a shared folder, a mapped network drive;
  - **External drives**: a USB flash drive, an external hard drive, an SD card. LifeSaver recognizes these by the drive's type and interface: **Thunderbolt / eSATA enclosures can't be recognized**, and what can't be recognized can't be blocked, so please keep the library off them yourself;
  - **Cloud sync folders**: only cloud clients that register their sync folder with Windows (such as OneDrive) can be recognized. **Ones that don't register, such as Baidu Netdisk and Aliyun Drive, can't be recognized or blocked**,
    and you aren't warned either; whether another cloud drive can be recognized depends on whether its client registers. Please don't put the library into any cloud sync folder;
  - **LifeSaver's install folder** `%LocalAppData%\LifeSaverApp\`.
- If the library is already in one of these places: it opens as usual at startup, but a reminder stays at the top of the main window; and while the library is on a network location, in a cloud sync folder or on an external drive, you can't import.
  Move it to an internal drive with Settings → "Library" → "Move elsewhere…" (see "Moving the library").
- To also keep a copy on a USB flash drive, an external hard drive, a NAS or a cloud drive: use Settings → "Backup & migration" → "Automatic export", which exports the whole library as one package to that place on a schedule (see "Automatic export").

**Changing machines, and two machines using the same library**

- Across machines, the only way is to pass exported `.lsbak` packages back and forth with export / import; there is no automatic sync.
- **An import replaces everything; it does not merge**: games that this machine has and the package doesn't (together with their snapshots), and, for games on both sides, the snapshots that exist only on this machine, are gone after the import.
  Before importing, the confirmation dialog lists one by one what would be lost; LifeSaver also first exports this machine's current library automatically as a pre-import backup, so a wrong import can be undone (see "Exporting and importing packages").

**Some games aren't backed up completely, or aren't backed up automatically**

- **Games whose saves can't be identified**: a game whose "Backup strategy" in the details panel is 🟡 "Auto-detect" is backed up from LifeSaver's guess based on common save folder names and file types, which isn't guaranteed to be complete; for one marked 🔴 "No saves found", nothing that looks like a save was found and backup is paused
  (the "Status" drop-down on the toolbar can filter them out by color).
  🔵 "Engine default" backs up according to the engine's save conventions, and misses saves if the game writes them somewhere outside those conventions.
  What to do: launch the game from LifeSaver and play once. For a game whose save location isn't settled yet, the location is worked out on exit; for a 🔵 game that wrote save-like files outside the conventions, you get the reminder "Backup rules may be missing save locations".
  You can also click "Preview backup / lock in rules" under "More actions" in the details panel to see which files would be backed up, and write backup rules yourself if it isn't right (see "Backing up" and "Custom backup rules").
- **Games opened directly from Steam, the desktop or another launcher aren't backed up automatically on exit**: automatic backup only knows about games launched from LifeSaver.
  Launch from LifeSaver (Steam games too; LifeSaver hands them to Steam to start), or click "Back up now" in the details panel when you finish playing.
- **For games with anti-cheat protection, the exit may not be detected correctly** (mostly online games, such as Genshin Impact and Valorant): LifeSaver may not be able to identify the game's main program.
  A Steam game launched from LifeSaver reports "Launch detection timed out", and that session isn't backed up automatically; other games may be taken to have exited while you are still playing, so the exit backup for that session is made too early.
  In both cases, your progress at the end of the session wasn't backed up automatically. Click "Back up now" by hand when you finish playing.
- **A game opened from outside through a wrapper launcher may be taken as "not running"**: LifeSaver doesn't let you restore while a game is running (see "Quit the game before restoring" in the details under "Manage branches").
  For games opened directly from Steam or the desktop, it looks for the program by name; but if you opened the game outside LifeSaver through a launcher, and the real game program has a different name from the launcher, it may fail to recognize that the game is running and so doesn't stop you.
  A game that is still open may then overwrite the saves you just restored at its next save or on exit. Before restoring or catching up, please make sure yourself that the game has fully exited. Games launched from LifeSaver don't have this problem.

**Files moved away by restores**

- A restore takes saves that appeared after the snapshot out of the game's save folder ("moved away", see "Restoring"). Files that are moved away **don't go to the Windows Recycle Bin**: before anything is touched, they have already been stored in the pre-restore backup.
  To get them back, open "Files moved away by restores…" on the right in Manage branches, or Settings → "Maintenance and diagnostics" → "Files moved away by restores…".
- If you don't want restores to move anything away: check "Never move anything away when restoring" under "General" in Settings, and save.

**Automatic export**

- Automatic export is new in this version and still **experimental**; feedback is welcome (see "Feedback").
- After importing a package from a different library (for what counts as a different library, see "Importing and automatic export" under "Exporting and importing packages"; importing a package this library exported itself usually isn't affected), switching libraries with "Switch to another library…" or "New library…", claiming an old machine identity, or copying the library elsewhere by hand, **the old packages written before that are no longer cleaned up automatically**:
  LifeSaver can't tell that they belong to the current library, and to avoid deleting the wrong thing it leaves all of them alone. Please delete them in the destination folder yourself. A move with "Move elsewhere…" isn't affected.
  The destination's row in Settings says: "The destination also has N package(s) this machine wrote earlier that don't belong to the current library (… in total); automatic cleanup won't touch them." "Show in File Explorer" next to it opens that folder.
  After any of these except claiming an old machine identity, that row also no longer shows the time and file name of the export made before the switch: until something has been exported to this destination since then, it says "Nothing exported here since the library was switched or replaced."
  If the library has games, the next check that can go ahead exports a package to this destination even if it isn't due yet, and even if the library is exactly the same as the package from before the switch (for example, you switched back to a library that hasn't changed since). The two packages then hold the same thing; as above, delete the old one yourself.
  Claiming an old machine identity keeps the same library: the row still shows the time and file name of the last export, and exports still happen only when the destination is due and the library has changed.
- When the same library is open in two LifeSavers at once (for example two Windows accounts on this machine both have LifeSaver open on the same library), an automatic export running on one side doesn't make way for a backup or restore on the other side:
  if the other side still hasn't got its turn after ten seconds or so, it reports "Another LifeSaver instance (or operation) is using this library" and that action isn't done this time. This can't happen when LifeSaver is only open in one account.
- Exporting to the sync folder of a cloud drive such as OneDrive, Baidu Netdisk or Nutstore (Jianguoyun), and exporting to USB flash drives and NAS devices, haven't been fully tested on real machines yet (for example the step that deletes old packages according to "Keep" inside OneDrive).
  If you use them, please look into the destination folder the first few times: was the package written, and were old packages cleaned up according to "Keep"?
- When exporting to a cloud sync folder that can't be recognized, such as Baidu Netdisk, the package may be written into it directly, and the sync client may see and upload the half-written `.partial` first (see "Automatic export").

**Interface language**

- The English and Japanese interfaces are AI-translated first drafts (the Japanese one is of beta quality); reports of mistranslations are welcome (see "Feedback"). "About LifeSaver" in Settings says the same.

**Installing and updating**

- LifeSaver isn't code-signed: when you double-click the installer, Windows SmartScreen may block it ("Windows protected your PC"); click "More info" → "Run anyway".
- On a computer with Windows 11's "Smart App Control" turned on, LifeSaver can't be installed, can't be opened and can't be uninstalled, and it can't be allowed individually; the only way is to turn Smart App Control off first (for how to turn it off, and how to repair the install afterwards, see step 1 of "Get started in 5 minutes").
- Downloads and automatic updates both go through GitHub, which can be very slow from mainland China.
- On the start right after a library move with "Move elsewhere…", if an update happens to have been downloaded already, LifeSaver goes on to install the update and restarts once more automatically,
  and the banner saying the library has been moved isn't seen that time (except when the library used to be inside LifeSaver's install folder and was moved to a different drive: then the update waits until the original copy has been deleted and is installed at the next start). The library has been moved and doesn't need to be moved again; for a move to a different drive, the original copy is still deleted in the background, and "The original copy has been deleted." still appears when that is done.

**Privacy**

- Logs record game names and full paths (the paths usually contain your Windows user name), and a diagnostic bundle also includes the full logs.
  If that matters to you, don't post logs or diagnostic bundles in public places (such as the public Issues); send them to the author by email instead (see "Diagnostics and feedback").

### FAQ

**Q: How much space do backups take?**  
A: It depends on the kind of game. For visual novels / RPG Maker games, one backup is usually a few MB to a few dozen MB; for big Steam titles it may be dozens to hundreds of MB. LifeSaver deduplicates automatically (identical content is stored only once) and compresses with zstd: when the same saves are backed up many times, content that hasn't changed isn't stored again, so over time it uses far less space than "copy-and-paste backups".

**Q: What happens if I don't launch the game through LifeSaver?**  
A: LifeSaver doesn't back up automatically (it has no way of knowing you played). But you can right-click the game → "Back up now" to trigger a backup by hand.

**Q: The game exited, but the dialog for choosing the save folder didn't appear?**  
A: There are a few possible reasons:
- LifeSaver judged the game to be "self-contained" (such as RPG Maker MV/MZ, whose saves are under save\ in the game folder) → it is backed up directly without asking
- The game is on "🔵 Engine default" (the engine was recognized, and it is backed up by the engine's save conventions) → it is backed up directly without asking; only when something is written outside the engine's default location do you get the reminder "Backup rules may be missing save locations"
- "Don't auto-detect saves for this game anymore" was checked for this game → to turn detection back on: right-click the game → "More actions" → "Re-detect save folder", and uncheck that option in the dialog that appears after the next time you launch from LifeSaver and quit the game
- An anti-cheat system (as in Genshin Impact / Valorant) protects the process, so LifeSaver can't detect the game exiting → for now, automatic backup with LifeSaver isn't recommended for such games (see "Known issues")

**Q: Why are some games marked with a red "No saves found" and their backup skipped?**  
A: Automatic detection found nothing that looks like a save in the game. Rather than back up a pile of game data and give the illusion of "backed up", LifeSaver says so and pauses (for a manual backup, the notification title is "Backup skipped"). **Just launch the game from LifeSaver and play once** (the save location is detected automatically on exit), or set it up by hand in the details panel. See the four colors in the "Backing up" section.

**Q: What is the "Backup rules may be missing save locations" dialog that appears after playing?**  
A: LifeSaver saw the game write likely save files to a location the backup rules don't cover. Check the locations that really are saves and click "Add N checked locations" to add them; for ones you are sure aren't saves, check only those and click "Always ignore checked locations". Leaving some unchecked, or leaving the whole thing alone, is fine too (you are asked again after the next exit). See "Mismatched-save protection" in the "Backing up" section.

**Q: I clicked "Always ignore checked locations" / "Stop checking this game" / "Don't auto-upgrade" and want to change it back. How?**  
A: Select that game; at the bottom of the details panel there is a "Turned-off reminders (N)" card, collapsed by default (N is the number of reminders that can be turned back on; it only appears when you have turned something off). Open it and click "Turn back on" / "Remind again". When the whole details panel is hidden, right-clicking the game also gives you the same "Turned-off reminders" submenu. These switches travel with the library, so once you change one back, it is restored on every machine.

**Q: Why does importing a backup ask for the password first, and why does verifying take a few seconds?**  
A: Verifying the password of an encrypted backup requires reading the whole file once (a few seconds for several hundred MB). The benefit of verifying first: a mistyped password can be re-entered on the spot, rather than being discovered halfway through the import after you clicked "Import and replace".

**Q: After importing a package, games "have gone missing" / a lot of games are gray?**  
A: Those games haven't had their install path located on this machine yet. The "Playable on this machine" switch on the toolbar (on by default) hides games that aren't located; turn it off to see them all. For games that really are installed on this machine: right-click → "Locate on this machine…", or simply scan the games drive again and let them be paired up automatically.

**Q: What does it mean when the backup-finished notification carries a yellow warning?**  
A: The backup ran and a snapshot was made, but something unusual happened along the way; LifeSaver tells you so rather than pretending all is well. The common cases:
- "The backup rules didn't take effect (parsed empty / errored); this backup used automatic detection" → the rules are written wrong. Right-click the game → "Edit paths / rules…" → the "Backup rules" tab; the editor marks problem lines in red
- "N file(s) failed to read" → most likely the game is still open and holding the files. Those files keep the version from the previous backup (they don't disappear from the snapshot); close the game and back up once more by hand
- "This snapshot is empty (0 files)" (for a game with rules: "The backup rules matched 0 files") → nothing was backed up; check the save folder settings

**Q: Restoring a snapshot says "Partial restore: x/y files succeeded"?**  
A: Some files couldn't be written back; the most common reason is that the game is still open and the files are locked. Close the game and restore once more; the message lists the specific kinds of problems.

**Q: Does it run on Linux / macOS?**  
A: No. LifeSaver is Windows-only (it is built on WPF) and relies heavily on Windows path variables. Cross-platform support is on the roadmap, but there are no short-term plans.

**Q: Can I keep the library on a cloud drive / in a OneDrive sync folder?**  
A: **No.** A sync client may upload a file while LifeSaver is halfway through writing it, create conflict copies, or replace files with online-only placeholders, and two machines opening the same library at once will overwrite each other. Any of these can damage the library.
Picking a cloud sync folder in Settings is refused, and nothing is saved; if the library is already there, a reminder that doesn't go away by itself appears in the main window after startup and tells you how to move it (see step 2).
**To sync your backups to a cloud drive, use automatic export under "Backup & migration"**: it exports the whole library as one `.lsbak` into the cloud drive's sync folder on a schedule, and the cloud client uploads it (see "Automatic export").

(**Network locations**, that is, a NAS, a shared folder or a mapped network drive, are **not supported** for the library either; LifeSaver's install folder `%LocalAppData%\LifeSaverApp\` can't hold it either;
and neither can **external drives** (a USB flash drive, an external hard drive, an SD card); to keep a copy on an external drive, use automatic export as well.
Cloud clients that don't register their sync folder with Windows can't be recognized by LifeSaver and aren't blocked, so please avoid them yourself (see "Known issues").)

**Q: How do I move the library to another drive?**  
A: Settings → "Library" → "Move elsewhere…", and pick an empty folder. LifeSaver restarts and does the move before it opens the library: for a move to a different drive, it copies first, reads every file back to check it, only switches over when everything matches, and then deletes the original copy in the background (it doesn't go to the Recycle Bin).
There is no need to copy the folder by hand. See the "Moving the library" section.

**Q: What if the power fails / the program is ended halfway through moving the library?**  
A: Do nothing, **don't move or delete those folders by hand**, and just start LifeSaver again: if it hadn't switched to the new location yet, it rolls back and uses the original library; if it had started switching, it carries on and finishes. See the "Moving the library" section.

**Q: Does uninstalling LifeSaver delete my backups?**  
A: **No.** Uninstalling LifeSaver from Windows "Settings → Apps" only deletes the install folder `%LocalAppData%\LifeSaverApp\`; the data folder `%LocalAppData%\LifeSaver\` (`config.json`, and the default library `Repo\`)
and a library you keep elsewhere are left as they are and work as usual after reinstalling. The exception: a library placed inside the install folder is deleted along with the uninstall. Settings doesn't allow putting it there, and if it is already there, the main window reminds you to move it.
Uninstalling also removes the startup entry written by "Start LifeSaver with Windows" (only the one pointing at this install), so after uninstalling, Windows doesn't go looking for a program that is no longer there at startup.

**Q: Can I recover a snapshot I deleted in LifeSaver by mistake?**  
A: **No.** "Delete snapshot", "Delete branch" and "Clear history" all delete directly; there is no recycle bin for them, and what is deleted can't be brought back. The underlying save data is only really cleared when you run "Garbage collection", but the list recording "which data this snapshot is made of" is already gone and can't be pieced together again. So **make sure you no longer need it before deleting**; if you are only worried about it being auto-trimmed, protecting it with "Lock / unlock" or "Name / rename" is enough, and there is no need to delete.

**Q: How do I keep an important save from being auto-trimmed?**  
A: Select that snapshot in "Manage branches" and click "**Lock / unlock**" to put a 🔒 on it. A locked snapshot is never deleted automatically by "Max snapshots to keep" or time-gradient retention. Note: a lock only protects against **auto-trim**; you can still delete the snapshot yourself with "Delete snapshot".

**Q: Does LifeSaver secretly upload my saves / Steam ID / game list?**  
A: **No.** The only time LifeSaver goes online is when the installed version checks GitHub Releases for a new version and downloads updates (after a check it doesn't check again for 20 hours, also while it stays open; if it can't get through, it tries again a while later; you can choose "Don't check automatically" under "Updates" in "About LifeSaver" in Settings). It doesn't upload your saves, your game list or any personal data. Your Steam ID / computer name / game list are only stored in the library and the program settings on your own machine and aren't sent to any third party.

**Q: What do I do if LifeSaver crashes / I find a bug?**  
A: On a crash, an error window appears; **click "Create diagnostic bundle"** (the zip is created on the desktop) and attach it to an email. If you only want to paste text, click "Copy all". Log files are in "**library folder \ Logs \\**". See the "Diagnostics and feedback" section.

**Q: At startup a dialog says "This library needs a newer LifeSaver", and then it exits?**  
A: The library was opened and upgraded by a newer version of LifeSaver (for example another machine has a newer install), and the LifeSaver on this machine is too old. So as not to damage the library, it refuses to open it and writes nothing.
Update LifeSaver to at least the version named in the message and it will open. If you just want to use a different library for now, change `RepoPath` in config.json; on the next start LifeSaver asks "Not the library from last time", so click "Use this one".

**Q: At startup LifeSaver says "Library not found", "Not the library from last time" or "Not a library"?**  
A: The library location in your settings doesn't hold the library this machine used last time: the library was deleted, renamed, moved, or replaced with another one. LifeSaver asks first and creates or changes nothing.
If you moved it, click "Find it…" and pick the folder it's in now; if you do want the library that's there now, click "Use this one"; if you don't need the original anymore, click "Create an empty library here". See the details under step 2.

### Diagnostics and feedback: getting material to the author

LifeSaver never reports anything on its own: **when something goes wrong, the author only sees it if you send the material yourself**:

- **The program crashed**: in the "Unexpected error — LifeSaver" window that appears, first click "**Create diagnostic bundle**" (a zip, created on the desktop), then click "**Email the author**", and then **drag that zip from the desktop into the email as an attachment yourself** (the email button can't attach files); add a line about what you were doing before the crash.
  If LifeSaver hit an error of its own and simply vanished without warning, the next start asks "Generate a diagnostic bundle?"; please click "Yes". After a power cut, a system freeze or a forced end it doesn't ask; just send the logs as described in the next item.
- **No crash, you just want to report a bug**: Settings → "Maintenance and diagnostics" → "**View log**" → "Open log folder", and attach the log files in it to an email; describe how to reproduce the problem, add screenshots, then click "Copy version info" under "About LifeSaver" in Settings and paste the version and system information into the email.
- Send the email to machineobsession@gmail.com.

Logs and diagnostic bundles contain game names and full paths (the paths usually include your Windows user name); **don't post them anywhere public**, send them by email.

<details>
<summary>Details: where the logs are, the log size limit, what a diagnostic bundle does and doesn't contain, version numbers</summary>

LifeSaver never reports anything on its own (the installed version checks GitHub once after it starts to see whether there is a new version; apart from that it doesn't go online):
**when something goes wrong, the author only sees it if you send the material yourself**. There are two kinds of material: log files, and a diagnostic bundle, which can only be created when something has gone wrong.

**Viewing the log / finding the log files**: the gear button → Settings → the "**Maintenance and diagnostics**" card, collapsed by default → open it → "**View log**".

- What opens is the built-in log viewer, which shows only **the newest** log file; when the file is very large, only the last part is shown (a note at the top says so).
  There are three buttons at the top: "Refresh", "Open log folder" and "Copy all"; when you are done, click "Close" at the bottom right.
- The log files themselves are in "**library folder \ Logs \\**". Normally there is only one file, `lifesaver.log`; a new one is started only when it reaches about 20 MB,
  so there **may be more than one** there. To send them, click "Open log folder" and attach all the files in it to the email.
- "**Total log size limit (MB)**" on the same card (0–500, default **80**) is the limit for **all log files added together**:
  0 = no limit; 20 or more keeps whole files in steps of 20 MB (enter 30 and 20 MB is actually kept; enter 50 and 40 MB is kept); a number below 20
  shrinks the single file to that size, and exactly what you entered is kept (10 = 10 MB). Save after changing it; **it only takes effect after a restart**.

**The diagnostic bundle (a zip): there is no button for it in Settings**. It only appears when something has gone wrong, in two ways:

- The interface hits an error and the "Unexpected error — LifeSaver" window appears → "Create diagnostic bundle" at the bottom. This window appearing **doesn't mean the program
  is dead**; when you are done with it, click "Continue" and you can usually go on using LifeSaver.
- LifeSaver **simply vanishes without warning** (no window appears at that moment) → **the next start** asks whether to create a diagnostic bundle ("LifeSaver exited abnormally last time due to a background error… Generate a diagnostic bundle?");
  **please click "Yes"**. This dialog appears only once; after you have answered, it doesn't ask again. It only asks when LifeSaver exited because of an error of its own; after a power cut, a system freeze or a forced end it doesn't ask, and you can just send the logs.
- The zip is created on the **desktop** (with a file name like `LifeSaver-diag-20260727_142530.zip`); when it is done, File Explorer opens automatically
  with the file selected.
- **The program never crashed and you just want to report a bug**: then there is no diagnostic bundle to create; attach the logs from Logs to the email as described above.

**What a diagnostic bundle contains and doesn't contain** (worth knowing before you send one):

- **It contains**: up to the 3 most recent log files; a copy of the config **with the library path and machine name removed**; a small text file
  (creation time, version, operating system, .NET version, system locale), plus the details of that exception when it was created from the crash window.
  If the library has ever been moved, it also includes the move record (with library paths removed), the per-file list and the 2 most recent move logs; the small text file also has a one-line summary of the automatic export status (without paths).
- **It doesn't contain**: the content of any save file, or any password (the config has no password entry at all; the password for an encrypted export is typed each time and never written to disk).
- **But the log text itself isn't masked in any way**: your game names, the full paths of game install folders and exes, and the library path all appear in it
  (on Windows, such paths usually include your user name). Only the config copy has its paths removed; the logs aren't affected,
  so **both kinds of material carry paths**. If that matters to you, open them and have a look before sending.

**Sending it to the author**: "Email the author" in the crash window opens your mail client with the recipient and subject filled in, but
**it can't attach files**. The whole procedure is three steps: **first click "Create diagnostic bundle" → then click "Email the author" → drag that
zip from the desktop into the attachments yourself**, and add a line about what you were doing before the crash. If the mail client doesn't start, send the email by hand to machineobsession@gmail.com.

- "Copy all" copies the full report (time, version, operating system, current library path, exception details, the last 50 lines of the log),
  which is suitable for pasting straight into the body of an email.
- **Please include the version number when reporting a bug**: what the author wants most is the full version with the build number (like `0.4.0-beta+abc1234`),
  which appears in the body of the crash report and in the small text file in the diagnostic bundle; the "Version …" shown under the title of the "About LifeSaver" card in Settings is a short form (without the build number after the `+`).

</details>

---

## Privacy, feedback and license

### Privacy and data safety

- **Almost entirely offline**: apart from the installed version checking GitHub for new versions (you can choose "Don't check automatically" under "Updates" in Settings), LifeSaver doesn't connect to any server and doesn't upload your saves, your game list or any personal data. All the data is on your own machine: the library, and this machine's settings in `%LocalAppData%\LifeSaver\` (if you have set up automatic export, packages are written to the folders you chose).
- **Backups in the library aren't encrypted** (for speed). Keep that in mind before handing the library folder to someone else or uploading it to a cloud drive; to encrypt, set a password when you use Settings → "Backup & migration" → "Export package..." (leave it empty = no encryption), and the exported `.lsbak` is encrypted with AES-256-CBC + HMAC.
- **Two machines' progress never silently overwrites each other**: the library records which machine the active snapshot is from; if this machine hasn't caught up, you are asked first when you launch or back up; `%variable%` paths in rules are resolved again for the current Windows user. But importing a package replaces the whole library; it does not merge (see "Known issues").

### Feedback

The "About LifeSaver" card in Settings has four buttons, all of which open pages in the public repository `machine-obsession/LifeSaver-releases`: "**User guide**" = this guide (it opens the version in the language the interface is in), "**Homepage**" = the repository's front page, "**Report an issue**" = the repository's Issues, "**Support the author**" = the Support section on the front page (LifeSaver is free to use; tips are entirely voluntary). Under the card title is the current version (like `0.4.0-beta`), and the same card also has the three-way "Updates" choice, "Check now" for updates, and the third-party licenses.

- **Email**: machineobsession@gmail.com
- **Issues**: [github.com/machine-obsession/LifeSaver-releases/issues](https://github.com/machine-obsession/LifeSaver-releases/issues). These Issues are public, so don't post logs or diagnostic bundles there (they contain your paths); send them by email.
- **Crash reports**: click "Create diagnostic bundle" in the crash window and attach the zip created on the desktop to an email (the email button can't attach files, so you have to drag it in yourself); see "Diagnostics and feedback".
- **Feature suggestions / bug reports**: screenshots + steps to reproduce + the LifeSaver version number are the most useful.

### License

LifeSaver is **free for personal and non-profit use** (tips are welcome). Streaming or recording your gameplay counts as personal use even if you earn money from ads or donations; and playing games yourself counts as personal use wherever you do it (at a company or an internet cafe too). Use by a for-profit business or organization (for example on the computers of a company, an internet cafe or a gaming center), or as part of a product or service offered for a fee, requires a separate paid commercial license; contact the author by email.

You may give the official, unmodified installer or portable package to other people free of charge (putting it in a zip, renaming the file or sharing it through a file-sharing service is fine); **you may not resell it or charge for it (points, coins, paid memberships, and rewards paid per download or per new user all count as charging), you may not repackage, rebrand or wrap it and then distribute it, and you may not modify, translate or decompile it** (except to the extent that the law expressly permits decompiling). "Before you start", shown the first time you open LifeSaver, says the same: using it means you accept the license. It is not open-source software, and the source code is not part of the grant.

The saves and backup files you create with LifeSaver are your own. The full terms are in `LICENSE` in the install folder, and can also be opened with "LifeSaver license" under "About LifeSaver" in Settings; if the Chinese and English versions differ, the English version prevails.

Third-party dependencies (CommunityToolkit / WPF-UI / Serilog and others) are all under the MIT / Apache 2.0 licenses; the list is in `THIRD_PARTY_LICENSES.md`. The installer carries the whole .NET runtime and WPF (MIT, also listed in `THIRD_PARTY_LICENSES.md`); the notices for other people's code inside the runtime (zlib-ng, Brotli and others) are in `dotnet-runtime-THIRD-PARTY-NOTICES.txt` in the install folder. All of these files are under the install folder `%LocalAppData%\LifeSaverApp\current\`.
