> Settings that fix a stream, video or page when it stops working

All of these are in **Settings › Fix Broken Streams**. Turn on the ones you need.

| Setting | Default | What it does |
|---|---|---|
| [**Recover Ads**](#recover-ads) | *off* | If an ad freezes, try to get it playing again |
| [**Recover Frames**](#recover-frames) | *on* | If the video freezes, reload the page |
| [**Recover Pages**](#recover-pages) | *off* | If a page doesn't load properly, try to fix it |
| [**Recover Stream**](#recover-stream) | *off* | If the stream freezes, try to get it playing again |
| [**Recover Video**](#recover-video) | *on* | If the video fails to load, reload the page |

The same group also has [[Hide Blank Ads]], [[Keep Pop-outs]] and [[RAM Alarms]].

### Recover Ads

* When an ad freezes, TTV Tools tries to get it playing again

### Recover Frames

* When the video freezes, TTV Tools reloads the page
* Added in `v4.12.4`

**Extras**

* **Try Embed** &mdash; First, try to replace the video with an embedded stream. If that works, the page does not need to reload. The default is *off*

### Recover Pages

* When a page doesn't load properly, TTV Tools tries to fix it. This can reopen the tab
* A hidden tab waits until you look at it before it reloads
* A tab does not reload just because you come back to it (fixed in `v5.35.6.28`)

### Recover Stream

* When the stream freezes, TTV Tools tries to get it playing again, without a reload

### Recover Video

* When the video fails to load, TTV Tools reloads the page

### Good to know

* A tab is reloaded or reopened at most once every `2` minutes, and never while it is still loading
* A reopened tab is a new tab. It forgets its own settings, like its [[Easy Lurk]] state, or an [[Up Next]] pause kept by **Keep Status**
* To stop TTV Tools from reloading tabs at all, turn off **Automatic Tab Reloads** (see [[Troubleshooting]])
