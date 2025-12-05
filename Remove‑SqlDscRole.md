## SYNOPSIS
Removes a server role from a SQL Server Database Engine instance.

## SYNTAX

### ServerObject
```
Remove-SqlDscRole -ServerObject <Server> -Name <String> [-Force] [-Refresh]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### RoleObject
```
Remove-SqlDscRole -RoleObject <ServerRole> [-Force] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
This command removes a server role from a SQL Server Database Engine instance.

## EXAMPLES

### EXAMPLE 1
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$roleObject = $serverObject | Get-SqlDscRole -Name 'MyCustomRole'
$roleObject | Remove-SqlDscRole
```

Removes the role named **MyCustomRole**.

### EXAMPLE 2
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$serverObject | Remove-SqlDscRole -Name 'MyCustomRole'
```

Removes the role named **MyCustomRole**.

### EXAMPLE 3
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$serverObject | Remove-SqlDscRole -Name 'MyCustomRole' -Force
```

Removes the role named **MyCustomRole** without prompting for confirmation.

## PARAMETERS

### -Force
Specifies that the role should be removed without any confirmation.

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

### -Name
Specifies the name of the server role to be removed.

```yaml
Type: String
Parameter Sets: ServerObject
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Refresh
Specifies that the **ServerObject**'s roles should be refreshed before
trying to remove the role object.
This is helpful when roles could have been
modified outside of the **ServerObject**, for example through T-SQL.
But
on instances with a large amount of roles it might be better to make
sure the **ServerObject** is recent enough, or pass in **RoleObject**.

```yaml
Type: SwitchParameter
Parameter Sets: ServerObject
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -RoleObject
Specifies a server role object to remove.

```yaml
Type: ServerRole
Parameter Sets: RoleObject
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -ServerObject
Specifies current server connection object.

```yaml
Type: Server
Parameter Sets: ServerObject
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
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

### `Microsoft.SqlServer.Management.Smo.Server`
### Accepts input via the pipeline.
### `Microsoft.SqlServer.Management.Smo.ServerRole`
### Accepts input via the pipeline.
## OUTPUTS

### None.
## NOTES

## RELATED LINKS




