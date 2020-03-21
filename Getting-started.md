These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

## Prerequisites

PowerShell, no surprise 😄. 

Windows 10 ships with [PowerShell](https://docs.microsoft.com/cs-cz/powershell/scripting/install/installing-windows-powershell) version 5.1. To open it press <kbd>![Windows Key](http://i.stack.imgur.com/Rfuw7.png)</kbd>+<kbd>R</kbd>, type `powershell` and hit <kbd>Enter</kbd>. If you are fine with this version you can skip to [Installation](#Installation) step.

I recommend using latest version, [PowerShell 7](https://devblogs.microsoft.com/powershell/announcing-powershell-7-0/). I assume you have [.NET Core SDK](https://dotnet.microsoft.com/download) installed. It features lots of [usefull commands](https://docs.microsoft.com/da-dk/dotnet/core/tools/), especialy if you are .NET dev. If you have .NET Core SDK installed, you can run(either from `cmd.exe` or `powershell` see above):

```ps1
dotnet tool install --global powershell
pwsh
```
This will install latest powershell and [run it](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pwsh?view=powershell-7)

## Installation

To install PoShLog, run following snippet from powershel:

```ps1
Install-Module -Name PoShLog
```

Congratulations, you have successfully installed PoShLog logging module.

You can continue to [Usage TODO]() page.
