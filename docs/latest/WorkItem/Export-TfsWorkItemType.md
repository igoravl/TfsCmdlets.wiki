# Export-TfsWorkItemType

Exports a work item type on XML format.

## Syntax
```powershell
Export-TfsWorkItemType [[-Name] <String>] [-IncludeGlobalLists] [[-Project] <Object>] [[-Collection] <Object>] [<CommonParameters>]
```

## Description


## Parameters
### -Name &lt;String&gt;
Uses this parameter to filter for an specific Work Item Type.
If suppress, cmdlet will return all Work Item Types on XML format.
```
Required?                    false
Position?                    1
Default value                *
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -IncludeGlobalLists &lt;SwitchParameter&gt;
Exports the definitions of referenced global lists. If not specified, global list definitions are omitted.
```
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -Project &lt;Object&gt;
Specifies either theï¿½name of the Team Project or a previously initialized Microsoft.TeamFoundation.WorkItemTracking.Client.Project object to connect to.ï¿½
Forï¿½moreï¿½details,ï¿½seeï¿½theï¿½-Projectï¿½argumentï¿½inï¿½theï¿½Get-TfsTeamProjectï¿½cmdlet.
```
Required?                    false
Position?                    2
Default value
Accept pipeline input?       true (ByValue)
Accept wildcard characters?  false
```
 
### -Collection &lt;Object&gt;
Specifies eitherï¿½aï¿½URLï¿½orï¿½theï¿½nameï¿½ofï¿½theï¿½Teamï¿½Projectï¿½Collectionï¿½toï¿½connectï¿½to,ï¿½orï¿½aï¿½previouslyï¿½initializedï¿½TfsTeamProjectCollectionï¿½object.
Forï¿½moreï¿½details,ï¿½seeï¿½theï¿½-Collectionï¿½argumentï¿½inï¿½theï¿½Get-TfsTeamProjectCollectionï¿½cmdlet.
```
Required?                    false
Position?                    3
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```

## Examples
### EXAMPLE 1
```powershell
PS C:\>$xml = Export-TfsWorkItemType -Name Task -Project "MyTeamProject" -IncludeGlobalLists

This example export a Work Item Type Task of Team Project "MyTeamProject" including the respective GlobalLists.
```



## Notes


## PowerShell Pipeline

### Inputs


### Outputs
System.Xml.XmlDocument[]


