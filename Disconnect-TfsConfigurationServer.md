<a id="top"></a>
## Disconnect-TfsConfigurationServer
Disconnects from the currently connected configuration server.



<a id="Syntax"></a>
### Syntax

```PowerShell
Disconnect-TfsConfigurationServer [<CommonParameters>]
```

### Index

[Detailed Description](#Description) | [Parameters](#Parameters) | [Related Topics](#RelatedTopics)

<a id="Description"></a>
### Detailed Description 

The Disconnect-TfsConfigurationServer cmdlet removes the global variable set by [Connect-TfsConfigurationServer](Connect-TfsConfigurationServer). Therefore, cmdlets relying on a "default server" as provided by "[Get-TfsConfigurationServer](Get-TfsConfigurationServer) -Current" will no longer work after a call to this cmdlet, unless their -Server argument is provided or a new call to [Connect-TfsConfigurationServer](Connect-TfsConfigurationServer) is made.

[Go to top](#top)

<a id="Parameters"></a>
### Parameters



[Go to top](#top)





### Related Topics

[Go to top](#Top)

