### Pulling

This will download the [Docker image from the registry](https://hub.docker.com/r/tyrrrz/discordchatexporter) to your computer. You can run this command again when a new version is released in order to update.

```
docker pull tyrrrz/discordchatexporter:stable
```
Note the `:stable` tag. It is not recommended to run the `:latest` docker releases since they are unstable.

> Only the CLI version is available in Docker.

### Usage

To run the CLI in Docker and render help text:

```
docker run --rm tyrrrz/discordchatexporter:stable
```
<br/>

To export a channel:

```
docker run --rm -v /path/on/machine:/app/out tyrrrz/discordchatexporter:stable export -t TOKEN -c CHANNELID
```
<br/>

If you want colored output, real-time progress reporting, and some other stuff, pass `-it` (interactive) option:

```
docker run --rm -it -v /path/on/machine:/app/out tyrrrz/discordchatexporter:stable export -t TOKEN -c CHANNELID
```
<br/>

Note the `-v /path/on/machine:/app/out` option which instructs Docker to bind the `/app/out` directory inside the container to a path on your host machine. Replace `/path/on/machine` with the directory you want the files to be saved at.

**If you are running SELinux, you will need to add the `:z` option after `/app/out`, e.g.:**

```
docker run --rm -v /path/on/machine:/app/out:z tyrrrz/discordchatexporter:stable export -t TOKEN -c CHANNELID
```

For more information, refer to the [Docker docs SELinux labels for bind mounts page](https://docs.docker.com/storage/bind-mounts/#configure-the-selinux-label).

You can also use the current working directory as the output directory by specifying:
* `-v $PWD:/app/out` in Mac/Linux 
* `-v $pwd.Path:/app/out` in PowerShell
<br/>

For more information, please refer to the [Dockerfile](https://github.com/Tyrrrz/DiscordChatExporter/blob/master/Dockerfile) and [Docker documentation](https://docs.docker.com/engine/reference/run/).<br/>
To get your Token and Channel IDs, please refer to [this page](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs).

### Environment variables (advanced)

DCE.CLI accepts environment variables as fallbacks for the `--token` and `--bot` options.

- `DISCORD_TOKEN` to set the token
- `DISCORD_TOKEN_BOT` to set whether it's a bot token (`true` or `false`)

You can use these variables either with the `--env` Docker option or with a combination of the `--env-file` Docker option and a `.env` file.<br/>
Please refer to the Docker documentation for more information:<br/>
* [Docker run - Set environment variables](https://docs.docker.com/engine/reference/commandline/run/#set-environment-variables--e---env---env-file)<br/>

##
Special thanks to [@simnalamburt](https://github.com/simnalamburt) (dockerize) and [@Nimja](https://github.com/nimja) (better instructions)