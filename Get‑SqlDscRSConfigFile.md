## SYNOPSIS
Gets the RsReportServer.config configuration file as an XML object.

## SYNTAX

### ByInstanceName (Default)
```
Get-SqlDscRSConfigFile -InstanceName <String> [<CommonParameters>]
```

### ByConfiguration
```
Get-SqlDscRSConfigFile -SetupConfiguration <Object> [<CommonParameters>]
```

### ByPath
```
Get-SqlDscRSConfigFile -Path <String> [<CommonParameters>]
```

## DESCRIPTION
Gets the RsReportServer.config configuration file for SQL Server
Reporting Services (SSRS) or Power BI Report Server (PBIRS) as an
XML document object.
This allows programmatic access to configuration
settings using standard XML navigation or XPath queries.

Use InstanceName to look up the file path in the registry.
If you
already have the setup configuration, use SetupConfiguration to read
the file without another registry lookup.
Use Path to specify the
file directly.

## EXAMPLES

### EXAMPLE 1
```
Get-SqlDscRSConfigFile -InstanceName 'SSRS'
```

Returns the rsreportserver.config file content as an XML object for
the SSRS instance.

### EXAMPLE 2
```
Get-SqlDscRSConfigFile -InstanceName 'PBIRS'
```

Returns the rsreportserver.config file content as an XML object for
the Power BI Report Server instance.

### EXAMPLE 3
```
$setup = Get-SqlDscRSSetupConfiguration -InstanceName 'SSRS' -Property 'InstanceName', 'ConfigFilePath'
Get-SqlDscRSConfigFile -SetupConfiguration $setup
```

Read the SSRS configuration file as XML using the path in the setup object.

### EXAMPLE 4
```
Get-SqlDscRSSetupConfiguration -Property 'InstanceName', 'ConfigFilePath' |
    Get-SqlDscRSConfigFile
```

Read the configuration file for each installed report server instance.

### EXAMPLE 5
```
Get-SqlDscRSConfigFile -Path 'C:\Backup\rsreportserver.config'
```

Reads the configuration file from the specified path.

### EXAMPLE 6
```
$config = Get-SqlDscRSConfigFile -InstanceName 'SSRS'
$config.Configuration.Service.IsSchedulingService
```

Gets the config file and accesses the scheduling service setting directly
using dot notation.

### EXAMPLE 7
```
$config = Get-SqlDscRSConfigFile -InstanceName 'SSRS'
$config.SelectSingleNode('//Authentication/AuthenticationTypes')
```

Uses XPath to query the authentication types configuration section.

### EXAMPLE 8
```
$config = Get-SqlDscRSConfigFile -InstanceName 'SSRS'
$config.SelectNodes('//Extension[@Name]') | ForEach-Object { $_.Name }
```

Uses XPath to list all extension names defined in the configuration.

### EXAMPLE 9
```
$config = Get-SqlDscRSConfigFile -InstanceName 'SSRS'
$config.Configuration.URLReservations.Application |
    Where-Object { $_.Name -eq 'ReportServerWebService' } |
    Select-Object -ExpandProperty URLs
```

Gets the URL reservations for the Report Server Web Service application.

### EXAMPLE 10
```
$config = Get-SqlDscRSConfigFile -InstanceName 'SSRS'
$smtpServer = $config.SelectSingleNode('//RSEmailDPConfiguration/SMTPServer')
if ($smtpServer) { $smtpServer.InnerText }
```

Uses XPath to retrieve the SMTP server configuration for email delivery.

## PARAMETERS

### -InstanceName
Specifies the name of the Reporting Services instance.
This is typically
'SSRS' for SQL Server Reporting Services or 'PBIRS' for Power BI Report
Server.
This parameter is mandatory when not passing a configuration object
or a direct path.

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

### -Path
Specifies the direct path to the RsReportServer.config file.
Use this
parameter to read configuration files from non-standard locations or
backup copies.

```yaml
Type: String
Parameter Sets: ByPath
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SetupConfiguration
Supply a setup configuration from `Get-SqlDscRSSetupConfiguration`.
The command reads the file at ConfigFilePath and uses InstanceName
in diagnostic messages.
This parameter accepts pipeline input.

```yaml
Type: Object
Parameter Sets: ByConfiguration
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

### `System.Object`
### Accepts the setup configuration object from `Get-SqlDscRSSetupConfiguration` via
### pipeline.
## OUTPUTS

### `System.Xml.XmlDocument`
### Returns the configuration file content as an XML document object.
## NOTES
For more information about the RsReportServer.config configuration file,
see the Microsoft documentation:
https://learn.microsoft.com/en-us/sql/reporting-services/report-server/rsreportserver-config-configuration-file

## RELATED LINKS




