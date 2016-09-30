<a id="top"></a>
## Disconnect-TfsTeamProject
Disconnects from the currently connected team project.



<a id="Syntax"></a>
### Syntax

```PowerShell
Disconnect-TfsTeamProject [<CommonParameters>]
```

### Index

[Detailed Description](#Description) | [Parameters](#Parameters) | [Related Topics](#RelatedTopics)

<a id="Description"></a>
### Detailed Description 

The Disconnect-TfsTeamProject cmdlet removes the global variable set by [Connect-TfsTeamProject](Connect-TfsTeamProject) . Therefore, cmdlets relying on a "default project" as provided by "[Get-TfsTeamProject](Get-TfsTeamProject) -Current" will no longer work after a call to this cmdlet, unless their -Project argument is provided or a new call to [Connect-TfsTeamProject](Connect-TfsTeamProject) is made.

[Go to top](#top)

<a id="Parameters"></a>
### Parameters



[Go to top](#top)





### Related Topics

[Go to top](#Top)

