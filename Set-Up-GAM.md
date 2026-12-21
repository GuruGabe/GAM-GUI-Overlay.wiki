GAMGUI needs GAM7 installed and authorized once per computer. You can do all of it from GAMGUI.

## Before you start

- Sign in as a Google Workspace **super administrator**.
- Know the address of one ordinary user (not an administrator). GAM uses it for its last check.
- If your organization restricts who can create Google Cloud projects, ask for that permission
  first: GAM needs its own project.

## The four steps

Choose **Settings > Set up GAM (install / authorize)...**. The window shows each step, whether it
is already done, and a button for it. Fill in **Admin email** and **A regular (non-admin) user's
email** first.

1. **Install GAM7.** On Windows GAMGUI downloads GAM's installer, checks its SHA-256 against
   GitHub's and runs it; Windows asks for administrator approval. On macOS and Linux it runs GAM's
   own install script.
2. **Create project.** Runs `gam create project`. This makes the Google Cloud project and the
   service account that GAM works through. Follow the questions in the terminal window; a browser
   opens for you to sign in.
3. **Authorize admin.** Runs `gam oauth create`. You choose the permissions (scopes) GAM may use
   and approve them in the browser. **Add or remove scopes** changes them later.
4. **Check service account.** Runs `gam user <regular user> check serviceaccount`. If something is
   missing it prints an Admin console link; open it as a super administrator, click **Authorize**,
   wait a few minutes and run the check again until every line says PASS.

Steps 2 to 4 open their own terminal window because GAM asks questions there. When one is done,
come back and click **Check again**.

The setup window opens by itself only when it is needed: GAM is not found, GAM has no
administrator sign-in, or a command failed because of the sign-in.

## If GAM is already installed

GAMGUI looks in the usual places: the folder saved from last time, `C:\Program Files\GAM7`,
`C:\GAM7`, `~/bin/gam7` and the PATH. If it does not find yours, choose **Settings > Locate
gam...** (or the **Locate gam.exe...** button) and pick the program. The choice is remembered.

## Checking that it works

- [GAM version (extended)](Tasks-Diagnostics#gam-version-extended) shows GAM's version, the `gam.cfg` in use and the time
  difference with Google.
- [Who is GAM authorized as?](Tasks-OAuth-Setup#who-is-gam-authorized-as-oauth-info) shows the administrator account and its scopes.
- [Check service account (domain-wide delegation)](Tasks-OAuth-Setup#check-service-account-domain-wide-delegation) checks the service account.

## Several administrators on one computer

Each person should use their own GAM authorization, so Google's audit log shows who did what. Give
each one a separate GAM configuration folder and choose it with **Settings > Locate gam.cfg...**.
See [gam.cfg and sections](GAM-Configuration-and-Sections).

> [!WARNING]
> GAM's files `client_secrets.json`, `oauth2.txt` and `oauth2service.json` are the keys to your
> Google Workspace. Keep them where only administrators can read them, and never attach them to an
> email or a support request.
