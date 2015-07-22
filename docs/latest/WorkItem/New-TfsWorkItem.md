# New-TfsWorkItem

Specifies that a new work item of the type entered be created. The object WorkItem of the new work item is displayed.

## Syntax
```powershell
New-TfsWorkItem [-Type] <Object> [[-Title] <String>] [-Fields <Hashtable>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]
```

## Description


## Parameters
### -Type &lt;Object&gt;
Represents the name of the work item type to create.
```
Required?                    true
Position?                    1
Default value
Accept pipeline input?       true (ByValue)
Accept wildcard characters?  false
```
 
### -Title &lt;String&gt;
Specifies a Title field of new work item type that will be created.
```
Required?                    false
Position?                    2
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -Fields &lt;Hashtable&gt;
Specifies the fields that are changed and the new values to give to them.
FieldN The name of a field to update.
ValueN The value to set on the fieldN.
[field1=value1[;field2=value2;...]
```
Required?                    false
Position?                    named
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
Accept pipeline input?       false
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
PS C:\>New-TfsWorkItem -Type Task -Title "Task 1" -Project "MyTeamProject"

This example creates a new Work Item on Team Project "MyTeamProject".
```



## Notes


## PowerShell Pipeline

### Inputs


### Outputs
Microsoft.TeamFoundation.WorkItemTracking.Client.WorkItem


