Every release has seven downloads. Pick one from the [latest release](https://github.com/GuruGabe/GAM-GUI-Overlay/releases/latest); no Python or
other software is needed for any of them.

| System | Installer | Portable copy (nothing is installed) |
|---|---|---|
| Windows | `GAMGUI-3.15-Setup.exe` (recommended) | `GAMGUI-3.15-Windows.zip` |
| macOS | `GAMGUI-3.15.dmg` | `GAMGUI-3.15-macOS.zip` |
| Linux, Debian / Ubuntu | `gamgui_3.15_amd64.deb` | `GAMGUI-3.15-Linux.tar.gz` |
| Linux, Fedora / RHEL | `gamgui-3.15-1.x86_64.rpm` | `GAMGUI-3.15-Linux.tar.gz` |

## Check the download

The release notes list a SHA-256 value for every file. If yours matches, the file is the one that
was published.

Windows (PowerShell):

```
Get-FileHash .\GAMGUI-3.15-Setup.exe -Algorithm SHA256
```

macOS and Linux:

```
shasum -a 256 GAMGUI-3.15.dmg
```

## Windows

1. Run `GAMGUI-3.15-Setup.exe`. It needs administrator rights.
2. If Windows shows *Windows protected your PC*, click **More info**, then **Run anyway**. GAMGUI
   is free and is not code-signed, so Windows does not recognize it.
3. Follow the installer. GAMGUI goes into `C:\Program Files\GAMGUI`, with shortcuts in the Start
   menu and on the desktop, and an entry in Add/Remove Programs.

### Why the installer is the safer choice

A program is only as safe as the folder it runs from. Only administrators can change
`C:\Program Files`. Most other folders - especially one made at the top of `C:`, such as
`C:\GAM7` or `C:\Tools`, and most network shares - can be changed by every person who signs in to
the computer.

GAMGUI runs GAM, and GAM signs in to Google as you, usually a super administrator. Someone who can
change the folder could replace the program, or add a file it loads when it starts, and their code
would run with your rights the next time you open it. Nothing would look different.

| | Setup.exe | Portable zip |
|---|---|---|
| Program folder | `C:\Program Files\GAMGUI`, changed only by administrators | Wherever you unzip it |
| Settings and logs | `%LOCALAPPDATA%\GAMGUI`, separate for each person | Next to the program |
| Updates | Runs the new Setup.exe, with one administrator prompt | Replaces the files in place |
| Removing it | Add/Remove Programs | Delete the folder |

### The portable copy

Unzip `GAMGUI-3.15-Windows.zip` and keep the whole `GAMGUI` folder together: `GAMGUI.exe`
needs the `_internal` folder next to it. Put it in a folder only you can change, such as
`C:\Users\<you>\GAMGUI`, or on a USB drive you keep. Do not put it at the top of `C:` or on a
shared network folder.

### The folder warning

A moment after it starts on Windows, GAMGUI checks whether other people can change the folder that
GAMGUI or GAM runs from. It only reads the permissions; it never changes them. If the folder is
open to others, a window names it and offers:

- **How to fix...** - install the program in Program Files, or keep the folder and secure it with
  the five `icacls` commands shown. **Copy the commands** puts them on the clipboard; paste them
  into a Command Prompt opened with *Run as administrator*.
- **Remind me next time** - closes the window.
- **Don't warn me about these folders** - you accept the risk for these folders. A different
  folder still warns.

Turn the check off or on with **Help > Warn at startup about folders other people can change**,
or run it any time with **Help > Check for folders other people can change...**.

## macOS

1. Open the `.dmg` and drag **GAMGUI** to **Applications**.
2. Open it the first time. GAMGUI is not signed with a paid Apple certificate, so macOS stops it
   once:
   - **macOS 15 and newer:** double-click GAMGUI, click **Done** on the warning, then open
     **System Settings > Privacy & Security**, scroll down and click **Open Anyway**.
   - **macOS 14 and older:** Control-click GAMGUI, choose **Open**, then **Open** again.
   - **Or in Terminal:** `xattr -dr com.apple.quarantine /Applications/GAMGUI.app`

Only do this for a copy downloaded from this project's Releases page.

If `gam` works in Terminal but not in GAMGUI, see
[Choosing the gam.cfg](GAM-Configuration-and-Sections#choosing-the-gamcfg): an app opened from the
Dock does not see the settings in your shell profile.

## Linux

```
sudo apt install ./gamgui_3.15_amd64.deb
```

```
sudo dnf install ./gamgui-3.15-1.x86_64.rpm
```

Either one installs to `/opt/GAMGUI`. For the portable copy, unpack `GAMGUI-3.15-Linux.tar.gz`
and run `GAMGUI` inside the folder.

## Installing with pip

If you use GAM as a Python library, GAMGUI can be installed the same way. It needs Python 3.10 or
newer with tkinter.

```
python -m pip install "gamgui[gam] @ https://github.com/GuruGabe/GAM-GUI-Overlay/archive/refs/heads/main.zip"
gamgui
```

- `[gam]` also installs GAM as a Python library. Leave it out if GAM is already installed.
- You get two commands: `gamgui` opens the window and `gamgui-web` starts the
  [browser version](Browser-Version).

## Running from the source code

GAMGUI uses only Python's standard library. With Python 3.10 or newer and tkinter, download the
source from [GitHub](https://github.com/GuruGabe/GAM-GUI-Overlay) and run:

```
python GAMGUI.py
```

tkinter comes with the python.org installers. On other systems add it first: `brew install
python-tk` (Homebrew), `sudo apt install python3-tk` (Debian / Ubuntu) or `sudo dnf install
python3-tkinter` (Fedora). Building your own app is described in the
[README](https://github.com/GuruGabe/GAM-GUI-Overlay#running-and-building-from-source-windows-macos-linux).

## Removing GAMGUI

- **Windows installer:** Settings > Apps, GAMGUI, Uninstall. Your settings and logs stay in
  `%LOCALAPPDATA%\GAMGUI`; delete that folder too if you do not need them.
- **macOS:** drag GAMGUI from Applications to the Trash. Settings are in
  `~/Library/Application Support/GAMGUI`.
- **Linux packages:** `sudo apt remove gamgui` or `sudo dnf remove gamgui`.
- **Portable copies:** delete the folder.
- **pip:** `python -m pip uninstall gamgui`.

Removing GAMGUI does not remove GAM or its authorization.
