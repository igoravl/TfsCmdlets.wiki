# Disconnect-TfsTeamProjectCollection

Disconnects from the currently connected TFS Team Project Collection

## Syntax
```powershell
Disconnect-TfsTeamProjectCollection [<CommonParameters>]
```

## Description
The Disconnect-TfsTeamProjectCollection removes the global variable set by Connect-TfsTeamProjectCollection. Therefore, cmdlets relying on a "default collection" as provided by Connect-TfsTeamProjectCollection will no longer work after a call to this cmdlets, unless their -Collection argument is provided or a new call to Connect-TfsTeamProjectCollection is made.

## Parameters
## Examples
### EXAMPLE 1
```powershell
PS C:\>Disconnect-TfsTeamProjectCollection

Disconnects from the currently connected TFS Team Project Collection
```



## Notes


## PowerShell Pipeline

### Inputs


### Outputs


