To pull the latest version:

    $ docker pull tyrrrz/discordchatexporter

To export:

    $ docker run tyrrrz/discordchatexporter export -t TOKEN -c CHANNEL

To export using a Bot Token just add `-b`:

    $ docker run tyrrrz/discordchatexporter export -t TOKEN -c CHANNEL -b

The CLI options can be found at:

    $ docker run -it tyrrrz/discordchatexporter
#

A docker image's export path is in /a, to export the file to host use:

    $ docker run -v $PWD:/a tyrrrz/discordchatexporter export -t TOKEN -c CHANNEL

#

A script to gather every channel you're on:

    #!/usr/bin/env bash
    # Info: https://github.com/Tyrrrz/DiscordChatExporter/wiki
    TOKEN=<token>
    TOKENTYPE=<BOT/USER>

    if [[ "$TOKENTYPE" == "BOT" ]]; then
    ISBOTYES=-b
    fi

    guilds=$(docker run --rm -v $PWD:/a tyrrrz/discordchatexporter guilds -t $TOKEN $ISBOTYES | tr -d '[:blank:]')

    for guild in $guilds; do
      guild_id=$(echo $guild | cut -d '|' -f 1)
      guild_name=$(echo $guild | cut -d '|' -f 2)
      echo "Guild: $guild_name - $guild_id"

      channels=$(docker run --rm -v $PWD:/a tyrrrz/discordchatexporter channels -t $TOKEN $ISBOTYES -g $guild_id | tr -d '[:blank:]')
      for channel in $channels; do
        channel_id=$(echo $channel | cut -d '|' -f 1)
        channel_name=$(echo $channel | cut -d '|' -f 2)

        echo "Channel: $channel_name - $channel_id"
        echo "Guild: $guild_name - $guild_id"
        result=$(docker run --rm -v $PWD:/a tyrrrz/discordchatexporter export -t $TOKEN $ISBOTYES -c $channel_id -o /a/${guild_name}_${channel_name}.html)
        if [ ! $? ]; then
          echo "Something went wrong: $result"
          exit
        else
          echo "File saved as ${guild_name}_${channel_name}.html"
          exit
        fi
      done
    done
    exit

##
Special thanks to [@simnalamburt](https://github.com/simnalamburt) (Dockerize) and [@shlagevuk](https://github.com/shlagevuk) (Script)