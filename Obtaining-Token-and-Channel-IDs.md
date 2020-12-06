# → NEVER SHARE YOUR TOKEN ←
**Do NOT scan strange QR codes with Discord on your phone.**

A token gives <u>full access</u> to an account.<br/>
To reset a user token, change your account's password.<br/>
To reset a bot token, click on "[Regenerate](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs#how-to-get-bot-token)".

#
**Index**
* [How to get a User Token](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs#how-to-get-a-user-token)
* [How to get a Bot Token](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs#how-to-get-a-bot-token)
* [How to get Server IDs and Server Channel IDs](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs#how-to-get-a-server-id-or-a-server-channel-id)
* [How to get a Direct Message Channel ID](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs#how-to-get-a-direct-message-channel-id)

#

### How to get a User Token
> Automating user accounts is technically against TOS, use at your own risk.

**1.** Press **Ctrl+Shift+I** (⌘⌥I on Mac) on Discord to show developer tools<br/>
**2.** Navigate to the **Application** tab<br/>
**3.** Select **Local Storage** > **https://discordapp.com** on the left<br/>
**4.** Press **Ctrl+R** (⌘R) to reload<br/>
**5.** Find **token** at the bottom and copy the value<br/>

> Disappearing too quickly? [Try this instead](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#my-token-is-disappearing-too-quickly-i-cant-copy-it).

![](https://i.imgur.com/jhgOULp.gif)

***

### How to get a Bot Token
**1.** Go to [Discord developer portal](https://discordapp.com/developers/applications/)<br/>
**2.** Open your Application's settings<br/>
**3.** Navigate to the **Bot** section on the left <br/>
**4.** Under **Token** click **Copy**<br/>

![https://discordapp.com/developers/applications/](https://i.imgur.com/BdrrxlY.png)
***

### How to get a Server ID or a Server Channel ID
**1.** Open Discord Settings<br/>
**2.** Go to the **Appearance** section<br/>
**3.** Enable **Developer Mode**<br/>
**4.** Right click on the desired server or channel and click Copy ID<br/>

### How to get a Direct Message Channel ID
**1.** Open the desired direct message channel<br/>
**2.** Press Ctrl+Shift+I (⌘⌥I on Mac) on Discord to show developer tools<br/>
**3.** Navigate to the `Console` tab<br/>
**4.** Type `window.location.href` and press Enter<br/>
**5.** Copy the second long sequence of numbers inside the URL (e.g https://discord.com/channels/671281212121/7455042128939881222
you should copy **7455042128939881222**)

Make sure you're not copying the user's ID; the easiest way to get a private channel's ID is to just take the number sequence in the channel's URL.