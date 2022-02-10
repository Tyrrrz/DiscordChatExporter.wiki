**.NET v6.0 Runtime** is required by **DiscordChatExporter v2.31 and newer**.  
If you are using GUI flavor of DiscordChatExporter, the runtime will be installed automatically (since v2.27.1).  
If you are using the CLI from Docker, installing the runtime on the host machine is not needed.

* Install
  * [Windows and macOS](#windows-and-macos)
  * [Linux](#linux)
  * [Docker](#docker)
* [Verify installation](#Verify-installation-optional)

## Windows and macOS

**Download from the direct links:**
  * [.NET v6.0 Runtime for **Windows x64**](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-desktop-6.0.0-windows-x64-installer)
  * [.NET v6.0 Runtime for **Windows x86**](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-desktop-6.0.0-windows-x86-installer)
  * [.NET v6.0 Runtime for **Macs with Apple silicon**](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-6.0.0-macos-arm64-installer)
  * [.NET v6.0 Runtime for **Macs with an Intel processor**](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-6.0.0-macos-x64-installer)


> 💡 [How can I tell if my computer is running a 32-bit (x86) or a 64-bit (x64) version of Windows?](https://support.microsoft.com/help/15056/windows-32-64-bit-faq)  
💡 [Is my Mac using an Intel processor or Apple silicon?](https://support.apple.com/en-us/HT211814)

**Otherwise:**  
[Check out the latest version in this page](https://dotnet.microsoft.com/download/dotnet/6.0).  
Look for the download link in the '**.NET Runtime**' section, under **Installers**:  

[![](https://i.imgur.com/t3PB3NC.png)](https://dotnet.microsoft.com/download/dotnet/6.0)

## Linux

**You only need to install .NET Core <u>Runtime</u> v6.0**

Check out the instructions for your distro:
* [Ubuntu](https://docs.microsoft.com/dotnet/core/install/linux-ubuntu#supported-distributions)
* [Debian](https://docs.microsoft.com/dotnet/core/install/linux-debian#supported-distributions)
* [Fedora](https://docs.microsoft.com/dotnet/core/install/linux-fedora#supported-distributions)

For other distros, please check the _'Install on Linux'_ menu on the left of [this page](https://docs.microsoft.com/dotnet/core/install/linux).

## Docker
Installing .NET Runtime is not needed. Please refer to the [Docker usage instructions](https://github.com/Tyrrrz/DiscordChatExporter/wiki/Docker-usage-instructions) page for more information.

  

## Verify installation (optional)

You can check which version of **.NET Core** is installed by following these instructions:
#### Step 1
**Windows:** Open Command Prompt (aka `cmd`)  
**macOS and Linux:** Open `Terminal`
#### Step 2
Run: `dotnet --info`  
If **.NET Core Runtime** is correctly installed, the command will output the following:

```
...

.NET runtimes installed:
  Microsoft.NETCore.App 6.0.x [C:\path\to\dotnet\shared\Microsoft.NETCore.App]
  Microsoft.WindowsDesktop.App 6.0.x [C:\path\to\dotnet\shared\Microsoft.WindowsDesktop.App]
...
```