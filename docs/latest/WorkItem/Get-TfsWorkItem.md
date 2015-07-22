# Get-TfsWorkItem

Gets one or more work items

## Syntax
```powershell
Get-TfsWorkItem [-WorkItem] <Object> -AsOf <DateTime> [-Project <Object>] [-Macros <Hashtable>] [-Collection <Object>] [<CommonParameters>]

Get-TfsWorkItem [-WorkItem] <Object> [-Revision <Int32>] [-Project <Object>] [-Macros <Hashtable>] [-Collection <Object>] [<CommonParameters>]

Get-TfsWorkItem -Query <String> [-Project <Object>] [-Macros <Hashtable>] [-Collection <Object>] [<CommonParameters>]

Get-TfsWorkItem -QueryName <String> [-Project <Object>] [-Macros <Hashtable>] [-Collection <Object>] [<CommonParameters>]

Get-TfsWorkItem -FreeText <String> [-Project <Object>] [-Macros <Hashtable>] [-Collection <Object>] [<CommonParameters>]

Get-TfsWorkItem -Where <String[]> [-Project <Object>] [-Macros <Hashtable>] [-Collection <Object>] [<CommonParameters>]
```

## Description


## Parameters
### -WorkItem &lt;Object&gt;

```
Required?                    true
Position?                    1
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -Revision &lt;Int32&gt;

```
Required?                    false
Position?                    named
Default value                0
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -AsOf &lt;DateTime&gt;

```
Required?                    true
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -Query &lt;String&gt;

```
Required?                    true
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -QueryName &lt;String&gt;

```
Required?                    true
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -FreeText &lt;String&gt;

```
Required?                    true
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -Where &lt;String[]&gt;

```
Required?                    true
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -Project &lt;Object&gt;

```
Required?                    false
Position?                    named
Default value
Accept pipeline input?       true (ByValue)
Accept wildcard characters?  false
```
 
### -Macros &lt;Hashtable&gt;

```
Required?                    false
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -Collection &lt;Object&gt;

```
Required?                    false
Position?                    named
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```

## Examples

## Notes


## PowerShell Pipeline

### Inputs


### Outputs


