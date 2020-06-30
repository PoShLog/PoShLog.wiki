# Add-SinkPowerShell ![](https://img.shields.io/badge/PoShLog-v1.0.0%2B-blue)

Writes log events to powershell console host

```ps1
Add-SinkPowerShell
    [-LoggerConfig] <LoggerConfiguration>
    [[-RestrictedToMinimumLevel] <LogEventLevel>]
    [[-OutputTemplate] <string>]
    [[-LevelSwitch] <LoggingLevelSwitch>]
    [<CommonParameters>
```

## Description

This cmdlet sinks log event messages into powershell console host. It allows you to to write log messages into powershell [streams](https://devblogs.microsoft.com/scripting/understanding-streams-redirection-and-write-host-in-powershell/). You can then [redirect](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_redirection?view=powershell-7) those messages or you can suppress them using [preference variables](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_preference_variables?view=powershell-7). Keep in mind that your preference variables "override" chosen minimum log level that is set using [`Set-MinimumLevel`](Set-MinimumLevel) cmdlet. You can propagate minimum log level into preference variables using [`To-Preference`](Set-MinimumLevel#-topreference) parameter.
This sink was suggested by [gitbute](https://github.com/gitbute) in this [issue](https://github.com/PoShLog/PoShLog/issues/5]).

## Examples

##### Example 1: Minimum setup needed to log into powershell console

```ps1
New-Logger |
    Add-SinkPowerShell |
    Start-Logger
```

##### Example 2: Restricting log levels

In this example we set minimum log level to `Debug`, but then we restrict minimum level for console sink, with `-RestrictedToMinimumLevel` to `Information`. This means that messages from `Debug` to `Fatal` log level will be logged into File sink, but only levels from `Information` to `Fatal` will appear in console.

```ps1
New-Logger |
    Set-MinimumLevel -Value Debug |
    Add-SinkFile -Path 'log.txt' |
    Add-SinkPowerShell -RestrictedToMinimumLevel Information |
    Start-Logger
```

##### Example 3: Formatting powershell output

Here we alter parameter `-OutputTemplate` to add formatting property `{Properties:j}` to add all event property values that don't appear elsewhere in the output.

```ps1
New-Logger |
    Add-SinkPowerShell -OutputTemplate '[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{Properties:j}{NewLine}{Exception}' |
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

##### `-RestrictedToMinimumLevel`

The minimum level for events passed through the sink. Ignored when LevelSwitch is specified. You can use `-RestrictedToMinimumLevel` to see only higher log level messages in console.

Following values are allowed:

* Verbose
* Debug
* Information
* Warning
* Error
* Fatal

|||
|-|-|
| Type: | LogEventLevel |
| Position: | Named |
| Default value: | Verbose |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-OutputTemplate`

A message template describing the format used to write to the sink.

|||
|-|-|
| Type: | String |
| Position: | Named |
| Default value: | `'[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}'` |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-LevelSwitch`

A switch allowing the pass-through minimum level to be changed at runtime.

|||
|-|-|
| Type: | Serilog.Core.LoggingLevelSwitch |
| Position: | Named |
| Default value: | $null |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |
