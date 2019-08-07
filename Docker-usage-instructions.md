  ### Pulling
To pull the [latest version](https://hub.docker.com/r/tyrrrz/discordchatexporter):

    $ docker pull tyrrrz/discordchatexporter

  ### Exporting

To export:

    $ docker run --rm tyrrrz/discordchatexporter export -t TOKEN -c CHANNEL

To export using a Bot Token just add `-b`:

    $ docker run --rm tyrrrz/discordchatexporter export -t TOKEN -c CHANNEL -b

To get more options, information about different formats, and real-time progress reporting, use the interactive mode:

    $ docker run --rm -it tyrrrz/discordchatexporter

### File output

When running in Docker, DiscordChatExporter's working directory is `/app/out`. In order to access the exported files, you need to bind the output directory to one on your host system.

In the example below, `-v ${PWD}:/app/out` sets the output to the Terminal's current directory. If you want to export to a specific folder, replace `${PWD}` with a folder's path

    $ docker run --rm -v ${PWD}:/app/out tyrrrz/discordchatexporter export -t TOKEN -c CHANNEL

For more information, please refer to the [Dockerfile](https://github.com/Tyrrrz/DiscordChatExporter/blob/master/Dockerfile) and [Docker documentation](https://docs.docker.com/engine/reference/run/).

##
Special thanks to [@simnalamburt](https://github.com/simnalamburt) (dockerize) and [@Nimja](https://github.com/nimja) (better instructions)