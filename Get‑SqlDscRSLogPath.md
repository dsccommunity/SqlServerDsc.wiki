## SYNOPSIS
Gets the log file path for SQL Server Reporting Services or Power BI
Report Server.

## SYNTAX

### ByConfiguration (Default)
```
Get-SqlDscRSLogPath -Configuration <CimInstance> [<CommonParameters>]
```

### ByInstanceName
```
Get-SqlDscRSLogPath -InstanceName <String> [<CommonParameters>]
```

### BySetupConfiguration
```
Get-SqlDscRSLogPath -SetupConfiguration <Object> [<CommonParameters>]
```

## DESCRIPTION
Gets the log file folder path for SQL Server Reporting Services (SSRS)
or Power BI Report Server (PBIRS).
The returned path is the ErrorDumpDirectory
from the instance's setup configuration, which contains the LogFiles folder
where service logs, portal logs, and memory dumps are stored.

The command uses ErrorDumpDirectory if the input object includes it.
Otherwise, the command reads the path from the registry.
If a read
fails, the command reports the error and continues with the next input.

The returned path can be used with `Get-ChildItem` and `Get-Content` to
access and read the log files.

Common log file types in this folder:
- ReportingServicesService*.log - Web service activity logs
- RSPortal*.log - Portal access and activity logs
- SQLDumpr*.mdmp - Memory dumps for error analysis

## EXAMPLES

### EXAMPLE 1
```
Get-SqlDscRSLogPath -InstanceName 'SSRS'
```

Returns the log file folder path for the SQL Server Reporting Services
instance 'SSRS'.

### EXAMPLE 2
```
Get-SqlDscRSLogPath -InstanceName 'PBIRS'
```

Returns the log file folder path for the Power BI Report Server
instance 'PBIRS'.

### EXAMPLE 3
```
Get-SqlDscRSConfiguration -InstanceName 'SSRS' | Get-SqlDscRSLogPath
```

Gets the configuration for SSRS and pipes it to Get-SqlDscRSLogPath to
retrieve the log folder path.

### EXAMPLE 4
```
Get-SqlDscRSLogPath -InstanceName 'SSRS' | Get-ChildItem -Filter '*.log'
```

Gets the log path for SSRS and lists all .log files in that folder.

### EXAMPLE 5
```
$logPath = Get-SqlDscRSLogPath -InstanceName 'SSRS'
Get-ChildItem -Path $logPath -Filter 'ReportingServicesService*.log' |
    Sort-Object -Property LastWriteTime -Descending |
    Select-Object -First 1 |
    Get-Content -Tail 100
```

Gets the most recent web service log file and displays the last 100 lines.

### EXAMPLE 6
```
$setup = Get-SqlDscRSSetupConfiguration -InstanceName 'SSRS' -Property 'ErrorDumpDirectory'
Get-SqlDscRSLogPath -SetupConfiguration $setup
```

Get the log folder from the supplied setup properties.

### EXAMPLE 7
```
Get-SqlDscRSSetupConfiguration -Property 'ErrorDumpDirectory' | Get-SqlDscRSLogPath
```

Get the log folders for all instances with one setup query.

## PARAMETERS

### -Configuration
Supply the CIM instance from `Get-SqlDscRSConfiguration`.
The command
uses InstanceName to look up the log folder.

```yaml
Type: CimInstance
Parameter Sets: ByConfiguration
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -InstanceName
Specifies the name of the Reporting Services instance.
This is typically
'SSRS' for SQL Server Reporting Services or 'PBIRS' for Power BI Report
Server.
This parameter is mandatory when not passing a configuration object.

```yaml
Type: String
Parameter Sets: ByInstanceName
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SetupConfiguration
Supply a setup object from `Get-SqlDscRSSetupConfiguration`.
Include
ErrorDumpDirectory to reuse the path or InstanceName to look it up.

```yaml
Type: Object
Parameter Sets: BySetupConfiguration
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

### `System.Management.Automation.PSCustomObject`
### Accepts a setup configuration from `Get-SqlDscRSSetupConfiguration`.
### `Microsoft.Management.Infrastructure.CimInstance`
### Accepts MSReportServer_ConfigurationSetting CIM instance via pipeline.
## OUTPUTS

### `System.String`
### Returns the path to the log files folder for the specified Reporting
### Services instance.
## NOTES

## RELATED LINKS




