> Highlight messages that contain one of your phrases, in every channel

* Find it in **Settings › Reading Chat › Highlight Phrases**
* The default is *off*
* Added in `v4.1`
* Enter your phrases as a comma-separated list. The rules work the same way as in [[Filter Messages]]
* To also play a sound, turn on **Phrases** in [[Notification Sounds]]

### How-to

<details><summary>How to highlight messages that contain certain words</summary>

Enter the words you want to highlight as a comma-separated list.

For example, to highlight messages about the streamer's shop:

> Not case-sensitive, matches part of a word
```
merch,promo,sponsor
```
</details>

<details><summary>How to highlight messages that contain certain emotes</summary>

Enter the emote's name, with a colon (`:`) on each side.

> Case-sensitive, matches the whole word
```
:LUL:,:KEKW:
```
</details>

<details><summary>How to highlight messages from certain users</summary>

Enter the usernames you want to highlight, each with `@` in front.

> Not case-sensitive, matches the whole word
```
@username,@otherUsername
```
</details>

<details><summary>How to highlight messages from users with certain badges</summary>

Enter the badges you want to highlight, each inside `<>`.

> Not case-sensitive, matches part of a word
```
<badge>,<another badge>
```

Only part of the badge name is needed:
```
<cheer> = <cheer100> <cheer500> ...
<mod> = <moderator>
<bro> = <broadcaster>
```
</details>

<details><summary>How to highlight messages in certain channels</summary>

Put `/` and the channel's name in front of the rule.

> Not case-sensitive
```
/channelname text-to-highlight
/channelname :emote-to-highlight:
/channelname @username-to-highlight
/channelname <badge-to-highlight>
```
</details>

<details><summary>How to highlight messages with a <a href="https://javascript.info/regular-expressions">JavaScript RegExp</a> pattern</summary>

Enter the pattern you want to highlight.

For example, to highlight every message with the word `praise` or `good word`:

> Not case-sensitive
```
praises?|g[o0]+d w[o0]rd
```

* This highlights: praise, praises, PRAISE, good word, g00d w0rd...
</details>

### Easy highlighter

* You can also highlight a user or an emote from their card. Click the `favorite` icon

![easy-filter](https://user-images.githubusercontent.com/8632548/131419702-fc282c81-e038-48af-9cc8-ea84f9db8647.png)
