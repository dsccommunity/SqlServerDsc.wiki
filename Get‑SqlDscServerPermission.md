## SYNOPSIS
Returns the current permissions for a SQL Server login or server role.

## SYNTAX

### ByName (Default)
```
Get-SqlDscServerPermission -ServerObject <Server> -Name <String> [-PrincipalType <String[]>]
 [<CommonParameters>]
```

### Login
```
Get-SqlDscServerPermission -Login <Login> [<CommonParameters>]
```

### ServerRole
```
Get-SqlDscServerPermission -ServerRole <ServerRole> [<CommonParameters>]
```

## DESCRIPTION
Returns the current permissions for a SQL Server login or server role.
The command can retrieve permissions for both user-defined and built-in
server principals including SQL Server logins and server roles.

The command supports two modes of operation:
1.
By name: Specify ServerObject, Name, and optionally PrincipalType
2.
By object: Pass Login or ServerRole objects via pipeline

## EXAMPLES

### EXAMPLE 1
```
$serverInstance = Connect-SqlDscDatabaseEngine
Get-SqlDscServerPermission -ServerObject $serverInstance -Name 'MyPrincipal'
```

Get the permissions for the principal 'MyPrincipal'.

### EXAMPLE 2
```
$serverInstance = Connect-SqlDscDatabaseEngine
Get-SqlDscServerPermission -ServerObject $serverInstance -Name 'sysadmin'
```

Get the permissions for the server role 'sysadmin'.

### EXAMPLE 3
```
$serverInstance = Connect-SqlDscDatabaseEngine
Get-SqlDscServerPermission -ServerObject $serverInstance -Name 'MyLogin' -PrincipalType 'Login'
```

Get the permissions for the login 'MyLogin', only checking if it exists as a login.

### EXAMPLE 4
```
$serverInstance = Connect-SqlDscDatabaseEngine
Get-SqlDscServerPermission -ServerObject $serverInstance -Name 'MyRole' -PrincipalType 'Role'
```

Get the permissions for the server role 'MyRole', only checking if it exists as a role.

### EXAMPLE 5
```
$serverInstance = Connect-SqlDscDatabaseEngine
$login = $serverInstance | Get-SqlDscLogin -Name 'MyLogin'
```

Get-SqlDscServerPermission -Login $login

Get the permissions for the login 'MyLogin' using a Login object.

### EXAMPLE 6
```
$serverInstance = Connect-SqlDscDatabaseEngine
$role = $serverInstance | Get-SqlDscRole -Name 'MyRole'
```

$role | Get-SqlDscServerPermission

Get the permissions for the server role 'MyRole' using a ServerRole object from the pipeline.

### EXAMPLE 7
```
$serverInstance = Connect-SqlDscDatabaseEngine
```

$serverInstance | Get-SqlDscLogin | Get-SqlDscServerPermission

Get the permissions for all logins from the pipeline.

## PARAMETERS

### -Login
Specifies the Login object for which the permissions are returned.
This parameter accepts pipeline input.

```yaml
Type: Login
Parameter Sets: Login
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Name
Specifies the name of the SQL Server login or server role for which
the permissions are returned.
This parameter is used in the default
parameter set for backward compatibility.

```yaml
Type: String
Parameter Sets: ByName
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -PrincipalType
Specifies the type(s) of principal to check.
Valid values are 'Login'
and 'Role'.
If not specified, both login and role checks will be performed.
If specified, only the specified type(s) will be checked.
This parameter
is used in the default parameter set for backward compatibility.

```yaml
Type: String[]
Parameter Sets: ByName
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ServerObject
Specifies current server connection object.
This parameter is used in the
default parameter set for backward compatibility.

```yaml
Type: Server
Parameter Sets: ByName
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -ServerRole
Specifies the ServerRole object for which the permissions are returned.
This parameter accepts pipeline input.

```yaml
Type: ServerRole
Parameter Sets: ServerRole
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### `Microsoft.SqlServer.Management.Smo.Server`
### Server object accepted from the pipeline.
### `Microsoft.SqlServer.Management.Smo.Login`
### Login object accepted from the pipeline.
### `Microsoft.SqlServer.Management.Smo.ServerRole`
### ServerRole object accepted from the pipeline.
## OUTPUTS

### `Microsoft.SqlServer.Management.Smo.ServerPermissionInfo[]`
### Returns server permissions for the specified principal.
## NOTES
If specifying `-ErrorAction 'SilentlyContinue'` then the command will silently
ignore if the principal (parameter **Name**) is not present.
In such case the
command will return `$null`.
If specifying `-ErrorAction 'Stop'` the command
will throw an error if the principal is missing.

The Login or ServerRole object must come from the same SQL Server instance
where the permissions will be retrieved.

## RELATED LINKS




