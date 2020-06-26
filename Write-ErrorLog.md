# Write-ErrorLog

Writes `Error` log message

```ps1
Write-ErrorLog 
    -MessageTemplate] <string> 
    [-Logger <ILogger>] 
    [-Exception <Exception>] 
    [-PropertyValues <Object[]>] 
    [-PassThru] [<CommonParameters>]
```

```ps1
Write-ErrorLog 
    [[-MessageTemplate] <string>] 
    -ErrorRecord <ErrorRecord> 
    [-Logger <ILogger>] 
    [-Exception <Exception>] 
    [-PropertyValues <Object[]>] 
    [-PassThru] 
    [<CommonParameters>]
```
