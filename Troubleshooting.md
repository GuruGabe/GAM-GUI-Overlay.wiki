Start with three questions: does `gam:` at the top show a version, does *signs in as* show your
administrator account, and does [Domain info](Tasks-Diagnostics#domain-info) work? If one is no, fix that first with
**Settings > Set up GAM (install / authorize)...**.

## GAMGUI itself

| What you see | What to do |
|---|---|
| `gam:` says *(not found)* | Click **Locate gam.exe...** and pick GAM, or install it with **Settings > Set up GAM** |
| *Windows protected your PC* | **More info > Run anyway**. See [Installing GAMGUI](Install-GAMGUI#windows) |
| macOS says it cannot check GAMGUI | See [Installing GAMGUI](Install-GAMGUI#macos) |
| The folder warning appears | See [The folder warning](Install-GAMGUI#the-folder-warning) |
| `gam` works in Terminal but not here (macOS) | Click **Locate gam.cfg...** and pick your `gam.cfg` |
| The wrong organization | Check **Section** and the `gam.cfg` in the line at the top |
| *(Missing required value: ...)* | Fill in the box it names |
| **Preview (dry run)** or **Run for each CSV row...** is gray | That task does not support it |
| An update did not finish | Look in `GAMGUI-Update.log` in the *Logs* folder. An installed copy needs an administrator; a portable copy has to be closed. You can always download the new Setup.exe yourself |

## Messages from GAM

| What you see | What it means and what to do |
|---|---|
| `insufficient permission`, `Not Authorized` or a scope message | GAM lacks a permission. Run [Update / add scopes to a GAM account](Tasks-OAuth-Setup#update--add-scopes-to-a-gam-account). For Gmail, Drive and Calendar of other users run [Check service account (domain-wide delegation)](Tasks-OAuth-Setup#check-service-account-domain-wide-delegation) |
| `invalid_grant` or `Token has been expired or revoked` | Authorize again: **Settings > Set up GAM**, *Authorize admin* |
| `User does not exist` | Check the spelling. [What is this address?](Tasks-Aliases#what-is-this-address) tells you what an address is |
| `Service/App not enabled` | The service is off for that person's OU, or their license does not include it |
| `[exit code 50]`, `[exit code 60]` | Usually not an error: accounts were skipped, or nothing matched |
| `Quota exceeded`, `rateLimitExceeded` | Google asks you to slow down. GAM tries again by itself. If it keeps failing, lower `num_threads` or wait |
| Values quoted with curly (smart) quotes | Type the quotes again as straight ones |
| `yubikey_pin is "prompt" but there is no terminal` | GAM's key is on a YubiKey that wants its PIN. Run the command in a terminal, or open a Command Prompt, type `set GAM_YUBIKEY_PIN=` and your PIN, and start GAMGUI from that window. Never save the PIN permanently |
| `Writer access required to both calendars` | Give the user *Make changes to events* on the destination calendar first |
| Your computer's time is off | Google refuses sign-ins if the clock is wrong by minutes. Set it to update automatically |

## A task did nothing

- Check the **Target** and its value. A path starts with `/`; a group is an address.
- An OU target can mean *only people directly in it*. Choose the one with sub-OUs.
- Run the listing task with the same values, to see whether anything matches.
- Forwarding, sharing and group changes can take a few minutes to appear in Google.

## A task takes very long

Tasks for the whole organization read every mailbox or Drive. Try one OU first. Leave the window open;
**Stop** ends it, but does not undo what is done.

## Reporting a problem

1. Note the GAMGUI version (**Help > About GAMGUI**) and the GAM version.
2. Run the task again and copy the command and the message.
3. Remove names, addresses, domains, IDs and passwords.
4. Open an issue on [GitHub](https://github.com/GuruGabe/GAM-GUI-Overlay/issues).

If the same command fails in a terminal too, it is a question about GAM. The GAM
[discussion group](https://groups.google.com/group/google-apps-manager) can help.
