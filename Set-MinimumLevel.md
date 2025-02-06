# Set-MinimumLevel ![](https://img.shields.io/badge/PoShLog-v1.0.0%2B-blue)

Sets current minimum level of logger configuration

```ps1
Set-MinimumLevel
    -LoggerConfig <LoggerConfiguration>
    -Value <LogEventLevel>
    [-ToPreference]
    [<CommonParameters>]
```

```ps1
Set-MinimumLevel
    -LoggerConfig <LoggerConfiguration>
    -ControlledBy <LoggingLevelSwitch>
    [<CommonParameters>]
```

```ps1
Set-MinimumLevel
    -LoggerConfig <LoggerConfiguration>
    -FromPreference [<CommonParameters>]
```

## Description

Sets current minimum level of logger configuration, below which no events should be generated.

## Examples

##### Example 1: Set logger minimum log level to `Warning`

```ps1
New-Logger |
    Set-MinimumLevel -Value Warning |
    Add-SinkConsole
    Start-Logger
```

Now let't see what happens when we try to log event messages:

```ps1
Write-VerboseLog 'Verbose message that is not logged because logger minimum level'
Write-Debug 'Debug message that is not logged because logger minimum level'
Write-InfoLog 'Information message that is not logged because logger minimum level'
Write-WarningLog 'Warning message that gets logged'
```

Outputs:

```txt
[17:08:16 WRN] Warning message that gets logged
```

You can see that `Verbose`, `Debug`, `Information` messages are not generated.

##### Example 2: Set logger minimum log level controlled by level switch

Let's assume we created level switch at minimum level `Verbose` using [`New-LevelSwitch`](New-LevelSwitch) cmdlet:

```ps1
$levelSwitch = New-LevelSwitch -MinimumLevel Verbose
```

we can now use `$levelSwitch` variable in logger setup(see [New-Logger](New-Logger) ):

```ps1
New-Logger |
    Set-MinimumLevel -ControlledBy $levelSwitch |
    Add-SinkFile -Path 'C:\Logs\test.log'
    Add-SinkConsole
    Start-Logger
```

Using this `$levelSwitch` variable we can then change current minimum logging level anywhere in following code. See also [New-LevelSwitch](New-LevelSwitch#examples)

##### Example 3: Set logger minimum log level to `Verbose` and propagate it to PowerShell preference variables

`-ToPreference` parameter is especially useful when working with PowerShell sink(`Add-SinkPowerShell`).

```ps1
New-Logger |
    Set-MinimumLevel -Value Verbose -ToPreference |
    Add-SinkPowerShell |
    Start-Logger

Write-VerboseLog 'Some verbose message in PowerShell verbose stream'
```

Outputs:

```txt
VERBOSE: Some verbose message in PowerShell verbose stream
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

Instance of LoggingLevelSwitch. This parameter is used to change logging level at runtime. You can create instance of LoggingLevelSwitch using cmdlet [`New-LevelSwitch`](New-LevelSwitch).

|||
|-|-|
| Type: | LoggingLevelSwitch |
| Position: | Named |
| Default value: |  |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-ControlledBy`

Instance of LoggingLevelSwitch. This parameter is used to change logging level at runtime. You can create instance of LoggingLevelSwitch using cmdlet [`New-LevelSwitch`](New-LevelSwitch).

|||
|-|-|
| Type: | LoggingLevelSwitch |
| Position: | Named |
| Default value: |  |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-ToPreference`

Set to propagate desired minimum level to PowerShell [preference variables](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_preference_variables?view=powershell-7).

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-FromPreference`

Sets the minimum level according to the lowest [preference variable](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_preference_variables?view=powershell-7). For example if `$DebugPreference -eq 'Continue'` and `$VerbosePreference -eq 'SilentlyContinue'` then minimum level will be `Debug`.

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |
