## SYNOPSIS
Get server audit.

## SYNTAX

```
Get-SqlDscAudit [-ServerObject] <Server> [[-Name] <String>] [-Refresh] 
 [<CommonParameters>]
```

## DESCRIPTION
This command gets a server audit from a SQL Server Database Engine instance.

## EXAMPLES

### EXAMPLE 1
```
$serverObject = Connect-SqlDscDatabaseEngine -InstanceName 'MyInstance'
$sqlServerObject | Get-SqlDscAudit -Name 'MyFileAudit'
```

Get the audit named **MyFileAudit**.

## PARAMETERS

### -Name
Specifies the name of the server audit to get.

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
Specifies that the **ServerObject**'s audits should be refreshed before
trying get the audit object.
This is helpful when audits could have been
modified outside of the **ServerObject**, for example through T-SQL.
But
on instances with a large amount of audits it might be better to make
sure the **ServerObject** is recent enough, or pass in **AuditObject**.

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
### Accepts a SQL Server server object via the pipeline.
## OUTPUTS

### `Microsoft.SqlServer.Management.Smo.Audit[]`
### Returns an array of SMO Audit objects from the target SQL Server instance.
## NOTES

## RELATED LINKS




