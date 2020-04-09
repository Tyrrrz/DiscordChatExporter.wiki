Welcome to the Frequently Asked Questions (FAQ) and Troubleshooting page!<br/>
Here you'll find the answers to most of the questions related to **DiscordChatExporter** (DCE for short) and its core features.<br/>

If you still have unanswered questions after reading this page or if you have encountered a problem that's not described here and it's not a [known issue](https://github.com/Tyrrrz/DiscordChatExporter/issues?q=is%3Aissue), feel free to [open a new issue](https://github.com/Tyrrrz/DiscordChatExporter/issues/new).

**Index**
* [**General questions**](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#general)
* [**First steps**](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#first-steps)
  * [Token](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#i-cant-find-my-token)
  * [Channel ID](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#where-are-the-channel-ids)
  * [Running the program in Mac/Linux](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#how-do-i-run-DCE-on-mac-or-linux)
  * [Scheduling exports (advanced)](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#how-can-i-set-DCE-to-export-automatically-at-certain-times)
  * [Exported chat crashes browser](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#the-file-is-too-big-i-cant-open-it)
  * [DCE is crashing/failing](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#DCE-is-crashingfailing)
  * [.NET Core Runtime is required](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#net-core-runtime-is-required)
* [**CLI help**](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#cli)

# General

### Token stealer?
No. That's why it's important for this kind of software to be open source, so the code can be audited by anyone.<br/>
If you're using the GUI, be aware that your token will be saved to a plaintext file unless you disable it in the settings menu.

### Why should I be worried about the safety of my Token?
A token can be used to log into your account, so treat it like a password and never share it.

### How can I reset my Token?
Follow the [instructions here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs).

### Will I get banned if I use this?
Automating user accounts is technically against TOS, use at your own risk. [Bot accounts](https://discordapp.com/developers/docs/topics/oauth2#bots) don't have this restriction.

### When a message is deleted will it disappear from the exported file?
Text messages are not removed from the exported file, but media such as images and user avatars are. You can avoid this by [saving the HTML file for offline viewing](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Storing-HTML-locally).

### Can DCE export messages that have already been deleted?
No, DCE cannot access them since they are deleted from Discord's servers.

### Can DCE export private chats?
Yes, if your account has access to them.

### Can DCE download images?
DiscordChatExporter itself doesn't save images to your PC, but you can "extract" the images from an HTML file if you [save it for offline viewing](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Storing-HTML-locally).

### Can the exported chats be shared?
Yes.

# First steps

### I can't find my Token
Check the following page:
* [Obtaining Token](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs)

### My Token is disappearing too quickly, I can't copy it!
[Try this](https://github.com/Tyrrrz/DiscordChatExporter/issues/76#issuecomment-412349261)

### How do I run DCE on Mac or Linux?
Check the following pages:
 * [macOS usage instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/macOS-usage-instructions)
 * [Linux usage instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Linux-usage-instructions)

### How can I set DCE to export automatically at certain times?
Check the following pages to learn how to schedule **DiscordChatExporter.CLI** runs (advanced): 
* [Windows scheduling](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-Windows)
* [macOS scheduling](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS) 
* [Linux scheduling](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-with-Mono-&-Crontab)

### The file is too big, I can't open it!
Try opening it with a different program or use a different file format, like `TXT` (aka `PlainText`).

### DCE is crashing/failing
Check the following page:
* [Installing .NET Core Runtime](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime)

If you already have the latest **recommended** .NET Core version installed, please check if it's not a [known issue](https://github.com/Tyrrrz/DiscordChatExporter/issues?q=is%3Aissue) before [opening a new one](https://github.com/Tyrrrz/DiscordChatExporter/issues/new).

### .NET Core Runtime is required
Check the following page:
* [Installing .NET Core Runtime](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime)

# CLI

### How do I use the CLI?
Check the following page: 
* [Using the CLI](https://github.com/Tyrrrz/DiscordChatExporter/wiki/GUI%2C-CLI-and-Formats-explained#using-the-cli)

If you're using **Docker**, please refer to the [Docker Usage Instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Docker-usage-instructions).

### I can't find Docker exported chats
Check the following page: 
* [Docker usage instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Docker-usage-instructions#file-output)

### Where are the 'Channel IDs'?
Check the following page:
 * [Obtaining Channel IDs](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs)

### I can't export Direct Messages
Make sure you're [copying the Direct Message Channel ID](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs#how-to-get-a-direct-message-channel-id), not a User ID.

### Option '-b' parse error: could not parse 'BOTTOKEN' to 'System.Boolean'
`-b` does not require a value, it just tells that the token is a bot token. The correct usage is:
```powershell
DiscordChatExporter.Cli.exe export -t BOTTOKEN -b -c CHANNEL
```

### Username is not in the sudoers file. This incident will be reported
Run `su` on Terminal, then `adduser USER sudo`, replacing `USER` with your username. Reboot.

### dotnet command not found
For **macOS only**:<br/>
Try restarting your computer before following the instructions below.<br/>
Adding `/usr/local/share/dotnet` to your `PATH` might solve it.<br/>
**1.** Run the command `sudo nano /etc/paths`. You will be prompted for your password and you won't be able to see it as you type<br/>
**2.** In a new paragraph, paste `/usr/local/share/dotnet`. Use the keyboard arrows to move the cursor<br/>
**3.** Hit Control+O, then Control+X<br/>
**4.** Open a new terminal window and test<br/>



### Unhandled Exception

```
Unhandled Exception:
DiscordChatExporter.Core.Exceptions.HttpErrorStatusCodeException: Error HTTP status code: Unauthorized - UNAUTHORIZED
...
```
↳ Make sure the token is correct. If it is a bot token, don't forget to use `-b`.

<br/>

```
Unhandled Exception:
System.ArgumentOutOfRangeException: Specified argument was out of the range of valid values.
...
```
↳ Make sure the arguments and the options (-t, -b, -c...) are correct.
<br/>
The command should be like:

`DiscordChatExporter.Cli.exe export -t <TOKEN> -c <CHANNEL>`

<br/>

```
Unhandled Exception:
System.TypeLoadException: Could not load type of field 'DiscordChatExporter.Cli.Program+<>c__DisplayClass1_0:container' (0) due to: Could not load file or assembly 'Stylet ...
```
↳ The `Stylet.dll` file is missing. Keep the `.exe` and the `.dll` files together. If you didn't move the files, try unzipping again.

<br/>


```
Unhandled Exception:
System.Net.WebException: Error: TrustFailure ... Invalid certificate received from server.
...
```
↳ Try running cert-sync.
<br/>
Debian/Ubuntu: `cert-sync /etc/ssl/certs/ca-certificates.crt`
<br/>
Red Hat: `cert-sync --user /etc/pki/tls/certs/ca-bundle.crt`
<br/><br/>
If it still doesn't work, try mozroots: `mozroots --import --ask-remove`

***

If the solution to your problem isn't here and it's not a [known issue](https://github.com/Tyrrrz/DiscordChatExporter/issues?q=is%3Aissue), please [open a new issue](https://github.com/Tyrrrz/DiscordChatExporter/issues/new).