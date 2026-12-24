## SYNOPSIS
Gets the SQL Server Reporting Services or Power BI Report Server setup
configuration from the Registry.

## SYNTAX

```
Get-SqlDscRSSetupConfiguration [[-InstanceName] <String>] [-RegistryOnly] [[-Property] <String[]>]
 [<CommonParameters>]
```

## DESCRIPTION
Gets the SQL Server Reporting Services and Power BI Report Server setup
configuration information from the Registry.
This includes information like
instance name, installation folder, service name, error dump directory,
customer feedback settings, error reporting settings, virtual root, configuration
file path, and various version information of the installed Reporting Services
instance.
By default, the command also queries the report server WMI
provider through CIM for edition and SharePoint integration information.

When no InstanceName is specified, it returns configuration information for all
installed Reporting Services instances.
Missing registry metadata is returned
as null.

## EXAMPLES

### EXAMPLE 1
```
Get-SqlDscRSSetupConfiguration
```

Returns configuration information about all SQL Server Reporting Services
and Power BI Report Server instances.

### EXAMPLE 2
```
Get-SqlDscRSSetupConfiguration -InstanceName 'SSRS'
```

Returns configuration information about the SQL Server Reporting Services
instance 'SSRS'.

### EXAMPLE 3
```
Get-SqlDscRSSetupConfiguration -InstanceName 'PBIRS'
```

Returns configuration information about the Power BI Report Server
instance 'PBIRS'.

### EXAMPLE 4
```
Get-SqlDscRSSetupConfiguration -InstanceName 'SSRS' -RegistryOnly
```

Get the registry settings for SSRS without querying the WMI provider.

### EXAMPLE 5
```
Get-SqlDscRSSetupConfiguration -RegistryOnly
```

Get the registry settings for all installed report server instances.

### EXAMPLE 6
```
Get-SqlDscRSSetupConfiguration -InstanceName 'SSRS' -Property 'ErrorDumpDirectory'
```

Get the log folder without reading other setup settings.

### EXAMPLE 7
```
Get-SqlDscRSSetupConfiguration -Property 'InstanceName', 'InstallFolder', 'EditionName'
```

Get the name, installation folder, and edition of each instance.

### EXAMPLE 8
```
Get-SqlDscRSSetupConfiguration -Property 'InstanceName', 'CurrentVersion' -RegistryOnly
```

Get the name and version of each instance from the registry.

### EXAMPLE 9
```
Get-SqlDscRSSetupConfiguration -InstanceName 'SSRS' -Property 'InstallFolder', 'EditionID' -RegistryOnly
```

Get the installation folder.
EditionID is null because RegistryOnly
skips the CIM query.

## PARAMETERS

### -InstanceName
Specifies the instance name to return configuration information for.
If not specified, configuration information for all Reporting Services
and Power BI Report Server instances will be returned.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Property
Specify one or more property names.
The command returns only the selected
properties in the order you specify.
Include InstanceName to identify
each instance.
If you omit this parameter, you get all properties.

The command reads only the settings it needs.
It reads CurrentVersion
to find the CIM provider for EditionID, EditionName, and
IsSharePointIntegrated.
Use RegistryOnly to skip that query.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RegistryOnly
Read only the registry to check an installation when the report server
WMI provider is unavailable.
The command skips the CIM query and returns
`$null` for `EditionID`, `EditionName`, and `IsSharePointIntegrated`.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None.
## OUTPUTS

### `PSCustomObject[]`
### Returns one setup object per matching instance. Each object contains
### all setup properties or only the properties that you select.
## NOTES

## RELATED LINKS




