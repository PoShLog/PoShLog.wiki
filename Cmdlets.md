*Note: All cmdlets marked as* **`EXTENSION`** *must be installed separately! See each cmdlet documentation for more information.*

## Core cmdlets

* **[[New-Logger|New-Logger]]** - Creates new logger configuraton
* **[[Start-Logger|Start-Logger]]** - Creates new instance of logger, that writes to configured sinks
* **[[Close-Logger|Close-Logger]]** - Resets Logger to the default and disposes the original if possible

## LevelSwitch cmdlets

* **New-LevelSwitch** - Creates instance of LoggingLevelSwitch at at the initial minimum level
* **Set-LevelSwitch** - Sets minimum level of given level switch.
* **Set-MinimumLevel** - Sets current minimum level of logger configuration

## Sink cmdlets

* **Add-SinkConsole** - Writes log events to console host
* **Add-SinkFile** - Write log events to the specified file
* **Add-SinkExceptionless** - Write log events into [exceptionless.com](https://exceptionless.com/) **`EXTENSION`**

## Enrichment cmdlets

* **Add-EnrichWithEnvironment** - 
* **Add-EnrichWithExceptionDetails** - 
* **Add-EnrichWithProcessId** - 
* **Add-EnrichWithProcessName** - 

## Write cmdlets

* **Write-VerboseLog** - Write a log event with the Verbose level.
* **Write-DebugLog** - Write a log event with the Debug level.
* **Write-InfoLog** - Write a log event with the Information level.
* **Write-WarningLog** - Write a log event with the Warning level.
* **Write-ErrorLog** - Write a log event with the Error level.
* **Write-FatalLog** - Write a log event with the Fatal level.
