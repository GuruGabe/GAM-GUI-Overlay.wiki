## Where they are

| How GAMGUI is installed | Folder |
|---|---|
| Windows Setup.exe | `%LOCALAPPDATA%\GAMGUI` |
| macOS app | `~/Library/Application Support/GAMGUI` |
| Linux `.deb` / `.rpm` | `~/GAMGUI` |
| Portable copy | Next to the program |
| pip on Windows | `%LOCALAPPDATA%\GAMGUI` |
| pip on Linux | `~/.local/share/GAMGUI` |

On Windows, paste `%LOCALAPPDATA%\GAMGUI` in the address bar of File Explorer to open it.

## What is in it

| File or folder | What it holds |
|---|---|
| `gamgui.ini` | Your settings: where GAM is, the section, dark mode, text size, update choices |
| `gamgui_tasklists.json` | Favorites and Recent |
| `Logs\GAMGUI_<date>_<time>.log` | One file per session: every command and what GAM answered. Passwords and keys are masked |
| `Logs\Compromised_...`, `Logs\Incident_...`, `Logs\Cleanup_...` | Evidence and reports of the security tasks |
| `Logs\GAMGUI-Update.log` | What the updater did |
| `Records` | What was there before a change, for example rollover records |

Other guided tasks save to the folder you give them, which starts as `C:\GAMExports`.

## How long to keep them

GAMGUI deletes none of these by itself. The session logs hold what appeared on the screen, including
names and addresses, so delete old ones from time to time. Keep evidence and undo files until you are
sure the matter is finished.

## Starting fresh

Close GAMGUI and rename `gamgui.ini`. GAMGUI makes a new one and looks for GAM again. To move your
Favorites to another computer, copy `gamgui_tasklists.json`.
