> Write your own chat automation in the **TTV DSL**, and run it inside TTV Tools

* Each script is its own small feature, with its own switch and settings
* Scripts live in **Settings › User Scripts**
* **v6 only** (pre-release)

### Managing scripts

* **New script** &mdash; start from the *Hello Bot* example
* **Import .ttv…** &mdash; load a script from a file
* **Edit** &mdash; open the editor (highlighting, line numbers, and a live list of problems; a script with problems can't be saved)
* **Approve…** &mdash; appears when a script asks for permissions (see below)
* **Remove** &mdash; uninstall the script (its settings are kept)

Every installed script gets its own section under the list: a switch (**off** until you turn it on) and whatever settings the script declares.

### A first script

```
plugin hello_bot -- "Hello Bot"
    about "Replies when someone says !hello."
    setting reply: text "Hi there!" -- "Reply with the following"

await (.command is "hello")
    REPLY setting.reply
```

* `plugin` names the script and declares its settings (`checkbox`, `number`, `text`, `select`)
* `await …` waits for something to happen in chat (a command, a message, a raid) or for time to pass (`await 15:00`)
* `POST` sends a message to chat; `REPLY` answers the message that triggered it
* `#live`, `#viewers`, `#title` … read the channel; `.sender`, `.argument`, `.message` … read the message

See [[TTV DSL Examples]] for more, and the [language specification](https://github.com/Ephellon/Twitch-Tools/blob/master/ttv-tools/dsl/SPEC.md) for everything the language can do.

### Where scripts run

* `frames chat` (the default) &mdash; in chat, on channel pages and in pop-out chat
* `frames main` &mdash; on channel pages only (`goto`, which moves to another channel, only works here)
* A script restarts when you change its settings, and when you move to another channel

### Permissions

A script that needs more than chat asks for it with a `using … +permission` line, for example `+read:datetime` to read the time. Such a script only runs once you **approve** it; the prompt lists every permission with the reason the script gives. If an edit changes what a script asks for, it must be approved again.

### Backups

Scripts, approvals and every script's settings are included in [[Sync & Backup|Sync-and-Backup]] (**Export file** / **Restore file**).
