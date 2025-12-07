## SYNOPSIS
Installs SQL Server Power BI Report Server.

## SYNTAX

```
Install-SqlDscPowerBIReportServer [-AcceptLicensingTerms] [-MediaPath] <String> [[-ProductKey] <String>]
 [-EditionUpgrade] [[-Edition] <String>] [[-LogPath] <String>] [[-InstallFolder] <String>] [-SuppressRestart]
 [[-Timeout] <UInt32>] [-Force] [-PassThru] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION
Installs SQL Server Power BI Report Server using the provided setup executable.

## EXAMPLES

### EXAMPLE 1
```
Install-SqlDscPowerBIReportServer -AcceptLicensingTerms -MediaPath 'E:\PowerBIReportServer.exe'
```

Installs Power BI Report Server with default settings.

### EXAMPLE 2
```
Install-SqlDscPowerBIReportServer -AcceptLicensingTerms -MediaPath 'E:\PowerBIReportServer.exe' -ProductKey '12345-12345-12345-12345-12345'
```

Installs Power BI Report Server using a product key.

### EXAMPLE 3
```
Install-SqlDscPowerBIReportServer -AcceptLicensingTerms -MediaPath 'E:\PowerBIReportServer.exe' -Edition 'Evaluation' -InstallFolder 'C:\Program Files\Power BI Report Server'
```

Installs Power BI Report Server in evaluation edition to a custom folder.

### EXAMPLE 4
```
Install-SqlDscPowerBIReportServer -AcceptLicensingTerms -MediaPath 'E:\PowerBIReportServer.exe' -ProductKey '12345-12345-12345-12345-12345' -EditionUpgrade -LogPath 'C:\Logs\PowerBIReportServer_Install.log'
```

Installs Power BI Report Server and upgrades the edition using a product key.
Also specifies a custom log path.

### EXAMPLE 5
```
$exitCode = Install-SqlDscPowerBIReportServer -AcceptLicensingTerms -MediaPath 'E:\PowerBIReportServer.exe' -PassThru
```

Installs Power BI Report Server with default settings and returns the setup exit code.

## PARAMETERS

### -AcceptLicensingTerms
Specifies that the acceptance of all license terms and notices for the
specified features is required to be able to run unattended install.
By specifying this
parameter you acknowledge the acceptance of all license terms and notices for
the specified features, the terms and notices that the setup executable
normally asks for.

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

### -Edition
Specifies a free custom edition to use for the installation.
This parameter
is mutually exclusive with the parameter ProductKey.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -EditionUpgrade
Specifies whether to upgrade the edition of the installed product.
Requires that either the
ProductKey or the Edition parameter is also assigned.
By default no edition
upgrade is performed.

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

### -Force
Specifies whether the command will not ask for confirmation.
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

### -InstallFolder
Specifies the folder where to install the product, e.g.
'C:\Program Files\Power BI Report Server'.
By default the product is installed under the default installation folder.

Reporting Services: %ProgramFiles%\Microsoft SQL Server Reporting Services
PI Report Server: %ProgramFiles%\Microsoft Power BI Report Server

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LogPath
Specifies the file path where to write the log files, e.g.
'C:\Logs\Install.log'.
By default log files are created under %TEMP%.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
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

### -ProductKey
Specifies the product key to use for the installation, e.g.
'12345-12345-12345-12345-12345'.
This parameter is mutually exclusive with the parameter Edition.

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

### -SuppressRestart
Specifies whether to suppress the restart of the computer after the installation is finished.
By default the computer is restarted after the installation is finished.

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
Position: 6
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

### `System.Int32`
### The exit code from the setup process when PassThru is specified.
### None.
### No output is generated when PassThru is not specified.
## NOTES

## RELATED LINKS




