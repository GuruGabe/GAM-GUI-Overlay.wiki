This page takes you from nothing to your first task. Allow about half an hour; most of it is the
one-time authorization of GAM.

## 1. Install GAMGUI

1. Open the [latest release](https://github.com/GuruGabe/GAM-GUI-Overlay/releases/latest).
2. Under **Assets**, download the file for your computer:
   - Windows: `GAMGUI-3.15-Setup.exe`
   - macOS: `GAMGUI-3.15.dmg`
   - Linux: the `.deb` or `.rpm` file
3. Run it, then start GAMGUI from the Start menu, Applications or your application menu.

Windows and macOS may warn that the program is not signed. [Installing GAMGUI](Install-GAMGUI)
shows how to continue and how to check that the download is genuine.

## 2. Install and authorize GAM

If GAM already works on this computer, GAMGUI normally finds it by itself - skip to step 3.

Otherwise choose **Settings > Set up GAM (install / authorize)...** and do its four steps in
order. You need to be a Google Workspace super administrator. The details are in
[Setting up GAM](Set-Up-GAM).

## 3. Check the line at the top

Under the buttons at the top of the window GAMGUI shows three things:

- **gam:** the GAM program it runs, and its version
- **gam.cfg:** GAM's settings file, and why that one is used
- **signs in as:** the Google administrator account GAM uses

If `gam:` says *(not found)*, click **Locate gam.exe...** and pick your GAM program.

## 4. Run a task that only looks

1. In the list on the left, open **Diagnostics** and click [Domain info](Tasks-Diagnostics#domain-info).
2. Read the description on the right, and the command in the **Command preview** box.
3. Click **Run**.

Information about your domain appears in the output box, followed by `[exit code 0]`. Zero means
it worked.

## 5. Look up a person

1. Click [User info](Tasks-Users#user-info).
2. Type an email address in the box, or click **Pick...** and choose someone.
3. Click **Run**.

That is how every task works: pick it, fill in the boxes, read the preview, click **Run**, read
the result.

## Where to go next

- [Running a task](Running-a-Task) explains the buttons and messages.
- [Preview (dry run)](Preview-Before-You-Run) shows how to see what a change would do first.
- [Doing it for many at once](Many-at-Once) covers whole OUs, groups and spreadsheets.
- Read [Safety and security](Safety-and-Security) before you run anything that deletes.
