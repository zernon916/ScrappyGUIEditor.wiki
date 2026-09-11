# Desktop App

The Windows installer is the **`Desktop-Version`** of Scrappy. Downloads live on [Releases](https://github.com/zernon916/ScrappyGUIEditor/releases).

Install steps: [[Getting Started]].

## SmartScreen

The installer is unsigned on purpose (a code-signing cert is not free). **More info → Run anyway** is the normal first-run path if you trust the repo. After that, Windows usually remembers it.

## Updates

On launch, the installed app can check the **latest GitHub Release** (a version tag like `v1.0.1`), not every git commit. It downloads in the background, autosaves, then asks to restart.

- Edit → **Preferences** → uncheck **Check GitHub for desktop updates on launch** to stop it contacting GitHub.
- File → **Check for Updates** does the same check on demand.

Updates never write into your mod folder and never overwrite a live `.layout`.

## vs the `.bat` editor

Same canvas, same Save rules, same sidecars. Differences:

- No Python, no browser tab, no `127.0.0.1` server
- Native folder dialogs
- Auto-update (optional)

The `.bat` build stays on [`main`](https://github.com/zernon916/ScrappyGUIEditor/tree/main) for people who do not want an EXE. See [[Bat Version]].
