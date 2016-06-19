<a id="top"></a>
## Disconnect-TfsTeamProjectCollection
Disconnects from the currently connected team project collection.



<a id="Syntax"></a>
### Syntax

```PowerShell
Disconnect-TfsTeamProjectCollection [<CommonParameters>]
```

### Index

[Detailed Description](#Description) | [Parameters](#Parameters) | [Related Topics](#RelatedTopics)

<a id="Description"></a>
### Detailed Description 

The Disconnect-TfsTeamProjectCollection cmdlet removes the global variable set by [Connect-TfsTeamProjectCollection](Connect-TfsTeamProjectCollection). Therefore, cmdlets relying on a "default collection" as provided by "[Get-TfsTeamProjectCollection](Get-TfsTeamProjectCollection) -Current" will no longer work after a call to this cmdlet, unless their -Collection argument is provided or a new call to [Connect-TfsTeamProjectCollection](Connect-TfsTeamProjectCollection) is made.

[Go to top](#top)

<a id="Parameters"></a>
### Parameters

| Parameter | Description |
| :--- | :--- |
| CommonParameters | This cmdlet supports the common parameters: -Verbose, -Debug, -ErrorAction, -ErrorVariable, -OutBuffer, and -OutVariable. For more information, see [About Common Parameter](https://technet.microsoft.com/en-us/library/hh847884.aspx) |

[Go to top](#top)




<a id="Examples"></a>
### Examples



[Go to top](#Top)

### Related Topics

[Go to top](#Top)

