<a id="top"></a>
## Get-TfsInstallationPath
Gets the installation path of a given Team Foundation Server component.



<a id="Syntax"></a>
### Syntax

```PowerShell
Get-TfsInstallationPath [[-Computer] <Object>] [[-Component] <String>] [-Version] <String> [[-Credential] <PSCredential>] [<CommonParameters>]
```

### Index

[Detailed Description](#Description) | [Parameters](#Parameters) | [Outputs](#Outputs) | [Related Topics](#RelatedTopics)

<a id="Description"></a>
### Detailed Description 



[Go to top](#top)

<a id="Parameters"></a>
### Parameters

| Parameter | Description |
| :--- | :--- |
| Computer | The machine name of the server where the TFS component is installed. It must be properly configured for PowerShell Remoting in case it's a remote machine. If omitted, defaults to the local machine where the script is being run. Optionally, a [System.Management.Automation.Runspaces.PSSession](https://msdn.microsoft.com/en-us/library/System.Management.Automation.Runspaces.PSSession) object pointing to a previously opened PowerShell Remote session can be provided instead. |
| Component | Indicates the TFS component whose installation path is being searched for. For the main TFS installation directory, use BaseInstallation. |
| Version | The TFS version number, in the format '##.#'. For TFS 2015, use '14.0' |
| Credential | The user credentials to be used to access a remote machine. Those credentials must have the required permission to execute a PowerShell Remote session on that computer and also the permission to access the Windows Registry. |

[Go to top](#top)





### Related Topics

[Go to top](#Top)

