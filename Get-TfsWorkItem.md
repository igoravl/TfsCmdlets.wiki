<a id="top"></a>
## Get-TfsWorkItem
Gets the contents of one or more work items.



<a id="Syntax"></a>
### Syntax

```PowerShell
# Query by text
Get-TfsWorkItem [-Text] <String> [-Macros <Hashtable>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]

# Query by date
Get-TfsWorkItem [-WorkItem] <Object> -AsOf <DateTime> [-Macros <Hashtable>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]

# Query by revision
Get-TfsWorkItem [-WorkItem] <Object> [-Revision <Int32>] [-Macros <Hashtable>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]

# Query by WIQL
Get-TfsWorkItem -QueryText <String> [-Macros <Hashtable>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]

# Query by saved query
Get-TfsWorkItem -StoredQueryPath <String> [-Macros <Hashtable>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]

# Query by filter
Get-TfsWorkItem -Filter <String> [-Macros <Hashtable>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]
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
| WorkItem | _N/A_ |
| Revision | _N/A_ |
| AsOf | _N/A_ |
| QueryText | _N/A_ |
| StoredQueryPath | _N/A_ |
| Filter | _N/A_ |
| Text | _N/A_ |
| Macros | _N/A_ |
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

* [Microsoft.TeamFoundation.WorkItemTracking.Client.WorkItem](https://msdn.microsoft.com/en-us/library/Microsoft.TeamFoundation.WorkItemTracking.Client.WorkItem)

[Go to top](#Top)



### Related Topics

[Go to top](#Top)

