## SYNOPSIS
Sets the default full-text catalog for a database in a SQL Server Database Engine instance.

## SYNTAX

### ServerObjectSet (Default)
```
Set-SqlDscDatabaseDefaultFullTextCatalog -ServerObject <Server> -Name <String> [-Refresh] -CatalogName <String>
 [-Force] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### DatabaseObjectSet
```
Set-SqlDscDatabaseDefaultFullTextCatalog -DatabaseObject <Database> -CatalogName <String> [-Force] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
This command sets the default full-text catalog for a database in a SQL Server
Database Engine instance.
The catalog name must be a valid full-text catalog
that exists in the database.
The command uses the SetDefaultFullTextCatalog()
method on the SMO Database object to set the default catalog.

The command checks that the catalog exists before confirmation,
including when you specify **WhatIf**.
After confirmation, it
refreshes the catalogs and checks the default.
After a successful
change, it refreshes the catalogs again to clear the previous
default flag.

If the refresh after a successful change fails, the command reports
`SSDDF0006` and returns no object.
The database change remains in
effect.
Use `Get-SqlDscDatabase -Refresh` to read the catalog flags again.

To check the default, read the IsDefault property of the catalog in
the FullTextCatalogs collection.
The SMO DefaultFullTextCatalog
property can return an empty name after a database refresh.

## EXAMPLES

### EXAMPLE 1
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
Set-SqlDscDatabaseDefaultFullTextCatalog -ServerObject $serverObject -Name 'MyDatabase' -CatalogName 'MyCatalog'
```

Sets the default full-text catalog of the database named **MyDatabase** to **MyCatalog**.

### EXAMPLE 2
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$databaseObject = $serverObject | Get-SqlDscDatabase -Name 'MyDatabase'
Set-SqlDscDatabaseDefaultFullTextCatalog -DatabaseObject $databaseObject -CatalogName 'MyCatalog' -Force
```

Sets the default full-text catalog using a database object without prompting for confirmation.

### EXAMPLE 3
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$database = Set-SqlDscDatabaseDefaultFullTextCatalog -ServerObject $serverObject -Name 'MyDatabase' -CatalogName 'MyCatalog' -PassThru
$database.FullTextCatalogs['MyCatalog'].IsDefault
```

Sets the default full-text catalog and checks the result on the returned database.

### EXAMPLE 4
```
$databaseObject | Set-SqlDscDatabaseDefaultFullTextCatalog -CatalogName 'MyCatalog'
```

Sets the default full-text catalog using pipeline input.

## PARAMETERS

### -CatalogName
Specifies the name of the full-text catalog to set as the default for the database.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -DatabaseObject
Specifies the database object to modify (from Get-SqlDscDatabase).

```yaml
Type: Database
Parameter Sets: DatabaseObjectSet
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Force
Specifies that the default full-text catalog should be modified without any confirmation.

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
Specifies the name of the database to modify.

```yaml
Type: String
Parameter Sets: ServerObjectSet
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Returns the database object with refreshed full-text catalog properties.
This also applies if the specified catalog is already the default.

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

### -Refresh
Refreshes the server's database collection before the command gets the
named database.
Use this parameter with **ServerObject** and **Name**.
This parameter controls only the initial database lookup.

```yaml
Type: SwitchParameter
Parameter Sets: ServerObjectSet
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
Parameter Sets: ServerObjectSet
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

### `Microsoft.SqlServer.Management.Smo.Database`
### The database object to modify (from Get-SqlDscDatabase).
## OUTPUTS

### None.
### `Microsoft.SqlServer.Management.Smo.Database`
### The database object if you specify **PassThru**.
## NOTES

## RELATED LINKS




