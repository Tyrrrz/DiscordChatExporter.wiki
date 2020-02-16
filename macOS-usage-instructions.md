### Installing .NET Core runtime
Please follow the [instructions provided here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime).

### Downloading and using DiscordChatExporter.Cli.exe
Download [DiscordChatExporter.CLI.zip](https://github.com/Tyrrrz/DiscordChatExporter/releases/latest) and extract it to a folder. 

In Terminal type `cd` , press the SPACE key, then drag & drop the folder into the Terminal window, press RETURN.

Replace `TOKEN` and `CHANNEL`, then execute this command to export:

    dotnet DiscordChatExporter.Cli.dll export -t TOKEN -c CHANNEL

##
Further reading: [**Getting started:** GUI, CLI and Formats explained](https://github.com/Tyrrrz/DiscordChatExporter/wiki/GUI%2C-CLI-and-Formats-explained) and [How to get Token and Channel IDs](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs)