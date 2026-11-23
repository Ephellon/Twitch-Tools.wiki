> Keep a short log of what happened on the page, so you can add it to a bug report

* Find it in **Settings › Troubleshooting › Debug Recording**
* The default is *off*
* Added in `v5.35.5.51`

### What it records

When *on*, TTV Tools keeps a log of the last `5` minutes (you can pick `1` to `30`). The log has:

* Your clicks
* Page changes and reloads
* The video's status
* What TTV Tools did

Chat messages are hidden. Text you write yourself is hidden too: extra emotes, filter, highlight and lurk rules, and your Upload ID.

### Save a recording

1. Something goes wrong on a Twitch&trade; page
2. Press **Ctrl** three times quickly
3. A file is saved. Add it to your [issue](https://github.com/Ephellon/Twitch-Tools/issues)

You can also right-click and pick **Save Debugging Report...**

The log stays when the tab goes to another Twitch page, or when the tab is reopened by [[RAM Alarms]] or **Recover Pages** (see [[Stream Recovery]]).

### Check a file

Saved files are signed. If someone sends you a recording, check it **before** you open it:

1. Go to **Settings › Troubleshooting › Debug Recording**
2. Click **Check a file** and pick the file

The check tells you if the file only runs TTV Tools' own code, and if its log was changed. You do not need to open the file to check it.
