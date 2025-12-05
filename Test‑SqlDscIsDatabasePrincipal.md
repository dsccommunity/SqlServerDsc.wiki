## SYNOPSIS
Returns whether the database principal exist.

## SYNTAX

```
Test-SqlDscIsDatabasePrincipal [-ServerObject] <Server> [-DatabaseName] <String> [-Name] <String>
 [-ExcludeUsers] [-ExcludeRoles] [-ExcludeFixedRoles] [-ExcludeApplicationRoles] [-Refresh]
 [<CommonParameters>]
```

## DESCRIPTION
Returns whether the database principal exist.

## EXAMPLES

### EXAMPLE 1
```
$serverInstance = Connect-SqlDscDatabaseEngine
Test-SqlDscIsDatabasePrincipal -ServerObject $serverInstance -DatabaseName 'MyDatabase' -Name 'MyPrincipal'
```

Returns $true if the principal exist in the database, if not $false is returned.

### EXAMPLE 2
```
$serverInstance = Connect-SqlDscDatabaseEngine
Test-SqlDscIsDatabasePrincipal -ServerObject $serverInstance -DatabaseName 'MyDatabase' -Name 'MyPrincipal' -ExcludeUsers
```

Returns $true if the principal exist in the database and is not a user, if not $false is returned.

### EXAMPLE 3
```
$serverInstance = Connect-SqlDscDatabaseEngine
Test-SqlDscIsDatabasePrincipal -ServerObject $serverInstance -DatabaseName 'MyDatabase' -Name 'MyPrincipal' -ExcludeRoles
```

Returns $true if the principal exist in the database and is not a role, if not $false is returned.

### EXAMPLE 4
```
$serverInstance = Connect-SqlDscDatabaseEngine
Test-SqlDscIsDatabasePrincipal -ServerObject $serverInstance -DatabaseName 'MyDatabase' -Name 'MyPrincipal' -ExcludeFixedRoles
```

Returns $true if the principal exist in the database and is not a fixed role, if not $false is returned.

### EXAMPLE 5
```
$serverInstance = Connect-SqlDscDatabaseEngine
Test-SqlDscIsDatabasePrincipal -ServerObject $serverInstance -DatabaseName 'MyDatabase' -Name 'MyPrincipal' -ExcludeApplicationRoles
```

Returns $true if the principal exist in the database and is not a application role, if not $false is returned.

### EXAMPLE 6
```
$serverInstance = Connect-SqlDscDatabaseEngine
Test-SqlDscIsDatabasePrincipal -ServerObject $serverInstance -DatabaseName 'MyDatabase' -Name 'MyPrincipal' -Refresh
```

Returns $true if the principal exist in the database, if not $false is returned.
The database's principal collections are refreshed before testing.

## PARAMETERS

### -DatabaseName
Specifies the SQL database name.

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

### -ExcludeApplicationRoles
Specifies that fixed application roles should not be evaluated for the
specified name.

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

### -ExcludeFixedRoles
Specifies that fixed roles should not be evaluated for the specified name.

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

### -ExcludeRoles
Specifies that database roles should not be evaluated for the specified
name.
This will also exclude fixed roles.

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

### -ExcludeUsers
Specifies that database users should not be evaluated.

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
Specifies the name of the database principal.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Refresh
Specifies that the database's principal collections (Users, Roles, and
ApplicationRoles) should be refreshed before testing if the principal exists.
This is helpful when principals could have been modified outside of the
**ServerObject**, for example through T-SQL.
But on databases with a large
amount of principals it might be better to make sure the **ServerObject**
is recent enough.
When exclude parameters are specified (e.g., **ExcludeUsers**,
**ExcludeRoles**, **ExcludeApplicationRoles**), only the collections that will
be used are refreshed to improve performance.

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

### `System.Boolean`
### Returns the output object.
## NOTES

## RELATED LINKS




