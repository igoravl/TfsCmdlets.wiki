<a id="top"></a>
## Set-TfsGlobalList
Changes the name or the contents of a Global List.



<a id="Syntax"></a>
### Syntax

```PowerShell
# Edit list items
Set-TfsGlobalList -Name <String> [-Add <String[]>] [-Remove <String[]>] [-Force] [-Collection <Object>] [<CommonParameters>]

# Rename list
Set-TfsGlobalList -Name <String> -NewName <String> [-Collection <Object>] [<CommonParameters>]
```

### Index

[Detailed Description](#Description) | [Parameters](#Parameters) | [Inputs](#Inputs) | [Related Topics](#RelatedTopics)

<a id="Description"></a>
### Detailed Description 



[Go to top](#top)

<a id="Parameters"></a>
### Parameters

| Parameter | Description |
| :--- | :--- |
| Name | _N/A_ |
| Add | _N/A_ |
| Remove | _N/A_ |
| NewName | _N/A_ |
| Force | _N/A_ |
| Collection | Specifies either a URL/name of the Team Project Collection to connect to, or a previously initialized TfsTeamProjectCollection object.  When using a URL, it must be fully qualified. The format of this string is as follows:  http[s]://<ComputerName>:<Port>/[<TFS-vDir>/]<CollectionName>  Valid values for the Transport segment of the URI are HTTP and HTTPS. If you specify a connection URI with a Transport segment, but do not specify a port, the session is created with standards ports: 80 for HTTP and 443 for HTTPS.  To connect to a Team Project Collection by using its name, a TfsConfigurationServer object must be supplied either via -Server argument or via a previous call to the [Connect-TfsConfigurationServer](Connect-TfsConfigurationServer) cmdlet.  For more details, see the [Get-TfsTeamProjectCollection](Get-TfsTeamProjectCollection) cmdlet. |
| CommonParameters | This cmdlet supports the common parameters: -Verbose, -Debug, -ErrorAction, -ErrorVariable, -OutBuffer, and -OutVariable. For more information, see [About Common Parameter](https://technet.microsoft.com/en-us/library/hh847884.aspx) |

[Go to top](#top)

<a id="Inputs"></a>
### Inputs
The input type is the type of the objects that you can pipe to the cmdlet.

* [System.String](https://msdn.microsoft.com/en-us/library/System.String)

[Go to top](#Top)

<a id="Outputs"></a>
### Outputs
The output type is the type of the objects that the cmdlet emits.



[Go to top](#Top)



### Related Topics

[Go to top](#Top)

