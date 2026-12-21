GAM reads its settings from a file called `gam.cfg`. Its folder also holds GAM's authorization
files. GAMGUI does not read those; it starts `gam`, and `gam` finds them.

## Choosing the gam.cfg

The line at the top shows which `gam.cfg` is in use and why. GAM looks in the folder named by the
`GAMCFGDIR` environment variable, or in `.gam` in your user folder.

To use another one, click **Locate gam.cfg...** and pick the file. GAMGUI remembers it, uses it for
every command and writes it into scripts you save. **Settings > Use GAM's default gam.cfg location**
goes back.

**On a Mac,** an app opened from Finder or the Dock does not see a `GAMCFGDIR` set in `~/.zshrc`. If
`gam` works in Terminal but not in GAMGUI, pick your `gam.cfg` once as described. The `.gam` folder is
hidden; press **Cmd+Shift+.** in the window to show hidden folders.

Check the result with [GAM version (extended)](Tasks-Diagnostics#gam-version-extended). Its *Config File* line names the file.

## Sections: more than one Google Workspace

A `gam.cfg` can have several sections, one for each Google Workspace you manage, each with its own
authorization. The **Section** dropdown at the top chooses which one a command runs against.

- *(default)* runs with your saved default.
- Choosing a section applies to every command you run from GAMGUI until you change it. Your saved
  default in `gam.cfg` stays as it is.
- The list shows sections that have their own authorization. **+** adds a section name by hand.
- If the `GAMCFGSECTION` environment variable is set on the computer, GAM uses that section for
  everything and the dropdown is locked to it.

### Add a section

This example adds a second Google Workspace, `school.example.com`, as the section `school`.

1. In the folder that holds your `gam.cfg`, make a new folder named `school`. The new section keeps
   its authorization files there.
2. In GAMGUI choose **Settings > Edit gam.cfg...** and open the **Edit the file (expert)** tab.
3. Add these lines at the end, then click **Save file**:

```
[school]
domain = school.example.com
customer_id = my_customer
config_dir = school
```

4. Open a terminal and authorize GAM for the new section. Sign in as a super administrator of
   *that* Google Workspace:

```
gam select school create project
gam select school oauth create
gam select school user user@school.example.com check serviceaccount
```

5. Start GAMGUI again and choose *school* in the **Section** dropdown. The line at the top shows
   which administrator it signs in as. Check it before you change anything.

## Editing gam.cfg

**Settings > Edit gam.cfg...** has three tabs. Choose the **Section** at the top first.

| Tab | Use it for |
|---|---|
| **Common settings** | The everyday ones, with an explanation of each: time zone, domain, customer ID, admin account, the number of commands GAM runs at the same time, the folder for downloaded files, and where Google Sheets go |
| **All settings** | Every setting GAM knows, with its value now, GAM's default and what is allowed. Type in **Find**, click a setting, change it and click **Change it** |
| **Edit the file (expert)** | The file as text. **Save file** checks it and has GAM read it back |

On the first two tabs GAM itself saves the change: it checks every value, and then writes the whole
file again, without comments. A backup is saved next to `gam.cfg` every time.

### Settings worth knowing

| Setting | Why you might change it |
|---|---|
| `timezone` | `local` shows times in your time zone instead of UTC |
| `num_threads` | More commands at the same time make bulk work faster, up to Google's limits |
| `todrive_parent` | The Drive folder new Google Sheets go into |
| `todrive_noemail` | `true` stops the email GAM sends for every new Sheet |
| `drive_dir` | Where downloads go |
