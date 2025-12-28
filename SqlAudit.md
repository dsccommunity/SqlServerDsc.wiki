## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **InstanceName** | Key | System.String | The name of the _SQL Server_ instance to be configured. Default value is `'MSSQLSERVER'`. | |
| **Name** | Key | System.String | The name of the audit. | |
| **AuditFilter** | Write | System.String | | |
| **AuditGuid** | Write | System.String | | |
| **Credential** | Write | System.Management.Automation.PSCredential | Specifies the credential to use to connect to the _SQL Server_ instance. If parameter **Credential'* is not provided then the resource instance is run using the credential that runs the configuration. | |
| **Enabled** | Write | System.Boolean | Specifies if the audit should be enabled. Defaults to `$false`. | |
| **Ensure** | Write | Ensure | Specifies if the server audit should be present or absent. If set to `Present` the audit will be added if it does not exist, or updated if the audit exist. If `Absent` then the audit will be removed from the server. Defaults to `Present`. | `Present`, `Absent` |
| **Force** | Write | System.Boolean | Specifies if it is allowed to re-create the server audit if a current audit exist with the same name but of a different audit type. Defaults to `$false` not allowing server audits to be re-created. | |
| **LogType** | Write | System.String | Specifies the to which log an audit logs to. Mutually exclusive to parameter **Path**. | `SecurityLog`, `ApplicationLog` |
| **MaximumFiles** | Write | System.UInt32 | Specifies the number of files on disk. Mutually exclusive to parameter **MaximumRolloverFiles**. Mutually exclusive to parameter **LogType**. | |
| **MaximumFileSize** | Write | System.UInt32 | Specifies the maximum file size in units by parameter **MaximumFileSizeUnit**. If this is specified the parameter **MaximumFileSizeUnit** must also be specified. Mutually exclusive to parameter **LogType**. Minimum allowed value is 2 (MB). It also allowed to set the value to 0 which mean unlimited file size. | |
| **MaximumFileSizeUnit** | Write | System.String | Specifies the unit that is used for the file size. If this is specified the parameter **MaximumFileSize** must also be specified. Mutually exclusive to parameter **LogType**. | `Megabyte`, `Gigabyte`, `Terabyte` |
| **MaximumRolloverFiles** | Write | System.UInt32 | Specifies the amount of files on disk before SQL Server starts reusing the files. Mutually exclusive to parameter **MaximumFiles** and **LogType**. | |
| **OnFailure** | Write | System.String | Specifies what should happen when writing events to the store fails. This can be `Continue`, `FailOperation`, or `Shutdown`. | `Continue`, `FailOperation`, `Shutdown` |
| **Path** | Write | System.String | Specifies the destination path for a file audit. Mutually exclusive to parameter **LogType**. | |
| **Port** | Write | System.UInt16 | Specifies the TCP port number to use when connecting to the _SQL Server_ instance. This parameter is only applicable when connecting via TCP/IP. If not specified for a named instance, the SQL Server Browser service will be used to determine the port. For default instances, port 1433 is used by default. | |
| **Protocol** | Write | System.String | Specifies the network protocol to use when connecting to the _SQL Server_ instance. Valid values are `'tcp'` for TCP/IP, `'np'` for Named Pipes, and `'lpc'` for Shared Memory. If not specified, the connection will use the default protocol order configured on the client. | `tcp`, `np`, `lpc` |
| **QueueDelay** | Write | System.UInt32 | Specifies the maximum delay before a event is written to the store. When set to low this could impact server performance. When set to high events could be missing when a server crashes. | |
| **ReserveDiskSpace** | Write | System.Boolean | Specifies if the needed file space should be reserved. only needed when writing to a file log. Mutually exclusive to parameter **LogType**. | |
| **ServerName** | Write | System.String | The host name of the _SQL Server_ to be configured. Default value is the current computer name. | |
| **Reasons** | Read | SqlReason[] | Returns the reason a property is not in desired state. | |

## Description

The `SqlAudit` DSC resource is used to create, modify, or remove
server audits.

The built-in parameter **PSDscRunAsCredential** can be used to run the resource
as another user. The resource will then authenticate to the SQL Server
instance as that user. It also possible to instead use impersonation by the
parameter **Credential**.

## Requirements

* Target machine must be running Windows Server 2012 or later.
* Target machine must be running SQL Server Database Engine 2012 or later.
* Target machine must have access to the SQLPS PowerShell module or the SqlServer
  PowerShell module.

## Known issues

All issues are not listed here, see [here for all open issues](https://github.com/dsccommunity/SqlServerDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+SqlAudit).

### Property **Reasons** does not work with **PSDscRunAsCredential**

When using the built-in parameter **PSDscRunAsCredential** the read-only
property **Reasons** will return empty values for the properties **Code**
and **Phrase. The built-in property **PSDscRunAsCredential** does not work
together with class-based resources that using advanced type like the parameter
**Reasons** have.

### Using **Credential** property

SQL Authentication and Group Managed Service Accounts is not supported as
impersonation credentials. Currently only Windows Integrated Security is
supported to use as credentials.

For Windows Authentication the username must either be provided with the User
Principal Name (UPN), e.g. `username@domain.local` or if using non-domain
(for example a local Windows Server account) account the username must be
provided without the NetBIOS name, e.g. `username`. Using the NetBIOS name, e.g
using the format `DOMAIN\username` will not work.

See more information in [Credential Overview](https://github.com/dsccommunity/SqlServerDsc/wiki/CredentialOverview).

## Examples

### Example 1

This example shows how to ensure that an audit destination
is absent on the instance sqltest.company.local\DSC.

```powershell
Configuration Example
{
    param
    (
        [Parameter(Mandatory = $true)]
        [System.Management.Automation.PSCredential]
        $SqlAdministratorCredential
    )

    Import-DscResource -ModuleName SqlServerDsc

    node localhost
    {
        SqlAudit FileAudit_Server
        {
            Ensure               = 'Present'
            ServerName           = 'SQL2019-01'
            InstanceName         = 'INST01'
            Name                 = 'FileAudit'
            Path                 = 'C:\Temp\audit'
            MaximumFileSize      = 10
            MaximumFileSizeUnit  = 'Megabyte'
            MaximumRolloverFiles = 11
            Enabled              = $true
            Credential           = $SqlAdministratorCredential
        }
    }
}
```

### Example 2

This example shows how to ensure that the windows security event log
audit destination is present on the instance sqltest.company.local\DSC.

```powershell
Configuration Example
{
    param
    (
        [Parameter(Mandatory = $true)]
        [System.Management.Automation.PSCredential]
        $SqlAdministratorCredential
    )

    Import-DscResource -ModuleName SqlServerDsc

    node localhost
    {
        SqlAudit SecurityLogAudit_Server
        {
            Ensure               = 'Present'
            ServerName           = 'sqltest.company.local'
            InstanceName         = 'DSC'
            Name                 = 'SecLogAudit'
            LogType              = 'SecurityLog'
            Enabled              = $true
            Credential           = $SqlAdministratorCredential
        }
    }
}
```

### Example 3

This example shows how to ensure that the windows security event log
audit destination is present on the instance sqltest.company.local\DSC.
The server should shutdown when logging is not possible.

```powershell
Configuration Example
{
    param
    (
        [Parameter(Mandatory = $true)]
        [System.Management.Automation.PSCredential]
        $SqlAdministratorCredential
    )

    Import-DscResource -ModuleName SqlServerDsc

    node localhost
    {
        SqlAudit SecurityLogAudit_Server
        {
            Ensure       = 'Present'
            ServerName   = 'sqltest.company.local'
            InstanceName = 'DSC'
            Name         = 'SecLogAudit'
            OnFailure    = 'Shutdown'
            Enabled      = $true
            Credential   = $SqlAdministratorCredential
        }
    }
}
```

### Example 4

This example shows how to ensure that the windows security event log
audit destination is present on the instance sqltest.company.local\DSC.
and adds a filter so only users with a name lie administrator are audited

```powershell
Configuration Example
{
    param
    (
        [Parameter(Mandatory = $true)]
        [System.Management.Automation.PSCredential]
        $SqlAdministratorCredential
    )

    Import-DscResource -ModuleName SqlServerDsc

    node localhost
    {
        SqlAudit SecurityLogAudit_Server
        {
            Ensure       = 'Present'
            ServerName   = 'sqltest.company.local'
            InstanceName = 'DSC'
            Name         = 'SecLogAudit'
            LogType      = 'SecurityLog'
            Enabled      = $true
            AuditFilter  = '([server_principal_name] like ''%ADMINISTRATOR'')'
            Credential   = $SqlAdministratorCredential
        }
    }
}
```

### Example 5

This example shows how to ensure that an audit destination
is absent on the instance sqltest.company.local\DSC.

```powershell
Configuration Example
{
    param
    (
        [Parameter(Mandatory = $true)]
        [System.Management.Automation.PSCredential]
        $SqlAdministratorCredential
    )

    Import-DscResource -ModuleName SqlServerDsc

    node localhost
    {
        SqlAudit FileAudit_Server
        {
            Ensure       = 'Absent'
            ServerName   = 'sqltest.company.local'
            InstanceName = 'DSC'
            Name         = 'FileAudit'
            Credential   = $SqlAdministratorCredential
        }
    }
}
```


