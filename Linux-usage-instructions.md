### Installing .NET Core runtime
Please follow the [instructions provided here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime).

### Running the exporter
Download and extract the [DiscordChatExporter.CLI.zip file](https://github.com/Tyrrrz/DiscordChatExporter/releases/latest).

`cd` to the extracted folder, replace `TOKEN` and `CHANNEL`, then run this command to export:
```
$ dotnet DiscordChatExporter.Cli.dll export -t TOKEN -c CHANNEL
```

##
Further reading: [GUI, CLI and Formats explained](https://github.com/Tyrrrz/DiscordChatExporter/wiki/GUI%2C-CLI-and-Formats-explained)