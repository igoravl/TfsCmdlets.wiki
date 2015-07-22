# Get-TfsWorkItemType

Shows information about Work Item Types.

## Syntax
```powershell
Get-TfsWorkItemType [[-Name] <String>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]
```

## Description


## Parameters
### -Name &lt;String&gt;
Uses this parameter to filter for an specific Work Item Type.
If suppress, cmdlet will show all Work Item Types.
```
Required?                    false
Position?                    1
Default value                *
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -Project &lt;Object&gt;
Specifies either theï¿½name of the Team Project or a previously initialized Microsoft.TeamFoundation.WorkItemTracking.Client.Project object to connect to.ï¿½
Forï¿½moreï¿½details,ï¿½seeï¿½theï¿½-Projectï¿½argumentï¿½inï¿½theï¿½Get-TfsTeamProjectï¿½cmdlet.
```
Required?                    false
Position?                    named
Default value
Accept pipeline input?       true (ByValue)
Accept wildcard characters?  false
```
 
### -Collection &lt;Object&gt;
Specifies eitherï¿½aï¿½URLï¿½orï¿½theï¿½nameï¿½ofï¿½theï¿½Teamï¿½Projectï¿½Collectionï¿½toï¿½connectï¿½to,ï¿½orï¿½aï¿½previouslyï¿½initializedï¿½TfsTeamProjectCollectionï¿½object.
Forï¿½moreï¿½details,ï¿½seeï¿½theï¿½-Collectionï¿½argumentï¿½inï¿½theï¿½Get-TfsTeamProjectCollectionï¿½cmdlet.
```
Required?                    false
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```

## Examples
### EXAMPLE 1
```powershell
PS C:\>Get-TfsWorkItemType -Name "Task" -Project "My Team Project"

Get informations about Work Item Type "Task" of a team project name "My Team Project"
```

 
### EXAMPLE 2
```powershell
PS C:\>Get-TfsWorkItemType -Project "My Team Project"

Get all Work Item Types of a team project name "My Team Project"
```



## Notes


## PowerShell Pipeline

### Inputs


### Outputs
Microsoft.TeamFoundation.WorkItemTracking.Client.WorkItemType[]


