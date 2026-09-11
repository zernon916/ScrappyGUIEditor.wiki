# Your First Menu

This walkthrough assumes the editor is already running ([[Getting Started]]). Use a menu you can afford to experiment with. Turn on **Save with backup** so the original file is copied before the first Save.

## 1. Open the mod

1. Click **Open mod folder**.
2. Pick the folder that **contains `Gui\`**. Example: `C:\sm\YourMod`, not `C:\sm\YourMod\Gui\Menu\Layouts`.
3. If Scrappy cannot find the usual folders, it will tell you. Use **Layouts folder…** and **Images folder…** to point at yours.

You should see a **Layout** dropdown fill with `.layout` files.

## 2. Pick a layout

Choose a menu from **Layout**. The canvas is a preview of that file. PNGs load from the images folder when the layout asks for them (`ImageTexture`).

If pictures are missing, the images folder is probably wrong. Use **Images folder…** and File → **Reload Assets**.

## 3. Select and move

- Click a widget on the canvas to select it.
- Drag to move. Corner / edge handles resize.
- **Shift-click** adds to the selection. Dragging a selected widget moves the whole set.
- The hierarchy list on the left is the same widgets. Click there if the canvas is crowded.

Look at the right-hand fields. **Name** is the Lua API. Leave it alone unless you are changing the Lua too. See [[Tips and Common Mistakes]].

## 4. Peek without chrome

Press **F5** (or the preview control) to hide editor overlays and look at the layout. Press it again to edit.

Zoom is view-only. It does not change the file.

## 5. Save

1. Make sure **Save with backup** is checked (toolbar or File menu).
2. Click **Save** (or `Ctrl+S`).
3. Read the diff if you want to see what changed, then confirm.

Save writes **the open layout’s real path**. It does not scatter copies around the mod.

A timestamped `Something.20260911-111500.bak.layout` appears next to the file when backup is on. The game does not load `.bak.layout` files. Restore later with File → **Restore Backup**.

## 6. Check in-game

Quit Scrap Mechanic before you copy the mod into Workshop / your live SM folder (if that is how you test). Then launch the game and open that GUI.

The canvas is a **good editor**, not a pixel-perfect screenshot of the game. Skins and fonts come from Scrap Mechanic, not from this tool.

## Next

- [[Saving Backups and Autosave]] — autosave is *not* the live file
- [[Tabs]] — if the menu has Craft / Upgrade pages
- [[Groups]] — if you keep re-selecting the same cluster of widgets
