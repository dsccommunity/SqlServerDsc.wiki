## SYNOPSIS
Sets the URL reservations for a SQL Server Reporting Services or Power BI
Report Server application to the specified list.

## SYNTAX

```
Set-SqlDscRSUrlReservation [-Configuration] <Object> [-Application] <String> [-UrlString] <String[]>
 [[-Lcid] <Int32>] [-PassThru] [-Force] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
The `Set-SqlDscRSUrlReservation` command ensures that only the specified
URL reservations exist for the given application.
It removes any existing
URL reservations that are not in the specified list and adds any URLs that
are not currently reserved.

This command uses the `Get-SqlDscRSUrlReservation`, `Add-SqlDscRSUrlReservation`,
and `Remove-SqlDscRSUrlReservation` commands internally.

## EXAMPLES

### EXAMPLE 1
```
$config = Get-SqlDscRSConfiguration -InstanceName 'SSRS'
$config | Set-SqlDscRSUrlReservation -Application 'ReportServerWebService' -UrlString 'http://+:80', 'https://+:443' -Force
```

Sets the URL reservations for the ReportServerWebService application to
only 'http://+:80' and 'https://+:443'.
Any other existing reservations
for this application will be removed.

### EXAMPLE 2
```
$config = Get-SqlDscRSConfiguration -InstanceName 'PBIRS'
$config | Set-SqlDscRSUrlReservation -Application 'ReportServerWebApp' -UrlString 'http://+:80' -Force -PassThru
```

Sets the URL reservations for the ReportServerWebApp application on a
Power BI Report Server instance and returns the configuration object.

## PARAMETERS

### -Application
Specifies the Reporting Services application for which to set URL reservations.
Valid values are: ReportServerWebService, ReportServerWebApp, ReportManager.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Configuration
Specifies the Reporting Services configuration CIM instance.
This is typically
obtained by calling the `Get-SqlDscRSConfiguration` command.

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

### -Lcid
Specifies the locale identifier (LCID) for the URL reservation.
If not
specified, the operating system language code is used.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
If specified, returns the Reporting Services configuration CIM instance.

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

### -UrlString
Specifies one or more URL strings to reserve.
Any existing URL reservations
for the application that are not in this list will be removed.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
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

### Microsoft.Management.Infrastructure.CimInstance
### Accepts a CIM instance for the Reporting Services configuration from the
### pipeline.
## OUTPUTS

### None by default.
### Microsoft.Management.Infrastructure.CimInstance
### If `-PassThru` is specified, returns the Reporting Services configuration
### CIM instance.
## NOTES
This command calls the ReserveUrl and RemoveURL methods on the
MSReportServer_ConfigurationSetting CIM class.

## RELATED LINKS

[Get-SqlDscRSUrlReservation]()

[Add-SqlDscRSUrlReservation]()

[Remove-SqlDscRSUrlReservation]()

[https://docs.microsoft.com/en-us/sql/reporting-services/wmi-provider-library-reference/configurationsetting-method-reserveurl](https://docs.microsoft.com/en-us/sql/reporting-services/wmi-provider-library-reference/configurationsetting-method-reserveurl)

[https://docs.microsoft.com/en-us/sql/reporting-services/wmi-provider-library-reference/configurationsetting-method-removeurl](https://docs.microsoft.com/en-us/sql/reporting-services/wmi-provider-library-reference/configurationsetting-method-removeurl)





