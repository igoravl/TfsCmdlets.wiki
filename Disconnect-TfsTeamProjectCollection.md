<a id="top"></a>
## Disconnect-TfsTeamProjectCollection
Disconnects from the currently connected team project collection.



<a id="Syntax"></a>
### Syntax

```PowerShell
Disconnect-TfsTeamProjectCollection [<CommonParameters>]
```

### Index

[Detailed Description](#Description) | [Parameters](#Parameters) | [Inputs](#Inputs) | [Outputs](#Outputs) | [Related Topics](#RelatedTopics)

<a id="Description"></a>
### Detailed Description 

The Disconnect-TfsTeamProjectCollection cmdlet removes the global variable set by [Connect-TfsTeamProjectCollection](Connect-TfsTeamProjectCollection). Therefore, cmdlets relying on a "default collection" as provided by "[Get-TfsTeamProjectCollection](Get-TfsTeamProjectCollection) -Current" will no longer work after a call to this cmdlet, unless their -Collection argument is provided or a new call to [Connect-TfsTeamProjectCollection](Connect-TfsTeamProjectCollection) is made.

[Go to top](#top)

<a id="Parameters"></a>
### Parameters



[Go to top](#top)

<a id="Inputs"></a>
### Inputs
The input type is the type of the objects that you can pipe to the cmdlet.

* [System.Object](https://msdn.microsoft.com/en-us/library/System.Object)
  You can pipe bla to Disconnect-TfsTeamProjectCollection

[Go to top](#Top)

<a id="Outputs"></a>
### Outputs
The output type is the type of the objects that the cmdlet emits.

[Go to top](#Top)



### Related Topics

[Go to top](#Top)

