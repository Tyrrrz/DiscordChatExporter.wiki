**.NET Core v3.1 Runtime** is required by **DiscordChatExporter 2.16 and newer**.
* Install
  * [Windows](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#windows)
  * [macOS](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#macos)
  * [Linux](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#linux)
  * [Docker](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#docker)
* [Verify installation](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#Verify-installation)

## Windows

[![](https://i.imgur.com/K6WdpaY.png)](https://dotnet.microsoft.com/download/dotnet/3.1/runtime)

The **x64** installer is for **64-bit** systems<br/>
The **x86** installer is for **32-bit** systems


[How can I tell if my computer is running a 32-bit or a 64-bit version?](https://support.microsoft.com/help/15056/windows-32-64-bit-faq)

Direct download links:

- [Windows x64](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-desktop-3.1.10-windows-x64-installer)
- [Windows x86](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-desktop-3.1.10-windows-x86-installer)

## macOS

[Click the recommended version in this page](https://dotnet.microsoft.com/download/dotnet-core)<br/>
Look for the download link in the '**.NET Core Runtime**' (not the preview version) table, under **Installers**:<br/>

![](https://i.imgur.com/d9GwLZn.png)

## Linux

**You only need to install .NET Core v3.1 <u>Runtime</u>**

Check out the instructions for your distro:
* [Debian](https://docs.microsoft.com/dotnet/core/install/linux-debian#supported-distributions)
* [Ubuntu](https://docs.microsoft.com/dotnet/core/install/linux-ubuntu#supported-distributions)
* [Fedora](https://docs.microsoft.com/dotnet/core/install/linux-fedora#supported-distributions)

For other distros, please check the _'Linux package managers'_ menu on the left of [this page](https://docs.microsoft.com/dotnet/core/install/linux-package-managers).

## Docker
**Docker** users don't need to install .NET runtime. Please refer to the [Docker usage instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Docker-usage-instructions) page for more information.

<br>

## Verify installation

You can check which version of **.NET Core** is installed by following these instructions:
### Step 1
**Windows:** Open Command Prompt (aka `cmd`)<br/>
**macOS and Linux:** Open `Terminal`
### Step 2
Execute: `dotnet --info`<br/>
If **.NET Core Runtime** is correctly installed, the command will output the following:

```
...

.NET Core runtimes installed:
  Microsoft.NETCore.App x.x.x [C:\path\to\dotnet\shared\Microsoft.NETCore.App]
  Microsoft.WindowsDesktop.App x.x.x [C:\path\to\dotnet\shared\Microsoft.WindowsDesktop.App]
...
```