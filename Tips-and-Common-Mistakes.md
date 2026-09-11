# Tips and Common Mistakes

## Do not rename `name=`

`name="CloseButton"` is how Lua finds the widget (`gui:setVisible("CloseButton", …)` and friends). Tidying XML names will break the menu in-game even if the canvas still looks fine. Rename only when you are changing Lua too.

## Open the mod root, not the `.layout`

**Open mod folder** wants the folder that contains `Gui\`. Then pick the menu from the Layout dropdown. Opening a lone file still works for a peek, but you lose the usual images folder and Save-over-the-mod-file flow.

Defaults:

- `Gui\Menu\Layouts\`
- `Gui\Menu\Images\` or `Image`

If yours is different, use the folder buttons. The game does not scan folders — it loads the path Lua gives it. Scrappy just uses those defaults so menus and art stay together.

## Missing pictures

- Wrong images folder → **Images folder…**, then File → **Reload Assets**
- Many `ImageBox` widgets have **no** `ImageTexture` in the XML. Lua assigns those at runtime. The editor cannot invent those PNGs.

## Hide in editor vs hidden in-game

**Hide in Editor** is for you. It does not set MyGUI `Visible=false`. Tab pages that Lua hides are a different thing — use [[Tabs]].

## Child widgets

Most RFS widgets use `position_real` (fractions of the **parent**). Children already follow the parent. You usually do **not** need “also scale child stored values.”

## Canvas vs the game

Preview resolution and zoom do not rewrite the file. Overlay an in-game screenshot if you need calibration. Skins (`PrimaryButton`, …) are names; the real art lives in Scrap Mechanic.

## Keyboard (short list)

| Key | Action |
|---|---|
| `Ctrl+S` | Save |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `Ctrl+D` | Duplicate |
| `F2` | Rename (careful) |
| `Ctrl+G` / `Ctrl+Shift+G` | Group / Ungroup |
| `F5` | Layout preview |
| `F11` | Fullscreen |
| Arrows | Nudge 1 px (Shift = 10) |

Help → **Keyboard Shortcuts** has the rest.

## Reveal in Explorer failed (`.bat` only)

You are not on the local server page. Use `http://127.0.0.1:8765` with `start_editor.bat` still running. See [[Bat Version]].
