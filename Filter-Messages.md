> Hide messages that match your rules, in every channel

* Find it in **Settings › Reading Chat › Filter Messages**
* The default is *on*
* Use it to hide messages that Twitch&trade; can't or won't hide
* Enter your rules as a comma-separated list. The Settings page sorts them into **Channel Rules**, **Badges**, **Users**, **Emotes**, **Text** and **RegExp**

![filter-messages](https://user-images.githubusercontent.com/8632548/102678228-61e71000-4164-11eb-918e-6a7604fb01b9.png)

### How-to

<details><summary>How to hide messages that contain certain words</summary>

Enter the words you want to hide as a comma-separated list.

For example, to hide ads in chat:

> Not case-sensitive, matches part of a word
```
merch,promo,sponsor
```
</details>

<details><summary>How to hide messages that contain certain emotes</summary>

Enter the emote's name, with a colon (`:`) on each side.

> Case-sensitive, matches the whole word
```
:LUL:,:KEKW:
```
</details>

<details><summary>How to hide messages from certain users</summary>

*You can also block the user on Twitch*

Enter the usernames you want to hide, each with `@` in front.

> Not case-sensitive, matches the whole word
```
@username,@otherUsername
```
</details>

<details><summary>How to hide messages from users with certain badges</summary>

Enter the badges you want to hide, each inside `<>`.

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

<details><summary>How to hide messages in certain channels</summary>

Put `/` and the channel's name in front of the rule.

> Not case-sensitive
```
/channelname text-to-hide
/channelname :emote-to-hide:
/channelname @username-to-hide
/channelname <badge-to-hide>
```
</details>

<details><summary>How to hide messages with a <a href="https://javascript.info/regular-expressions">JavaScript RegExp</a> pattern</summary>

Enter the pattern you want to hide.

For example, to hide every message with the word `swear` or `bad word`:

> Not case-sensitive
```
swears?|bad w[o0]rd
```

* This hides: swear, swears, SWEAR, bad word, bad w0rd...
</details>

### Bulletins

Twitch&trade; also shows bulletins in chat. Each type has its own switch. All are *off* by default:

* **Raids** &mdash; Hide raid bulletins
* **Channel Points** &mdash; Hide channel point bulletins
* **Subscriptions** &mdash; Hide subscription bulletins
* **Announcements** &mdash; Hide announcements
* **Pinned Messages** &mdash; Hide pinned messages

### Easy Filter

* You can also hide a user or an emote from their card. Click the `delete` icon

![easy-filter](https://user-images.githubusercontent.com/8632548/131419702-fc282c81-e038-48af-9cc8-ea84f9db8647.png)
