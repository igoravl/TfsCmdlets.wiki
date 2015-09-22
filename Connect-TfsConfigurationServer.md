<a id="top"></a>
## Connect-TfsConfigurationServer
Connects to a configuration server.

### Aliases
The following abbreviations are aliases for this cmdlet:

* tfsrv

<a id="Syntax"></a>
### Syntax

```PowerShell
Connect-TfsConfigurationServer [-Server] <Object> [[-Credential] <PSCredential>] [-Passthru] [<CommonParameters>]
```

### Index

[Detailed Description](#Description) | [Parameters](#Parameters) | [Inputs](#Inputs) | [Outputs](#Outputs) | [Notes](#Notes) | [Related Topics](#RelatedTopics)

<a id="Description"></a>
### Detailed Description 

The Connect-TfsConfigurationServer function connects to a TFS configuration server. Functions that operate on a server level (as opposed to those operation on a team project collection level) will use by default a connection opened by this function.

[Go to top](#top)

<a id="Parameters"></a>
### Parameters

| Parameter | Description |
| :--- | :--- |
| Server | _N/A_ |
| Credential | _N/A_ |
| Passthru | Returns the results of the command. By default, this cmdlet does not generate any output. |

[Go to top](#top)

<a id="Inputs"></a>
### Inputs
The input type is the type of the objects that you can pipe to the cmdlet.

* [System.Object](https://msdn.microsoft.com/en-us/library/System.Object)
  You can pipe bla to Connect-TfsConfigurationServer

[Go to top](#Top)

<a id="Outputs"></a>
### Outputs
The output type is the type of the objects that the cmdlet emits.

[Go to top](#Top)

<a id="Notes"></a>
### Notes
A TFS Configuration Server represents the server that is running Team Foundation Server. On a database level, it is represented by the Tfs_Configuration database. 
Operations that should be performed on a server level (such as setting server-level permissions) require a connection to a TFS configuration server. 
Internally, this connection is represented by an instance of the [Microsoft.TeamFoundation.Client.TfsConfigurationServer](https://msdn.microsoft.com/en-us/library/Microsoft.TeamFoundation.Client.TfsConfigurationServer) class and is kept in a PowerShell global variable caled TfsServerConnection .

[Go to top](#Top)


### Related Topics

[Go to top](#Top)

