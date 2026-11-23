> Send a chat message for you, by rules you set. When a rule has several messages, one is picked at random

* Find it in **Settings › Lurking › Lurk Message**
* Added in `v5.29` (as **Auto-Chat**). Updated in `v5.32.5`
* **Lurk Message** works on its own. It does not need [[Easy Lurk]] to be on

### When a message is sent

1. You open a channel's page
2. TTV Tools waits for the **Wait Time** (`5` minutes by default)
3. It does **not** send if:
    * you already wrote in this channel's chat, or
    * a Lurk Message was already sent in this channel in the last `8` hours
4. If not, it picks a message by your rules (see below) and sends it

So each channel gets at most one Lurk Message every `8` hours.

### Who gets a general message

**Send a general message for you where you have this badge** &mdash; The default is *Disabled (never send)*.

* *Disabled (never send)*
* *Moderator*
* *VIP*
* *Subscriber*
* *Everyone (always send)*

### Rules and messages

Enter your messages in the **Message(s)** box. The Settings page sorts them into **Channel Specific Messages**, **Badge Specific Messages** and **General Messages**.

TTV Tools uses the first rule that matches, in this order:

1. A rule for this channel
2. A rule for a badge you have in this channel
3. A general message (if the badge setting above allows it)

Examples:

```
/dashducks another day, another duck :D
```
Send a message on a certain channel (here, `DashDucks`).

```
<mod> modCheck I have risen modCheck
```
Send a message where you have a certain badge (here, moderator).

```
/dashducks <mod> modCheck I have risen modCheck
```
Send a message on a certain channel, only where you have a certain badge.

### Options

* **Mentions** &mdash; What to do when someone mentions you (`@username`). The only option is *Do nothing*
* **Wait Time** &mdash; Wait `5` minutes before sending the message. You can pick `0` to `30` minutes
