## SYNOPSIS
Sets the service account for SQL Server Reporting Services.

## SYNTAX

```
Set-SqlDscRSServiceAccount [-Configuration] <Object> [-Credential] <PSCredential> [-UseBuiltInAccount]
 [-RestartService] [-PassThru] [-Force] [-SuppressUrlReservationWarning] 
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Sets the Windows service account for SQL Server Reporting Services or
Power BI Report Server by calling the `SetWindowsServiceIdentity`
method on the `MSReportServer_ConfigurationSetting` CIM instance.

This command changes the Windows service account that the Reporting
Services service runs under.
Sets file permissions on files and folders
in the report server installation directory.
The account requires
LogonAsService rights in Windows, the specified account will be granted
this right.

The configuration CIM instance can be obtained using the
`Get-SqlDscRSConfiguration` command and passed via the pipeline.

## EXAMPLES

### EXAMPLE 1
```
$credential = Get-Credential
Get-SqlDscRSConfiguration -InstanceName 'SSRS' | Set-SqlDscRSServiceAccount -Credential $credential -RestartService
```

Sets the service account for Reporting Services and restarts the service.

### EXAMPLE 2
```
$credential = New-Object System.Management.Automation.PSCredential('NT AUTHORITY\NetworkService', (New-Object System.Security.SecureString))
Get-SqlDscRSConfiguration -InstanceName 'SSRS' | Set-SqlDscRSServiceAccount -Credential $credential -UseBuiltInAccount -Force
```

Sets the service account to NetworkService without confirmation.

### EXAMPLE 3
```
$credential = Get-Credential
Get-SqlDscRSConfiguration -InstanceName 'SSRS' | Set-SqlDscRSServiceAccount -Credential $credential -PassThru
```

Sets the service account and returns the configuration CIM instance.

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

### -Credential
Specifies the credentials for the new service account.
The username
should be in the format 'DOMAIN\Username' for domain accounts or
'Username' for local accounts.

```yaml
Type: PSCredential
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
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
If specified, returns the configuration CIM instance after setting
the service account and completing the restart, if requested.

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

### -RestartService
If specified, restarts the Reporting Services service after changing
the service account.
The service must be restarted for the change to
take effect.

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

### -SuppressUrlReservationWarning
If specified, suppresses the warning message about URL reservations
needing to be updated when the service account changes.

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

### -UseBuiltInAccount
Indicates that the account specified is a built-in Windows account
such as 'NT AUTHORITY\NetworkService' or 'NT AUTHORITY\LocalSystem'.
When this switch is used, only the username portion of the Credential
is used and the password is ignored.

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
The Reporting Services service must be restarted for the change to take
effect.
Use the -RestartService parameter or manually restart the service.

URL reservations are created for the current service account.
Changing the service account requires updating all URL
reservations.

## RELATED LINKS

[https://docs.microsoft.com/en-us/sql/reporting-services/wmi-provider-library-reference/configurationsetting-method-setwindowsserviceidentity](https://docs.microsoft.com/en-us/sql/reporting-services/wmi-provider-library-reference/configurationsetting-method-setwindowsserviceidentity)





