## SYNOPSIS
Gets the current version of SQL Server Reporting Services or Power BI Report Server.

## SYNTAX

### BySetupConfiguration (Default)
```
Get-SqlDscRSVersion [-SetupConfiguration] <Object> [<CommonParameters>]
```

### ByInstanceName
```
Get-SqlDscRSVersion -InstanceName <String> [-AllowMissing] 
 [<CommonParameters>]
```

### ByInstanceId
```
Get-SqlDscRSVersion -InstanceId <String> [-AllowMissing] 
 [<CommonParameters>]
```

## DESCRIPTION
Reads CurrentVersion from the registry or uses the value in a setup
configuration.
The command does not query the report server CIM provider.
If the instance name is not registered, the command returns no object.

## EXAMPLES

### EXAMPLE 1
```
Get-SqlDscRSVersion -InstanceName 'SSRS'
```

Get the installed version of SQL Server Reporting Services.

### EXAMPLE 2
```
Get-SqlDscRSVersion -InstanceName 'PBIRS' -AllowMissing
```

Get the version of Power BI Report Server if the registry contains it.

### EXAMPLE 3
```
Get-SqlDscRSVersion -InstanceId 'MSRS13.MSSQLSERVER'
```

Get the version of a registered SQL Server 2016 report server instance.

### EXAMPLE 4
```
Get-SqlDscRSVersion -InstanceId 'SSRS' -AllowMissing
```

Get the version by registry ID if the version is available.

### EXAMPLE 5
```
$setupConfiguration = Get-SqlDscRSSetupConfiguration -InstanceName 'SSRS' -Property 'CurrentVersion'
Get-SqlDscRSVersion -SetupConfiguration $setupConfiguration
```

Use the version in the setup object without reading the registry again.

### EXAMPLE 6
```
Get-SqlDscRSSetupConfiguration -Property 'CurrentVersion' |
    Get-SqlDscRSVersion
```

Get the version of each installed report server instance.

## PARAMETERS

### -AllowMissing
Return no object if the registry has no CurrentVersion value.
The command
still reports an invalid version or a registry access failure.

```yaml
Type: SwitchParameter
Parameter Sets: ByInstanceName, ByInstanceId
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -InstanceId
Supply the registry ID from `Get-SqlDscInstalledInstance` to skip instance
discovery.
On older installations, the ID can differ from the instance name.

```yaml
Type: String
Parameter Sets: ByInstanceId
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -InstanceName
Specify the name of the local report server instance, such as SSRS or PBIRS.

```yaml
Type: String
Parameter Sets: ByInstanceName
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SetupConfiguration
Supply a setup configuration that includes CurrentVersion.
You can
pipe the output of `Get-SqlDscRSSetupConfiguration` to this command.

```yaml
Type: Object
Parameter Sets: BySetupConfiguration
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

### `System.Management.Automation.PSCustomObject`
### Accepts setup configuration object via pipeline.
## OUTPUTS

### `System.Version`
### Returns the version of the Reporting Services instance.
## NOTES

## RELATED LINKS




