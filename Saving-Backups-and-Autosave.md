# Saving, Backups, and Autosave

Three different files. Mixing them up is the usual panic.

| File | What it is | Does the game load it? |
|---|---|---|
| `YourMenu.layout` | The live layout. **Save** writes this. | **Yes** |
| `YourMenu.<time>.bak.layout` | Copy of the live file *before* a Save | No |
| `YourMenu.layout.autosave.<time>` | Crash / interval copy from the editor | No |

## Save

**Save** (`Ctrl+S`) overwrites the layout you opened.

- Check **Save with backup** if you want a `.bak.layout` written first. That checkbox is remembered (toolbar, File menu, save dialog, Preferences).
- **Save As** writes a *new* file. The original layout is left alone.

Save never puts tab or group data into the XML. Those live in sidecar files next to the layout. The game ignores them.

## Restore a backup

1. File → **Restore Backup**.
2. Pick a `.bak.layout`.
3. It loads into the editor. It does **not** instantly replace the live file.
4. **Save** if you want that backup to become the live layout.

## Autosave

On a timer (default every 5 minutes, keep 4 copies), Scrappy writes `YourMenu.layout.autosave.<time>` **beside** the layout.

- It skips if nothing changed.
- It does **not** overwrite `YourMenu.layout`.
- Change the interval (or turn it off) in Edit → **Preferences**.

File → **Restore Autosave** works like Restore Backup: load into the editor, then Save to make it live.

The desktop app also autosaves before it installs an update or you quit, so a restart does not eat unsaved canvas work.

## Disk changed under you

If something else edits the open `.layout` or a PNG while Scrappy is open, a banner offers **Reload** or **Keep editor**. Reload drops unsaved editor changes for that file. Keep editor keeps what you see.

## Session

By default the next launch reopens the last mod, folders, and layout. Turn that off in Preferences if you would rather start blank.
