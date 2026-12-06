> Write your own chat automation in the **TTV DSL**, and run it inside TTV Tools

> **v6 only.** User Scripts are in the `v6` pre-release, not in the Chrome Web Store version (`v5`). This wiki describes TTV DSL **2.3.0**.

* Each script is its own small feature, with its own switch and settings
* Scripts live in **Settings › User Scripts**

### Managing scripts

* **New script** &mdash; start from the *Hello Bot* example
* **Import .ttv…** &mdash; load a script from a file
* **Edit** &mdash; open the editor (highlighting, line numbers, and a live list of problems; a script with problems can't be saved)
* **Approve…** &mdash; appears when a script asks for permissions (see below)
* **Remove** &mdash; uninstall the script (its settings are kept)

Every installed script gets its own section under the list: a switch (**off** until you turn it on) and whatever settings the script declares.

### A first script

```ttv
plugin hello_bot -- "Hello Bot"
    about "Replies when someone says !hello."
    setting reply: text "Hi there!" -- "Reply with the following"

await (.command is "hello")
    REPLY setting.reply
```

* `plugin` names the script and declares its settings (`checkbox`, `number`, `text`, `select`). `setting.name` reads one
* `await …` waits for something to happen in chat (a command, a message, a raid) or for time to pass (`await 15:00`). `after 1:00` waits once
* `POST` sends a message to chat; `REPLY` answers the message that triggered it
* `#live`, `#game`, `#title`, `#viewers`, `#uptime` … read the channel; `.sender`, `.command`, `.argument` … read the message
* `[moderator]`, `[vip moderator]` are badges; emotes are plain text, like `'Kappa'`
* Names in ALL-CAPS (`POST`, `USERNAME`) belong to TTV Tools. Your own variables use lower-case letters

### Fixed values with `<-`

`value -> name` gives a name a value. For a value that never changes, write it the other way round, with `<-`:

```ttv
greeting <- `Hi there!`
delay <- 0:05
choices <- (`rock`, `paper`, `scissors`)

await (.command is "rps")
    REPLY `${ greeting } Ready?`
    after delay
        REPLY `I pick ${ any from choices }!`
```

* A `<-` value must be written out in full: text, a number, a time like `0:05`, `true` / `false`, or a list of those. It can't use `${ }`, another name, `calc( … )` or anything else worked out while the script runs. For those, use `->`
* At the top level, a `<-` name is set before the script starts, so every part of the script can use it
* `<-` goes on a line of its own, and each name gets only one `<-` in a block
* `a <-> b` swaps the values of two names

### Messages with `${ }`

Text in backticks is a **template**. It is the normal way to write a message. `${ … }` puts a value into the text:

```ttv
await (.message is SOMETHING)
    REPLY `what do you want now, ${ .sender }?`
```

Every `${` must be closed by a `}`. There are two ways to write one.

**On one line.** If there is code after the `${`, close it with `}` on the same line. The code can go onto more lines only inside `( )` or `[ ]`:

```ttv
POST `I pick ${ any from (
    `red`
    `blue`
) }!`
```

**Over several lines.** If the `${` is the last thing on its line, write the code on the next lines. Indent those lines **deeper** than the line with the `${`. Then close it with `}` at the start of a line, back at the first line's indentation:

```ttv
await (.message is SOMETHING)
    POST `hi ${
        any from (
            .sender
            `friend`
        )
    }!`
```

**To show `${` as text, write `\${`:**

```ttv
POST `cost: \${ dollars`         // sends: cost: ${ dollars
```

**The error.** A `${` that is not closed is an error. The editor marks the `${` itself:

```text
This `${` is never closed
```

To fix it, do one of these:

* Add the missing `}` on the same line
* Or end the line right after `${`, indent the next lines deeper, and put `}` at the start of a line
* Or, if you meant the characters `${`, write `\${`

The full version of the first script is [[Hello Bot|Example-Hello-Bot]]. See [[TTV DSL Examples]] for more, and the [language specification](https://github.com/Ephellon/Twitch-Tools/blob/claude/trusting-gauss-7hxa5n/src/dsl/SPEC.md) for everything the language can do.

### `POST?` (ask first)

Put `?` right after `POST`, with no space, and TTV Tools asks you before the message goes to chat. It shows you the message, and sends it only if you click **Send**:

```ttv
await (.raider is SOMETHING)
    POST? `!so ${ .raider }`
```

* **Skip**, or no answer within a minute, sends nothing. The minute pauses while your pointer is over the question
* The script doesn't wait for your answer. The lines after `POST?`, and the rest of the script, go on running
* If the script stops before you answer, the question closes and nothing is sent
* At most 3 questions can wait at once. Another `POST?` is skipped
* Only `POST` can ask. `REPLY?`, and `POST ?` with a space, are errors

### Where scripts run

* `frames chat` (the default) &mdash; in chat, on `www.twitch.tv` and in pop-out chat
* `frames main` &mdash; on the channel page
* A script can list both: `frames chat, main`
* A script restarts when you change its settings, and when you move to another channel

### Permissions

A script that needs more than chat asks for it on a `using` line, for example `+read:datetime` to read the clock, or `+eval:calc` for arithmetic. Such a script only runs once you **approve** it; the prompt lists every permission with the reason the script gives. A `+write:…` or `+eval:…` permission must come with a reason (`-- "…"`), or the script can't be saved. If an edit changes what a script asks for, it must be approved again.

### Backups

Scripts, approvals and every script's settings are included in [[Sync & Backup|Sync-and-Backup]] (**Export file** / **Restore file**).
