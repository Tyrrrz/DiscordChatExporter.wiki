# General

### I can't find my Token
The steps to find your Token are [here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs). If your token is disappearing before you're able to copy it, [try this instead](https://github.com/Tyrrrz/DiscordChatExporter/issues/76#issuecomment-412349261).

### Where are the 'Channel IDs'?
The steps to find Channel IDs are [here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs).

### How do I run this tool on Mac/Linux?
You can find the instructions to run DiscordChatExporter on [macOS here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/macOS-usage-instructions), and on [Linux here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Linux-usage-instructions).

### How do I set DCE to export automatically at certain times?
You can find the instructions on how to schedule **DiscordChatExporter CLI** runs on [Windows here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-Windows), on [macOS here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS), and on [Linux here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-with-Mono-&-Crontab).

### It crashes/fails
Please check the version of your .NET Framework:<br/>
Windows 7 - 'Control Panel > Programs and Features'<br/>
Windows 10 - 'Start > Settings > Apps > Apps & Features'<br/>
Or [follow alternative instructions here](https://docs.microsoft.com/en-us/dotnet/framework/migration-guide/how-to-determine-which-versions-are-installed).
<br/>
If your **.NET is older than 4.6**, [please upgrade](https://dotnet.microsoft.com/download/dotnet-framework). 
<br/>
If your .**NET is up-to-date**, please check if the solution to your problem is on this page.

### System.OutOfMemoryException
Try using date ranges or partitioning. (Issue [#125](https://github.com/Tyrrrz/DiscordChatExporter/issues/125))

# CLI

### How do I use the CLI?
Just run the CLI with the `-h` parameter when you need help, it should output the usage instructions:
```
DiscordChatExporter.Cli.exe -h
```

If you're using Docker, please refer to the [Docker Usage Instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Docker-usage-instructions).

### How do I export to TXT, CSV or Light HTML?
The file format can be changed with the `-f` option. The available formats are PlainText, HtmlDark, HtmlLight and Csv.

### How can I change the date format?
Date formats can be changed with the `--dateformat` option. The default one is `dd-MMM-yyyy hh:mm tt`.
<br/>
More info about .NET date formats [here](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings).

### I can't find Docker exported chats
Please refer to the [Docker Usage Instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Docker-usage-instructions#file-output)

### Option '-b' parse error: could not parse 'BOTTOKEN' to 'System.Boolean'
`-b` does not require a value, it just tells that the token is a bot token. The correct usage is:
```
DiscordChatExporter.Cli.exe export -t BOTTOKEN -b -c CHANNEL
```

### Username is not in the sudoers file. This incident will be reported
Run `su` on Terminal, then `adduser USER sudo`, replacing `USER` with your username. Reboot.

### Mono command not found
If you're trying to execute Mono within a script on macOS, make sure you include the PATH variable. 
<br/>
Adding `PATH=/Library/Frameworks/Mono.framework/Versions/Current/bin/:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin` before the command should solve this.

### Unhandled Exception

```
Unhandled Exception:
DiscordChatExporter.Core.Exceptions.HttpErrorStatusCodeException: Error HTTP status code: Unauthorized - UNAUTHORIZED
...
```
Make sure the token is correct. If it is a bot token, don't forget to use `-b`.

<br/>

```
Unhandled Exception:
System.ArgumentOutOfRangeException: Specified argument was out of the range of valid values.
...
```
Make sure the arguments and the options (-t, -b, -c...) are correct.
<br/>
The command should be like:

`DiscordChatExporter.Cli.exe export -t <TOKEN> -c <CHANNEL>`

<br/>

```
Unhandled Exception:
System.TypeLoadException: Could not load type of field 'DiscordChatExporter.Cli.Program+<>c__DisplayClass1_0:container' (0) due to: Could not load file or assembly 'Stylet ...
```
The `Stylet.dll` file is missing. Keep the `.exe` and the `.dll` files together. If you didn't move the `.exe`, try unzipping again.

<br/>

```
Unhandled Exception:
System.Net.WebException: Error: TrustFailure ... Invalid certificate received from server.
...
```
Try running cert-sync.
<br/>
Debian/Ubuntu: `cert-sync /etc/ssl/certs/ca-certificates.crt`
<br/>
Red Hat: `cert-sync --user /etc/pki/tls/certs/ca-bundle.crt`
<br/><br/>
If it still doesn't work, try mozroots: `mozroots --import --ask-remove`
<br/>
Further reading: [(3) Verify Installation](https://www.mono-project.com/download/stable/#download-lin).

<br/>


```
Unhandled Exception:
System.MissingMethodException: Method 'System.Net.Logging.get_Http' not found.
...
```

Make sure Mono is correctly installed if you're running [macOS](https://github.com/Tyrrrz/DiscordChatExporter/wiki/macOS-usage-instructions) or [Linux](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Linux-usage-instructions).

***

If the solution to your problem isn't here and it's not a [known issue](https://github.com/Tyrrrz/DiscordChatExporter/issues?q=is%3Aissue), please [open a new issue](https://github.com/Tyrrrz/DiscordChatExporter/issues/new).