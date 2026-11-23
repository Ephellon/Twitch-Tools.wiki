> Settings that help you find and report problems

All of these are in **Settings › Troubleshooting**.

| Setting | Default | What it does |
|---|---|---|
| [**Automatic Tab Reloads**](#automatic-tab-reloads) | *on* | Let TTV Tools reload tabs when needed |
| [[Debug Recording]] | *off* | Keep a short log to add to a bug report |
| [**Display Console Messages**](#display-console-messages) | *off* | Show TTV Tools messages in the browser console |
| [**Display Statistics**](#display-statistics) | *off* | Show extra details from some features |
| [**Experimental Features**](#experimental-features) | *off* | Try features that are still being tested |
| [[Extra Keyboard Shortcuts]] | *on* | Add extra keyboard shortcuts |
| [**Show Default Values**](#show-default-values) | &mdash; | Show each setting's default value |
| [**Use Fine Details**](#use-fine-details) | *off* | Use data from Twitch&trade; to improve some features |

### Automatic Tab Reloads

* Lets TTV Tools reload or reopen tabs when needed, for example for [[Stream Recovery]] and [[RAM Alarms]]
* **Unsaved work in those tabs may be lost**
* Added in `v5.33.4.7`
* Tabs that are frozen, already reloading or still loading are left alone

### Display Console Messages

* Shows TTV Tools' messages in the browser console (press **F12** to open it)
* Use this when a developer asks you for the console output

**Extras.** Each type of message has its own switch. All are *on* by default:

* **Allow logs** &mdash; `console.log` messages
* **Allow warnings** &mdash; `console.warn` messages
* **Allow errors** &mdash; `console.error` messages
* **Allow remarks** &mdash; `console.remark` messages
* **Allow notices** &mdash; `console.notice` messages
* **Allow ignores** &mdash; `console.ignore` messages

### Display Statistics

* Shows extra details from some features, such as calculations, images and errors
* Example: [[Streak Saver]]'s "Recent Saves" list only shows when this is *on*

### Experimental Features

* Shows and turns on features that are still being tested. **Some of them may lose data**
* [[Prevent Raiding]] › **Greedy Raiding** needs this
* See also the **Experimental** group: [[Auto-Focus]], [[Convert Emotes]] and [[Soft Unban]]

### Show Default Values

* Click **Show** to see each setting's default value on the Settings page

### Use Fine Details

* Uses data from Twitch&trade;'s API to improve some features
* TTV Tools collects no data. It only uses what Twitch&trade; already has
