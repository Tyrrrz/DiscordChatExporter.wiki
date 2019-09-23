### Pulling

To pull the [latest version](https://hub.docker.com/r/tyrrrz/discordchatexporter):

```$ docker pull tyrrrz/discordchatexporter```

This will download the Docker image from the registry to your computer. You can run this command again when a new version is released in order to update.

_Note: for obvious reasons, only the CLI version is available in Docker._

### Usage

To run the CLI in Docker and render help text:

```$ docker run --rm tyrrrz/discordchatexporter```

To export a channel:

```$ docker run --rm -v path/on/your/machine:/app/out tyrrrz/discordchatexporter export -t TOKEN -c CHANNEL```

If you want colored output, real-time progress reporting, and some other stuff, pass `-it` (interactive) option:

```$ docker run --rm -it -v path/on/your/machine:/app/out tyrrrz/discordchatexporter export -t TOKEN -c CHANNEL```

Note the `-v path/on/your/machine:/app/out` option which instructs Docker to bind `/app/out` directory inside container to `path/on/your/machine` on your host machine. This is where the exported files are saved, so make sure to specify this option.

You can also use current working directory as output directory by specifying `-v PWD:/app/out` in Bash or `-v $pwd.Path:/app/out` in PowerShell.

For more information, please refer to the [Dockerfile](https://github.com/Tyrrrz/DiscordChatExporter/blob/master/Dockerfile) and [Docker documentation](https://docs.docker.com/engine/reference/run/).

##
Special thanks to [@simnalamburt](https://github.com/simnalamburt) (dockerize) and [@Nimja](https://github.com/nimja) (better instructions)