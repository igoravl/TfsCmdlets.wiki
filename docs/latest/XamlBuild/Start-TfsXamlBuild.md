# Start-TfsXamlBuild

Queues a new XAML Build.

## Syntax
```powershell
Start-TfsXamlBuild [-BuildDefinition] <Object> -Project <Object> [-Collection <Object>] [-GetOption <String>] [-GetVersion <String>] [-DropLocation <String>] [-Parameters <Hashtable>] [<CommonParameters>]
```

## Description


## Parameters
### -BuildDefinition &lt;Object&gt;
Build Definition Name that you want to queue.
```
Required?                    true
Position?                    1
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -Project &lt;Object&gt;
Specifies either theï¿½name of the Team Project or a previously initialized Microsoft.TeamFoundation.WorkItemTracking.Client.Project object to connect to.ï¿½
Forï¿½moreï¿½details,ï¿½seeï¿½theï¿½-Projectï¿½argumentï¿½inï¿½theï¿½Get-TfsTeamProjectï¿½cmdlet.
```
Required?                    true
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
 
### -GetOption &lt;String&gt;

```
Required?                    false
Position?                    named
Default value                LatestOnBuild
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -GetVersion &lt;String&gt;

```
Required?                    false
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -DropLocation &lt;String&gt;

```
Required?                    false
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -Parameters &lt;Hashtable&gt;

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
PS C:\>Start-TfsBuild -BuildDefinition "My Build Definition" -Project "MyTeamProject"

This example queue a Build Definition "My Build Definition" of Team Project "MyTeamProject".
```



## Notes


## PowerShell Pipeline

### Inputs


### Outputs


