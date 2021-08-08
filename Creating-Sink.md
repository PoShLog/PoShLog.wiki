# Creating Sink

In PoShLog we use sinks to log messages in particular places. You will learn how to create your own sink on this page. **If you want to start building - skip to [Using PoShLog.Sinks.Template section](#using-poshlogsinkstemplate)**

## Project structure

* `src` - *Source code*
    * `functions` - *All module functions separated in single ps1 files*
        * sinks
            * Add-SinkSinkName.ps1 - *Main sink function - **This is where we wrap C# code***
    * `lib` - *Libraries built from Dependencies.csproj. These are later loaded by module into appdomain.*
    * `output` - *Final module built by `PoShLog.Sinks.SinkName.Build.ps1` script*
    * `Dependencies.csproj` - *C# project file is used to hold information about C#(nuget) libraries, that our project needs and is later used to build dlls into `\lib` folder.*
    * `PoShLog.Sinks.SinkName.Build.ps1` - *Build script - prepares module for publish into `output` directory.*
    * `PoShLog.Sinks.SinkName.psd1` - *Module manifest*
    * `PoShLog.Sinks.SinkName.psm1` - *Main module file*
* `.gitignore`
* `LICENSE`
* `Readme.md`

## How it works

Let's say we want to use `Serilog.Sinks.Notepad` in powershell. 

### How it's done in C#

In C#/Visual Studio we would first add [`Serilog.Sinks.Notepad` nuget](https://www.nuget.org/packages/Serilog.Sinks.Notepad/) in our project - `Dependencies.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Serilog.Sinks.Notepad" Version="2.0.0" />
  </ItemGroup>
</Project>
```

Then we could create logger with Notepad sink and use it:
```cs
Log.Logger = new LoggerConfiguration()
			.WriteTo.Notepad()
			.CreateLogger();
Log.Information("Hi");
Log.CloseAndFlush();
```

That's it, we can build the project and Visual Studio will create the output library/application for us.

### How it's done in PowerShell

In PowerShell we need to get Serilog.Sinks.Notepad dll, including it's dependencies and load them into PS session using [Add-Type](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/add-type?view=powershell-7.1) cmdlet. 

So all we need is `Serilog.Sinks.Notepad.dll`, because it has only one dependency `Serilog` and this library is already included in main PoShLog module. In this case is fairly simple, but let's look for example at sink [Serilog.Sinks.Http](https://www.fuget.org/packages/Serilog.Sinks.Http/7.2.0), it has four direct dependencies(*Microsoft.Extensions.Configuration, Serilog.Sinks.File, Serilog.Sinks.PeriodicBatching, Serilog.Sinks.RollingFile* - [see fuget(.NETStandard 2.0)](https://www.fuget.org/packages/Serilog.Sinks.Http/7.2.0)) and it goes on and on recursively, we could not do this manually. That's why we use `Dependencies.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Serilog.Sinks.Notepad" Version="2.0.0" />
  </ItemGroup>
</Project>
```

We just add reference to sink we need, then build this project file using `dotnet` command and it will get all necessay libraries(*dlls*) automatically - This step is done in `PoShLog.Sinks.SinkName.Build.ps1`. All librareies are then prepared in `output` folder and loaded in PS session using `Add-PackageTypes "$PSScriptRoot\lib"` in main module file - `PoShLog.Sinks.SinkName.psm1`.

Then we can call Serilog.Sinks.Notepad C# methods from powershell. In this case we would like to call the `Notepad()` extension method(*see `.WriteTo.Notepad()` above*) to register notepad sink.

### Wrapping C# code

Let's take a look at method definition. We can use [ILSpy](https://github.com/icsharpcode/ILSpy/releases), [dnSpy](https://github.com/dnSpy), [dotPeek](https://www.jetbrains.com/decompiler/download/#section=web-installer) or other .net disassembler. I'll use ILSpy. When we load `Serilog.Sinks.Notepad.dll` in ILSpy(*drag and drop or File - Open*), we can expand Serilog namespace, `NotepadLoggerConfigurationExtensions` class and we can see that `Notepad(...)` method has two [overloads](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/member-overloading), see image bellow.

![](images/ilspy_notepad.png)

Here are methods we need to wrap. We just need to convert C# parameters into PowerShell parameters. **Always use pascal case for parameter names e.g. `$LevelSwitch` instead of `levelSwitch`. Always include namespace when defining type e.g. `[Serilog.Core.LoggingLevelSwitch]` instead of `[LoggingLevelSwitch]`.**

Example calling Notepad method:
```ps1
$LoggerConfig = [Serilog.NotepadLoggerConfigurationExtensions]::Notepad([Serilog.Configuration.LoggerSinkConfiguration]$LoggerConfig.WriteTo, 
				[Serilog.Formatting.ITextFormatter]$Formatter,
				[Serilog.Events.LogEventLevel]$RestrictedToMinimumLevel,
				[Serilog.Core.LoggingLevelSwitch]$LevelSwitch,
				[System.Func``1[System.Diagnostics.Process]]$NotepadProcessFinderFunc,
				[object]$SyncRoot
			)
```

Method is in `Serilog.NotepadLoggerConfigurationExtensions` namespace/class and it's static method so we call it like this `[Serilog.NotepadLoggerConfigurationExtensions]::Notepad(...)`.

When sink method has overloads - there are more than one method(*2x `Notepad(...)` in this case*) we need to create multiple [parameter sets](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_parameter_sets?view=powershell-7.1) in PowerShell, because there are no overloads in PS.

You can see fully implemented/wrapped sink in [Add-SinkNotepad.ps1)](https://github.com/PoShLog/PoShLog.Sinks.Notepad/blob/main/src/functions/sinks/Add-SinkNotepad.ps1)

## Using PoShLog.Sinks.Template

### Prerequisities

* [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* .NET - install [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download)
* InvokeBuild - run `Install-Module InvokeBuild`
* PoShLog.Tools - run `Install-Module PoShLog.Tools`

### Generating module files

* Create new folder - `New-Item SinkTest -ItemType Directory`
* `cd .\SinkTest\`
* Clone template repository - `git clone https://github.com/PoShLog/PoShLog.Sinks.Template.git`
* Generate your sink files - `.\PoShLog.Sinks.Template\Generate.ps1 -ProjectTemplateRoot .\PoShLog.Sinks.Template\`
* Script will prompt for information, fill all correctly, especialy 
    * Sink Name - **Please use following format: PoShLog.Sinks.YourSinkName** where *YourSinkName* is name of your sink. **Name should be same as in Serilog namespace**, so for example when you are wrapping [`Serilog.Sinks.ApplicationInsights`](https://nuget.org/packages/serilog.sinks.applicationinsights), your name should be *PoShLog.Sinks.ApplicationInsights*. Use pascal case name.
    * Serilog nuget name and it's version - go to your C# sink Readme.md and click on nuget badge, you will be redirected to [nuget.org](https://www.nuget.org).

![](images/appinsights_readme.png)

You can see sink nuget name and version on top:

![](images/appinsights_nuget.png)

* Script should then create new directory `PoShLog.Sinks.YourSinkName` where *YourSinkName* is name of your sink.

* Now it's time to wrap the C# code. Open `.\PoShLog.Sinks.YourSinkName\src\functions\sinks\Add-SinkYourSinkName.ps1` and add call to C# method. See **Wrapping C# code** section above.

* Finally check `.\PoShLog.Sinks.YourSinkName\src\PoShLog.Sinks.YourSinkName.psd1` and `.\PoShLog.Sinks.YourSinkName\README.md` for TODO placeholders. You can also add `LicenseUri` and `ProjectUri` in `PoShLog.Sinks.YourSinkName.psd1`.

### Build your module

* Run `Invoke-Build . .\PoShLog.Sinks.YourSinkName\src\PoShLog.Sinks.YourSinkName.Build.ps1 -ModuleVersion 1.0.0 -ReleaseNotes 'Init'`, this will create module prepared for publish in `.\PoShLog.Sinks.YourSinkName\src\output` directory

### Test your module

* Run `Import-Module .\PoShLog.Sinks.YourSinkName\src\output\PoShLog.Sinks.YourSinkName\`
* Run
```ps1
New-Logger |
    Add-SinkYourSinkName |
    Start-Logger
    
Write-InfoLog 'Test'

Close-Logger
```

* If everything is ok, you can continue to publishing your module. 

### Create module repository if you haven't already

* https://github.com/new
* TODO

### Publish module to powershellgallery.com

* Sign into powershellgallery.com and go to [powershellgallery.com](https://www.powershellgallery.com/) - [API Keys](https://www.powershellgallery.com/account/apikeys)
* Click `Create`
* Enter `Key Name`, expiration and select scopes `Push` - `Push new packages and package versions`
* Click `Create`
* Store your API key safely!
* Run `Publish-Module -Path .\PoShLog.Sinks.YourSinkName\src\output\PoShLog.Sinks.YourSinkName -NuGetApiKey 'Your API Key from previous step'`