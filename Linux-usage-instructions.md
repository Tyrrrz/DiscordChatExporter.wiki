The GUI version doesn't work on non-Windows OS.

# Manual Install
## Installing Mono
### Debian 9

Open Terminal and type
1. `su`
2. `apt install apt-transport-https dirmngr`
3. `apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF`
4. `echo "deb https://download.mono-project.com/repo/debian stable-stretch main" | tee /etc/apt/sources.list.d/mono-official-stable.list`
5. `apt update`
6. `apt install mono-devel`

### Ubuntu 18

1. `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF`
2. `echo "deb https://download.mono-project.com/repo/ubuntu stable-bionic main" | sudo tee /etc/apt/sources.list.d/mono-official-stable.list`
3. `sudo apt update`
4. `sudo apt install mono-devel`

##
Check if mono was installed using `mono -V`. If it didn't work, try [this link](https://www.mono-project.com/download/stable).

## Downloading and using DiscordChatExporter.Cli.exe
Download the latest DiscordChatExporter.CLI.zip [here](https://github.com/Tyrrrz/DiscordChatExporter/releases/latest) and move it to your Desktop. In Terminal type:
1. `cd ~/Desktop`
2. `unzip DiscordChatExporter.CLI.zip -d /DiscordChatExporter | cd DiscordChatExporter`
3. Replace `TOKEN` and `CHANNEL`, and execute this command to run DiscordChatExporter.Cli.exe 
`mono DiscordChatExporter.Cli.exe -t TOKEN -c CHANNEL`

# Automatic Install
**First run only**

Download the latest maclinux.command and DiscordChatExporter [here], and move it inside a folder. In Terminal:
1. `cd` to its Directory
2. Run `chmod +x maclinux.command` as root
3. Run `./maclinux.command` as root
4. Choose options [5] and [6]

##
When the dependencies have been installed, to use the tool again just:
1. `cd` to its Directory
2. Run `./maclinux.command`
##
Credits to [@RenanYudi](https://github.com/RenanYudi)