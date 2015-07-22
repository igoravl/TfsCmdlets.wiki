# Set-TfsIteration

Set Iteration Dates of an specific Iteration of one Team Project.

## Syntax
```powershell
Set-TfsIteration [-Iteration] <Object> [-NewName <String>] [-MoveBy <Int32>] [-StartDate <Nullable`1>] [-FinishDate <Nullable`1>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]
```

## Description


## Parameters
### -Iteration &lt;Object&gt;

```
Required?                    true
Position?                    1
Default value                \**
Accept pipeline input?       true (ByValue)
Accept wildcard characters?  false
```
 
### -NewName &lt;String&gt;

```
Required?                    false
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -MoveBy &lt;Int32&gt;

```
Required?                    false
Position?                    named
Default value                0
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -StartDate &lt;Nullable`1&gt;

```
Required?                    false
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -FinishDate &lt;Nullable`1&gt;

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
PS C:\>xxxx.
```



## Notes


## PowerShell Pipeline

### Inputs


### Outputs


