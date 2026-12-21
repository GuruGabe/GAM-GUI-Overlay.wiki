`gam_web.py` is GAMGUI in a web browser. Use it where there is no desktop, such as
[Google Cloud Shell](https://cloud.google.com/shell) or a server you reach over SSH. It has the same
tasks, searches, **Pick...** lists, dry runs, CSV runs and guided workflows as the desktop program,
and it runs `gam` on the machine it is started on.

## Google Cloud Shell

1. Open Cloud Shell. Install and authorize GAM there if you have not done so; `gam version` should
   work.
2. Get GAMGUI and start the server:

```
git clone https://github.com/GuruGabe/GAM-GUI-Overlay
cd GAM-GUI-Overlay
python3 gam_web.py
```

3. Click **Web Preview** at the top right of Cloud Shell, then **Preview on port 8080**. GAMGUI
   opens in a new tab.

To update it later, run `git pull` in that folder and start it again.

## Another computer or server

It needs Python 3 and GAM. Start it with `python3 gam_web.py` and open `http://127.0.0.1:8080/` on
the same computer. For a remote server, forward the port first and open the same address locally:

```
ssh -L 8080:127.0.0.1:8080 server
```

| Setting (environment variable) | Meaning |
|---|---|
| `PORT` | Another port, for example `PORT=8081 python3 gam_web.py` |
| `GAMWEB_ALLOWED_HOSTS` | Extra host names the page may be opened under, separated by commas |

## What is different from the desktop program

- **Files are on the server.** A box that takes a file needs a path on the machine that runs GAM.
  For *Run for each CSV row* you can upload the CSV from your own computer.
- **Set up GAM...** installs GAM on the server. The steps that ask questions are shown as commands
  to paste into a terminal there.
- **Times are in your browser's time zone,** not the server's.
- The page follows your computer's light or dark setting.
- The **Manual** link at the top right opens this manual (the desktop program has **Help > Manual**).

## Security

The server listens only on the computer it runs on. Every start makes a new secret that is built
into its own page, and requests without it are refused, so another web page cannot send it
commands. It runs your GAM with your authorization and stores no sign-in. Stop it with Ctrl+C when
you are finished.
