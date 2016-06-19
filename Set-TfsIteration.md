<a id="top"></a>
## Set-TfsIteration
Changes the value of a property of an Iteration.



<a id="Syntax"></a>
### Syntax

```PowerShell
Set-TfsIteration [-Iteration] <Object> [-NewName <String>] [-MoveBy <Int32>] [-StartDate <Nullable`1>] [-FinishDate <Nullable`1>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]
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
| Iteration | Specifies the name, URI or path of an Iteration. Wildcards are permitted. If omitted, all Iterations in the given Team Project are returned.  To supply a path, use a backslash ("\") between the path segments. Leading and trailing backslashes are optional.  When supplying a URI, use URIs in the form of "vstfs:///Classification/Node/<GUID>" (where <GUID> is the unique identifier of the given node) |
| NewName | Specifies the new name of the iteration. Enter only a name, not a path and name. If you enter a path that is different from the path that is specified in the Iteration parameter, [Rename-TfsIteration](Rename-TfsIteration) generates an error. To rename and move an item, use the [Move-TfsIteration](Move-TfsIteration) cmdlet. |
| MoveBy | Reorders an iteration by moving it either up or down inside its parent. A positive value moves an iteration down, whereas a negative one moves it up. |
| StartDate | Sets the start date of the iteration. To clear the start date, set it to $null. Note that when clearing a date, both must be cleared at the same time (i.e. setting both StartDate and FinishDate to $null) |
| FinishDate | Sets the finish date of the iteration. To clear the finish date, set it to $null. Note that when clearing a date, both must be cleared at the same time (i.e. setting both StartDate and FinishDate to $null) |
| Project | Specifies either the name of the Team Project or a previously initialized [Microsoft.TeamFoundation.WorkItemTracking.Client.Project](https://msdn.microsoft.com/en-us/library/Microsoft.TeamFoundation.WorkItemTracking.Client.Project) object to connect to. If omitted, it defaults to the connection opened by [Connect-TfsTeamProject](Connect-TfsTeamProject) (if any).  For more details, see the [Get-TfsTeamProject](Get-TfsTeamProject) cmdlet. |
| Collection | Specifies either a URL/name of the Team Project Collection to connect to, or a previously initialized TfsTeamProjectCollection object.  When using a URL, it must be fully qualified. The format of this string is as follows:  http[s]://<ComputerName>:<Port>/[<TFS-vDir>/]<CollectionName>  Valid values for the Transport segment of the URI are HTTP and HTTPS. If you specify a connection URI with a Transport segment, but do not specify a port, the session is created with standards ports: 80 for HTTP and 443 for HTTPS.  To connect to a Team Project Collection by using its name, a TfsConfigurationServer object must be supplied either via -Server argument or via a previous call to the [Connect-TfsConfigurationServer](Connect-TfsConfigurationServer) cmdlet.  For more details, see the [Get-TfsTeamProjectCollection](Get-TfsTeamProjectCollection) cmdlet. |
| CommonParameters | This cmdlet supports the common parameters: -Verbose, -Debug, -ErrorAction, -ErrorVariable, -OutBuffer, and -OutVariable. For more information, see [About Common Parameter](https://technet.microsoft.com/en-us/library/hh847884.aspx) |

[Go to top](#top)

<a id="Inputs"></a>
### Inputs
The input type is the type of the objects that you can pipe to the cmdlet.

* [Microsoft.TeamFoundation.WorkItemTracking.Client.Project](https://msdn.microsoft.com/en-us/library/Microsoft.TeamFoundation.WorkItemTracking.Client.Project)
* [System.String](https://msdn.microsoft.com/en-us/library/System.String)

[Go to top](#Top)

<a id="Outputs"></a>
### Outputs
The output type is the type of the objects that the cmdlet emits.

* [Microsoft.TeamFoundation.Server.NodeInfo](https://msdn.microsoft.com/en-us/library/Microsoft.TeamFoundation.Server.NodeInfo)

[Go to top](#Top)



### Related Topics

[Go to top](#Top)

