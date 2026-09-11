# Bat Version

This is Scrappy in your browser, with a tiny Python helper. It lives on the [`main`](https://github.com/zernon916/ScrappyGUIEditor/tree/main) branch.

Install: [[Getting Started]] option B.

## Why a `.bat` at all?

A browser cannot list your mod folder, watch PNGs, or write a `.bak.layout` by itself. `start_editor.bat` starts a server on **`127.0.0.1` only**. Nothing is exposed to the LAN. There is no account or cloud.

## Rules of the road

- Leave the console open while you edit.
- Always use [http://127.0.0.1:8765/index.html](http://127.0.0.1:8765/index.html). Opening `index.html` as a file breaks Save, folder pickers, and Reveal in Explorer.
- After HTML / JS / CSS changes, **refresh the browser**.
- Restart the `.bat` only when `server.py` changed.

## Python missing

Install [Python 3](https://www.python.org/downloads/) and tick **Add python.exe to PATH**. Close the console and double-click `start_editor.bat` again.

## Prefer an installer?

Use the [[Desktop App]] instead. You can ignore SmartScreen or stay on this `.bat` forever — both are supported.
