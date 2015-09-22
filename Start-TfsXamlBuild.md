<a id="top"></a>
## Start-TfsXamlBuild
Queues a XAML Build.



<a id="Syntax"></a>
### Syntax

```PowerShell
Start-TfsXamlBuild [-BuildDefinition] <Object> -Project <Object> [-Collection <Object>] [-GetOption <String>] [-GetVersion <String>] [-DropLocation <String>] [-Parameters <Hashtable>] [<CommonParameters>]
```

### Index

[Detailed Description](#Description) | [Parameters](#Parameters) | [Inputs](#Inputs) | [Outputs](#Outputs) | [Related Topics](#RelatedTopics)

<a id="Description"></a>
### Detailed Description 



[Go to top](#top)

<a id="Parameters"></a>
### Parameters

| Parameter | Description |
| :--- | :--- |
| BuildDefinition | Build Definition Name that you want to queue. |
| Project | Specifies either the name of the Team Project or a previously initialized [Microsoft.TeamFoundation.WorkItemTracking.Client.Project](https://msdn.microsoft.com/en-us/library/Microsoft.TeamFoundation.WorkItemTracking.Client.Project) object to connect to. If omitted, it defaults to the connection opened by [Connect-TfsTeamProject](Connect-TfsTeamProject) (if any).  For more details, see the [Get-TfsTeamProject](Get-TfsTeamProject) cmdlet. |
| Collection | Specifies either a URL/name of the Team Project Collection to connect to, or a previously initialized TfsTeamProjectCollection object.  When using a URL, it must be fully qualified. The format of this string is as follows:  http[s]://<ComputerName>:<Port>/[<TFS-vDir>/]<CollectionName>  Valid values for the Transport segment of the URI are HTTP and HTTPS. If you specify a connection URI with a Transport segment, but do not specify a port, the session is created with standards ports: 80 for HTTP and 443 for HTTPS.  To connect to a Team Project Collection by using its name, a TfsConfigurationServer object must be supplied either via -Server argument or via a previous call to the [Connect-TfsConfigurationServer](Connect-TfsConfigurationServer) cmdlet.  For more details, see the [Get-TfsTeamProjectCollection](Get-TfsTeamProjectCollection) cmdlet. |
| GetOption | _N/A_ |
| GetVersion | _N/A_ |
| DropLocation | _N/A_ |
| Parameters | _N/A_ |

[Go to top](#top)

<a id="Inputs"></a>
### Inputs
The input type is the type of the objects that you can pipe to the cmdlet.

* [System.Object](https://msdn.microsoft.com/en-us/library/System.Object)
  You can pipe bla to Start-TfsXamlBuild

[Go to top](#Top)

<a id="Outputs"></a>
### Outputs
The output type is the type of the objects that the cmdlet emits.

[Go to top](#Top)



### Related Topics

[Go to top](#Top)

