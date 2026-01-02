## SYNOPSIS
Disables secure connection for SQL Server Reporting Services.

## SYNTAX

```
Disable-SqlDscRsSecureConnection [-Configuration] <Object> [-PassThru] [-Force]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Disables secure connection (TLS/SSL) for SQL Server Reporting Services
or Power BI Report Server by setting the secure connection level to 0.

This command calls the `SetSecureConnectionLevel` method on the
`MSReportServer_ConfigurationSetting` CIM instance with a level value
of 0, which disables the secure connection requirement for connections
to the Reporting Services web service and portal.

The configuration CIM instance can be obtained using the
`Get-SqlDscRSConfiguration` command and passed via the pipeline.

## EXAMPLES

### EXAMPLE 1
```
Get-SqlDscRSConfiguration -InstanceName 'SSRS' | Disable-SqlDscRsSecureConnection
```

Disables secure connection for the SSRS instance by piping the configuration
from `Get-SqlDscRSConfiguration`.

### EXAMPLE 2
```
$config = Get-SqlDscRSConfiguration -InstanceName 'SSRS'
Disable-SqlDscRsSecureConnection -Configuration $config
```

Disables secure connection for the SSRS instance by passing the
configuration as a parameter.

### EXAMPLE 3
```
Get-SqlDscRSConfiguration -InstanceName 'SSRS' | Disable-SqlDscRsSecureConnection -PassThru
```

Disables secure connection for the SSRS instance and returns the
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
If specified, returns the configuration CIM instance after disabling
secure connection.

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
The Reporting Services service may need to be restarted for the change
to take effect.

## RELATED LINKS

[https://docs.microsoft.com/en-us/sql/reporting-services/wmi-provider-library-reference/configurationsetting-method-setsecureconnectionlevel](https://docs.microsoft.com/en-us/sql/reporting-services/wmi-provider-library-reference/configurationsetting-method-setsecureconnectionlevel)





