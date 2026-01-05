## SYNOPSIS
Upgrades a SQL Server instance to a different edition.

## SYNTAX

```
Update-SqlDscServerEdition [-AcceptLicensingTerms] [-MediaPath] <String> [-InstanceName] <String>
 [-ProductKey] <String> [[-SkipRules] <String[]>] [-ProductCoveredBySA] [[-Timeout] <UInt32>] [-Force]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Upgrades a SQL Server instance to a different edition using the Microsoft
SQL Server setup executable.
This command performs an edition upgrade
(for example, from Evaluation to Standard or Enterprise edition).

See the link in the commands help for information on each parameter.
The
link points to SQL Server command line setup documentation.

## EXAMPLES

### EXAMPLE 1
```
Update-SqlDscServerEdition -AcceptLicensingTerms -ProductKey 'NewEditionProductKey' -InstanceName 'MyInstance' -MediaPath 'E:\'
```

Upgrades the instance 'MyInstance' with the SQL Server edition that is provided by the product key.

## PARAMETERS

### -AcceptLicensingTerms
Required parameter to be able to run unattended install.
By specifying this
parameter you acknowledge the acceptance all license terms and notices for
the specified features, the terms and notices that the Microsoft SQL Server
setup executable normally ask for.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Force
If specified the command will not ask for confirmation.
Same as if Confirm:$false
is used.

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

### -InstanceName
See the notes section for more information.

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

### -MediaPath
Specifies the path where to find the SQL Server installation media.
On this
path the SQL Server setup executable must be found.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ProductCoveredBySA
See the notes section for more information.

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

### -ProductKey
See the notes section for more information.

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

### -SkipRules
See the notes section for more information.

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

### -Timeout
Specifies how long to wait for the setup process to finish.
Default value
is `7200` seconds (2 hours).
If the setup process does not finish before
this time, an exception will be thrown.

```yaml
Type: UInt32
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: 7200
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

### None.
## OUTPUTS

### None.
## NOTES
The parameters are intentionally not described since it would take a lot
of effort to keep them up to date.
Instead there is a link that points to
the SQL Server command line setup documentation which will stay relevant.

## RELATED LINKS

[https://docs.microsoft.com/en-us/sql/database-engine/install-windows/install-sql-server-from-the-command-prompt](https://docs.microsoft.com/en-us/sql/database-engine/install-windows/install-sql-server-from-the-command-prompt)





