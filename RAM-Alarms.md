> What should TTV Tools do when a page uses a lot of memory?

* Find it in **Settings › Fix Broken Streams › RAM Alarms**
* Added in `v5.35.1`
* TTV Tools checks how much memory each Twitch&trade; tab's page uses

The browser's Task Manager shows a bigger number than TTV Tools. That is because it counts the whole tab, not only the page.

### Alarms

There are three levels. You can change each limit:

| Level | Default limit | Default action |
|---|---|---|
| **LOW** | `500` MB | *Ignore* |
| **MEDIUM** | `1` GB | *Ignore* |
| **HIGH** | `2` GB | *Ignore* |

For each level, pick what happens:

* *Ignore* &mdash; Do nothing
* *Notify* &mdash; Show a "RAM Warning" pop-up with the page's memory use, and a **Respawn** button
* *Respawn* &mdash; Show a "Respawn Pending" pop-up with **Respawn** and **Cancel**. If you don't answer in time, the tab is respawned

### What "respawn" means

The tab is closed, and a new tab opens with the same page. This frees the memory.

* The tab you are using is never respawned
* A page that is less than `10` minutes old is not respawned. The pop-up says "Respawn Skipped"
* A respawned tab is a new tab. It forgets its own state, like its [[Easy Lurk]] state

### Scale RAM usage with tab age

When *on*, older tabs count as using more memory: the memory is multiplied by (1 + the hours the tab has been open).

For example, a tab open for `2` hours that uses `400` MB counts as `1.2` GB.

### Logged Alarms

The Settings page lists the alarms from the last day.
