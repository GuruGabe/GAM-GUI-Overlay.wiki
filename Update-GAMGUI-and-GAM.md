## Updating GAMGUI

When GAMGUI starts and a newer version is out, it asks *A newer version is available. Update now?*

- **Yes** - GAMGUI closes, updates itself and opens again on the new version. An installed copy on
  Windows shows the usual administrator prompt.
- **No** - nothing changes; it asks again next time.

GAMGUI installs a download only if its SHA-256 matches the value in the release notes. Your
settings, Favorites, Recent list and logs are kept.

| How it was installed | What an update does |
|---|---|
| Windows Setup.exe | Runs the new Setup.exe, with one administrator prompt |
| Windows portable folder | Replaces the program files in the folder |
| macOS app | Downloads the new app, checks its signature, swaps it in; the old one is put back if anything fails |
| Linux portable folder | Replaces the program files in the folder |
| Linux `.deb` / `.rpm` | Saves the checked package in `~/Downloads` and gives you the one `sudo` command to run |
| pip | Runs `pip install --upgrade` after GAMGUI closes |

### The update choices in the Help menu

| Menu item | What it does |
|---|---|
| **Check for updates now...** | Looks right away and tells you the answer |
| **Check for updates at startup** | Turns the startup question off or on |
| **Install updates automatically (no question)** | Installs an update found at startup straight away. GAMGUI still asks when an answer is needed, such as the administrator prompt of an installed copy, and never updates while a command is running |
| **What's new...** | Lists what changed in the newest versions |
| **Show What's new after an update** | Turns that window off or on for the first start after an update |

The complete list of changes is on the [Update history](Update-History) page.

### Updating by hand or on a schedule

On Windows the program folder contains `updategamgui.ps1`, the script the updater runs. Close
GAMGUI, open PowerShell in that folder and run `.\updategamgui.ps1`. Useful switches are `-Quiet`
(no questions), `-Force` (install again even if it is current) and `-Launch` (open GAMGUI
afterwards). Updating an installed copy needs an administrator window.

## Updating GAM

GAM is a separate program with its own versions. Once a day GAMGUI asks GitHub whether a newer GAM
is out and, if you say yes, updates GAM the same way it was installed: with its installer, its own
updater, pip or its install script. **Settings > Update GAM...** checks right away, and **Help >
Check for new GAM versions (once a day)** turns the daily check off.

If a task uses something your GAM is too old for, GAMGUI tells you before it runs and offers to
update GAM first.

> [!NOTE]
> GAM's Windows installer is moving GAM from `C:\GAM7` to `C:\Program Files\GAM7`. GAMGUI finds
> the new place by itself. Your own scripts that call `C:\GAM7\gam.exe` need the new path.
