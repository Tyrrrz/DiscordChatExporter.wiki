Make sure you already have DiscordChatExporter and Mono properly installed ([instructions here](https://github.com/RenanYudi/DiscordChatExporter/wiki/macOS-usage-instructions)).

* [Creating a Workflow](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS#creating-a-workflow-with-automator)
* [Scheduling with Calendar](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS#scheduling-exports-with-calendar)
* [Scheduling with Lingon](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS#scheduling-exports-with-lingon)
* [Exporting on User login](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS#exporting-on-user-login)


## Creating a Workflow with Automator

**1.** Search for `Automator.app` on Spotlight (⌘+SPACE) and open it

**2.** Create a new `Workflow` file

![](https://i.imgur.com/DpsQkAR.png)

**3.** Search for `Shell` and Drag it to the empty space on the right

![](https://i.imgur.com/AIv3iS6.png)

**4.** Paste the following into the empty text box:
```
# Info: https://github.com/Tyrrrz/DiscordChatExporter/wiki

TOKEN=<token>
TOKENTYPE=<BOT/USER>
CHANNEL=<channel>
EXEPATH=<exe>
FILENAME=<name>
EXPORTDIRECTORY=<dir>
EXPORTFORMAT=<format>
# Available export formats: PlainText, HtmlDark, HtmlLight, Csv

cd $EXEPATH || exit

if [[ "$TOKENTYPE" == "BOT" ]]; then
ISBOTYES=-b
fi

PATH=/Library/Frameworks/Mono.framework/Versions/Current/bin/:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin

mono DiscordChatExporter.Cli.exe export -t ${TOKEN//\"} $ISBOTYES -c $CHANNEL -f $EXPORTFORMAT -o exporttmp
CURRENTTIME=`date +"%Y-%m-%d-%H-%M-%S"`

if [[ "$EXPORTFORMAT" == "PlainText" ]]; then
        mv "exporttmp" ${EXPORTDIRECTORY//\"}/$FILENAME-$CURRENTTIME.txt
        
elif [[ "$EXPORTFORMAT" == "Html"* ]]; then
        mv "exporttmp" ${EXPORTDIRECTORY//\"}/$FILENAME-$CURRENTTIME.html

elif [[ "$EXPORTFORMAT" == "Csv" ]]; then
        mv "exporttmp" ${EXPORTDIRECTORY//\"}/$FILENAME-$CURRENTTIME.csv
else
exit
fi
exit
```

**5.** Replace:

 `<token>` with your [Token](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs)

 `<BOT/USER>` If the Token is from a bot replace it with `BOT`, if it's from a user, `USER`

 `<channel>` with a [Channel ID](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs)

 `<exe>` with the .exe path (e.g. /Users/user/Desktop/DiscordChatExporter) 

 `<name>` with a filename without spaces

 `<dir>` with the export directory (e.g. /Users/user/Documents/Discord\ Exports) 

 `<format>` with one of the available export formats


**6.** Run the Workflow (this may take a while to complete). If the export file was created, you're ready to save the file.

![](https://i.imgur.com/ogPrhNp.png)


## Scheduling with Calendar

**1.** Search for `Calendar.app` on Spotlight (⌘+SPACE) and open it

**2.** Create a New Event (⌘N). 

![](https://i.imgur.com/BtmOxc3.png)

* Set `starts` hour to the time you want the Workflow to be executed
* Set `repeat` frequency
* Set `alert` as `Custom…`, `Open File`, `Other…` and select your Workflow file, and `At time of event`

![](https://i.imgur.com/GbUOPmt.png)

## Scheduling with Lingon
[Lingon](https://www.peterborgapps.com/lingon/) ($14.99) is an easy tool to manage `launchd`, which allows you to set schedules for system tasks.

![](https://i.imgur.com/5wl4AXb.png)

**1.** Create a new scheduled task (⌘N)

**2.** Name it

**3.** Choose the Workflow file

**4.** Select the "Scheduled" box and set the time

**5.** Don't forget to save

## Exporting on User Login

**1.** Open System Preferences on the Apple () menu

**2.** Open Users & Groups

**3.** Click on User and then on Login Items

**4.** Drag your Workflow file into the list

![](https://i.imgur.com/xacYWCA.png)

#
Special thanks to [@RenanYudi](https://github.com/RenanYudi)