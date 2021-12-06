**.NET v6.0 Runtime** is required by **DiscordChatExporter v2.31 and newer**.  
If you are using GUI flavor of DiscordChatExporter, the runtime will be installed automatically (since v2.27.1).  
If you are using the CLI from Docker, installing the runtime on the host machine is not needed.

* Install
  * [Windows and macOS](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#windows-and-macos)
  * [Linux](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#linux)
  * [Docker](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#docker)
* [Verify installation](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Install-.NET-Core-runtime#Verify-installation)

## Windows and macOS

**Download from the direct links:**
  * [.NET v6.0 Runtime for **Windows x64**](https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-desktop-6.0.0-windows-x64-installer)
  * [.NET v6.0 Runtime for **Windows x86**](https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-desktop-6.0.0-windows-x86-installer)
  * [.NET v6.0 Runtime for **macOS x64**](https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-6.0.0-macos-x64-installer)


> 💡 [How can I tell if my computer is running a 32-bit (x86) or a 64-bit (x64) version?](https://support.microsoft.com/help/15056/windows-32-64-bit-faq)

**Otherwise:**  
[Check out the latest version in this page](https://dotnet.microsoft.com/download/dotnet/6.0).  
Look for the download link in the '**.NET Runtime**' section, under **Installers**:  

[![](https://i.imgur.com/t3PB3NC.png)](https://dotnet.microsoft.com/download/dotnet/3.1)

## Linux

**You only need to install .NET Core <u>Runtime</u> v6.0**

Check out the instructions for your distro:
* [Ubuntu](https://docs.microsoft.com/dotnet/core/install/linux-ubuntu#supported-distributions)
* [Debian](https://docs.microsoft.com/dotnet/core/install/linux-debian#supported-distributions)
* [Fedora](https://docs.microsoft.com/dotnet/core/install/linux-fedora#supported-distributions)

For other distros, please check the _'Install on Linux'_ menu on the left of [this page](https://docs.microsoft.com/dotnet/core/install/linux).

## Docker
Installing .NET Runtime is not needed. Please refer to the [Docker usage instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Docker-usage-instructions) page for more information.

  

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
  Microsoft.NETCore.App 6.0.x [C:\path\to\dotnet\shared\Microsoft.NETCore.App]
  Microsoft.WindowsDesktop.App 6.0.x [C:\path\to\dotnet\shared\Microsoft.WindowsDesktop.App]
...
```