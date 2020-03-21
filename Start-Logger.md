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

**Example 1: Setup logger that logs into `'C:\Logs\test.log'` and console host - short verion**

```ps1
Start-Logger -FilePath 'C:\Logs\test.log' -Console
```

**Example 2: Setup logger that logs into `'C:\Logs\test.log'` and console host**

```ps1
New-Logger |
    Add-SinkFile -Path 'C:\Logs\test.log' |
    Add-SinkConsole |
    Start-Logger
```

**Example 3: Setup logger that logs into `'C:\Logs\test.log'` and console host with more options specified**

```ps1

New-Logger |
    Add-SinkFile -Path 'C:\Logs\test-.txt' -RollingInterval Hour -OutputTemplate '{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz} [{Level:u3}] {Message:lj}{NewLine}{Exception} {Properties:j}{NewLine}' |
    Add-SinkConsole -OutputTemplate "[{EnvironmentUserName}{MachineName} {Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}" -RestrictedToMinimumLevel Verbose |
    Start-Logger
```
