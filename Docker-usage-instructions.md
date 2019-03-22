To pull the latest version:

    $ docker pull tyrrrz/discordchatexporter

To export:

    $ docker run --rm tyrrrz/discordchatexporter export -t TOKEN -c CHANNEL

To export using a Bot Token just add `-b`:

    $ docker run --rm tyrrrz/discordchatexporter export -t TOKEN -c CHANNEL -b

To get help and real-time progress reporting, use interactive mode:

    $ docker run --rm -it tyrrrz/discordchatexporter

When running in Docker, DiscordChatExporter exports to `/app/out` unless `-o/--output` parameter is specified. In order to access the output files, you need to bind the output directory to a directory on your host system.

    $ docker run --rm -v /some/path/on/host:/app/out tyrrrz/discordchatexporter export -t TOKEN -c CHANNEL


##
Special thanks to [@simnalamburt](https://github.com/simnalamburt) (Dockerize) and [@shlagevuk](https://github.com/shlagevuk) (Legacy Script)