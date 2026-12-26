# Caprock: Scoop bucket

[**Caprock**](https://github.com/dspv/caprock) is a free, open-source desktop app (a GUI) for macOS, Windows and
Linux. It runs Claude Code, Codex, OpenCode, Gemini CLI, Cursor and other coding agents side by side, shows which one is
waiting for you, and searches your past sessions. Website: [caprock.dev](https://caprock.dev).

This [Scoop](https://scoop.sh) bucket installs the browser version on Windows:

```powershell
scoop bucket add dspv https://github.com/dspv/scoop-bucket
scoop install caprock
caprock up          # http://localhost:22776
```

**The desktop app** for Windows (PowerShell):

```powershell
irm https://caprock.dev/win.ps1 | iex
```

On macOS or Linux? See [all the ways to install](https://github.com/dspv/caprock/blob/master/docs/install.md).
Docs, releases and issues are in the main repository, [**dspv/caprock**](https://github.com/dspv/caprock).

The `caprock.json` manifest is updated here by each Caprock release. Do not edit it by hand.
