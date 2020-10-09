**.NET Core Runtime** is required by **DiscordChatExporter 2.16 and newer**.

* [Windows](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#windows)
* [macOS](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#macos)
* [Linux](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#linux)
* [Docker](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#docker)

## Windows

[![](https://i.imgur.com/K6WdpaY.png)](https://dotnet.microsoft.com/download/dotnet-core/current/runtime)

The **x64** installer is for **64-bit** systems<br/>
The **x86** installer is for **32-bit** systems


[How can I tell if my computer is running a 32-bit or a 64-bit version?](https://support.microsoft.com/help/15056/windows-32-64-bit-faq)

## macOS

[Click the recommended version in this page](https://dotnet.microsoft.com/download/dotnet-core)<br/>
Look for the download link in the '.NET Core Runtime' (not the preview version) table, under **Installers**:<br/>

![](https://i.imgur.com/d9GwLZn.png)

[**Troubleshooting: dotnet command not found**](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Troubleshooting#dotnet-command-not-found)

## Linux

**You only need to install .NET Core <u>Runtime</u>**

Check out the instructions for your distro:
* [Debian 10](https://docs.microsoft.com/dotnet/core/install/linux-package-manager-debian10)
* [Ubuntu 19.10](https://docs.microsoft.com/dotnet/core/install/linux-package-manager-ubuntu-1910)
* [Fedora 31-33](https://docs.microsoft.com/dotnet/core/install/linux-package-manager-fedora31)

For other distros and versions, please check the _'Linux package managers'_ menu on the left of [this page](https://docs.microsoft.com/dotnet/core/install/linux-package-managers).

## Docker
**Docker** users don't need to install **.NET Core**. Please refer to the [Docker usage instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Docker-usage-instructions) page for more information.

## Verify installation

You can check which version of **.NET Core** is installed by following these instructions:
### Step 1
**Windows:** Open `cmd`<br/>
**macOS and Linux:** Open `Terminal`
### Step 2
Execute: `dotnet --info`<br/>
If **.NET Core Runtime** is correctly installed, the command will output the following:

```
...

.NET Core runtimes installed:
  Microsoft.NETCore.App x.x.x [/path/to/dotnet/shared/Microsoft.NETCore.App]
...
```