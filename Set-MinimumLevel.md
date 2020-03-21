# Set-MinimumLevel

Sets current minimum level of logger configuration

```ps1
Set-MinimumLevel
    -LoggerConfig <LoggerConfiguration>
    -Value <LogEventLevel>
    [<CommonParameters>]
```

```ps1
Set-MinimumLevel
    -LoggerConfig <LoggerConfiguration>
    -ControlledBy <LoggingLevelSwitch>
    [<CommonParameters>]
```

## Description

Sets current minimum level of logger configuration, below which no events should be generated.

## Examples

**Example 1: Set logger minimum log level to `Verbose`**

```ps1
New-Logger |
    Set-MinimumLevel -Value Information |
    Add-SinkConsole
    Start-Logger
```

Now let't see what happens when we try to log event messages:

```ps1
Write-VerboseLog 'Verbose message that is not logged because logger minimum level'
Write-Debug 'Debug message that is not logged because logger minimum level'
Write-InfoLog 'Information message that gets logged'
```

Outputs:

```txt
[17:08:16 INF] Information message that gets logged
```

You can see that `Verbose` and `Debug` messages are not gnerated.

**Example 2: Set logger minimum log level controled by level switch**

Let's assume we created level switch at minimum level `Verbose` using [`New-LevelSwitch`](https://github.com/TomasBouda/PoShLog/wiki/New-LevelSwitch) cmdlet:

```ps1
$levelSwitch = New-LevelSwitch -MinimumLevel Verbose
```

we can now use `$levelSwitch` variable in logger setup(see [New-Logger](https://github.com/TomasBouda/PoShLog/wiki/New-Logger) ):

```ps1
New-Logger |
    Set-MinimumLevel -ControlledBy $levelSwitch |
    Add-SinkFile -Path 'C:\Logs\test.log'
    Add-SinkConsole
    Start-Logger
```

Using this `$levelSwitch` variable we can then change current minimum logging level anywhere in following code. See also [New-LevelSwitch](https://github.com/TomasBouda/PoShLog/wiki/New-LevelSwitch#examples)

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

##### `-Value`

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
| Default value: |  |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-ControlledBy`

Instance of LoggingLevelSwitch. This parameter is used to change logging level at runtime. You can create instance of LoggingLevelSwitch using cmdlet [`New-LevelSwitch`](https://github.com/TomasBouda/PoShLog/wiki/New-LevelSwitch).

|||
|-|-|
| Type: | LoggingLevelSwitch |
| Position: | Named |
| Default value: |  |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |
