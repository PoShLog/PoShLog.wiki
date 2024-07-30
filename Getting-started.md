These instructions will get you a copy of PoShLog up and running.

## Prerequisites

### PowerShell

#### Windows

Windows 10 ships with [PowerShell](https://docs.microsoft.com/cs-cz/powershell/scripting/install/installing-windows-powershell) version 5.1. To open it, press <kbd>![Windows Key](http://i.stack.imgur.com/Rfuw7.png)</kbd>+<kbd>R</kbd>, type `powershell` and hit <kbd>Enter</kbd>. If you are fine with this version, you can skip to [installation](#Installation) step.

I recommend using latest version, [PowerShell 7](https://devblogs.microsoft.com/powershell/announcing-powershell-7-0/). I assume you have [.NET Core SDK](https://dotnet.microsoft.com/download) installed, if not, follow [this link](https://dotnet.microsoft.com/download), click `Download .NET Core SDK` and when it's downloaded, install it. It features lots of [useful commands](https://docs.microsoft.com/da-dk/dotnet/core/tools/), especially if you are .NET developer. If you have .NET Core SDK installed, you can run(either from `cmd` or `powershell`):

```ps1
dotnet tool install --global powershell
pwsh
```
This will install latest powershell and [start new session](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pwsh?view=powershell-7).

Alternatively you can follow official microsoft [instructions](https://docs.microsoft.com/cs-cz/powershell/scripting/install/installing-powershell-core-on-windows?view=powershell-7).

#### Linux

Follow [these instructions](https://docs.microsoft.com/en-us/powershell/scripting/install/installing-powershell-core-on-linux?view=powershell-7) to install PowerShell on linux.

#### macOS

Follow [these instructions](https://docs.microsoft.com/cs-cz/powershell/scripting/install/installing-powershell-core-on-macos?view=powershell-7) to install PowerShell on macOS.

## Installation [![PowerShell Gallery](https://img.shields.io/powershellgallery/p/poshlog?color=blue)](https://www.powershellgallery.com/packages/PoShLog/)

### Stable [![psgallery](https://img.shields.io/powershellgallery/v/poshlog.svg)](https://www.powershellgallery.com/packages/PoShLog/)

To install PoShLog, run following snippet from PowerShell:

```ps1
Install-Module -Name PoShLog
```

Congratulations, you have successfully installed PoShLog logging module :rocket:

### Preview [![psgallery](https://img.shields.io/powershellgallery/v/poshlog.svg?include_prereleases)](https://www.powershellgallery.com/packages/PoShLog/)

In case you would like to install **non stable** preview version, run following(*Requires [PowerShellGet](https://www.powershellgallery.com/packages/PowerShellGet) 2.0+. If you are having trouble updating PowerShellGet, check [this post](https://www.locktar.nl/programming/powershell/upgrading-powershellget-to-the-latest-version/).*):

```ps1
Install-Module -Name PoShLog -AllowPrerelease
```

[[Continue to Usage|Usage]]
