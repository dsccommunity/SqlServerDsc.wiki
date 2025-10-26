## SYNOPSIS
Uninstalls SQL Server Reporting Services or Power BI Report Server.

## SYNTAX

```
Uninstall-SqlDscReportingService [-MediaPath] <String> [[-LogPath] <String>] [-SuppressRestart]
 [[-Timeout] <UInt32>] [-Force] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Uninstalls SQL Server Reporting Services or Power BI Report Server using
the provided setup executable.

## EXAMPLES

### EXAMPLE 1
```
Uninstall-SqlDscReportingService -MediaPath 'E:\SQLServerReportingServices.exe'
```

Uninstalls SQL Server Reporting Services.

### EXAMPLE 2
```
Uninstall-SqlDscReportingService -MediaPath 'E:\PowerBIReportServer.exe' -LogPath 'C:\Logs\PowerBIReportServer_Uninstall.log'
```

Uninstalls Power BI Report Server and specifies a custom log path.

### EXAMPLE 3
```
Uninstall-SqlDscReportingService -MediaPath 'E:\SQLServerReportingServices.exe' -Force
```

Uninstalls SQL Server Reporting Services without prompting for confirmation.

### EXAMPLE 4
```
$exitCode = Uninstall-SqlDscReportingService -MediaPath 'E:\SQLServerReportingServices.exe' -PassThru
```

Uninstalls SQL Server Reporting Services and returns the setup exit code.

## PARAMETERS

### -Force
Specifies whether the command will not ask for confirmation.
Same as if '-Confirm:$false'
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

### -LogPath
Specifies the file path where to write the log files, e.g.
'C:\Logs\Uninstall.log'.
By default log files are created under %TEMP%.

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

### -PassThru
Specifies whether the command will return the setup process exit code.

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

### -SuppressRestart
Specifies whether to suppress the restart of the computer after the uninstallation is finished.
By default the computer is restarted after the uninstallation is finished.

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
Position: 3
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

## OUTPUTS

### When PassThru is specified the function will return the setup process exit
### code as System.Int32. Otherwise, the function does not generate any output.
## NOTES

## RELATED LINKS




