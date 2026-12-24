## SYNOPSIS
Get databases from a SQL Server Database Engine instance.

## SYNTAX

```
Get-SqlDscDatabase [-ServerObject] <Server> [[-Name] <String>] [-Refresh] 
 [<CommonParameters>]
```

## DESCRIPTION
This command gets one or more databases from a SQL Server Database Engine instance.
If no name is specified, all databases are returned.

If the named database is missing, the command reports a non-terminating
error and returns no object.
Use -ErrorAction SilentlyContinue when absence is
expected.
A failed lookup terminates a direct call without **Refresh**.
By default, with pipeline input or **Refresh**, the command reports the
failure and skips the affected server.

## EXAMPLES

### EXAMPLE 1
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$serverObject | Get-SqlDscDatabase
```

Get all databases from the instance.

### EXAMPLE 2
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$serverObject | Get-SqlDscDatabase -Name 'MyDatabase'
```

Get the database named **MyDatabase**.

### EXAMPLE 3
```
$database = $serverObject | Get-SqlDscDatabase -Name 'MyDatabase' -Refresh
$database.FileGroups['UserData'].IsDefault
```

Check if **UserData** is the default filegroup after a change through
another connection.

### EXAMPLE 4
```
$database = $serverObject | Get-SqlDscDatabase -Name 'MyDatabase' -Refresh
$database.FullTextCatalogs['MyCatalog'].IsDefault
```

Check if `MyCatalog` is the default full-text catalog after a change
through another connection.

## PARAMETERS

### -Name
Specifies the name of the database to get.
If not specified, all
databases are returned.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Refresh
Refreshes the database collection and each database that the command
returns.
For accessible databases, the command also refreshes the
filegroups, full-text catalogs, and their properties.
Use this
parameter after a change through another connection.
Specify **Name**
to limit the additional queries to one database.

If the full-text catalog refresh fails, the command returns the
database with a warning.
The catalog properties can be out of date.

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
### Accepts input via the pipeline.
## OUTPUTS

### `Microsoft.SqlServer.Management.Smo.Database[]`
### Returns one or more database objects from the SQL Server instance.
## NOTES

## RELATED LINKS




