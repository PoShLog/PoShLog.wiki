# New-LevelSwitch ![](https://img.shields.io/badge/PoShLog-v1.0.0%2B-blue)

Creates instance of LoggingLevelSwitch that dynamically controls logging level

```ps1
New-LevelSwitch
    [[-MinimumLevel] <LogEventLevel>]
    [-ToPreference]
    [<CommonParameters>]
```

## Description

Creates logging level switch that can dynamically control minimum logging level, below which no events should be generated.

## Examples

##### Example 1: Level switch with initial `Verbose` logging level

```ps1
$levelSwitch = New-LevelSwitch -MinimumLevel Verbose
```

This level switch variable is then further used during logger setup:

```ps1
New-Logger |
    Set-MinimumLevel -ControlledBy $levelSwitch |
    Add-SinkFile -Path 'C:\Logs\test.log'
    Add-SinkConsole
    Start-Logger
```

and using this `$levelSwitch` variable we can then change current minimum logging level anywhere in following code.

```ps1
Write-VerboseLog 'Verbose message that gets logged'

Set-LevelSwitch $levelSwitch -MinimumLevel Debug

Write-VerboseLog 'Verbose message that is not logged because of changed level switch minimum level'
Write-DebugLog 'Debug message that gets logged'
```

Outputs:

```txt
[17:08:15 VRB] Verbose message that gets logged
[17:08:15 DBG] Debug message that gets logged
```

## Parameters

##### `-MinimumLevel`

Sets current minimum level, below which no events should be generated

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
