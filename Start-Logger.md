# Start-Logger ![](https://img.shields.io/badge/PoShLog-v1.0.0%2B-blue)

Creates new instance of logger, that writes to configured sinks.

```ps1
Start-Logger
    -LoggerConfig <LoggerConfiguration>
    [<CommonParameters>]
```

```ps1
Start-Logger
    [-MinimumLevel <LogEventLevel>]
    [-Console]
    [-PowerShell]
    [-FilePath <string>]
    [-FileRollingInterval <RollingInterval>]
    [-SetAsDefault]
    [-PassThru]
    [<CommonParameters>]
```

## Description

Starts logging. This cmdlet is crucial for leveraging all functionalities of Serilog logger. Without this cmdlet, `Write-*Log` cmdlets won't provide any output.

## Examples

##### Example 1: Setup logger that logs into `'C:\Logs\test.log'` and console host - short version

```ps1
Start-Logger -FilePath 'C:\Logs\test.log' -Console
```

##### Example 2: Setup logger that logs into `'C:\Logs\test.log'` and console host using fluent API

```ps1
New-Logger |
    Add-SinkFile -Path 'C:\Logs\test.log' |
    Add-SinkConsole |
    Start-Logger
```

##### Example 3: Setup logger that logs into `'C:\Logs\test.log'` and console host with more options specified

```ps1

New-Logger |
    Add-SinkFile -Path 'C:\Logs\test-.txt' -RollingInterval Hour -OutputTemplate '{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception} {Properties:j}{NewLine}' |
    Add-SinkConsole -OutputTemplate "[{EnvironmentUserName}{MachineName} {Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}" -RestrictedToMinimumLevel Verbose |
    Start-Logger
```

##### Example 4: Setup logger that logs into PowerShell only - short version

Note that if you don't specify any sink (`-Console`, `-PowerShell` or `-FilePath 'C:\Log\...'`), powershell sink is created by default.

```ps1
Start-Logger
```

## Parameters

##### `-LoggerConfig`

Instance of LoggerConfiguration that is already setup.

|||
|-|-|
| Type: | LoggerConfiguration |
| Position: | Named |
| Default value: | None |
| Accept pipeline input: | True (ByValue) |
| Accept wildcard characters: | False |

##### `-MinimumLevel`

Sets current minimum level, below which no events should be generated.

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
| Default value: | Information |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-Console`

Setups console sink. All event messages will be written to console host. This is shortcut for `Add-SinkConsole`.

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-PowerShell`

Setups PowerShell sink. All event messages will be written to PowerShell streams. This is shortcut for `Add-SinkPowerShell`.

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-FilePath`

Setups File sink at given path. All messages will be written to given file path. This is shortcut for `Add-SinkFile`.

|||
|-|-|
| Type: | String |
| Position: | Named |
| Default value: |  |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-FileRollingInterval`

The interval at which logging will roll over to a new file. Let's say you set `-FilePath 'C:\Logs\test-.log'` and `-FileRollingInterval Day`, then logger will create file `C:\Logs\test-20200321.log` assuming today date is 21.03.2020. Next day, logger will create file `C:\Logs\test-20200322.log` and so on until file count in directory hits 31(If you want to alter this setting use `Add-SinkFile` cmdlet with `-RetainedFileCountLimit` parameter).

Following values are allowed:

* Infinite
* Year
* Month
* Day
* Hour
* Minute

|||
|-|-|
| Type: | RollingInterval |
| Position: | Named |
| Default value: | Infinite |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-PassThru`

Sets to output created instance of Serilog.Logger into pipeline. This parameter is useful when you want to create more loggers.

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-SetAsDefault`

Assigns created and outputted logger into static static property [Serilog.Log]::Logger that can be then used globally. Works only together with `-PassThru` parameter.

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |
