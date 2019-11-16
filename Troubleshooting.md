# General

### I can't find my Token
Check the following page:
* [Obtaining Token](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs)

### Where are the 'Channel IDs'?
Check the following page:
 * [Obtaining Channel IDs](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs)

### How do I run this tool on Mac/Linux?
Check the following pages:
 * [macOS usage instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/macOS-usage-instructions)
 * [Linux usage instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Linux-usage-instructions)

### How do I set DCE to export automatically at certain times?
Check the following pages to learn how to schedule **DiscordChatExporter.CLI** runs: 
* [Windows scheduling](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-Windows)
* [macOS scheduling](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS) 
* [Linux scheduling](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-with-Mono-&-Crontab)

### It crashes/fails
Please **check the version of your .NET Framework**:<br/>
* **Windows 7** - 'Control Panel > Programs and Features'<br/>
* **Windows 10** - 'Start > Settings > Apps > Apps & Features'<br/>
* Or [follow alternative instructions here](https://docs.microsoft.com/en-us/dotnet/framework/migration-guide/how-to-determine-which-versions-are-installed).

If your **.NET Framework is older than 4.6**, [please upgrade](https://dotnet.microsoft.com/download/dotnet-framework). 
<br/>
If your .**NET Framework is up-to-date**, please check if the solution to your problem is on this page.

### System.OutOfMemoryException
Try using date ranges or partitioning. (Issue [#125](https://github.com/Tyrrrz/DiscordChatExporter/issues/125))

# CLI

### How do I use the CLI?
Check the following page: 
* [Using the CLI](https://github.com/Tyrrrz/DiscordChatExporter/wiki/GUI%2C-CLI-and-Formats-explained#using-the-cli).

If you're using **Docker**, please refer to the [Docker Usage Instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Docker-usage-instructions).

### I can't find Docker exported chats
Check the following page: 
* [Docker usage instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Docker-usage-instructions#file-output)

### Option '-b' parse error: could not parse 'BOTTOKEN' to 'System.Boolean'
`-b` does not require a value, it just tells that the token is a bot token. The correct usage is:
```powershell
DiscordChatExporter.Cli.exe export -t BOTTOKEN -b -c CHANNEL
```

### Username is not in the sudoers file. This incident will be reported
Run `su` on Terminal, then `adduser USER sudo`, replacing `USER` with your username. Reboot.

### Mono command not found
If you're trying to execute Mono within a script on macOS, make sure you include the PATH variable. 
<br/>
Adding the following text before the command should solve this:

```
PATH=/Library/Frameworks/Mono.framework/Versions/Current/bin/:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin
```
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
↳ The `Stylet.dll` file is missing. Keep the `.exe` and the `.dll` files together. If you didn't move the `.exe`, try unzipping again.

<br/>

```
Unhandled Exception:
System.MissingMethodException: Method 'System.Net.Logging.get_Http' not found.
...
```

↳ Make sure Mono is correctly installed if you're running [macOS](https://github.com/Tyrrrz/DiscordChatExporter/wiki/macOS-usage-instructions) or [Linux](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Linux-usage-instructions).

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
<br/>
Further reading: [(3) Verify Installation](https://www.mono-project.com/download/stable/#download-lin).

***

If the solution to your problem isn't here and it's not a [known issue](https://github.com/Tyrrrz/DiscordChatExporter/issues?q=is%3Aissue), please [open a new issue](https://github.com/Tyrrrz/DiscordChatExporter/issues/new).