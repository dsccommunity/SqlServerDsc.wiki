## SYNOPSIS
Gets the Reporting Services web portal application name based on version.

## SYNTAX

### ByVersion (Default)
```
Get-SqlDscRSWebPortalApplicationName -Version <Version> 
 [<CommonParameters>]
```

### BySetupConfiguration
```
Get-SqlDscRSWebPortalApplicationName [-SetupConfiguration] <Object> 
 [<CommonParameters>]
```

## DESCRIPTION
Gets the Reporting Services web portal application name based on the SQL
Server major version.
SQL Server 2016 (version 13) and later use
'ReportServerWebApp', while earlier versions use 'ReportManager'.

Supply a version from `Get-SqlDscRSVersion` or a setup object
that includes CurrentVersion.

See more information at:
https://docs.microsoft.com/en-us/sql/reporting-services/breaking-changes-in-sql-server-reporting-services-in-sql-server-2016

## EXAMPLES

### EXAMPLE 1
```
$version = Get-SqlDscRSVersion -InstanceName 'SSRS'
Get-SqlDscRSWebPortalApplicationName -Version $version
```

Get the web portal application name using a known version.

### EXAMPLE 2
```
Get-SqlDscRSVersion -InstanceName 'SSRS' | Get-SqlDscRSWebPortalApplicationName
```

Get the web portal application name for the installed report server.

### EXAMPLE 3
```
Get-SqlDscRSSetupConfiguration -InstanceName 'SSRS' -Property 'CurrentVersion' |
    Get-SqlDscRSWebPortalApplicationName
```

Returns 'ReportServerWebApp' or 'ReportManager' based on the SQL Server
version, using pipeline input from the setup configuration object.

## PARAMETERS

### -SetupConfiguration
Supply a setup object from `Get-SqlDscRSSetupConfiguration` that
includes CurrentVersion.

```yaml
Type: Object
Parameter Sets: BySetupConfiguration
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Version
Supply the report server version from `Get-SqlDscRSVersion`.

```yaml
Type: Version
Parameter Sets: ByVersion
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### `System.Version`
### Accepts the report server version via the pipeline.
### `System.Management.Automation.PSCustomObject`
### Accepts setup configuration object via pipeline.
## OUTPUTS

### `System.String`
### Returns either 'ReportServerWebApp' for SQL Server 2016 and later,
### or 'ReportManager' for earlier versions.
## NOTES

## RELATED LINKS




