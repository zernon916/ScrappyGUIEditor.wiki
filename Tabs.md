# Tabs

Scrap Mechanic does not have a real “tab control” in the `.layout`. In-game, Lua shows one page and hides the others. Scrappy cannot read that Lua.

You still need to edit one page at a time. That is what **Layout Tabs** is for.

## In the editor (no extra file)

1. Open the layout.
2. Open **View → Layout Tabs**, or use the tab control on the canvas toolbar if you see it.
3. Pick **All (stacked)** or a single tab.

If the menu uses names like `TabCraft` / `MainTab` / `PanelUpgrade`, Scrappy **guesses** the pages. Guessing is a fallback. Clicking a tab button on the canvas often switches the editor page too.

This does **not** change the `.layout`. It only changes what you see.

## When guessing is wrong

Put a small sidecar next to the layout. Same folder, layout name plus `.tabs.json`:

```
Gui\Menu\Layouts\Rfs_Menu.layout
Gui\Menu\Layouts\Rfs_Menu.layout.tabs.json
```

The **game never loads** that file. Do not copy tab membership into the XML. Do not rename widgets to “make tabs work” — `name=` is the Lua API.

The mapping file lists:

- Tab buttons that stay visible
- Shared chrome (`CloseButton`, title, background, …)
- One page root per tab (children come along)

Full field list for people writing the JSON: [tab-mapping.md in the repo](https://github.com/zernon916/ScrappyGUIEditor/blob/main/scrap_gui_editor/docs/tab-mapping.md). There is a bundled example at `scrap_gui_editor/samples/Rfs_Menu.layout.tabs.json`.

## After you add a mapping

Reopen the layout (or pick it again from the dropdown). The tab list should match the file.

On the `.bat` editor, a brand-new tab feature in `server.py` needed a bat restart. HTML/JS-only changes only need a browser refresh. The Windows app just needs the layout reopened.
