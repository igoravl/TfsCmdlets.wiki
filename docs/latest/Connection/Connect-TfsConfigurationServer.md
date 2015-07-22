# Connect-TfsConfigurationServer

Connects to a Team Foundation Server configuration server.

## Syntax
```powershell
Connect-TfsConfigurationServer [-Server] <Object> [[-Credential] <PSCredential>] [-Passthru] [<CommonParameters>]
```

## Description
The Connect-TfsConfigurationServer function connects to a TFS configuration server. Functions that operate on a server level (as opposed to those operation on a team project collection level) will use by default a connection opened by this function.

## Parameters
### -Server &lt;Object&gt;

```
Required?                    true
Position?                    1
Default value
Accept pipeline input?       true (ByValue)
Accept wildcard characters?  false
```
 
### -Credential &lt;PSCredential&gt;

```
Required?                    false
Position?                    2
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -Passthru &lt;SwitchParameter&gt;

```
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false
```

## Examples

## Notes
A TFS Configuration Server represents the server that is running Team Foundation Server. On a database level, it is represented by the Tfs_Configuration database. 

Operations that should be performed on a server level (such as setting server-level permissions) require a connection to a TFS configuration server. 

Internally, this connection is represented by an instance of the Microsoft.TeamFoundation.Client.TfsConfigurationServer class and is kept in a PowerShell global variable caled TfsServerConnection .

## PowerShell Pipeline

### Inputs


### Outputs
Microsoft.TeamFoundation.Client.TfsConfigurationServer


