## SYNOPSIS
Sets trace flags on a Database Engine instance.

## SYNTAX

### ByServerName (Default)
```
Set-SqlDscTraceFlag [-ServerName <String>] [-InstanceName <String>] -TraceFlag <UInt32[]> [-Force]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### ByServiceObject
```
Set-SqlDscTraceFlag -ServiceObject <Service> -TraceFlag <UInt32[]> [-Force]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Sets trace flags on a Database Engine instance, replacing any trace flags
currently set.

## EXAMPLES

### EXAMPLE 1
```
Set-SqlDscTraceFlag -TraceFlag 4199
```

Replaces the trace flags with 4199 on the Database Engine default instance
on the server where the command in run.

### EXAMPLE 2
```
$serviceObject = Get-SqlDscManagedComputerService -ServiceType 'DatabaseEngine'
Set-SqlDscTraceFlag -ServiceObject $serviceObject -TraceFlag 4199
```

Replaces the trace flags with 4199 on the Database Engine default instance
on the server where the command in run.

### EXAMPLE 3
```
Set-SqlDscTraceFlag -InstanceName 'SQL2022' -TraceFlag 4199,3226
```

Replaces the trace flags with 4199 and 3226 on the Database Engine instance
'SQL2022' on the server where the command in run.

### EXAMPLE 4
```
$serviceObject = Get-SqlDscManagedComputerService -ServiceType 'DatabaseEngine' -InstanceName 'SQL2022'
Set-SqlDscTraceFlag -ServiceObject $serviceObject -TraceFlag 4199,3226
```

Replaces the trace flags with 4199 and 3226 on the Database Engine instance
'SQL2022' on the server where the command in run.

### EXAMPLE 5
```
Set-SqlDscTraceFlag -InstanceName 'SQL2022' -TraceFlag @()
```

Removes all the trace flags from the Database Engine instance 'SQL2022'
on the server where the command in run.

## PARAMETERS

### -Force
Specifies that the trace flag should be set without any confirmation.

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
Specifies the instance name on which to set the trace flags.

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
Specifies the Service object on which to set the trace flags.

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

Required: True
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
## NOTES

## RELATED LINKS




