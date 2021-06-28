PoShLog is extensible just like Serilog. In order to add more cmdlets, you can install following modules:

* [**PoShLog.Enrichers**](https://github.com/PoShLog/PoShLog.Enrichers) - Contains lot of helpful enricher methods, useful when enriching log messages with more properties.
* [**PoShLog.Sinks.Exceptionless**](https://github.com/PoShLog/PoShLog.Sinks.Exceptionless) - Contains sink that publishes log messages to [Exceptionless.com](https://exceptionless.com/).
* [**PoShLog.Sinks.EventLog**](https://github.com/PoShLog/PoShLog.Sinks.EventLog) - Contains sink that publishes log messages to Windows Event Log
* [**PoShLog.Sinks.Syslog**](https://github.com/gitbute/PoShLog.Sinks.Syslog) - Contains a sink that publishes log messages to syslog servers
* [**PoShLog.Sinks.Elasticsearch**](https://github.com/mamidenn/PoShLog.Sinks.Elasticsearch) -  Contains a sink that publishes log messages to Elasticsearch