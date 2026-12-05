> When a channel goes live, go to its stream for you. Up Next keeps a queue of live channels and takes you to each one in turn

* Find it in **Settings › Up Next & Channel Hopping › Up Next**
* The default is *Disabled*
* This feature used to be called **First in Line**

![first-in-line](https://user-images.githubusercontent.com/8632548/102678229-61e71000-4164-11eb-96bc-31189adcd876.png)

### Options

* *Disabled* &mdash; Off
* *Immediate* &mdash; Go to each followed channel as soon as it goes live
* *Notification* &mdash; When Twitch&trade; notifies you that a channel went live, go to it after `15` minutes
* *Appearance* &mdash; When a channel shows up in your Followed Channels, go to it after `15` minutes. This is also called **Up Next+**
* *Automatic* &mdash; Go to every followed channel that goes live, after `15` minutes

`15` minutes is the default wait. You can change it.

### The Up Next panel

Live channels wait in the **Up Next** panel. One minute before **Up Next** moves on, it shows a "Coming up next" prompt.

* **The queue** &mdash; The first channel is the next one
    * Click a channel to go to it now
    * Drag a channel to change the order
    * Click **×** to remove a channel from the queue
* **Pause / Resume** &mdash; Pause the queue, or start it again
* **Rush** &mdash; Shorten the wait to about `5` minutes. See **Rushing** below
* **Pin** &mdash; Pin channels to use when the queue is empty **and** the current stream ends. The first pinned channel that is live is used. A new pin goes last. Click a pin to remove it
* **Live Reminders** &mdash; Lists your LIVE Reminders

### Extras

* **One Instance** &mdash; Only the first tab that loads **Up Next** runs it. Your other tabs don't. The default is *off*
* **Keep Status** &mdash; If you pause **Up Next**, it stays paused when you go to another channel in the same tab. The default is *off*
* **Rushing** &mdash; What happens to the countdown when you start or stop rushing the queue. The default is *Keep time left*
* **LIVE Reminders** &mdash; Adds a reminder button to a channel's **About** panel. The default is *on*
* **Keep Reminders** &mdash; Keep a LIVE Reminder after it goes off, instead of removing it. The default is *off*

![The Up Next panel](https://user-images.githubusercontent.com/8632548/102679246-78449a00-416b-11eb-870e-aa22f23edd5d.png)

#### Rushing

Click the **Rush** button in the panel's header to start or stop rushing. Its tooltip shows the time left.

While rushing, the wait is about `5` minutes. If the channel has been live for less than `10` minutes, **Up Next** also waits until it has been live for `10` minutes.

| Option | What it does |
|---|---|
| *Keep time left* | Starting a rush cuts the time left to about `5` minutes. Stopping keeps the time left |
| *Reset* | Stopping a rush starts the full wait again |
| *Two timers* | The rush and the normal countdown each keep their own time. Stopping goes back to the normal countdown, where it was |
| *Scale* | The time left changes by the same amount as the wait (for example, `5` minutes instead of `15`) |
| *Rush once* | Like *Keep time left*, but rushing turns off by itself after the next channel |

### Works with

* [[Max Watchtime]] &mdash; uses your other tabs, never the **Up Next** tab
* [[Streak Saver]] &mdash; lists Watch Streaks you can still save in the panel
* [[Claim Drops]] &mdash; only runs in the tab that runs **Up Next**
* [[Clips & DVR|Clips-and-DVR]] &mdash; a DVR channel pauses the queue while it records
* [[Auto-Focus]] &mdash; can adjust **Up Next** by how active the stream is
* [[Stay Live]] and [[Next Channel Pick|Next-Channel-Pick]] &mdash; decide where to go when the queue is empty
