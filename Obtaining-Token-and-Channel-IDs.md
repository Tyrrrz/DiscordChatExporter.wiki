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

**1.** Open and login using the Discord desktop app<br/>
> But the same steps apply if using Discord.com via Chrome or Brave

**2.** Press **Ctrl+Shift+I** (⌘⌥I on Mac) to open the **Developer tools** pane<br/>
**3.** Press **Ctrl+Shift+M** (⌘⇧M on Mac) to **Toggle device toolbar** (enables **Device Mode**)<br/>
**4.** Navigate to the **Application** tab<br/>
**5.** On the left, expand **Local Storage** and select **https://discordapp.com**<br/>
**6.** Type `token` into the Filter box<br/>
**7.** If the **token** key does not appear, press **Ctrl+R** (⌘R) to reload<br/>
**8.** Copy the value for the **token** key<br/>

> Token disappearing too quickly? [Try this instead](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#my-token-is-disappearing-too-quickly-i-cant-copy-it).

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
**2.** Go to the **Advanced** section<br/>
**3.** Enable **Developer Mode**<br/>
**4.** Right click on the desired server or channel and click Copy ID<br/>

### How to get a Direct Message Channel ID
**1.** Open the desired direct message channel<br/>
**2.** Press Ctrl+Shift+I (⌘⌥I on Mac) on Discord to show developer tools<br/>
**3.** Navigate to the `Console` tab<br/>
**4.** Type `window.location.href` and press Enter<br/>
**5.** Copy the first long sequence of numbers inside the URL 
> E.g. In https://discord.com/channels/@me/671281212121, you should copy **671281212121**

Make sure you're not copying the user's ID.