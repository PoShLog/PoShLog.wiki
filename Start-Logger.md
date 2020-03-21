# Start-Logger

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
    [-FilePath <string>]
    [-FileRollingInterval <RollingInterval>]
    [<CommonParameters>]
```

## Description

Starts logging. This cmdlet is crucial for leveraging all functinalities of Serilog logger. Without this cmdlet, `Write-*Log` cmdlets will still work but with basic functionality and they will only log messages  into conosle host.

## Examples

##### Example 1: Setup logger that logs into `'C:\Logs\test.log'` and console host - short verion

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

##### Example 4: Setup logger that logs into console host only - short verion

Note that if you don't specify any sink (`-Console` or `-FilePath 'C:\Log\...'`), console sink is cretated by default.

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

Setups console sink. All event messages will be writen to console host.

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-FilePath`

Setups File sink at given path. All messages will be written to given file path.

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
