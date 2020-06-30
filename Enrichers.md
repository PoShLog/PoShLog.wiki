# Enrichers

With enrichers, you can automatically add properties to log event messages. For example `MachineName`, `ProcessName` or `ErrorRecord`. You can use added property in sink `OutputTemplate` or you can just view/process it later from file or any other storage location.

## Core Enrichers

* [**Add-EnrichWithErrorRecord**](Add-EnrichWithErrorRecord) - Adds `ErrorRecord` property to log events
* [**Add-EnrichWithProperty**](Add-EnrichWithProperty) - Adds custom properties to log events
  
## Extensions

* [**Add-EnrichWithEnvironment**](Add-EnrichWithEnvironment) - Adds `MachineName` and `EnvironmentUserName` properties to log events
* [**Add-EnrichWithExceptionDetails**](Add-EnrichWithExceptionDetails) - Adds additional structured properties from exceptions into log events
* [**Add-EnrichWithProcessId**](Add-EnrichWithProcessId) - Enriches log events with current `ProcessId` property
* [**Add-EnrichWithProcessName**](Add-EnrichWithProcessName) - Enriches log events with current `ProcessName` property
