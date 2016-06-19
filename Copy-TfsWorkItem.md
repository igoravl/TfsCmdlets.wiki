<a id="top"></a>
## Copy-TfsWorkItem
Creates a copy of a work item, optionally changing its type



<a id="Syntax"></a>
### Syntax

```PowerShell
Copy-TfsWorkItem [[-WorkItem] <Object>] [[-Type] <Object>] [[-Project] <Object>] [-IncludeAttachments] [-IncludeLinks] [-SkipSave] [[-Passthru] <String>] [[-Collection] <Object>] [<CommonParameters>]
```

### Index

[Detailed Description](#Description) | [Parameters](#Parameters) | [Related Topics](#RelatedTopics)

<a id="Description"></a>
### Detailed Description 



[Go to top](#top)

<a id="Parameters"></a>
### Parameters

| Parameter | Description |
| :--- | :--- |
| WorkItem | _N/A_ |
| Type | _N/A_ |
| Project | _N/A_ |
| IncludeAttachments | _N/A_ |
| IncludeLinks | _N/A_ |
| SkipSave | _N/A_ |
| Passthru | _N/A_ |
| Collection | Specifies either a URL/name of the Team Project Collection to connect to, or a previously initialized TfsTeamProjectCollection object.  When using a URL, it must be fully qualified. The format of this string is as follows:  http[s]://<ComputerName>:<Port>/[<TFS-vDir>/]<CollectionName>  Valid values for the Transport segment of the URI are HTTP and HTTPS. If you specify a connection URI with a Transport segment, but do not specify a port, the session is created with standards ports: 80 for HTTP and 443 for HTTPS.  To connect to a Team Project Collection by using its name, a TfsConfigurationServer object must be supplied either via -Server argument or via a previous call to the [Connect-TfsConfigurationServer](Connect-TfsConfigurationServer) cmdlet.  For more details, see the [Get-TfsTeamProjectCollection](Get-TfsTeamProjectCollection) cmdlet. |
| CommonParameters | This cmdlet supports the common parameters: -Verbose, -Debug, -ErrorAction, -ErrorVariable, -OutBuffer, and -OutVariable. For more information, see [About Common Parameter](https://technet.microsoft.com/en-us/library/hh847884.aspx) |

[Go to top](#top)





### Related Topics

[Go to top](#Top)

