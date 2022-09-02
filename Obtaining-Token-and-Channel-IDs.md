# → NEVER SHARE YOUR TOKEN ←
**Do NOT scan strange QR codes with Discord on mobile.**

A token gives <u>full access</u> to an account.  
To reset a user token, change your account password.  
To reset a bot token, click on "[Regenerate](#how-to-get-a-bot-token)".

#
**Index**
* [How to get a User Token](#how-to-get-a-user-token)
* [How to get a Bot Token](#how-to-get-a-bot-token)
* [How to get Server IDs and Server Channel IDs](#how-to-get-a-server-id-or-a-server-channel-id)
* [How to get a Direct Message Channel ID](#how-to-get-a-direct-message-channel-id)

#

### How to get a User Token
> Automating user accounts is technically against TOS, use at your own risk.

#### Through your web browser
**1.** Open Discord in your **web browser** and login  
**2.** Press **Ctrl+Shift+I** (⌥⌘I on macOS) to open **developer tools**  
**3.** Press **Ctrl+Shift+M** (⇧⌘M) to toggle **device toolbar**  
**4.** Navigate to the **Application** tab  
**5.** On the left, expand **Local Storage** and select **https꞉//discord.com**  
**6.** Type `token` into the **Filter** box  
**7.** If the **token** key does not appear, press **Ctrl+R** (⌘R) to reload  
**8.** Copy the **value** of the token key  

##### Example, Windows 11, x64, Firefox 98.0.2 (64-bit) 

1. Visit https://discord.com/login and login  
2. Press **F12**(or Ctrl+Shift+I) to open **Web Developer Tools**, which is in **Application Menu\More Tools** with the mouse  
3. Press **Ctrl+Shift+M** to toggle **Responsive Design Mode**  , which is a button at upper right of **Web Developer Tools** with the mouse  
(3.1. It is like on mobile. It may be useful to change the selection of **Device Settings** at left of top bar such as iPhone)  
4. Navigate to the **Storage** tab  
5. On the left, expand **Local Storage** and select **https꞉//discord.com**  
6. Type `token` into the **Filter** box  
7. If the **token** key does not appear, press **Ctrl+R** to reload, or check step 3/3.1  
8. Copy the **value** of the token key, looked like "xODk3NTk4NpeB7jMwMTYzMTU.43QYjx.4k4h_H-i8feb_rY5OTk07bYv9xI" while the "" does not matter

> Still can't copy your token? [Try these instructions instead](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#i-cant-findcopy-my-token).

#### Through the desktop app
**1.** Find and open `settings.json` in your preferred text editor.

**Windows:** Press **Windows+R** and paste `%appdata%/discord` into the text box, then press Enter. Look for the file in the newly opened window.  
**macOS:** Open Finder, press **⇧⌘G** and paste `~/Library/Application Support/discord/settings.json` into the text box, then press Return.  
**Linux:** The path is `~/.config/discord/settings.json`.  

**2.** Add `"DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOURE_DOING": true,` to the second line, below the open curly bracket`{`.  
Your file should look similar to this:

```json
{
  "DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOURE_DOING": true,
  "BACKGROUND_COLOR": "#202225",
  "IS_MAXIMIZED": true,
  ...
}
```

> Do not copy and paste the entire block of code above, edit only the second line.


**4.** Restart Discord.  
**5.** [Follow these steps](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#i-cant-findcopy-my-token).

***

### How to get a Bot Token
**1.** Go to [Discord developer portal](https://discord.com/developers/applications)  
**2.** Open your Application's settings  
**3.** Navigate to the **Bot** section on the left  
**4.** Under **Token** click **Copy**  

**Important**: your bot needs to have **Message Content Intent** enabled for it to be able to read messages!

![https://discord.com/developers/applications/](https://i.imgur.com/BdrrxlY.png)
***

### How to get a Server ID or a Server Channel ID
**1.** Open Discord Settings  
**2.** Go to the **Advanced** section  
**3.** Enable **Developer Mode**  
**4.** Right click on the desired server or channel and click Copy ID  

### How to get a Direct Message Channel ID
**1.** Open the desired direct message channel  
**2.** Press **Ctrl+Shift+I** (⌥⌘I on macOS) on Discord to show developer tools  
**3.** Navigate to the `Console` tab  
**4.** Type `window.location.href` and press Enter  
**5.** Copy the first long sequence of numbers inside the URL 

> E.g. in https꞉//discord.com/channels/@me/**84289740160**, you should copy **84289740160**

**Alternatively, you can also:**  
**1.** Click the three dots next to any message in the channel you want to export.  
**2.** Paste the link into a text editor.  
**3.** Copy the text in the highlighted part of the link.  

> E.g. in https꞉//discord.com/channels/@me/**189716987098470**/0985709387059874, you should copy **189716987098470**

Make sure you're not copying the user's ID.