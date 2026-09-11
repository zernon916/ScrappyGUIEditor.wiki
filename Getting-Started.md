# Getting Started

You only need one of these. If you just want to edit a menu, use the **Windows app**.

## Option A — Windows app (recommended)

1. Open [Releases](https://github.com/zernon916/ScrappyGUIEditor/releases).
2. Download **`ScrappyGUIEditor-Setup-1.0.0.exe`** (or whatever the newest Setup file is called).
3. Run it.

**Windows may warn you.** This build is unsigned. That is expected.

1. Click **More info**.
2. Click **Run anyway** if you trust this GitHub repo.

Install like any other program. It does **not** install into your mod. Shortcuts land in Start Menu / Desktop.

Then go to [[Your First Menu]].

More on updates: [[Desktop App]].

## Option B — `.bat` / browser

Use this if you do not want an installer.

**Need:** [Python 3](https://www.python.org/downloads/) with **Add python.exe to PATH** checked. You do not need Node.

1. Download the [`main` zip](https://github.com/zernon916/ScrappyGUIEditor/archive/refs/heads/main.zip) (or clone the repo).
2. Unzip it. You want `start_editor.bat` at the top of the folder.
3. Double-click **`start_editor.bat`**. Leave that console open.
4. Your browser should open [http://127.0.0.1:8765/index.html](http://127.0.0.1:8765/index.html). If it does not, paste that address yourself.
5. Do **not** open `index.html` as a file. Folder pickers and Save only work through that local page.

Then go to [[Your First Menu]].

More detail: [[Bat Version]].

## What you will open

Always the **mod root** — the folder that contains `Gui\`. Not a single `.layout` file, and not `Gui\Menu\Layouts` unless the editor asks you to pick that later.

Typical defaults inside the mod:

- Layouts: `Gui\Menu\Layouts\`
- Images: `Gui\Menu\Images\` (or `Image`)

If your mod uses a different tree, the editor has **Layouts folder…** and **Images folder…** buttons after you open the mod.
