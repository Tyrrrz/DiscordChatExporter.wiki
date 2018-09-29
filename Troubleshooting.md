# General

### I can't find my Token
The instructions to find your Token are [here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs).

### Where is Channel ID?
The instructions to find Channel IDs are [here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs).


# CLI

### How do I use the CLI?
Just run the CLI without parameters, it should output the usage instructions.

### How can I change the date format?
Date formats can be changed with the `--dateformat` option. The default one is `dd-MMM-yyyy hh:mm tt`.

`dd` for day, `MMM` for abbreviated month, `yyyy` year, `hh` 12-hour clock, `mm` minute 00 through 59, and `tt` for AM/PM.

More info about .NET date formats [here](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings).

### Option '-b' parse error: could not parse '\<BOTTOKEN>' to 'System.Boolean'
`-b` does not require a value, it just tells that the token is a bot token. The correct usage is:

`DiscordChatExporter.Cli.exe -t <BOTTOKEN> -b -c <CHANNEL>`

## Linux

### Unhandled Exception
```
Unhandled Exception:
System.MissingMethodException: Method 'System.Net.Logging.get_Http' not found.
...
```

Make sure you've installed Mono correctly. The instructions are available [here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Linux-usage-instructions) and also on [Mono's Official Documentation](https://www.mono-project.com/download/stable/#download-lin).


```
Unhandled Exception:
System.ArgumentOutOfRangeException: Specified argument was out of the range of valid values.
...
```
Make sure the arguments and the options (-t, -b, -c...) are correct.

The command should be like:

Mono:
`mono DiscordChatExporter.Cli.exe export -t <TOKEN> -c <CHANNEL>`

Docker:
`docker run tyrrrz/discordchatexporter export -t <TOKEN> -c <CHANNEL>`

### Username is not in the sudoers file. This incident will be reported
Run `su` on Terminal, then `adduser USER sudo`, replacing `USER` with your username. Reboot.


## macOS

### Mono command not found
If you're trying to execute mono within a script, make sure you include the PATH variable. 

Adding `PATH=/Library/Frameworks/Mono.framework/Versions/Current/bin/:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin` before the mono command should solve this.

***

If the solution for your problem isn't here, please [open a new issue](https://github.com/Tyrrrz/DiscordChatExporter/issues/new).