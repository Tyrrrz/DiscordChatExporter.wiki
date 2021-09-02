**.NET Core v3.1 Runtime** is required by **DiscordChatExporter v2.16 and newer**.
If you are using GUI flavor of DiscordChatExporter, the runtime will be installed automatically (since v2.27.1).
If you are using the CLI from Docker, installing the runtime on the host machine is not needed.

* Install
  * [Windows](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#windows)
  * [macOS](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#macos)
  * [Linux](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#linux)
  * [Docker](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#docker)
* [Verify installation](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#Verify-installation)

## Windows

[![](https://i.imgur.com/T4hUMYl.png)](https://dotnet.microsoft.com/download/dotnet/3.1/runtime)

The **x64** installer is for **64-bit** systems  
The **x86** installer is for **32-bit** systems


[How can I tell if my computer is running a 32-bit or a 64-bit version?](https://support.microsoft.com/help/15056/windows-32-64-bit-faq)

Direct download links:

- [Windows x64](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-desktop-3.1.10-windows-x64-installer)
- [Windows x86](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-desktop-3.1.10-windows-x86-installer)

## macOS

[Check out the latest version in this page](https://dotnet.microsoft.com/download/dotnet/3.1).  
Look for the download link in the '**.NET Runtime**' section, under **Installers**:  

[![](https://i.imgur.com/8xQLem1.png)](https://dotnet.microsoft.com/download/dotnet/3.1)

## Linux

**You only need to install .NET Core <u>Runtime</u> v3.1**

Check out the instructions for your distro:
* [Ubuntu](https://docs.microsoft.com/dotnet/core/install/linux-ubuntu#supported-distributions)
* [Debian](https://docs.microsoft.com/dotnet/core/install/linux-debian#supported-distributions)
* [Fedora](https://docs.microsoft.com/dotnet/core/install/linux-fedora#supported-distributions)

For other distros, please check the _'Install on Linux'_ menu on the left of [this page](https://docs.microsoft.com/dotnet/core/install/linux).

## Docker
**Docker** users don't need to install .NET runtime. Please refer to the [Docker usage instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Docker-usage-instructions) page for more information.

  

## Verify installation

You can check which version of **.NET Core** is installed by following these instructions:
### Step 1
**Windows:** Open Command Prompt (aka `cmd`)  
**macOS and Linux:** Open `Terminal`
### Step 2
Run: `dotnet --info`  
If **.NET Core Runtime** is correctly installed, the command will output the following:

```
...

.NET runtimes installed:
  Microsoft.NETCore.App 3.1.x [C:\path\to\dotnet\shared\Microsoft.NETCore.App]
  Microsoft.WindowsDesktop.App 3.1.x [C:\path\to\dotnet\shared\Microsoft.WindowsDesktop.App]
...
```