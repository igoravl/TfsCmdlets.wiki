# Import-TfsWorkItemType

This cmdlet imports a work item type XML definition file into a team project on a Team Foundation Server.
If a work item type with the same name already exists, the new work item type definition will overwrite the existing definition.
If the work item type does not already exist, a new work item type will be created..

## Syntax
```powershell
Import-TfsWorkItemType [[-Xml] <XmlDocument>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]
```

## Description


## Parameters
### -Xml &lt;XmlDocument&gt;
Specifies the work item type XML definition file to import.
```
Required?                    false
Position?                    1
Default value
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
PS C:\>Import-TfsWorkItemType -Xml "C:\temp\Task.xml" -Project "MyTeamProject"

This example imports a Work Item Type Task on Team Project "MyTeamProject".
```



## Notes


## PowerShell Pipeline

### Inputs


### Outputs
Microsoft.TeamFoundation.WorkItemTracking.Client.WorkItemType[]


