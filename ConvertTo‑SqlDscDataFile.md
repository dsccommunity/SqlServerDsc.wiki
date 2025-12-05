## SYNOPSIS
Converts a DatabaseFileSpec object to a SMO DataFile object.

## SYNTAX

```
ConvertTo-SqlDscDataFile [-FileGroupObject] <FileGroup> [-DataFileSpec] <DatabaseFileSpec>
 [<CommonParameters>]
```

## DESCRIPTION
This command takes a DatabaseFileSpec specification object and converts it
to a SMO (SQL Server Management Objects) DataFile object.
This is used
internally when creating databases with custom file configurations.

## EXAMPLES

### EXAMPLE 1
```
$fileSpec = New-SqlDscDataFile -Name 'TestDB_Data' -FileName 'C:\SQLData\TestDB.mdf' -AsSpec
$fileGroup = [Microsoft.SqlServer.Management.Smo.FileGroup]::new($database, 'PRIMARY')
$dataFile = ConvertTo-SqlDscDataFile -FileGroupObject $fileGroup -DataFileSpec $fileSpec
```

Converts a DatabaseFileSpec to a SMO DataFile object.

## PARAMETERS

### -DataFileSpec
The DatabaseFileSpec object containing the data file configuration.

```yaml
Type: DatabaseFileSpec
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -FileGroupObject
The SMO FileGroup object to which the DataFile will belong.

```yaml
Type: FileGroup
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None.
### This command does not accept pipeline input.
## OUTPUTS

### `Microsoft.SqlServer.Management.Smo.DataFile`
### Returns a SMO DataFile object bound to the provided FileGroup.
## NOTES

## RELATED LINKS




