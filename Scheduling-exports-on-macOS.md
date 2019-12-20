# » OUTDATED «
# This guide will NOT work as of 2.16

Scheduling on macOS is a bit tricky, but it should work if you follow the instructions accordingly.

Make sure you already have DiscordChatExporter and Mono properly installed ([instructions here](https://github.com/Tyrrrz/DiscordChatExporter/wiki/macOS-usage-instructions)).

* [**1.** Creating the script](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS#1-creating-the-script)
* [**2.** Creating the .plist file](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS#2-creating-the-plist-file)
   * [Exporting on System Boot/User Login](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS#exporting-on-system-bootuser-login)
   * [Exporting every _n_ seconds](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS#exporting-every-n-seconds)
   * [Exporting at a specific time and date](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS#exporting-at-a-specific-time-and-date)
* [**3.** Loading the .plist into launchctl](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS#3-loading-the-plist-into-launchctl)


## 1. Creating the script

**1.** Open TextEdit.app and create a new file

**2.** Convert the file to plain text in 'Format > Make Plain Text' (⇧⌘T)

![](https://i.imgur.com/WXrTtXM.png)

**3.** Paste the following into the editor:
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

**4.** Replace:

 `<token>` with your [Token](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs)

 `<BOT/USER>` If the Token is from a bot replace it with `BOT`, if it's from a user, `USER`

 `<channel>` with a [Channel ID](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Obtaining-Token-and-Channel-IDs)

 `<exe>` with the .exe **directory's path** (e.g. `/Users/user/Desktop/DiscordChatExporter`) 

 `<name>` with a filename without spaces

 `<dir>` with the directory you want the files to be saved at, it can be different from the .exe path (e.g. `/Users/user/Documents/Discord\ Exports`) 

 `<format>` with one of the available export formats

<br/>

To quickly get file or folder paths, select the file/folder, hit Command+I (⌘I) and copy what's after `Where:`. <br/>
After copying and pasting, make sure the file/folder name is not missing. And if a folder has a space in its name, add `\` before the space, like in the example below:
* `/Users/user/Documents` - Wrong ✗
* `/Users/user/Documents/Discord Exports` - Wrong ✗
* `/Users/user/Documents/Discord\ Exports` - Correct ✓
* `/Users/user/Desktop/DiscordChatExporter/DiscordChatExporter.Cli.exe` - Correct ✓

![](https://i.imgur.com/29u6Nyx.png)

<br/>

**5.** Save the file as `filename.sh` not `.txt`

**6.** Open Terminal.app, type `sudo chmod +x`, press the SPACE key, then drag & drop the folder into the Terminal window and hit RETURN. You may be prompted for your password, and you won't be able to see it as you type.

## 2. Creating the .plist file

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <dict>
        <key>Label</key>
        <string>local.discordchatexporter</string>
        <key>Program</key>
        <string>/path/to/filename.sh</string>
        REPLACEME
    </dict>
</plist>
```
* The `Label` string is the name of the export job, it must be something unique. Replace `local.discordchatexporter` between the `<string>` if you want to run more than one script.

* The `Program` string is the path to the script. Replace `/path/to/filename.sh` between the `<string>` to the path of the previously created script.

* Replace the `REPLACEME` with the content presented in the following sections, according to <u>when</u> you want to export. <br/>

Save the file with the same name as the `Label`, like `local.discordchatexporter.plist` (not `.txt`) when you're finished. <br/>
Please notice that if the system is asleep, the job will be started the next time the computer wakes up.

### Exporting on System Boot/User Login

```xml
<key>RunAtLoad</key>
<true/>
```

### Exporting every _n_ seconds

The following example is to export every 3600 seconds (1 hour), replace the integer value with your desired time:

```xml
<key>StartInterval</key>
<integer>3600</integer>
```

### Exporting at a specific time and date

Template:
```xml
<key>StartCalendarInterval</key> 
<dict> 
    <key>Weekday</key> 
    <integer>0</integer> 
    <key>Month</key> 
    <integer>0</integer> 
    <key>Day</key> 
    <integer>0</integer> 
    <key>Hour</key> 
    <integer>0</integer> 
    <key>Minute</key> 
    <integer>0</integer> 
</dict>
```

Key |  Integer
------------ | -------------
**Month** | 1-12
**Day** | 1-31
**Weekday** | 0-6 (0 is Sunday)
**Hour** | 0-23
**Minute** | 0-59

**Sunday** - 0; **Monday** - 1; **Tuesday** - 2; **Wednesday** - 3; **Thursday** - 4; **Friday** - 5; **Saturday** - 6

Replace the template's `0`s according to the desired times.<br/>
You can delete the `<key>`s you don't want, don't forget to remove the `<integer>0</integer>` under it. Omitted keys are interpreted as wildcards, for example, if you delete the Minute key, the script will run at every minute, delete the Weekday key and it'll run at every weekday, and so on.

**Examples ([or skip to step 3](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Scheduling-exports-on-macOS#3-loading-the-plist-into-launchctl))**

Export everyday at 5:15 PM:

```xml
<key>StartCalendarInterval</key> 
<dict> 
    <key>Hour</key> 
    <integer>17</integer> 
    <key>Minute</key> 
    <integer>15</integer> 
</dict>

```

Every 15 minutes of an hour (xx:15):

```xml
<key>StartCalendarInterval</key> 
<dict>  
    <key>Minute</key> 
    <integer>15</integer> 
</dict>

```

Every Sunday at midnight and every Wednesday full hour (xx:00). Notice the inclusion of `<array>` and `</array>` to enable multiple times:

```xml
<key>StartCalendarInterval</key> 
<array>
        <dict>  
		<key>Weekday</key>
		<integer>0</integer>
                <key>Hour</key> 
                <integer>00</integer> 
                <key>Minute</key> 
                <integer>00</integer> 
        </dict>
	<dict>
		<key>Weekday</key>
		<integer>3</integer>
		<key>Minute</key>
		<integer>00</integer>
	</dict>
</array>
```

## 3. Loading the .plist into launchctl

**1.** Copy your `something.plist` file according to how you want it to run:

* `~/Library/LaunchAgents` runs as the current logged in user. Choose this if you want it to run when this user logs-in.

* `/Library/LaunchDaemons` runs as the system _"administrator"_ (root). Choose this if you want it to run on System Startup.

**If you don't wan't to run at System Startup/User Login:**<br/>
* If macOS has a single user:
  * If you want to export when the user is logged in, choose the first one.<br/>
  * If you want the script to always run, choose the seconds one.<br/>
* If macOS has multiple users:
  * If you want the script to run only when a certain user is logged in, choose the first one.<br/> 
  * If you want the script to always run, choose the second one.<br/> 

To quickly go to these directories, open Finder and press Command+Shift+G (⌘⇧G), then paste the path into the text box.

**2.** To load the job into launchctl, in Terminal, type `launchctl load`, press SPACE, drag and drop the `.plist` into the Terminal window, hit RETURN. It won't output anything if it was successfully loaded.

### Extra launchctl commands

**Force a job to run**<br/>
To run a job regardless of its conditions (time), being `local.discordchatexporter` its `Label`:
```
launchctl start local.discordchatexporter
```

**Unloading a job**
```
launchctl unload /path/to/Library/LaunchAgents/local.discordchatexporter.plist
```

**List every loaded job**
```
launchctl list
```

**Check if a specific job is enabled**<br/>
You can also see error codes (2nd number) by running this command.
```
launchctl list | grep local.discordchatexporter
```
#
Further reading: [Script management with launchd in Terminal on Mac](https://support.apple.com/guide/terminal/script-management-with-launchd-apdc6c1077b-5d5d-4d35-9c19-60f2397b2369/mac).<br/>
Special thanks to [@RenanYudi](https://github.com/RenanYudi)