# NetHack Savestates

A small, local, in-browser checkpoint tool for **NetHack 5.0**. Every time you save your game, it copies the save file into a numbered checkpoint, with a screenshot of the game window if you want one. Restore any checkpoint later to go back to that exact point. That lets you save-split a whole game, segmented-speedrun style, and see parts of NetHack you might never reach otherwise.

**Use it here:** https://davidfeuling.com/nethack-savestates/

> **Heads up:** this is an unofficial hobby tool, vibecoded with AI-assisted coding and **mostly untested**. It is not affiliated with or endorsed by the NetHack DevTeam. It runs entirely in your browser: nothing is uploaded, and your files stay in folders you choose. It copies and overwrites save files, so **keep your own backups**. Use it at your own risk. It is meant for your own local single-player games only, not public servers or tournaments.

## What you need

- **Windows** with **NetHack 5.0** from [nethack.org](https://www.nethack.org/) (the zip version).
- **Google Chrome** or **Microsoft Edge** on a computer. The tool uses the browser's folder access and window capture features, which Firefox and Safari don't support.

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
5. **Optional screenshots.** Each checkpoint can keep a screenshot. There are two ways to set this up:
   - **Automatic, from OBS (recommended).** In OBS, open **Tools → WebSocket Server Settings**, tick **Enable WebSocket server**, and copy the password. On the page, type your NetHack capture source's name and the password, then click **Use OBS screenshots**. The page remembers this and reconnects by itself, so there's nothing to pick each session. Keep the NetHack source showing in OBS.
   - **Manual.** Click **Choose window or screen**. A picked window has to be picked again each time NetHack restarts. Picking **Entire Screen** keeps working when NetHack restarts.

## Playing with checkpoints

- **To make a checkpoint:** press `S` in NetHack and confirm. NetHack saves and closes, and a new checkpoint card appears within a few seconds. You can type a note on each card, like "before Sokoban".
- **To go back:** close NetHack first. Click **Restore** on a checkpoint, then start NetHack and enter the same character name.
- **Nothing gets lost on restore.** If a different save is sitting in the save folder, the tool keeps a copy of it as its own checkpoint first.
- **Deleting checkpoints:** use the **Delete** button on a card. If you delete `cp-...` folders in File Explorer instead, the page drops them from the list the next time it loads or you switch back to it.
- **Screenshots:** each checkpoint keeps `screenshot-full.png` (full size) and `screenshot.png` (a smaller preview). The **Full size** button on a card opens the big one.

## Limits and known issues

- **Checkpoints only exist where you press `S`.** Save before anything risky.
- **The game must be closed before you restore.** If NetHack is running, it can overwrite the restored save when you next save.
- **Save file names.** The tool looks for files whose names match `saved-game|\.sav$|savedgame`, which covers NetHack 5.0's `name.NetHack-saved-game`. The Watching panel lists every file in the save folder, with matches in green. If your save shows up grey, change the pattern box.
- **It doesn't edit saves.** It only copies files around, so it can't change your character.
- **Mostly untested.** It has only been tried on Windows with NetHack 5.0 and Chrome. Other setups might not work.

## Files

- `index.html`: the whole tool, a single self-contained page with no build step and no dependencies.

## Credits

Made by David Feuling ([davidfeuling.com](https://davidfeuling.com)). NetHack is by the NetHack DevTeam. This project isn't affiliated with them.

Provided as is, with no warranty of any kind.
