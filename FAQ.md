# FAQ

## Will this upload my mod?

No. Layouts stay on disk. The desktop app only talks to GitHub if you leave auto-update on, and then only to download a newer *editor*, never your menus.

## Does Save change Lua?

No. It writes the open `.layout` (and optional backup / autosave / sidecar JSON). Widget **names** are the Lua API — do not rename them in Scrappy unless you change Lua too.

## Where did my work go?

- **Save** → live `YourMenu.layout`
- **Save with backup** → extra `*.bak.layout` beside it
- **Autosave** → `YourMenu.layout.autosave.<time>` beside it (not live)

File → Restore Backup / Restore Autosave loads a copy into the editor. Save again to make it live. See [[Saving Backups and Autosave]].

## The canvas does not match the game

Expected. Fonts, nine-slice skins, and some images are assigned in-game. Use F5 preview, overlay a screenshot if you need to line things up, then confirm in Scrap Mechanic.

## I picked a layout and the pictures are blank

Point **Images folder…** at `Gui\Menu\Images` (or `Image`), then Reload Assets. Some widgets have no `ImageTexture` in XML on purpose.

## Can I put tab pages in the `.layout`?

Do not. Use [[Tabs]] and an optional `.tabs.json` sidecar. The game never reads that sidecar.

## SmartScreen says the EXE is unknown

Unsigned installer. [[Getting Started]] → More info → Run anyway, or use the [[Bat Version]].

## Should I install the EXE if I already use the `.bat`?

Only if you want a windowed app and optional auto-update. You do not need both. They must not be aimed at two different copies of the same layout at once (you would fight over the file).

## Something edited the file while I was working

Use the disk banner: **Reload** (disk wins) or **Keep editor** (canvas wins until you Save).
