## SYNOPSIS
Initializes SQL Server Reporting Services.

## SYNTAX

```
Initialize-SqlDscRS [-Configuration] <Object> [-PassThru] [-Force] 
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Initializes SQL Server Reporting Services or Power BI Report Server
by calling the `InitializeReportServer` method on the
`MSReportServer_ConfigurationSetting` CIM instance.

This command initializes the report server with the current
configuration settings.
The report server must have a database
connection configured before initialization.

The configuration CIM instance can be obtained using the
`Get-SqlDscRSConfiguration` command and passed via the pipeline.

## EXAMPLES

### EXAMPLE 1
```
Get-SqlDscRSConfiguration -InstanceName 'SSRS' | Initialize-SqlDscRS
```

Initializes the Reporting Services instance 'SSRS'.

### EXAMPLE 2
```
Get-SqlDscRSConfiguration -InstanceName 'SSRS' | Initialize-SqlDscRS -Force
```

Initializes the Reporting Services instance without confirmation.

### EXAMPLE 3
```
Get-SqlDscRSConfiguration -InstanceName 'SSRS' | Initialize-SqlDscRS -PassThru
```

Initializes the Reporting Services instance and returns the
configuration CIM instance.

## PARAMETERS

### -Configuration
Specifies the `MSReportServer_ConfigurationSetting` CIM instance for
the Reporting Services instance.
This can be obtained using the
`Get-SqlDscRSConfiguration` command.
This parameter accepts pipeline
input.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Force
If specified, suppresses the confirmation prompt.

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

### -PassThru
If specified, returns the configuration CIM instance after
initialization.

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

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### `Microsoft.Management.Infrastructure.CimInstance`
### Accepts MSReportServer_ConfigurationSetting CIM instance via pipeline.
## OUTPUTS

### None. By default, this command does not generate any output.
### `Microsoft.Management.Infrastructure.CimInstance`
### When PassThru is specified, returns the MSReportServer_ConfigurationSetting
### CIM instance.
## NOTES
The report server database must be configured before calling this
command.
Use `Set-SqlDscRSDatabaseConnection` to configure the
database connection first.

The Reporting Services service may need to be restarted after
initialization.

## RELATED LINKS

[https://docs.microsoft.com/en-us/sql/reporting-services/wmi-provider-library-reference/configurationsetting-method-initializereportserver](https://docs.microsoft.com/en-us/sql/reporting-services/wmi-provider-library-reference/configurationsetting-method-initializereportserver)





