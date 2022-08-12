> Highlight messages across all channels

* This feature allows you to highlight messages

* The list is comma-separated (CSV)

![filter-messages](https://user-images.githubusercontent.com/8632548/102678228-61e71000-4164-11eb-918e-6a7604fb01b9.png)

### How-to

<details><summary>How to highlight messages that contain certain words</summary>

Enter the text you want to highlight as a comma-separated list.

For instance, to highlight in-text ads you could use:

> Case insensitive, matches partial word
```
merch,promo,sponsor
```
</details>

<details><summary>How to highlight messages that contain certain emotes</summary>

Enter the emote name you want to highlight, padded by colons (`:`).

> Case sensitive, matches entire word
```
:LUL:,:KEKW:
```
</details>

<details><summary>How to highlight messages from certain users</summary>

Enter the username(s) you want to highlight, preceded by `@`.

> Case insensitive, matches entire word
```
@username,@otherUsername
```
</details>

<details><summary>How to highlight messages from certain badges</summary>

Enter the badge(s) you want to highlight, encased in `<>`.

> Case insensitive, matches partial word
```
<badge>,<another badge>
```

Only part of badge names are required &rarr;
```
<cheer> = <cheer100> <cheer500> ...
<mod> = <moderator>
<bro> = <broadcaster>
```
</details>

<details><summary>How to highlight messages on certain channels</summary>

Enter the text you want to highlight, preceded by the channel's name.

> Case insensitive
```
/channelname text-to-hide
/channelname :emote-to-hide:
/channelname @username-to-hide
/channelname <badge-to-hide>
```
</details>

<details><summary>How to highlight messages using <a href="https://javascript.info/regular-expressions">JavaScript-based RegExp</a></summary>

Enter the RegExp you want to highlight.

For instance, if you want to highlight all messages that contain the word `swear`

> Case insensitive
```
swears?
```

* Will highlight: swear, swears, SWEAR, SWEARS...
</details>

### Easy highlighter

* In conjunction with the phrase highlighters, you can also highlight users and emotes by selecting the `favorite` icon from their profile

![easy-filter](https://user-images.githubusercontent.com/8632548/131419702-fc282c81-e038-48af-9cc8-ea84f9db8647.png)