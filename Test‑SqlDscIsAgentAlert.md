## SYNOPSIS
Tests if a SQL Agent Alert exists.

## SYNTAX

```
Test-SqlDscIsAgentAlert [-ServerObject] <Server> [-Name] <String> 
 [<CommonParameters>]
```

## DESCRIPTION
This command tests if a SQL Agent Alert exists on a SQL Server Database Engine
instance.

## EXAMPLES

### EXAMPLE 1
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
Test-SqlDscIsAgentAlert -ServerObject $serverObject -Name 'MyAlert'
```

Tests if the SQL Agent Alert named 'MyAlert' exists.

### EXAMPLE 2
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$serverObject | Test-SqlDscIsAgentAlert -Name 'MyAlert'
```

Tests if the SQL Agent Alert named 'MyAlert' exists using pipeline input.

## PARAMETERS

### -Name
Specifies the name of the SQL Agent Alert to test.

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

### -ServerObject
Specifies current server connection object.

```yaml
Type: Server
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### `Microsoft.SqlServer.Management.Smo.Server`
### SQL Server Database Engine instance object.
## OUTPUTS

### `System.Boolean`
### Returns the output object.
## NOTES

## RELATED LINKS




