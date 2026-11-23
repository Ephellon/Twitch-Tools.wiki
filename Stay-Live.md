> After the current stream ends, go to the Next Channel

* Find it in **Settings › Up Next & Channel Hopping › Stay Live**
* The default is *on*
* Added in `v4.5`

![stay-live](https://user-images.githubusercontent.com/8632548/102678236-63183d00-4164-11eb-8e85-1737bea384ac.png)

### How the next channel is picked

1. If a channel is waiting in [[Up Next]], go there
2. If you **Pin** channels in **Up Next**, go to the first pinned channel that is live
3. If not, [[Next Channel Pick|Next-Channel-Pick]] picks a live followed channel

If none of your followed channels are live, **Stay Live** says so once and stays on the page.

### Extras

* **Rerun → Offline** &mdash; Treat reruns as offline. The default is *off*

### Good to know

* **Stay Live** waits at most `5` seconds for the next channel, and only after the stream has ended
* It also moves on from a channel that is offline when the page loads
