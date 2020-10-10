# Add-SinkConsole ![](https://img.shields.io/badge/PoShLog-v1.0.0%2B-blue)

Writes log events to console host

```ps1
Add-SinkConsole
    [-LoggerConfig] <LoggerConfiguration>
    [[-RestrictedToMinimumLevel] <LogEventLevel>]
    [[-OutputTemplate] <string>]
    [[-FormatProvider] <IFormatProvider>]
    [[-LevelSwitch] <LoggingLevelSwitch>]
    [[-StandardErrorFromLevel] <LogEventLevel>]
    [[-Theme] <ConsoleTheme>]
    [<CommonParameters>]
```

## Description

Use this cmdlet if you want your log event messages appear in console host. **Keep in mind that Console sink writes to `Success` *(1 or stdout)* and `Error` *(2 or stderr)* streams only and `Error` stream is used only when `-StandardErrorFromLevel` parameter is present.** If you want to write log message into powershell streams use [`Add-SinkPowerShell`](Add-SinkPowerShell) instead.

## Examples

##### Example 1: Minimum setup needed to log into console

```ps1
New-Logger |
    Add-SinkConsole |
    Start-Logger
```

##### Example 2: Restricting log levels

In this example we set minimum log level to `Debug`, but then we restrict minimum level for console sink, with `-RestrictedToMinimumLevel` to `Information`. This means that messages from `Debug` to `Fatal` log level will be logged into File sink, but only levels from `Information` to `Fatal` will appear in console.

```ps1
New-Logger |
    Set-MinimumLevel -Value Debug |
    Add-SinkFile -Path 'log.txt' |
    Add-SinkConsole -RestrictedToMinimumLevel Information |
    Start-Logger
```

##### Example 3: Formatting console output

Here we alter parameter `-OutputTemplate` to add formatting property `{Properties:j}` to add all event property values that don't appear elsewhere in the output.

```ps1
New-Logger |
    Add-SinkConsole -OutputTemplate '[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{Properties:j}{NewLine}{Exception}' |
    Start-Logger
```

![console sink format](https://raw.githubusercontent.com/PoShLog/PoShLog/master/images/poshlog_example_addsinkconsole_format.png)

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

##### `-FormatProvider`

Supplies culture-specific formatting information, or null.

|||
|-|-|
| Type: | System.IFormatProvider |
| Position: | Named |
| Default value: | $null |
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

##### `-StandardErrorFromLevel`

Specifies the level at which events will be written to standard error.

|||
|-|-|
| Type: | Nullable[Serilog.Events.LogEventLevel] |
| Position: | Named |
| Default value: | $null |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-Theme`

The theme to apply to the styled output. If not specified uses [Serilog.Sinks.SystemConsole.Themes.SystemConsoleTheme.Literate](https://github.com/serilog/serilog-sinks-console/blob/dev/src/Serilog.Sinks.Console/Sinks/SystemConsole/Themes/SystemConsoleThemes.cs).

|||
|-|-|
| Type: | [Serilog.Sinks.SystemConsole.Themes.ConsoleTheme](https://github.com/serilog/serilog-sinks-console/tree/dev/src/Serilog.Sinks.Console/Sinks/SystemConsole/Themes) |
| Position: | Named |
| Default value: | None |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |
