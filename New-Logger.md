# New-Logger ![](https://img.shields.io/badge/PoShLog-v1.0.0%2B-blue)

Creates instance of serilog logger configuration

```ps1
New-Logger
    [<CommonParameters>]
```

## Description

`New-Logger` cmdlet is used to create new logger configuration, that is then passed trough pipeline to other cmdlets, setting up sinks and finally starting logger with [`Start-Logger`](Start-Logger).

It's basically first cmdlet that must be used in order to setup logger. If you want simpler/faster solution use [`Start-Logger`](Start-Logger#example-1-setup-logger-that-logs-into-clogstestlog-and-console-host---short-verion) - short version.

## Examples

Setup logger that logs into `"C:\Logs\test.log"` and console host.

```ps1
New-Logger |
    Add-SinkFile -Path "C:\Logs\test.log" |
    Add-SinkConsole |
    Start-Logger
```
