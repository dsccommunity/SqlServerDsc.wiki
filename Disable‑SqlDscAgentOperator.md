## SYNOPSIS
Disables a SQL Agent Operator.

## SYNTAX

### ServerObject
```
Disable-SqlDscAgentOperator -ServerObject <Server> -Name <String> [-Force] [-Refresh]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### OperatorObject
```
Disable-SqlDscAgentOperator -OperatorObject <Operator> [-Force] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
This command disables a SQL Agent Operator on a SQL Server Database Engine instance.

## EXAMPLES

### EXAMPLE 1
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$operatorObject = $serverObject | Get-SqlDscAgentOperator -Name 'MyOperator'
$operatorObject | Disable-SqlDscAgentOperator
```

Disables the operator named **MyOperator**.

### EXAMPLE 2
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$serverObject | Disable-SqlDscAgentOperator -Name 'MyOperator'
```

Disables the operator named **MyOperator**.

### EXAMPLE 3
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$serverObject | Disable-SqlDscAgentOperator -Name 'MyOperator' -Force
```

Disables the operator without confirmation using **-Force**.

### EXAMPLE 4
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$serverObject | Disable-SqlDscAgentOperator -Name 'MyOperator' -Refresh
```

Refreshes the server operators collection before disabling **MyOperator**.

## PARAMETERS

### -Force
Specifies that the operator should be disabled without any confirmation.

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
Specifies the name of the SQL Agent Operator to be disabled.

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

### -OperatorObject
Specifies a SQL Agent Operator object to disable.

```yaml
Type: Operator
Parameter Sets: OperatorObject
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Refresh
Specifies that the **ServerObject**'s operators should be refreshed before
trying to disable the operator object.
This is helpful when operators could have
been modified outside of the **ServerObject**, for example through T-SQL.
But on instances with a large amount of operators it might be better to make
sure the **ServerObject** is recent enough, or pass in **OperatorObject**.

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

### [Microsoft.SqlServer.Management.Smo.Server]
### Server object accepted from the pipeline (ServerObject parameter set).
### [Microsoft.SqlServer.Management.Smo.Agent.Operator]
### Operator object accepted from the pipeline (OperatorObject parameter set).
## OUTPUTS

### None.
## NOTES

## RELATED LINKS




