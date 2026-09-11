# Groups

Groups are **editor-only**. They do not parent widgets in MyGUI and **Save does not write them into the `.layout`**.

Use a group when you keep selecting the same cluster — queue bars, a row of pills, upgrade slots — and you do not want to nest them in XML.

## Make a group

1. **Shift-click** the widgets (they must have a `name=`).
2. **Ctrl+G**, or Layout → Groups → **Group Selection**, or the Group button in the hierarchy.
3. Optionally rename the group.

Pick that group from the **Groups** dropdown later to select everyone again. **Ctrl+Shift+G** ungroups (widgets stay).

Clicking an already-selected widget drags the whole selection. Groups work the same way.

## Where it is stored

Next to the layout:

```
Gui\Menu\Layouts\YourMenu.layout
Gui\Menu\Layouts\YourMenu.layout.groups.json
```

The game never loads that file. You can delete it if you want the editor groups gone; the layout is unchanged.

Unnamed widgets cannot join a group. A widget may sit in more than one group.

Schema if you are curious: [groups.md in the repo](https://github.com/zernon916/ScrappyGUIEditor/blob/main/scrap_gui_editor/docs/groups.md).
