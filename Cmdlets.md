*Note: All cmdlets marked as* **`EXTENSION`** *must be installed separately! See each cmdlet documentation for more information.*

## Core cmdlets

* **[[New-Logger|New-Logger]]** - Creates new logger configuraton
* **[[Start-Logger|Start-Logger]]** - Creates new instance of logger, that writes to configured sinks
* **[[Close-Logger|Close-Logger]]** - Resets Logger to the default and disposes the original if possible

## LevelSwitch cmdlets

* **[[New-LevelSwitch|New-LevelSwitch]]** - Creates instance of LoggingLevelSwitch at at the initial minimum level
* **[[Set-LevelSwitch|Set-LevelSwitch]]** - Sets minimum level of given level switch.
* **[[Set-MinimumLevel|Set-MinimumLevel]]** - Sets current minimum level of logger configuration

## Sink cmdlets

* **[[Add-SinkConsole|Add-SinkConsole]]** - Writes log events to console host
* **[[Add-SinkPowerShell|Add-SinkPowerShell]]** - Writes log events into PowerShell streams
* **[[Add-SinkFile|Add-SinkFile]]** - Write log events to the specified file
* **[Add-SinkDataDog](https://github.com/cdhunt/PoShLog.Sinks.Datadog)** - Write log events into DataDog server **`EXTENSION`**
* **[Add-SinkElasticsearch](https://github.com/mamidenn/PoShLog.Sinks.Elasticsearch)** - Write log events into ElasticSearch server **`EXTENSION`**
* **[[Add-SinkExceptionless|Add-SinkExceptionless]]** - Write log events into [exceptionless.com](https://exceptionless.com/) **`EXTENSION`**
* **[[Add-SinkEventLog|Add-SinkEventLog]]** - Writes log events into Windows Event Log **`EXTENSION`**
* **[[Add-SinkElasticsearch|]]** - Writes log messages to Elasticsearch [**`EXTENSION`**](https://github.com/mamidenn/PoShLog.Sinks.Elasticsearch)
* **[[Add-SinkSeq|Add-SinkSeq]]** - Writes log messages to Seq [**`EXTENSION`**](https://github.com/PoShLog/PoShLog.Sinks.Seq)
* **[[Add-SinkMSSqlServer|Add-SinkMSSqlServer]]** - Writes log messages into MSSQL server databse [**`EXTENSION`**](https://github.com/PoShLog/PoShLog.Sinks.MSSqlServer)
* **[[Add-SinkElmahIo|Add-SinkElmahIo]]** - Write log events into [elmah.io](https://elmah.io/) **`EXTENSION`**

## Enrichment cmdlets

* **[[Add-EnrichWithErrorRecord|Add-EnrichWithErrorRecord]]** - Enriches log events with ErrorRecord property if available
* **[[Add-EnrichWithProperty|Add-EnrichWithProperty]]** - Enriches log events with custom property
* **[[Add-EnrichWithEnvironment|Add-EnrichWithEnvironment]]** - Enriches events with information from the process environment **`EXTENSION`**
* **[[Add-EnrichWithExceptionDetails|Add-EnrichWithExceptionDetails]]** - Adds additional structured properties from exceptions into log events **`EXTENSION`**
* **[[Add-EnrichWithProcessId|Add-EnrichWithProcessId]]** - Enriches log events with current process id **`EXTENSION`**
* **[[Add-EnrichWithProcessName|Add-EnrichWithProcessName]]** - Enriches log events with current process name **`EXTENSION`**

## Write cmdlets

* **[[Write-VerboseLog|Write-VerboseLog]]** - Write a log event with the Verbose level.
* **[[Write-DebugLog|Write-DebugLog]]** - Write a log event with the Debug level.
* **[[Write-InformationLog|Write-InfoLog]]** - Write a log event with the Information level.
* **[[Write-WarningLog|Write-WarningLog]]** - Write a log event with the Warning level.
* **[[Write-ErrorLog|Write-ErrorLog]]** - Write a log event with the Error level.
* **[[Write-FatalLog|Write-FatalLog]]** - Write a log event with the Fatal level.

## Formatters

* **[[Get-JsonFormatter|Get-JsonFormatter]]** - Returns new instance of `Serilog.Formatting.Json.JsonFormatter`