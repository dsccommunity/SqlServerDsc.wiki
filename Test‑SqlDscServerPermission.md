## SYNOPSIS
Tests if server permissions for a principal are in the desired state.

## SYNTAX

### LoginDeny
```
Test-SqlDscServerPermission -Login <Login> [-Deny] -Permission <SqlServerPermission[]> [-WithGrant]
 [-ExactMatch] [<CommonParameters>]
```

### LoginGrant
```
Test-SqlDscServerPermission -Login <Login> [-Grant] -Permission <SqlServerPermission[]> [-WithGrant]
 [-ExactMatch] [<CommonParameters>]
```

### ServerRoleDeny
```
Test-SqlDscServerPermission -ServerRole <ServerRole> [-Deny] -Permission <SqlServerPermission[]> [-WithGrant]
 [-ExactMatch] [<CommonParameters>]
```

### ServerRoleGrant
```
Test-SqlDscServerPermission -ServerRole <ServerRole> [-Grant] -Permission <SqlServerPermission[]> [-WithGrant]
 [-ExactMatch] [<CommonParameters>]
```

## DESCRIPTION
This command tests if server permissions for an existing principal on a SQL Server
Database Engine instance are in the desired state.
The principal can be specified as either
a Login object (from Get-SqlDscLogin) or a ServerRole object (from Get-SqlDscRole).

## EXAMPLES

### EXAMPLE 1
```
$serverInstance = Connect-SqlDscDatabaseEngine
$login = $serverInstance | Get-SqlDscLogin -Name 'MyLogin'
$isInDesiredState = Test-SqlDscServerPermission -Login $login -Grant -Permission ConnectSql, ViewServerState
```

Tests if the specified permissions are granted to the login 'MyLogin'.

### EXAMPLE 2
```
$serverInstance = Connect-SqlDscDatabaseEngine
$role = $serverInstance | Get-SqlDscRole -Name 'MyRole'
$isInDesiredState = $role | Test-SqlDscServerPermission -Grant -Permission AlterAnyDatabase -WithGrant
```

Tests if the specified permissions are granted with grant option to the role 'MyRole'.

### EXAMPLE 3
```
$serverInstance = Connect-SqlDscDatabaseEngine
$login = $serverInstance | Get-SqlDscLogin -Name 'MyLogin'
$isInDesiredState = Test-SqlDscServerPermission -Login $login -Grant -Permission @()
```

Tests if the login 'MyLogin' has no permissions granted (empty permission set).

## PARAMETERS

### -Deny
Specifies that the test should verify if the permissions are denied to the principal.

```yaml
Type: SwitchParameter
Parameter Sets: LoginDeny, ServerRoleDeny
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -ExactMatch
Specifies that the test should verify that only the specified permissions
are present and no additional permissions exist in the specified state.
When this parameter is not used, the test will return true if the specified
permissions are present, regardless of any additional permissions.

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

### -Grant
Specifies that the test should verify if the permissions are granted to the principal.

```yaml
Type: SwitchParameter
Parameter Sets: LoginGrant, ServerRoleGrant
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Login
Specifies the Login object for which the permissions are tested.
This parameter accepts pipeline input.

```yaml
Type: Login
Parameter Sets: LoginDeny, LoginGrant
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Permission
Specifies the desired permissions.
Specify multiple permissions by
providing an array of SqlServerPermission enum values that should be present in the
specified state.
An empty collection can be specified to test that no permissions
are set for the principal.

```yaml
Type: SqlServerPermission[]
Parameter Sets: (All)
Aliases:
Accepted values: AdministerBulkOperations, AlterAnyAvailabilityGroup, AlterAnyConnection, AlterAnyCredential, AlterAnyDatabase, AlterAnyEndpoint, AlterAnyEventNotification, AlterAnyEventSession, AlterAnyEventSessionAddEvent, AlterAnyEventSessionAddTarget, AlterAnyEventSessionDisable, AlterAnyEventSessionDropEvent, AlterAnyEventSessionDropTarget, AlterAnyEventSessionEnable, AlterAnyEventSessionOption, AlterAnyLinkedServer, AlterAnyLogin, AlterAnyServerAudit, AlterAnyServerRole, AlterResources, AlterServerState, AlterSettings, AlterTrace, AuthenticateServer, ConnectAnyDatabase, ConnectSql, ControlServer, CreateAnyDatabase, CreateAnyEventSession, CreateAvailabilityGroup, CreateDdlEventNotification, CreateEndpoint, CreateLogin, CreateServerRole, CreateTraceEventNotification, DropAnyEventSession, ExternalAccessAssembly, ImpersonateAnyLogin, SelectAllUserSecurables, Shutdown, UnsafeAssembly, ViewAnyCryptographicallySecuredDefinition, ViewAnyDatabase, ViewAnyDefinition, ViewAnyErrorLog, ViewAnyPerformanceDefinition, ViewAnySecurityDefinition, ViewServerPerformanceState, ViewServerSecurityAudit, ViewServerSecurityState, ViewServerState

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ServerRole
Specifies the ServerRole object for which the permissions are tested.
This parameter accepts pipeline input.

```yaml
Type: ServerRole
Parameter Sets: ServerRoleDeny, ServerRoleGrant
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -WithGrant
Specifies that the principal should have the right to grant other principals
the same permission.
This parameter is only valid when parameter **Grant** is
used.
When this parameter is used, the effective state tested will
be 'GrantWithGrant'.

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### `Microsoft.SqlServer.Management.Smo.Login`
### Accepts input via the pipeline.
### `Microsoft.SqlServer.Management.Smo.ServerRole`
### Accepts input via the pipeline.
## OUTPUTS

### `System.Boolean`
### Returns $true if the permissions are in the desired state.
### Returns $false if the permissions differ, the principal is missing,
### or the command cannot read or convert the permissions.
## NOTES
The Login or ServerRole object must come from the same SQL Server instance
where the permissions will be tested.
Permission read or conversion failures report an error and return $false
by default.
Use -ErrorAction Stop to catch the error before the command
returns a result for the failed input.

## RELATED LINKS




