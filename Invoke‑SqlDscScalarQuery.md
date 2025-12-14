## SYNOPSIS
Executes a scalar query on the specified server.

## SYNTAX

```
Invoke-SqlDscScalarQuery [-ServerObject] <Server> [-Query] <String> [[-StatementTimeout] <Int32>]
 [[-RedactText] <String[]>] [<CommonParameters>]
```

## DESCRIPTION
Executes a scalar query on the specified server using the server connection
context.
This command is designed for queries that return a single value,
such as `SELECT @@VERSION` or `SELECT SYSDATETIME()`.

The command uses `Server.ConnectionContext.ExecuteScalar()` which is
server-level and does not require any database to be online.

## EXAMPLES

### EXAMPLE 1
```
$serverObject = Connect-SqlDscDatabaseEngine
Invoke-SqlDscScalarQuery -ServerObject $serverObject -Query 'SELECT @@VERSION'
```

Connects to the default instance and then runs a query to return the SQL Server version.

### EXAMPLE 2
```
$serverObject = Connect-SqlDscDatabaseEngine
$serverObject | Invoke-SqlDscScalarQuery -Query 'SELECT SYSDATETIME()'
```

Connects to the default instance and then runs the query to return the current
date and time from the SQL Server instance.

### EXAMPLE 3
```
$serverObject = Connect-SqlDscDatabaseEngine
Invoke-SqlDscScalarQuery -ServerObject $serverObject -Query "SELECT name FROM sys.databases WHERE name = 'MyPassword123'" -RedactText @('MyPassword123') -Verbose
```

Shows how to redact sensitive information in the query when the query string
is output as verbose information when the parameter Verbose is used.

## PARAMETERS

### -Query
Specifies the scalar query string to execute.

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

### -RedactText
Specifies one or more text strings to redact from the query when verbose messages
are written to the console.
Strings will be escaped so they will not
be interpreted as regular expressions (RegEx).

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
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

### -StatementTimeout
Specifies the query StatementTimeout in seconds.
Default 600 seconds (10 minutes).

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 600
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### `Microsoft.SqlServer.Management.Smo.Server`
### Accepts input via the pipeline.
## OUTPUTS

### `System.Object`
### Returns the scalar value returned by the query.
## NOTES

## RELATED LINKS




