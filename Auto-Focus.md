> Adjust Up Next and Easy Lurk by how active the stream is

* Find it in **Settings › Experimental › Auto-Focus**
* The default is *off*
* **Auto-Focus** watches only the stream's video, not the rest of the page
* It does not stop [[Up Next]]'s one-minute timer

### How it works &mdash; an example

1. The streamer says they'll be right back, and shows a "BRB" screen
2. **Auto-Focus** sees the same picture for a while. It turns [[Easy Lurk]] on, so the video uses less data
3. The streamer comes back, and there is a lot of movement again (a game, running, a dropped camera...)
4. **Auto-Focus** turns **Easy Lurk** off again
5. **Auto-Focus** keeps watching the stream for low activity

### Pause it

* Click the **Auto-Focus** readout to pause or resume it. The readout shows when **Display Statistics** is *on* (see [[Troubleshooting]])
* **Auto-Focus** does not undo your own changes. If you pause **Up Next** or switch **Easy Lurk** yourself, it leaves that alone
* It rests by itself when there is nothing to control, for example on an offline channel

### Options

* **Detection Level** &mdash; How much activity should turn on **Auto-Focus**? The default is *Automatic*
    - *High activity* &mdash; FPS, IRL, Rhythm
    - *Modest activity* &mdash; Action, Adventure, Platformer
    - *Seasonal activity* &mdash; Horror, Puzzle, Trivia
    - *Low activity* &mdash; Just Chatting, Simulation, Strategy
* **Polling Interval** &mdash; How often should the stream be checked? The default is *Every 3 seconds*
    - *Every second* &mdash; uses more CPU, great detection
    - *Every 3 seconds* &mdash; CPU friendly, good detection
    - *Every 5 seconds* &mdash; CPU friendly, fair detection
    - *Every 10 seconds* &mdash; CPU friendly, poor detection
* **Image Type** &mdash; What image type should be used for checks? The default is *Automatic*
    - *Automatic*
    - *JPG* &mdash; CPU friendly, good detection
    - *PNG* &mdash; uses more CPU, great detection
    - *WebP* &mdash; CPU friendly, great detection
