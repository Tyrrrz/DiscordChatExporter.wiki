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


##
Special thanks to [@simnalamburt](https://github.com/simnalamburt) (Dockerize) and [@shlagevuk](https://github.com/shlagevuk) (Legacy Script)