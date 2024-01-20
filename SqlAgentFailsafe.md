# SqlAgentFailsafe

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Required | String | The name of the _SQL Server Agent_ failsafe operator. | |
| **Ensure** | Write | String | Specifies if the _SQL Server Agent_ failsafe operator should be present or absent. Default value is `'Present'`. | `Present`, `Absent` |
| **ServerName** | Write | String | The host name of the _SQL Server_ to be configured. Default value is the current computer name. | |
| **InstanceName** | Key | String | The name of the _SQL Server_ instance to be configured. | |
| **NotificationMethod** | Write | String | The method of notification for the failsafe operator. The default value is `'None'`. | `None`, `NotifyEmail`, `Pager`, `NetSend`, `NotifyAll` |

## Description

The `SqlAgentFailsafe` DSC resource is used to add/remove the SQL Agent
Failsafe Operator. The resource can also update the Notification method.

## Requirements

* Target machine must be running Windows Server 2012 or later.
* Target machine must be running SQL Server Database Engine 2012 or later.

## Known issues

All issues are not listed here, see [here for all open issues](https://github.com/dsccommunity/SqlServerDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+SqlAgentFailsafe).

## Examples

### Example 1

This example shows how to ensure that the SQL Agent
Failsafe Operator 'FailsafeOp' exists with the correct Notification.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'SqlServerDsc'

    node localhost
    {
        SqlAgentFailsafe 'Add_FailsafeOp'
        {
            Ensure             = 'Present'
            Name               = 'FailsafeOp'
            ServerName         = 'TestServer'
            InstanceName       = 'MSSQLServer'
            NotificationMethod = 'NotifyEmail'
        }
    }
}
```

### Example 2

This example shows how to ensure that the SQL Agent
failsafe operator FailsafeOp does not exist.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'SqlServerDsc'

    node localhost
    {
        SqlAgentFailsafe 'Remove_FailsafeOp'
        {
            Ensure       = 'Absent'
            Name         = 'FailsafeOp'
            ServerName   = 'TestServer'
            InstanceName = 'MSSQLServer'
        }
    }
}
```


