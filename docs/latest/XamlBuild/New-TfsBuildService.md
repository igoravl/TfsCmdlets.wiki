# New-TfsBuildService C:\Users\Igor.Abade\OneDrive\Bin\New-TfsBuildService.ps1

Sets up an additional build service in the current computer Sets up an additional build service in the current computer

## Syntax
```powershell
New-TfsBuildService [-CollectionName] <String> [[-BuildServiceName] <String>] [[-ComputerName] <String>] [[-Port] <Int32>] [-ServiceCredential] <PSCredential> [-Force] [<CommonParameters>]



C:\Users\Igor.Abade\OneDrive\Bin\New-TfsBuildService.ps1 [-TeamProjectCollectionName] <String> [[-TeamFoundationServerVersion] <Int32>] [[-TfsInstallationPath] <String>] [[-BuildServiceName] <String>] [<CommonParameters>]
```

## Description
In Team Foundation Server, the Build Service is a Windows Service that is associated with a particular TFS Team Project Collection (since 2010). 

Each Build Service support zero to one (0..1) Build Controllers and zero to n (0..n) Build Agents. 

Each Build Agent is associated to a specific Build Controller but an Agent and its corresponding Controller donï¿½t need to be on the same machine. 

This topology lets you configure a continuous integration build that queues its builds on the Build Controller youï¿½ve specified which then farms out the heavy lifting to any of the n agents it manages. This gives you an easy way to load balance your builds across a set of machines.

There is a potential down-side, however, in that each build service can only service one particular project collection and you cannot install more than one build service in any given computer.

This script allows you work around that limitation, setting up more than one build service in the same machine.

In Team Foundation Server, the Build Service is a Windows Service that is associated with a particular TFS Team Project Collection (since 2010). 

Each Build Service support zero to one (0..1) Build Controllers and zero to n (0..n) Build Agents. 

Each Build Agent is associated to a specific Build Controller but an Agent and its corresponding Controller don’t need to be on the same machine. 

This topology lets you configure a continuous integration build that queues its builds on the Build Controller you’ve specified which then farms out the heavy lifting to any of the n agents it manages. This gives you an easy way to load balance your builds across a set of machines.

There is a potential down-side, however, in that each build service can only service one particular project collection and you cannot install more than one build service in any given computer.

This script allows you work around that limitation, setting up more than one build service in the same machine.

IMPORTANT: This is not supported and should not be used in production environments.

## Parameters
### -CollectionName &lt;String&gt;

```
Required?                    true
Position?                    1
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -BuildServiceName &lt;String&gt;

```
Required?                    false
Position?                    2
Default value                TFSBuildServiceHost.2013
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -ComputerName &lt;String&gt;

```
Required?                    false
Position?                    3
Default value                $env:COMPUTERNAME
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -Port &lt;Int32&gt;

```
Required?                    false
Position?                    4
Default value                9191
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -ServiceCredential &lt;PSCredential&gt;

```
Required?                    true
Position?                    5
Default value                (Get-Credential)
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -Force &lt;SwitchParameter&gt;

```
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -TeamProjectCollectionName &lt;String&gt;

```
Required?                    true
Position?                    1
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -TeamFoundationServerVersion &lt;Int32&gt;

```
Required?                    false
Position?                    2
Default value                2013
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -TfsInstallationPath &lt;String&gt;

```
Required?                    false
Position?                    3
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -BuildServiceName &lt;String&gt;

```
Required?                    false
Position?                    4
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```

## Examples

## Notes
This is not supported and should not be used in production environments.

## PowerShell Pipeline

### Inputs


### Outputs




