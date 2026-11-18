# Scoop bucket for WindowDock

Install [WindowDock](https://github.com/poikilometis/WindowDock) with [Scoop](https://scoop.sh). WindowDock groups existing terminals, AI agent sessions, and desktop apps into one tabbed workspace on Windows x64.

```powershell
scoop bucket add poikilometis https://github.com/poikilometis/scoop-bucket
scoop install poikilometis/windowdock
```

Start it from the Start menu (**Scoop Apps → WindowDock**) or with the `WindowDock` command.

## Updating

```powershell
scoop update
scoop update windowdock
```

Update through Scoop rather than with the **Install** button on WindowDock's update card. Scoop runs the app from a linked `current` folder, and the built-in installer is made for the plain ZIP download.

## Your data

Settings, saved groups, and recovery files are kept in `~\scoop\persist\windowdock\data`. They survive updates and `scoop uninstall windowdock`. Add `--purge` to the uninstall command to remove them too.

## Good to know

- `WindowDock.exe` is not code-signed yet. Microsoft Defender SmartScreen may show "Windows protected your PC" on first launch. Choose **More info**, then **Run anyway**.
- The manifest takes the Windows ZIP and its SHA-256 checksum from [GitHub Releases](https://github.com/poikilometis/WindowDock/releases). A scheduled workflow checks for new releases every four hours and updates the version here.
- Report problems with the app in the [WindowDock issue tracker](https://github.com/poikilometis/WindowDock/issues), and problems with this bucket [here](https://github.com/poikilometis/scoop-bucket/issues).
