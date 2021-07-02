# Sinks

Sinks are basically locations where we want to log our event messages. So for example, we have file sink, that logs into file, console sink that outputs into console host and so on. Here are [[supported sinks|Sinks]].

You can see all Serilog(C# library, PoShLog is built upon) sinks [here](https://github.com/serilog/serilog/wiki/Provided-Sinks), but keep in mind, that at this moment PoShLog supports just few of them. If you would like to implement sink into PoShLog, please raise an [issue](https://github.com/PoShLog/PoShLog/issues).

## Core sinks

* [**Add-SinkConsole**](Add-SinkConsole)
* [**Add-SinkFile**](Add-SinkFile)
* [**Add-SinkPowerShell**](Add-SinkPowerShell)

## Extensions

**`These sinks must be installed separately! See each cmdlet documentation for more information.`**

* [**Add-SinkMSSqlServer**](Add-SinkMSSqlServer)
* [**Add-SinkNotepad**](Add-SinkNotepad)
* [**Add-SinkSeq**](Add-SinkSeq)
* [**Add-SinkExceptionless**](Add-SinkExceptionless)
* [**Add-SinkEventLog**](Add-SinkEventLog)
* [**Add-SinkElasticsearch**](https://github.com/mamidenn/PoShLog.Sinks.Elasticsearch)
* [**Add-SinkSeq**](https://github.com/PoShLog/PoShLog.Sinks.Seq)
* [**Add-SinkMSSqlServer**](https://github.com/PoShLog/PoShLog.Sinks.MSSqlServer)
* [**Add-SinkSyslog**](Add-SinkSyslog)
