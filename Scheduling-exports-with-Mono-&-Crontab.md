# » OUTDATED «
# This guide will NOT work as of 2.16

Make sure you have DiscordChatExporter and Mono properly installed ([instructions here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Linux-usage-instructions)).

You can use Cron on macOS, but [this method](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS) is preferred.

#

**1.** Open Terminal, create a new script with `sudo nano /path/to/DiscordChatExporter/cron.sh`

**2.** Paste the following into the file:

```bash
#!/bin/bash
# Info: https://github.com/Tyrrrz/DiscordChatExporter/wiki

TOKEN=<token>
TOKENTYPE=<BOT/USER>
CHANNEL=<channel>
EXEPATH=<exe>
FILENAME=<name>
EXPORTDIRECTORY=<dir>
EXPORTFORMAT=<format>
# Available export formats: PlainText, HtmlDark, HtmlLight, Csv
# /\ CaSe-SeNsItIvE /\

cd $EXEPATH || exit 1

if [[ "$TOKENTYPE" == "BOT" ]]; then
ISBOTYES=-b
fi

PATH=/Library/Frameworks/Mono.framework/Versions/Current/bin/:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin

mono DiscordChatExporter.Cli.exe export -t $TOKEN $ISBOTYES -c $CHANNEL -f $EXPORTFORMAT -o $FILENAME.tmp
CURRENTTIME=$(date +"%Y-%m-%d-%H-%M-%S")

if [[ "$EXPORTFORMAT" == "PlainText" ]]; then
        mv "$FILENAME.tmp" "${EXPORTDIRECTORY//\"}/$FILENAME-$CURRENTTIME.txt"
        
elif [[ "$EXPORTFORMAT" == "HtmlDark" ]] || [[ "$EXPORTFORMAT" == "HtmlLight" ]]; then
        mv "$FILENAME.tmp" "${EXPORTDIRECTORY//\"}/$FILENAME-$CURRENTTIME.html"

elif [[ "$EXPORTFORMAT" == "Csv" ]]; then
        mv "$FILENAME.tmp" "${EXPORTDIRECTORY//\"}/$FILENAME-$CURRENTTIME.csv"
else
echo "$EXPORTFORMAT - Unknown export format"
echo "Available export formats: PlainText, HtmlDark, HtmlLight, Csv"
echo "/\ CaSe-SeNsItIvE /\\"
if ! rm -Rf "$FILENAME.tmp" ;then
echo "Unable to delete $PWD/$FILENAME.tmp"
fi
exit 1
fi
exit 0
```

**3.** Replace:

 `<token>` with your [Token](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs)

 `<BOT/USER>` If the Token is from a bot replace it with `BOT`, if it's from a user, `USER`

 `<channel>` with a [Channel ID](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs)

 `<exe>` with the .exe **directory's path** (e.g. /home/user/DiscordChatExporter) 

 `<name>` with a filename without spaces

 `<dir>` with the export directory (e.g. /home/user/Documents/Discord\ Exports) 

 `<format>` with one of the available export formats

**Remember to escape spaces** (add `\` before spaces)!<br/><br/>

**4.** Give the script permissions with `sudo chmod 755 /path/to/DiscordChatExporter/cron.sh`

**5.** Add a new job to crontab using `sudo crontab –e`

**6.** Add `* * * * * /path/to/DiscordChatExporter/cron.sh >/tmp/discordchatexporter.log 2>/tmp/discordchatexportererror.log` to the end of the file

Replace the *s according to:

![](https://i.imgur.com/gEWvOhS.png)

#
**Extra Info.**

Week starts on Sunday. 0 = SUN, 1 = MON...

Filename date format is YYYY-MM-DD-hh-mm-ss.

The Cron file is located at `/var/spool/cron/crontabs` on Linux, and at `/usr/lib/cron/tabs` on macOS,  but should always be edited with `crontab -e`.

#

**Examples**

If you want to execute the script at minute 15 of every hour: `15 * * * *`

Every 5 minutes `*/5 * * * *`

Everyday at midnight `0 0 * * *`

Everyday at noon `0 12 * * *`

Everyday at 3, 4, 6 PM `0 15,16,18 * * *`

Every Wednesday at 9 AM `0 9 * * 3`

Verify your cron time [here](https://crontab.guru).

#
Special thanks to [@RenanYudi](https://github.com/RenanYudi)