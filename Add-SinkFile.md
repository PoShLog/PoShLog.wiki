# Add-SinkConsole ![](https://img.shields.io/badge/PoShLog-v1.0.0%2B-blue)

Writes log events into file

```ps1
Add-SinkFile
    -LoggerConfig <LoggerConfiguration>
    -Path <string>
    [-RestrictedToMinimumLevel <LogEventLevel>]
    [-OutputTemplate <string>]
    [-FormatProvider <IFormatProvider>]
    [-FileSizeLimitBytes <long>]
    [-LevelSwitch <LoggingLevelSwitch>]
    [-Buffered]
    [-Shared]
    [-FlushToDiskInterval <timespan>]
    [-RollingInterval <RollingInterval>]
    [-RollOnFileSizeLimit]
    [-RetainedFileCountLimit <int>]
    [-Encoding <Encoding>]
    [-Hooks <FileLifecycleHooks>]
    [<CommonParameters>
```

```ps1
Add-SinkFile
    -LoggerConfig <LoggerConfiguration>
    -Path <string>
    -Formatter <ITextFormatter>
    [-RestrictedToMinimumLevel <LogEventLevel>]
    [-OutputTemplate <string>]
    [-FileSizeLimitBytes <long>]
    [-LevelSwitch <LoggingLevelSwitch>]
    [-Buffered]
    [-Shared]
    [-FlushToDiskInterval <timespan>]
    [-RollingInterval <RollingInterval>]
    [-RollOnFileSizeLimit]
    [-RetainedFileCountLimit <int>]
    [-Encoding <Encoding>]
    [-Hooks <FileLifecycleHooks>]
    [<CommonParameters>
```

## Description

Allows you to log event messages into file.

## Examples

##### Example 1: Minimum setup needed to log into file

In this example all log messages will be written into `C:\Logs\log.txt`.

```ps1
New-Logger |
    Add-SinkFile -Path 'C:\Logs\log.txt' |
    Start-Logger
```

##### Example 2: Logging in new file every day

In this example PoShLog will create new log file every day and write all messages into it. The file name format depends on `-RollingInterval`. In this case we set `Day` interval, so filename will look for example like this: `C:\Logs\log-20200329.txt`.

```ps1
New-Logger |
    Add-SinkFile -Path 'C:\Logs\log-.txt' -RollingInterval Day |
    Start-Logger
```

##### Example 3: Formatting file output

```ps1
New-Logger |
    Add-SinkFile -Path 'C:\Logs\log-.txt' -RollingInterval Hour -OutputTemplate '{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception} {Properties:j}{NewLine}' |
    Start-Logger
```

Example output:

```txt
2020-03-29 15:24:33.156 +02:00 [FTL] Error reading file!
System.Management.Automation.ItemNotFoundException: Cannot find path 'C:\somefile' because it does not exist.
   at System.Management.Automation.LocationGlobber.ExpandMshGlobPath(String path, Boolean allowNonexistingPaths, PSDriveInfo drive, ContainerCmdletProvider provider, CmdletProviderContext context)
   at System.Management.Automation.LocationGlobber.ResolveDriveQualifiedPath(String path, CmdletProviderContext context, Boolean allowNonexistingPaths, CmdletProvider& providerInstance)
   at System.Management.Automation.LocationGlobber.GetGlobbedMonadPathsFromMonadPath(String path, Boolean allowNonexistingPaths, CmdletProviderContext context, CmdletProvider& providerInstance)
   at Microsoft.PowerShell.Commands.ContentCommandBase.ResolvePaths(String[] pathsToResolve, Boolean allowNonexistingPaths, Boolean allowEmptyResult, CmdletProviderContext currentCommandContext)
 {}
```

##### Example 4: Json Formatting

```ps1
New-Logger |
    Set-MinimumLevel -Value Verbose -ToPreference |
    Add-SinkFile -Path 'C:\test.log' -Formatter (Get-JsonFormatter) |
    Add-SinkPowerShell  |
    Start-Logger
```

Example otput:

```json
{"Timestamp":"2020-06-26T21:14:14.5715884+02:00","Level":"Fatal","MessageTemplate":"Test fatal message"}
```

## Parameters

##### `-LoggerConfig`

Instance of LoggerConfiguration.

|||
|-|-|
| Type: | LoggerConfiguration |
| Position: | Named |
| Default value: | None |
| Accept pipeline input: | True (ByValue) |
| Accept wildcard characters: | False |

##### `-Path`

Path to the file.

|||
|-|-|
| Type: | string |
| Position: | Named |
| Default value: | None |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-Formatter`

A formatter, such as JsonFormatter(See [`Get-JsonFormatter`](Get-JsonFormatter)), to convert the log events into text for the file. If control of regular text formatting is required, use Default parameter set.

|||
|-|-|
| Type: | Serilog.Formatting.ITextFormatter |
| Position: | Named |
| Default value: | $null |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-RestrictedToMinimumLevel`

The minimum level for events passed through the sink. Ignored when LevelSwitch is specified. You can use `-RestrictedToMinimumLevel` to see only higher log level messages in file.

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
| Default value: | `'{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception}` |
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

##### `-FileSizeLimitBytes`

The approximate maximum size, in bytes, to which a log file will be allowed to grow. For unrestricted growth, pass null. The default is 1 GB. To avoid writing partial events, the last event within the limit will be written in full even if it exceeds the limit.

|||
|-|-|
| Type: | Nullable[long] |
| Position: | Named |
| Default value: | 1073741824 |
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

##### `-Buffered`

Indicates if flushing to the output file can be buffered or not. The default is false.

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-Shared`

Allow the log file to be shared by multiple processes. The default is false.

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-FlushToDiskInterval`

If provided, a full disk flush will be performed periodically at the specified interval.

|||
|-|-|
| Type: | Nullable[timespan] |
| Position: | Named |
| Default value: | $null |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-RollingInterval`

The interval at which logging will roll over to a new file.

Following values are allowed:

* Infinite
* Year
* Month
* Day
* Hour
* Minute

|||
|-|-|
| Type: | Serilog.RollingInterval |
| Position: | Named |
| Default value: | Infinite |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-RollOnFileSizeLimit`

If true, a new file will be created when the file size limit is reached. Filenames will have a number appended in the format _NNN, with the first filename given no number.

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-RetainedFileCountLimit`

The maximum number of log files that will be retained, including the current log file. For unlimited retention, pass null. The default is 31.

|||
|-|-|
| Type: | Nullable[int] |
| Position: | Named |
| Default value: | 31 |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-Encoding`

Character encoding used to write the text file. The default is UTF-8 without BOM.

|||
|-|-|
| Type: | System.Text.Encoding |
| Position: | Named |
| Default value: | $null |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-Hooks`

Optionally enables hooking into log file lifecycle events.

|||
|-|-|
| Type: | Serilog.Sinks.File.FileLifecycleHooks |
| Position: | Named |
| Default value: | $null |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |
