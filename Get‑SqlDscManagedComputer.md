## SYNOPSIS
Returns the managed computer object.

## SYNTAX

```
Get-SqlDscManagedComputer [[-ServerName] <String>] [<CommonParameters>]
```

## DESCRIPTION
Returns the managed computer object, by default for the node the command
is run on.

## EXAMPLES

### EXAMPLE 1
```
Get-SqlDscManagedComputer
```

Returns the managed computer object for the current node.

### EXAMPLE 2
```
Get-SqlDscManagedComputer -ServerName 'MyServer'
```

Returns the managed computer object for the server 'MyServer'.

## PARAMETERS

### -ServerName
Specifies the server name for which to return the managed computer object.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: (Get-ComputerName -ErrorAction 'Stop')
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None.
## OUTPUTS

### `Microsoft.SqlServer.Management.Smo.Wmi.ManagedComputer`
### A managed computer object representing the SQL Server instance.
## NOTES

## RELATED LINKS




