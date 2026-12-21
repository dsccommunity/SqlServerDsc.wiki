## SYNOPSIS
Sets the default filegroup for a database in a SQL Server Database Engine instance.

## SYNTAX

### ServerObjectSet (Default)
```
Set-SqlDscDatabaseDefaultFileGroup -ServerObject <Server> -Name <String> [-Refresh] -DefaultFileGroup <String>
 [-Force] [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### ServerObjectSetFileStream
```
Set-SqlDscDatabaseDefaultFileGroup -ServerObject <Server> -Name <String> [-Refresh]
 -DefaultFileStreamFileGroup <String> [-Force] [-PassThru] [-WhatIf]
 [-Confirm] [<CommonParameters>]
```

### DatabaseObjectSetFileStream
```
Set-SqlDscDatabaseDefaultFileGroup -DatabaseObject <Database> -DefaultFileStreamFileGroup <String> [-Force]
 [-PassThru] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### DatabaseObjectSet
```
Set-SqlDscDatabaseDefaultFileGroup -DatabaseObject <Database> -DefaultFileGroup <String> [-Force] [-PassThru]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
This command sets the default filegroup or default FILESTREAM filegroup for a
database in a SQL Server Database Engine instance.

The filegroup must exist in the database.
The command uses the SetDefaultFileGroup()
or SetDefaultFileStreamFileGroup() methods on the SMO Database object to change
the default filegroup.

The command checks that the filegroup exists and has the correct
type before confirmation, including when you specify **WhatIf**.
After confirmation, it refreshes the filegroups and repeats these
checks before it reads IsDefault.
After a successful change, it
refreshes the filegroups again to clear the previous default flag.

SMO can return a null database-level default when it cannot read
the database properties through a separate connection.

## EXAMPLES

### EXAMPLE 1
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
Set-SqlDscDatabaseDefaultFileGroup -ServerObject $serverObject -Name 'MyDatabase' -DefaultFileGroup 'UserData'
```

Sets the default filegroup of the database named **MyDatabase** to **UserData**.

### EXAMPLE 2
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
Set-SqlDscDatabaseDefaultFileGroup -ServerObject $serverObject -Name 'MyDatabase' -DefaultFileStreamFileGroup 'FileStreamData'
```

Sets the default FILESTREAM filegroup of the database named **MyDatabase** to **FileStreamData**.

### EXAMPLE 3
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$databaseObject = $serverObject | Get-SqlDscDatabase -Name 'MyDatabase'
Set-SqlDscDatabaseDefaultFileGroup -DatabaseObject $databaseObject -DefaultFileGroup 'UserData' -Force
```

Sets the default filegroup of the database using a database object without prompting for confirmation.

### EXAMPLE 4
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$databaseObject = $serverObject | Get-SqlDscDatabase -Name 'MyDatabase'
Set-SqlDscDatabaseDefaultFileGroup -DatabaseObject $databaseObject -DefaultFileStreamFileGroup 'FileStreamData'
```

Sets the default FILESTREAM filegroup of the database using a database object.

### EXAMPLE 5
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
Set-SqlDscDatabaseDefaultFileGroup -ServerObject $serverObject -Name 'MyDatabase' -DefaultFileGroup 'UserData' -PassThru
```

Sets the default filegroup and returns the updated database object.

## PARAMETERS

### -DatabaseObject
Specifies the database object to modify (from Get-SqlDscDatabase).

```yaml
Type: Database
Parameter Sets: DatabaseObjectSetFileStream, DatabaseObjectSet
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -DefaultFileGroup
Specifies the name of the filegroup that should be set as the default filegroup
for the database.
This is mutually exclusive with **DefaultFileStreamFileGroup**.

```yaml
Type: String
Parameter Sets: ServerObjectSet, DatabaseObjectSet
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -DefaultFileStreamFileGroup
Specifies the name of the filegroup that should be set as the default FILESTREAM
filegroup for the database.
This is mutually exclusive with **DefaultFileGroup**.

```yaml
Type: String
Parameter Sets: ServerObjectSetFileStream, DatabaseObjectSetFileStream
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
Specifies that the default filegroup should be modified without any confirmation.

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
Parameter Sets: ServerObjectSet, ServerObjectSetFileStream
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PassThru
Returns the refreshed database object.
To check the default, read
IsDefault on the corresponding member of the FileGroups collection.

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
Specifies that the **ServerObject**'s databases should be refreshed before
trying to get the database object.
This is helpful when databases could have been
modified outside of the **ServerObject**, for example through T-SQL.
But
on instances with a large amount of databases it might be better to make
sure the **ServerObject** is recent enough.

This parameter is only used when setting the default filegroup using **ServerObject**
and **Name** parameters.

```yaml
Type: SwitchParameter
Parameter Sets: ServerObjectSet, ServerObjectSetFileStream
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
Parameter Sets: ServerObjectSet, ServerObjectSetFileStream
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
### No output is returned by default.
### `Microsoft.SqlServer.Management.Smo.Database`
### Returns the database object when PassThru is specified.
## NOTES

## RELATED LINKS




