# Set-LevelSwitch ![](https://img.shields.io/badge/PoShLog-v1.0.0%2B-blue)

Sets minimum level of given level switch.

```ps1
Set-LevelSwitch
    [-LevelSwitch] <LoggingLevelSwitch>
    [-MinimumLevel] <LogEventLevel>
    [-ToPreference]
    [-PassThru]
    [<CommonParameters>]
```

## Description

Cmdlet is used to change minimum logging level of given switch at runtime.

## Examples

Let's assume we created level switch at minimum level `Verbose` using [`New-LevelSwitch`](New-LevelSwitch) cmdlet:

```ps1
$levelSwitch = New-LevelSwitch -MinimumLevel Verbose
```

and we used `$levelSwitch` variable in logger setup(see [[New-Logger|New-Logger]] and [Set-MinimumLevel `-ControlledBy` parameter](Set-MinimumLevel#-controlledby)):

```ps1
New-Logger |
    Set-MinimumLevel -ControlledBy $levelSwitch |
    Add-SinkConsole
    Start-Logger
```

##### Example 1: Changing minimum log level to `Debug` at runtime

```ps1
Write-VerboseLog 'Verbose message that gets logged'
Write-DebugLog 'Debug message that gets logged'

Set-LevelSwitch $levelSwitch -MinimumLevel Debug

Write-VerboseLog 'Verbose message that is not logged because of changed level switch minimum level'
Write-DebugLog 'Debug message that gets logged'
```

Outputs:

```txt
[17:08:15 VRB] Verbose message that gets logged
[17:08:15 DBG] Debug message that gets logged
[17:08:16 DBG] Debug message that gets logged
```

You can see, that after changing minimum level to `Debug`, `Verbose` event messages are no longer generated.

## Parameters

##### `-LevelSwitch`

Instance of LoggingLevelSwitch to change. You can create instance of LoggingLevelSwitch using cmdlet [`New-LevelSwitch`](New-LevelSwitch).

|||
|-|-|
| Type: | LoggingLevelSwitch |
| Position: | Named |
| Default value: | None |
| Accept pipeline input: | True (ByValue) |
| Accept wildcard characters: | False |

##### `-MinimumLevel`

Sets current minimum level, below which no events should be generated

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

##### `-ToPreference`

Set to propagate desired minimum level to PowerShell [preference variables](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_preference_variables?view=powershell-7).

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |

##### `-PassThru`

Sets to output created instance of `Serilog.Core.LoggingLevelSwitch` into pipeline.

|||
|-|-|
| Type: | SwitchParameter |
| Position: | Named |
| Default value: | False |
| Accept pipeline input: | False |
| Accept wildcard characters: | False |
