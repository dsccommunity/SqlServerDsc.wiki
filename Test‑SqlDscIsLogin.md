## SYNOPSIS
Returns whether the server principal exist and is a login.

## SYNTAX

```
Test-SqlDscIsLogin [-ServerObject] <Server> [-Name] <String> 
 [<CommonParameters>]
```

## DESCRIPTION
Returns whether the server principal exist and is a login.

## EXAMPLES

### EXAMPLE 1
```
$serverInstance = Connect-SqlDscDatabaseEngine
Test-SqlDscIsLogin -ServerObject $serverInstance -Name 'MyPrincipal'
```

Returns $true if the principal exist as a login, if not $false is returned.

## PARAMETERS

### -Name
Specifies the name of the server principal.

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
### Accepts input via the pipeline.
## OUTPUTS

### `System.Boolean`
### Returns $true if the principal exists as a login; otherwise $false.
## NOTES

## RELATED LINKS




