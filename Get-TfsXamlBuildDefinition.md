<a id="top"></a>
## Get-TfsXamlBuildDefinition
Gets one or more XAML Build definitions.



<a id="Syntax"></a>
### Syntax

```PowerShell
Get-TfsXamlBuildDefinition [[-BuildDefinition] <Object>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]
```

### Index

[Detailed Description](#Description) | [Parameters](#Parameters) | [Inputs](#Inputs) | [Outputs](#Outputs) | [Examples](#Examples) | [Related Topics](#RelatedTopics)

<a id="Description"></a>
### Detailed Description 



[Go to top](#top)

<a id="Parameters"></a>
### Parameters

| Parameter | Description |
| :--- | :--- |
| BuildDefinition | Uses this parameter to filter for an specific Build Defintion. If suppress, cmdlet will show all queue builds. |
| Project | Specifies either the name of the Team Project or a previously initialized [Microsoft.TeamFoundation.WorkItemTracking.Client.Project](https://msdn.microsoft.com/en-us/library/Microsoft.TeamFoundation.WorkItemTracking.Client.Project) object to connect to. If omitted, it defaults to the connection opened by [Connect-TfsTeamProject](Connect-TfsTeamProject) (if any).  For more details, see the [Get-TfsTeamProject](Get-TfsTeamProject) cmdlet. |
| Collection | Specifies either a URL/name of the Team Project Collection to connect to, or a previously initialized TfsTeamProjectCollection object.  When using a URL, it must be fully qualified. The format of this string is as follows:  http[s]://<ComputerName>:<Port>/[<TFS-vDir>/]<CollectionName>  Valid values for the Transport segment of the URI are HTTP and HTTPS. If you specify a connection URI with a Transport segment, but do not specify a port, the session is created with standards ports: 80 for HTTP and 443 for HTTPS.  To connect to a Team Project Collection by using its name, a TfsConfigurationServer object must be supplied either via -Server argument or via a previous call to the [Connect-TfsConfigurationServer](Connect-TfsConfigurationServer) cmdlet.  For more details, see the [Get-TfsTeamProjectCollection](Get-TfsTeamProjectCollection) cmdlet. |

[Go to top](#top)

<a id="Inputs"></a>
### Inputs
The input type is the type of the objects that you can pipe to the cmdlet.

* [System.Object](https://msdn.microsoft.com/en-us/library/System.Object)
  You can pipe bla to Get-TfsXamlBuildDefinition

[Go to top](#Top)

<a id="Outputs"></a>
### Outputs
The output type is the type of the objects that the cmdlet emits.

[Go to top](#Top)


<a id="Examples"></a>
### Examples

### Example 1
```
Get-TfsBuildQueue -BuildDefinition "My Build Definition" -Project "My Team Project"
```

Get all queued builds given a definition name and a team project name

### Example 2
```
Get-TfsBuildQueue
```

Get all queued builds, regardless of definition name or team project name


[Go to top](#Top)

### Related Topics

[Go to top](#Top)

