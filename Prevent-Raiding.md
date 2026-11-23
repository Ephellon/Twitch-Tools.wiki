> When a channel raids another, go to the Next Channel instead of following the raid

* Find it in **Settings › Up Next & Channel Hopping › Prevent Raiding**
* The default is *Off (follow every raid)*
* Added in `v4.12.11`

![prevent-raiding](https://user-images.githubusercontent.com/8632548/102678237-63b0d380-4164-11eb-9faf-8959c36d018b.png)

### Options

* *Off (follow every raid)* &mdash; Every raid is followed, like normal
* *Only follow raids that earn channel points* &mdash; Stay in the raid only if you can get channel points from it
* *Never follow a raid* &mdash; Leave every raid, and go to the next channel (if one is live)
* *Leave when the raided channel isn't followed* &mdash; Leave the raid if you don't follow the channel being raided
    * For example: you follow `channel A`, and it raids `channel B`. If you don't follow `B`, you leave
    * If you follow both `A` and `B`, you stay in the raid

The next channel is picked by [[Up Next]] and [[Next Channel Pick|Next-Channel-Pick]].

### Extras

* **Greedy Raiding** &mdash; When a followed channel starts a raid, go to it so you join the raid. The default is *off*

#### Greedy Raiding

* **Experimental.** It needs **Experimental Features** to be *on* (see [[Troubleshooting]])
* One hidden chat checks each of your live followed channels in turn, for `15` seconds each
* A raid has a `90`-second countdown. So up to `6` live channels are checked before a raid starts
* When a followed channel starts a raid, your tab goes to it, so you join the raid
* The hidden chat does not take focus from the chat box, and its turns do not show in the tab's **Back** history
