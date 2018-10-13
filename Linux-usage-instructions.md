## Manual Installation
### Installing Mono
### Debian 9

Open Terminal and type

    $ su
    # apt install apt-transport-https dirmngr
    # apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
    # echo "deb https://download.mono-project.com/repo/debian stable-stretch main" | tee /etc/apt/sources.list.d/mono-official-stable.list
    # apt update
    # apt install mono-devel

### Ubuntu 18

    $ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF`
    $ echo "deb https://download.mono-project.com/repo/ubuntu stable-bionic main" | sudo tee /etc/apt/sources.list.d/mono-official-stable.list`
    $ sudo apt update`
    $ sudo apt install mono-devel`


[**Other versions**](https://www.mono-project.com/download/stable)
##

### Downloading and using DiscordChatExporter.Cli.exe
Download and unzip the [latest version](https://github.com/Tyrrrz/DiscordChatExporter/releases/latest) to a folder. 

Replace `TOKEN` and `CHANNEL`, then execute this command to export:

    mono DiscordChatExporter.Cli.exe export -t TOKEN -c CHANNEL

## Automatic Installation
**First run**

Download and unzip the [latest tool](https://github.com/RenanYudi/DiscordChatExporter-Unix/releases/latest). In Terminal:
1. `cd` to its directory
2. Run `chmod +x maclinux.command` as root
3. Run `./maclinux.command` as root

##
To use the tool again just:
1. `cd` to its directory
2. Run `./maclinux.command`
##
Credits to [@RenanYudi](https://github.com/RenanYudi)