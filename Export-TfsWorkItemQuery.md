<a id="top"></a>
## Export-TfsWorkItemQuery
Exports a saved work item query to XML.



<a id="Syntax"></a>
### Syntax

```PowerShell
Export-TfsWorkItemQuery [[-Query] <String>] [[-Folder] <String>] [[-Destination] <String>] [[-Encoding] <String>] [[-Project] <Object>] [[-Collection] <Object>] [<CommonParameters>]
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
| Query | _N/A_ |
| Folder | _N/A_ |
| Destination | _N/A_ |
| Encoding | _N/A_ |
| Project | _N/A_ |
| Collection | Specifies either a URL/name of the Team Project Collection to connect to, or a previously initialized TfsTeamProjectCollection object.  When using a URL, it must be fully qualified. The format of this string is as follows:  http[s]://<ComputerName>:<Port>/[<TFS-vDir>/]<CollectionName>  Valid values for the Transport segment of the URI are HTTP and HTTPS. If you specify a connection URI with a Transport segment, but do not specify a port, the session is created with standards ports: 80 for HTTP and 443 for HTTPS.  To connect to a Team Project Collection by using its name, a TfsConfigurationServer object must be supplied either via -Server argument or via a previous call to the [Connect-TfsConfigurationServer](Connect-TfsConfigurationServer) cmdlet.  For more details, see the [Get-TfsTeamProjectCollection](Get-TfsTeamProjectCollection) cmdlet. |

[Go to top](#top)

<a id="Inputs"></a>
### Inputs
The input type is the type of the objects that you can pipe to the cmdlet.

* [Microsoft.TeamFoundation.Client.TfsTeamProjectCollection](https://msdn.microsoft.com/en-us/library/Microsoft.TeamFoundation.Client.TfsTeamProjectCollection)
* [System.String](https://msdn.microsoft.com/en-us/library/System.String)
* [System.Uri](https://msdn.microsoft.com/en-us/library/System.Uri)

[Go to top](#Top)

<a id="Outputs"></a>
### Outputs
The output type is the type of the objects that the cmdlet emits.

* [System.Xml.XmlDocument](https://msdn.microsoft.com/en-us/library/System.Xml.XmlDocument)

[Go to top](#Top)



### Related Topics

[Go to top](#Top)

