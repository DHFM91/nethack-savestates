# NetHack Savestates

A small, local, in-browser checkpoint tool for **NetHack 5.0**. Every time you save your game, it copies the save file into a numbered checkpoint. Restore any checkpoint later to go back to that exact point. That lets you save-split a whole game, segmented-speedrun style, and see parts of NetHack you might never reach otherwise.

**Use it here:** https://davidfeuling.com/nethack-savestates/

> **Heads up:** this is an unofficial hobby tool, vibecoded with AI-assisted coding and **mostly untested**. It is not affiliated with or endorsed by the NetHack DevTeam. It runs entirely in your browser: nothing is uploaded, and your files stay in folders you choose. It copies and overwrites save files, so **keep your own backups**. Use it at your own risk. It is meant for your own local single-player games only, not public servers or tournaments.

## What you need

- **Windows** with **NetHack 5.0** from [nethack.org](https://www.nethack.org/) (the zip version).
- **Google Chrome** or **Microsoft Edge** on a computer. The tool uses the browser's folder access feature, which Firefox and Safari don't support.

## How it works

NetHack keeps your whole game in one save file. When you press `S` (save and quit), it writes that file. When you load the game again, it deletes the file. That deletion is what makes death permanent.

This page watches the folder NetHack saves into. Each time a new save file appears, it copies it into a checkpoint folder you pick, as `cp-<time>/`. It also writes a list of your checkpoints to `savestates-index.json`. To go back, you restore a checkpoint: the tool copies that save back into NetHack's save folder, and you load it as normal.

It's all plain files on your own computer, so you can browse, back up or delete checkpoints yourself.

## One-time setup

1. **Make two folders,** for example:
   - `C:\Games\NetHack Savestates\Saves`
   - `C:\Games\NetHack Savestates\Checkpoints`
2. **Point NetHack's saves at the Saves folder.** Chrome and Edge won't let a web page open anything inside `AppData`, which is where NetHack 5.0 saves by default. So:
   - Run NetHack once, so it creates its settings files.
   - Open `C:\ProgramData\NetHack\5.0\sysconf` in Notepad. If Windows won't let you save it, run Notepad as administrator.
   - Find the line `#SAVEDIR=...` and add this line under it, using your own folder:
     ```
     SAVEDIR=C:\Games\NetHack Savestates\Saves
     ```
   - Save the file. Not sure where things are? Run `NetHack.exe --showpaths` in a terminal in the NetHack folder.
3. **Open the tool** at https://davidfeuling.com/nethack-savestates/ in Chrome or Edge. You can also download `index.html` from this repo and open it from your computer.
4. Click **Choose save folder** and pick your Saves folder. Then click **Choose checkpoint folder** and pick your Checkpoints folder. Allow access when the browser asks. It remembers both next time; if it asks, click **Reconnect folders**.

## Playing with checkpoints

- **To make a checkpoint:** press `S` in NetHack and confirm. NetHack saves and closes, and a new checkpoint card appears within a few seconds. You can type a note on each card, like "before Sokoban".
- **To go back:** close NetHack first. Click **Restore** on a checkpoint, then start NetHack and enter the same character name.
- **Nothing gets lost on restore.** If a different save is sitting in the save folder, the tool keeps a copy of it as its own checkpoint first.
- **Deleting checkpoints:** use the **Delete** button on a card. It moves the checkpoint into a `_Recycle` folder inside your checkpoint folder rather than deleting it outright. If you delete `cp-...` folders in File Explorer instead, the page drops them from the list the next time it loads or you switch back to it.

## Several characters and rosters

NetHack keeps one save file per character name, so the tool checkpoints each character separately. The **Characters** panel lists every character it has seen, with its latest checkpoint.

- **Roster checkpoints:** tick two or more characters and click **Make roster checkpoint**. It bundles each one's latest checkpoint into a single checkpoint, and restoring it puts all of their saves back at once. Each character is still its own separate game; a roster is just a bundle of saves.
- **Checkpoint current saves now** makes one roster checkpoint if more than one save is sitting in the save folder.
- The **Show** filter narrows the list to one character, or to rosters only.

## Cleaning up old checkpoints

The **Clean up** panel lets you delete many checkpoints at once, safely:

- Tick checkpoints yourself, or set **Keep the newest N per character** and click **Select old ones**. That skips any checkpoint with a note.
- **Delete selected** moves them to the `_Recycle` folder. **Put all back** undoes it; nothing is gone for good until you click **Empty recycle folder**.
- The newest checkpoint of each character is always protected and can't be deleted.

## Backups

The **Backups** panel copies every checkpoint and every live save into a new dated folder (like `NetHack backup 2026-12-13 0830`) inside a backup folder you choose. The page remembers that folder. Pick one outside any cloud-sync folder if you want a separate local copy.

## Limits and known issues

- **Checkpoints only exist where you press `S`.** Save before anything risky.
- **The game must be closed before you restore.** If NetHack is running, it can overwrite the restored save when you next save.
- **Save file names.** The tool looks for files whose names match `saved-game|\.sav$|savedgame`, which covers NetHack 5.0's `name.NetHack-saved-game`. The Watching panel lists every file in the save folder, with matches in green. If your save shows up grey, change the pattern box.
- **It doesn't edit saves.** It only copies files around, so it can't change your character.
- **Keep one tab open.** If two copies of the page are open, or you edit the checkpoint folder by hand while the page is open, reload the page before you save again so it picks up the current list.
- **Mostly untested.** It has only been tried on Windows with NetHack 5.0 and Chrome. Other setups might not work.

## NetHack Map Reader

This repo also has a second tool, **NetHack Map Reader**: a read-only viewer for the same save files.

**Use it here:** https://davidfeuling.com/nethack-savestates/map-reader.html

Open a character's `name.NetHack-saved-game` (from NetHack's save folder, or a copy in a checkpoint folder) and it shows:

- **Every level the character has visited**, listed by Dlvl, with the full map of each. Squares the character hasn't seen yet are dimmed.
- **Stairs**: which ones have been found, which haven't, where each leads, and a route from where you stand to the stairs down.
- **Branch alarms**: a table of the levels where the dungeon branches or something big happens (Gnomish Mines, Oracle, Sokoban, Quest portal, Big Room, Medusa, the Castle and more). It's read from this game's own dungeon layout, so the levels are exact for this character, including ones not reached yet.

Notes:

- **It never changes the save.** It only reads it, entirely in your browser; nothing is uploaded.
- **Save with `S` first.** NetHack deletes the save file while a game is loaded, so there's nothing to open mid-game.
- **It's a spoiler.** It can show parts of levels your character hasn't explored.
- **NetHack 5.0, Windows 64-bit saves only.** The save format changes between versions and builds, so other saves will likely fail to read.
- Works in any modern browser, Firefox included, because it just opens one file.

## Files

- `index.html`: NetHack Savestates, a single self-contained page with no build step and no dependencies.
- `map-reader.html`: NetHack Map Reader, also a single self-contained page.

## Credits

Made by David Feuling ([davidfeuling.com](https://davidfeuling.com)). NetHack is by the NetHack DevTeam. This project isn't affiliated with them.

Provided as is, with no warranty of any kind.
