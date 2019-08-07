## Manual Installation
### Installing Homebrew and Mono

In Spotlight (⌘+SPACE) search for and open `Terminal.app`. In Terminal paste: 

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
    brew install mono

### Downloading and using DiscordChatExporter.Cli.exe
Download the [latest version](https://github.com/Tyrrrz/DiscordChatExporter/releases/latest), and extract it to a folder. 

In Terminal type:
`cd` , press the SPACE key, then drag & drop the folder to the Terminal window.

Replace `TOKEN` and `CHANNEL`, then execute this command to export:

    mono DiscordChatExporter.Cli.exe export -t TOKEN -c CHANNEL


## Automatic Installation
Download the [latest tool](https://github.com/RenanYudi/DiscordChatExporter-Unix/releases/latest).

Click on `maclinux.command` while holding Control, then Open it.

To use the tool again, just double-click it.
##
Special thanks to [@RenanYudi](https://github.com/RenanYudi)