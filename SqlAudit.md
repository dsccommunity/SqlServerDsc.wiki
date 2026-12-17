## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **InstanceName** | Key | System.String | The name of the _SQL Server_ instance to be configured. Default value is `'MSSQLSERVER'`. | |
| **Name** | Key | System.String | For each operation, specify the name of the server audit on the target instance. | |
| **AuditFilter** | Write | System.String | Use a predicate expression to select which events the audit records. If you omit **AuditFilter** when you create an audit, the audit records all events that its audit specifications select. For the syntax, see [CREATE SERVER AUDIT](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-server-audit-transact-sql). | |
| **AuditGuid** | Write | System.String | If a database audit specification must work across replicas, use the same audit GUID on each replica. Specify the GUID when you create the audit. You cannot change the GUID of an existing audit in place. | |
| **Credential** | Write | System.Management.Automation.PSCredential | Specifies the credential to use to connect to the _SQL Server_ instance. If parameter **Credential'* is not provided then the resource instance is run using the credential that runs the configuration. | |
| **Enabled** | Write | System.Boolean | Set **Enabled** to `$true` to enable the audit or to `$false` to disable it. If you omit this parameter, a new or replacement audit starts disabled. An existing audit keeps its current state. | |
| **Ensure** | Write | Ensure | By default, **Ensure** has the value `Present`. With this value, _SqlAudit_ creates or updates the audit. To create an audit, specify either **Path** or **LogType**. To remove the audit, set **Ensure** to `Absent`. | `Present`, `Absent` |
| **Force** | Write | System.Boolean | By default, _SqlAudit_ prevents a change between a file destination (**Path**) and a Windows event log (**LogType**). To allow this change, set **Force** to `$true`. _SqlAudit_ then removes the existing audit and creates a new audit with the selected destination. | |
| **LogType** | Write | System.String | If you create an audit without **Path**, you must select a Windows event log. Set **LogType** to `ApplicationLog` or `SecurityLog`. When you select an event log, omit **Path**, **MaximumFiles**, **MaximumFileSize**, **MaximumFileSizeUnit**, **MaximumRolloverFiles**, and **ReserveDiskSpace**. To replace a file audit with an event log audit, set **Force** to `$true`. | `SecurityLog`, `ApplicationLog` |
| **MaximumFiles** | Write | System.UInt32 | Use **MaximumFiles** to limit the number of audit files and keep the existing files. If _SQL Server_ needs another file after it reaches this limit, audited operations can fail. For a new audit, specify the directory in **Path**. You cannot use **MaximumFiles** with **MaximumRolloverFiles** or **LogType**. | |
| **MaximumFileSize** | Write | System.UInt32 | To limit the size of each audit file, specify **MaximumFileSize** and **MaximumFileSizeUnit** together. For a new audit, specify **Path** and use a size from `2` to `2147483647`. If you omit both size parameters, the new audit has no file size limit. To remove an existing limit, set **MaximumFileSize** to `0` and specify **MaximumFileSizeUnit**. You cannot use **MaximumFileSize** with **LogType**. | |
| **MaximumFileSizeUnit** | Write | System.String | Set **MaximumFileSizeUnit** to `Megabyte`, `Gigabyte`, or `Terabyte`. You must specify **MaximumFileSizeUnit** and **MaximumFileSize** together. For a new file audit, also specify **Path**. You cannot use **MaximumFileSizeUnit** with **LogType**. | `Megabyte`, `Gigabyte`, `Terabyte` |
| **MaximumRolloverFiles** | Write | System.UInt32 | Specify how many old audit files to keep in addition to the current file. Use a value from `0` to `2147483647`. If a new file would exceed this limit, _SQL Server_ deletes the oldest file. For a new audit, specify **Path** to select the directory. You cannot use **MaximumRolloverFiles** with **MaximumFiles**, **ReserveDiskSpace**, or **LogType**. | |
| **OnFailure** | Write | System.String | Select what happens if _SQL Server_ cannot write an audit event. By default, `Continue` lets the operation proceed without a record of the event. Use `FailOperation` to prevent the audited operation. Use `Shutdown` to stop the _SQL Server_ instance. If you select `Shutdown`, the account that connects to _SQL Server_ also needs the `SHUTDOWN` permission on the instance. | `Continue`, `FailOperation`, `Shutdown` |
| **Path** | Write | System.String | If you create an audit without **LogType**, use **Path** to specify the directory for the audit files. You cannot use **Path** and **LogType** together. Before you apply the configuration, create the directory. Give the _SQL Server_ service account permission to write to it. To replace an event log audit with a file audit, set **Force** to `$true`. | |
| **Port** | Write | System.UInt16 | Specifies the TCP port number to use when connecting to the _SQL Server_ instance. This parameter is only applicable when connecting via TCP/IP. If not specified for a named instance, the SQL Server Browser service will be used to determine the port. For default instances, port 1433 is used by default. | |
| **Protocol** | Write | System.String | Specifies the network protocol to use when connecting to the _SQL Server_ instance. Valid values are `'tcp'` for TCP/IP, `'np'` for Named Pipes, and `'lpc'` for Shared Memory. If not specified, the connection will use the default protocol order configured on the client. | `tcp`, `np`, `lpc` |
| **QueueDelay** | Write | System.UInt32 | Specify how long _SQL Server_ can wait before it processes audit events. Use a value from `1000` to `2147483647` milliseconds. A new audit uses `1000` milliseconds by default. For an existing audit, you can also set **QueueDelay** to `0` for synchronous delivery. | |
| **ReserveDiskSpace** | Write | System.Boolean | To reserve space for each audit file in advance, set **ReserveDiskSpace** to `$true`. If you specify **ReserveDiskSpace**, you must also specify **MaximumFiles**. This rule also applies if you explicitly set **ReserveDiskSpace** to its default value of `$false`. For a new audit, also specify **Path**, **MaximumFileSize**, and **MaximumFileSizeUnit**. You cannot use **ReserveDiskSpace** with **LogType** or **MaximumRolloverFiles**. | |
| **ServerName** | Write | System.String | The host name of the _SQL Server_ to be configured. Default value is the current computer name. | |
| **Reasons** | Read | SqlReason[] | Returns the reason a property is not in desired state. | |

## Description

Use _SqlAudit_ to create, change, or remove a server audit. You can
select where _SQL Server_ writes audit events and what happens if
it cannot write an event.

## Requirements

- The target node must run _Windows Server_ 2012 or later.
- The target instance must run _SQL Server Database Engine_ 2012 or later.
- The target node must have the _SqlServer_ or _SQLPS_ PowerShell module
  installed.

### SQL permissions

For each consistency check, the account that connects to _SQL Server_
must be able to read the audit settings. To create, change, or remove
an audit, this account needs `ALTER ANY SERVER AUDIT` on the instance.
This permission also lets the account read the audit settings.

By default, _SqlAudit_ connects as the account that runs the resource.
To run the entire resource as a different user, set **PsDscRunAsCredential**.
If only the SQL connection needs a different account, set **Credential**
instead.

**Credential** requires a Windows account. Use `user@domain.local` for
a domain account or `user` for a local account. You cannot use a SQL
login or a group managed service account for impersonation. For more
information, see
[Credential overview](https://github.com/dsccommunity/SqlServerDsc/wiki/Credential-overview).

## Choose an audit destination

When you create an audit, specify either **Path** or **LogType**.
You cannot use both parameters together.

### Write events to files

Set **Path** to the directory for the audit files. Create the directory
before you apply the configuration. The account that runs the resource
must have access to this directory from the target node. The _SQL Server_
service account must have permission to write to the directory on the
database server.

### Write events to a Windows event log

Set **LogType** to `ApplicationLog` or `SecurityLog`. Omit all file
settings.

For `SecurityLog`, configure the Windows audit policy before you run
DSC. Give the _SQL Server_ service account permission to write to the
Security log. See [Write SQL Server Audit events to the Security log](https://learn.microsoft.com/en-us/sql/relational-databases/security/auditing/write-sql-server-audit-events-to-the-security-log).

## Start recording events

To enable a new audit, set **Enabled** to `$true`. If you omit this
parameter, the new audit starts disabled.

An audit specification selects the actions to record. Create a server
or database audit specification separately. Associate the specification
with the audit. Then enable the specification. To record only some of
these events, use **AuditFilter**.

## Manage audit files

To limit the size of each file, specify **MaximumFileSize** and
**MaximumFileSizeUnit** together. To limit the number of files, choose
one of the following options.

- Use **MaximumRolloverFiles** to specify how many old files to keep.
  If a new file would exceed this limit, _SQL Server_ deletes the
  oldest file.
- To keep all files, set **MaximumFiles**. Move older files to an
  archive before you reach the limit. If _SQL Server_ cannot create
  the next file, audited operations can fail.

## Change the destination of an existing audit

To switch between files and a Windows event log, _SqlAudit_ must
remove the audit and create it again. If you get error `SA0008`,
check the destination in your configuration. Set **Force** to `$true`
only if you intend to replace the audit.

After the change, check whether the new audit is enabled. If an audit
specification no longer refers to the audit, associate it with the
new audit.

## Known issues

If you use **PsDscRunAsCredential**, **Reasons** returns empty values
for **Code** and **Phrase**. To see why the audit differs from your
configuration, omit **PsDscRunAsCredential**. If the SQL connection
needs a different account, use **Credential**.

[View all open issues for SqlAudit](https://github.com/dsccommunity/SqlServerDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+SqlAudit).

## Examples

### Example 1

Create and enable a file audit with a 10 MB limit per file. Keep up to
11 older files in addition to the current file. Create the audit directory
and grant the SQL Server service account write access before running DSC.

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

Create and enable an audit that writes to the Windows Security log.
Configure the Windows audit policy and SQL Server service account
permissions first.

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

Configure the existing audit named SecLogAudit to shut down the SQL Server
instance if it cannot write audit events. The account applying this
change needs the SHUTDOWN permission.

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

Create and enable a Windows Security log audit. Limit the recorded events
to those where the server principal name ends in ADMINISTRATOR.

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

Remove the audit named FileAudit from the DSC instance on sqltest.company.local.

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


