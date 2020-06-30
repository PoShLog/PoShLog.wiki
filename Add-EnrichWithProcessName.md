### Dependencies

This cmdlet requires extension module [PoShLog.Enrichers](https://github.com/PoShLog/PoShLog.Enrichers) to be installed.

```ps1
Install-Module PoShLog.Enrichers
```

# Add-EnrichWithProcessName [![Dependency](https://img.shields.io/badge/PoShLog.Enrichers-v1.0.0%2B-orange)](https://github.com/PoShLog/PoShLog.Enrichers)

Enriches log events with current process name

```ps1
Add-EnrichWithProcessName
    [-LoggerConfig] <LoggerConfiguration>
    [<CommonParameters>]
```

## Description

This cmdlet will automatically add current process name(`ProcessName`) into log event properties. You can view this property by adding it to sink's `-OutputTemplate` or by adding `{Properties:j}` to sink's `-OutputTemplate`. You can also view all properties in many cloud sinks(Seq, Exceptionless, ...).

## Examples

##### Example 1: Show process name in console

Notice `{ProcessName}` property added to `OutputTemplate`.

```ps1
New-Logger |
    Add-EnrichWithProcessName |
    Add-SinkConsole -OutputTemplate '[{Timestamp:HH:mm:ss} {ProcessName} {Level:u3}] {Message:lj}{NewLine}{Exception}{ErrorRecord}' |
    Start-Logger
```

## Parameters

##### `-LoggerConfig`

Instance of LoggerConfiguration

|||
|-|-|
| Type: | LoggerConfiguration |
| Position: | Named |
| Default value: | None |
| Accept pipeline input: | True (ByValue) |
| Accept wildcard characters: | False |
