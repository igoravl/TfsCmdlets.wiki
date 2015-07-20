## TfsCmdlets (version 1.0.0-alpha1) ##
PowerShell Cmdlets for Team Foundation Server and Visual Studio Online

### [Administration](Admin) ###

- [Get-TfsInstallationPath](Admin/Get-TfsInstallationPath)
Get-TfsInstallationPath [[-Computer] <string>] [[-Component] <string>] [[-Version] <string>] [[-Credential] <pscredential>] [<CommonParameters>]

### [Areas and Iterations](AreaIteration) ###

- [Get-TfsArea](AreaIteration/Get-TfsArea)
Get an specific Area of one Team Project.
- [Get-TfsIteration](AreaIteration/Get-TfsIteration)
Get an specific Iteration of one Team Project.
- [Move-TfsArea](AreaIteration/Move-TfsArea)
Move-TfsArea [-Area] <Object> [[-Destination] <Object>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]
- [Move-TfsIteration](AreaIteration/Move-TfsIteration)
Move-TfsIteration [-Iteration] <Object> [[-Destination] <Object>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]
- [New-TfsArea](AreaIteration/New-TfsArea)
Create a new Area on Team Project.
- [New-TfsIteration](AreaIteration/New-TfsIteration)
Create a new Iteration on Team Project.
- [Remove-TfsArea](AreaIteration/Remove-TfsArea)
Remove-TfsArea [-Area] <Object> [[-MoveTo] <Object>] [-Project <Object>] [-Collection <Object>] [-WhatIf] [-Confirm] [<CommonParameters>]
- [Remove-TfsIteration](AreaIteration/Remove-TfsIteration)
Remove-TfsIteration [-Iteration] <Object> [[-MoveTo] <Object>] [-Project <Object>] [-Collection <Object>] [-WhatIf] [-Confirm] [<CommonParameters>]
- [Rename-TfsArea](AreaIteration/Rename-TfsArea)
Rename-TfsArea [-Area] <Object> [[-NewName] <string>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]
- [Rename-TfsIteration](AreaIteration/Rename-TfsIteration)
Rename-TfsIteration [-Iteration] <Object> [[-NewName] <string>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]
- [Set-TfsArea](AreaIteration/Set-TfsArea)
Set-TfsArea [-Area] <Object> [-NewName <string>] [-MoveBy <int>] [-Project <Object>] [-Collection <Object>] [<CommonParameters>]
- [Set-TfsIteration](AreaIteration/Set-TfsIteration)
Set Iteration Dates of an specific Iteration of one Team Project.

### [Configuration Server](ConfigServer) ###

- [Get-TfsConfigurationServer](ConfigServer/Get-TfsConfigurationServer)
Get-TfsConfigurationServer [[-Server] <Object>] [[-Credential] <pscredential>] [<CommonParameters>]
- [Get-TfsConfigurationServerConnectionString](ConfigServer/Get-TfsConfigurationServerConnectionString)
Get-TfsConfigurationServerConnectionString [[-Computer] <string>] [[-Version] <string>] [[-Credential] <pscredential>] [<CommonParameters>]
- [Get-TfsRegisteredConfigurationServer](ConfigServer/Get-TfsRegisteredConfigurationServer)
Get-TfsRegisteredConfigurationServer [[-Name] <string>] [<CommonParameters>]

### [Connection](Connection) ###

- [Connect-TfsConfigurationServer](Connection/Connect-TfsConfigurationServer)
Connects to a Team Foundation Server configuration server.
- [Connect-TfsTeamProject](Connection/Connect-TfsTeamProject)
Connect-TfsTeamProject [-Project] <Object> [-Collection <Object>] [-Credential <pscredential>] [-Passthru] [<CommonParameters>]
- [Connect-TfsTeamProjectCollection](Connection/Connect-TfsTeamProjectCollection)
Connects to a TFS Team Project Collection.
- [Disconnect-TfsConfigurationServer](Connection/Disconnect-TfsConfigurationServer)
Disconnect-TfsConfigurationServer
- [Disconnect-TfsTeamProject](Connection/Disconnect-TfsTeamProject)
Disconnect-TfsTeamProject
- [Disconnect-TfsTeamProjectCollection](Connection/Disconnect-TfsTeamProjectCollection)
Disconnects from the currently connected TFS Team Project Collection

### [Global Lists](GlobalList) ###

- [Export-TfsGlobalList](GlobalList/Export-TfsGlobalList)
Export-TfsGlobalList [[-Name] <string>] [[-Collection] <Object>] [<CommonParameters>]
- [Get-TfsGlobalList](GlobalList/Get-TfsGlobalList)
Get-TfsGlobalList [[-Name] <string>] [[-Collection] <Object>] [<CommonParameters>]
- [Import-TfsGlobalList](GlobalList/Import-TfsGlobalList)
Import-TfsGlobalList [-Xml] <xml> [[-Collection] <Object>] [<CommonParameters>]
- [New-TfsGlobalList](GlobalList/New-TfsGlobalList)
New-TfsGlobalList [-Name] <string> [-Items] <string[]> [[-Collection] <Object>] [-Force] [<CommonParameters>]
- [Remove-TfsGlobalList](GlobalList/Remove-TfsGlobalList)
Remove-TfsGlobalList [[-Name] <string>] [[-Collection] <Object>] [-WhatIf] [-Confirm] [<CommonParameters>]
- [Set-TfsGlobalList](GlobalList/Set-TfsGlobalList)
Set-TfsGlobalList -Name <string> [-Add <string[]>] [-Remove <string[]>] [-Force] [-Collection <Object>] [<CommonParameters>]

Set-TfsGlobalList -Name <string> -NewName <string> [-Collection <Object>] [<CommonParameters>]

### [Git Repositories](Git) ###

- [New-TfsGitRepository](Git/New-TfsGitRepository)
New-TfsGitRepository [-ProjectName] <string> [-Name] <string> [<CommonParameters>]

### [Process Templates](ProcessTemplate) ###

- [Export-TfsProcessTemplate](ProcessTemplate/Export-TfsProcessTemplate)
Export-TfsProcessTemplate [[-Process] <Object>] -DestinationPath <string> [-NewName <string>] [-NewDescription <string>] [-Collection <TfsTeamProjectCollection>] [<CommonParameters>]
- [Get-TfsProcessTemplate](ProcessTemplate/Get-TfsProcessTemplate)
Get-TfsProcessTemplate [[-Name] <string>] [-Collection <Object>] [<CommonParameters>]

### [Teams](Team) ###

- [Add-TfsTeamField](Team/Add-TfsTeamField)
Add-TfsTeamField [-TfsCollection] <TfsTeamProjectCollection> [-TfsTeamProject] <ProjectInfo> [-TfsTeam] <TeamFoundationTeam> [-TeamFieldValue] <string> [<CommonParameters>]
- [Get-TfsTeam](Team/Get-TfsTeam)
Get-TfsTeam [-ProjectName] <string> [-Name] <string> [<CommonParameters>]
- [Get-TfsTeamSettingsConfigurationService](Team/Get-TfsTeamSettingsConfigurationService)
Get-TfsTeamSettingsConfigurationService [[-TfsCollection] <TfsTeamProjectCollection>]
- [New-TfsTeam](Team/New-TfsTeam)
New-TfsTeam [-Name] <string> [-Project] <string> [[-Description] <string>] [[-Picture] <string>] [[-WorkingDays] <DayOfWeek[]>] [[-Collection] <TfsTeamProjectCollection>] [-ShowBugsInBacklog] [-Default] [<CommonParameters>]
- [Remove-TfsTeam](Team/Remove-TfsTeam)
Remove-TfsTeam
- [Set-TfsTeam](Team/Set-TfsTeam)
Set-TfsTeam [-ProjectName] <string> [-Name] <string> [[-NewName] <string>] [[-Description] <string>] [[-Picture] <string>] [[-WorkingDays] <DayOfWeek[]>] [-ShowBugsInBacklog] [<CommonParameters>]

### [Team Projects](TeamProject) ###

- [Get-TfsTeamProject](TeamProject/Get-TfsTeamProject)
Gets a TFS Team Project.

### [Team Project Collections](TeamProjectCollection) ###

- [Dismount-TfsTeamProjectCollection](TeamProjectCollection/Dismount-TfsTeamProjectCollection)
Dismount-TfsTeamProjectCollection [-Collection] <Object> [-Server <Object>] [-Reason <string>] [-Timeout <timespan>] [-Credential <pscredential>] [-WhatIf] [-Confirm] [<CommonParameters>]
- [Get-TfsRegisteredTeamProjectCollection](TeamProjectCollection/Get-TfsRegisteredTeamProjectCollection)

- [Get-TfsTeamProjectCollection](TeamProjectCollection/Get-TfsTeamProjectCollection)
Gets a TFS Team Project Collection.
- [Mount-TfsTeamProjectCollection](TeamProjectCollection/Mount-TfsTeamProjectCollection)
Mount-TfsTeamProjectCollection [-Name] <string> -DatabaseServer <string> -DatabaseName <string> [-Description <string>] [-InitialState <string>] [-Clone] [-PollingInterval <int>] [-Timeout <timespan>] [-Server <Object>] [-Credential <pscredential>] [<CommonParameters>]

Mount-TfsTeamProjectCollection [-Name] <string> -ConnectionString <string> [-Description <string>] [-InitialState <string>] [-Clone] [-PollingInterval <int>] [-Timeout <timespan>] [-Server <Object>] [-Credential <pscredential>] [<CommonParameters>]
- [New-TfsTeamProjectCollection](TeamProjectCollection/New-TfsTeamProjectCollection)
New-TfsTeamProjectCollection [-Name] <string> -DatabaseServer <string> [-Description <string>] [-DatabaseName <string>] [-Default] [-UseExistingDatabase] [-InitialState <string>] [-PollingInterval <int>] [-Timeout <timespan>] [-Server <Object>] [-Credential <pscredential>] [<CommonParameters>]

New-TfsTeamProjectCollection [-Name] <string> -ConnectionString <string> [-Description <string>] [-Default] [-UseExistingDatabase] [-InitialState <string>] [-PollingInterval <int>] [-Timeout <timespan>] [-Server <Object>] [-Credential <pscredential>] [<CommonParameters>]
- [Remove-TfsTeamProjectCollection](TeamProjectCollection/Remove-TfsTeamProjectCollection)
Remove-TfsTeamProjectCollection [-Collection] <Object> [-Server <Object>] [-Timeout <timespan>] [-Credential <pscredential>] [-WhatIf] [-Confirm] [<CommonParameters>]
- [Start-TfsTeamProjectCollection](TeamProjectCollection/Start-TfsTeamProjectCollection)
Start-TfsTeamProjectCollection [-Collection] <Object> [-Server <Object>] [-Credential <pscredential>] [<CommonParameters>]

### [WorkItem](WorkItem) ###

- [Export-TfsWorkItemType](WorkItem/Export-TfsWorkItemType)
Exports a work item type on XML format.
- [Get-TfsWorkItem](WorkItem/Get-TfsWorkItem)
Gets one or more work items
- [Get-TfsWorkItemType](WorkItem/Get-TfsWorkItemType)
Shows information about Work Item Types.
- [Import-TfsWorkItemType](WorkItem/Import-TfsWorkItemType)
This cmdlet imports a work item type XML definition file into a team project on a Team Foundation Server.
If a work item type with the same name already exists, the new work item type definition will overwrite the existing definition.
If the work item type does not already exist, a new work item type will be created..
- [New-TfsWorkItem](WorkItem/New-TfsWorkItem)
Specifies that a new work item of the type entered be created. The object WorkItem of the new work item is displayed.
- [Remove-TfsWorkItem](WorkItem/Remove-TfsWorkItem)
Remove-TfsWorkItem [-WorkItem] <Object> [-Collection <Object>] [-WhatIf] [-Confirm] [<CommonParameters>]

### [XAML Builds](XamlBuild) ###

- [Get-TfsXamlBuildAgent](XamlBuild/Get-TfsXamlBuildAgent)
Get-TfsXamlBuildAgent [[-BuildController] <Object>] [-Collection <Object>] [<CommonParameters>]
- [Get-TfsXamlBuildController](XamlBuild/Get-TfsXamlBuildController)
Get-TfsXamlBuildController [[-BuildController] <Object>] [-Collection <Object>] [<CommonParameters>]
- [Get-TfsXamlBuildDefinition](XamlBuild/Get-TfsXamlBuildDefinition)
Gets all queued builds
- [Get-TfsXamlBuildQueue](XamlBuild/Get-TfsXamlBuildQueue)
Gets all queued builds
- [New-TfsBuildService](XamlBuild/New-TfsBuildService)
Sets up an additional build service in the current computer Sets up an additional build service in the current computer
- [Start-TfsXamlBuild](XamlBuild/Start-TfsXamlBuild)
Queues a new XAML Build.
