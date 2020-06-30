### Dependencies

This cmdlet requires extension module [PoShLog.Enrichers](https://github.com/PoShLog/PoShLog.Enrichers) to be installed.

```ps1
Install-Module PoShLog.Enrichers
```

# Add-EnrichWithEnvironment [![Dependency](https://img.shields.io/badge/PoShLog.Enrichers-v1.0.0%2B-orange)](https://github.com/PoShLog/PoShLog.Enrichers)

Enriches events with information from the process environment

```ps1
Add-EnrichWithEnvironment
    [-LoggerConfig] <LoggerConfiguration>
    [-UserName]
    [-MachineName]
    [<CommonParameters>]
```

## Description

This cmdlet will automatically add current `UserName` and/or `MachineName` into log event properties. You can view this property by adding it to sink's `-OutputTemplate` or by adding `{Properties:j}` to sink's `-OutputTemplate`. You can also view all properties in many cloud sinks(Seq, Exceptionless, ...).

## Examples

##### Example 1: Show user name in console

Notice `{UserName}` property added to `OutputTemplate`. Also note that if you don't specify any parameter when calling `Add-EnrichWithEnvironment`, UserName is added by default.

```ps1
New-Logger |
    Add-EnrichWithEnvironment |
    Add-SinkConsole -OutputTemplate '[{Timestamp:HH:mm:ss} {UserName} {Level:u3}] {Message:lj}{NewLine}{Exception}{ErrorRecord}' |
    Start-Logger
```

##### Example 2: Show machine name in console

Notice `{MachineName}` property added to `OutputTemplate`.

```ps1
New-Logger |
    Add-EnrichWithEnvironment -MachineName |
    Add-SinkConsole -OutputTemplate '[{Timestamp:HH:mm:ss} {MachineName} {Level:u3}] {Message:lj}{NewLine}{Exception}{ErrorRecord}' |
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

##### `-UserName`

Adds UserName property to log event messages

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-MachineName`

Adds MachineName property to log event messages

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |
