## SYNOPSIS
Sets startup parameters on a Database Engine instance.

## SYNTAX

### ByServerName (Default)
```
Set-SqlDscStartupParameter [-ServerName <String>] [-InstanceName <String>] [-TraceFlag <UInt32[]>]
 [-InternalTraceFlag <UInt32[]>] [-Force] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

### ByServiceObject
```
Set-SqlDscStartupParameter -ServiceObject <Service> [-TraceFlag <UInt32[]>] [-InternalTraceFlag <UInt32[]>]
 [-Force] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Sets the trace flags on a Database Engine instance.
SqlServerDsc
uses SQL Server Management Objects (SMO) to apply the changes.

Do not change startup parameters from another process during this update.
Wait until this command finishes before you use another tool or script
to change startup parameters for the same instance.

See NOTES for a known issue with the log file path and how the
command corrects it.

## EXAMPLES

### EXAMPLE 1
```
Set-SqlDscStartupParameter -TraceFlag 4199
```

Replaces the trace flags with 4199 on the Database Engine default instance
on the server where the command in run.

### EXAMPLE 2
```
$serviceObject = Get-SqlDscManagedComputerService -ServiceType 'DatabaseEngine'
Set-SqlDscStartupParameter -ServiceObject $serviceObject -TraceFlag 4199
```

Replaces the trace flags with 4199 on the Database Engine default instance
on the server where the command in run.

### EXAMPLE 3
```
Set-SqlDscStartupParameter -InstanceName 'SQL2022' -TraceFlag @()
```

Removes all the trace flags from the Database Engine instance 'SQL2022'
on the server where the command in run.

## PARAMETERS

### -Force
Specifies that the startup parameters should be set without any confirmation.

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

### -InstanceName
Specifies the instance name on which to set the startup parameters.

```yaml
Type: String
Parameter Sets: ByServerName
Aliases:

Required: False
Position: Named
Default value: MSSQLSERVER
Accept pipeline input: False
Accept wildcard characters: False
```

### -InternalTraceFlag
Specifies the internal trace flags to set.

From the [Database Engine Service Startup Options](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/database-engine-service-startup-options)
documentation: "...this sets other internal trace flags that are required
only by SQL Server support engineers."

```yaml
Type: UInt32[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ServerName
Specifies the server name where the instance exist.

```yaml
Type: String
Parameter Sets: ByServerName
Aliases:

Required: False
Position: Named
Default value: (Get-ComputerName -ErrorAction 'Stop')
Accept pipeline input: False
Accept wildcard characters: False
```

### -ServiceObject
Specifies the Service object on which to set the startup parameters.

```yaml
Type: Service
Parameter Sets: ByServiceObject
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -TraceFlag
Specifies the trace flags to set.

```yaml
Type: UInt32[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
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

### `Microsoft.SqlServer.Management.Smo.Wmi.Service`
### Accepts input via the pipeline.
## OUTPUTS

### None.
### This command does not generate any output.
## NOTES
The command checks the path to the master database log file (-l) in
the Windows registry.
An invisible character (a null terminator) marks
the end of the path.
Without it, SQL Server tools can show extra
characters after the file name.

In the integration tests, SqlServerDsc passed the correct path to SMO,
but the null terminator sometimes disappeared during Service.Alter().
The likely cause is how the SQL Server WMI provider saves the startup
parameters, although tests have not confirmed this.

If only the null terminator is lost during the update, the command
repairs the registry value automatically.
It checks that the path
has not changed, writes the original path with the null terminator,
and verifies the result.

The time between the check and the write varies.
If another tool
changes the path during that time, the command can overwrite the new
path without warning.

For remote instances, the registry check requires Remote Registry
access with the current credentials.
If the command cannot open the
registry or the SMO connection uses separate credentials, the command
shows a warning.
It updates the trace flags without checking or
repairing the registry value.
Run the command on the target to enable
the check.

## RELATED LINKS

[https://github.com/dsccommunity/SqlServerDsc/issues/2531](https://github.com/dsccommunity/SqlServerDsc/issues/2531)

[https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/database-engine-service-startup-options](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/database-engine-service-startup-options)





