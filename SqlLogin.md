## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **InstanceName** | Key | String | Name of the _SQL Server_ instance to be configured. | |
| **Name** | Key | String | The name of the login. | |
| **DefaultDatabase** | Write | String | Specifies the default database name. | |
| **Disabled** | Write | Boolean | Specifies if the login is disabled. Default value is `$false`. | |
| **Ensure** | Write | String | The specified login should be `'Present'` or `'Absent'`. Default is `'Present'`. | `Present`, `Absent` |
| **Language** | Write | String | Specifies the default language. | |
| **LoginCredential** | Write | PSCredential | Specifies the password as a `[PSCredential]` object. Only applies to _SQL Logins_. | |
| **LoginMustChangePassword** | Write | Boolean | Specifies if the login is required to have its password change on the next login. Only applies to _SQL Logins_. This cannot be updated on a pre-existing _SQL Login_ and any attempt to do this will throw an exception. | |
| **LoginPasswordExpirationEnabled** | Write | Boolean | Specifies if the login password is required to expire in accordance to the operating system security policy. Only applies to _SQL Logins_. | |
| **LoginPasswordPolicyEnforced** | Write | Boolean | Specifies if the login password is required to conform to the password policy specified in the system security policy. Only applies to _SQL Logins_. | |
| **LoginType** | Write | String | The type of login to be created. If LoginType is `'WindowsUser'` or `'WindowsGroup'` then provide the name in the format `DOMAIN\name`. Default is `'WindowsUser'`. The login types `'Certificate'`, `'AsymmetricKey'`, `'ExternalUser'`, and `'ExternalGroup'` are not yet implemented and will currently throw an exception if used. | `WindowsUser`, `WindowsGroup`, `SqlLogin`, `Certificate`, `AsymmetricKey`, `ExternalUser`, `ExternalGroup` |
| **ServerName** | Write | String | The hostname of the _SQL Server_ to be configured. Default value is the current computer name. | |
| **Sid** | Write | String | Specifies the security identifier (SID) for the login. Only applies to _SQL Logins_. The value should be a hexadecimal string (e.g. `'0x1234...'`). | |

## Description

The `SqlLogin` DSC resource manages SQL Server logins
for a SQL Server instance.

## Requirements

* Target machine must be running Windows Server 2012 or later.
* Target machine must be running SQL Server Database Engine 2012 or later.
* When the `LoginType` of `'SqlLogin'` is used, then the login authentication
  mode must have been set to `Mixed` or `Normal`. If set to `Integrated`
  and error will be thrown.
* The `LoginMustChangePassword` parameter is only valid on a `SqlLogin`
  where the `LoginType` parameter is set to `'SqlLogin'`.
* The `LoginMustChangePassword` parameter can **not** be used to change
  this setting on a pre-existing `SqlLogin` - This parameter can only
  be used when creating a new `SqlLogin` and where subsequent updates will
  not be applied or, alternatively, when the desired state will not change (for example,
  where `LoginMustChangePassword` is initially set to `$false` and will always
  be set to `$false`).
* The `LoginPasswordPolicyEnforced` parameter cannot be set to `$false` if
  the parameter `LoginPasswordExpirationEnabled` is set to `$true`, or if
  the property `PasswordExpirationEnabled` of the login has already been
  set to `$true` by other means. It will result in the error
  _"The CHECK_EXPIRATION option cannot be used when CHECK_POLICY is OFF"_.
  If the parameter `LoginPasswordPolicyEnforced` is set to to `$false` then
  `LoginPasswordExpirationEnabled` must also be set to `$false`.

## Known issues

All issues are not listed here, see [here for all open issues](https://github.com/dsccommunity/SqlServerDsc/issues?q=is%3Aissue+is%3Aopen+in%3Atitle+SqlLogin).

## Examples

### Example 1

This example shows how to ensure that the SQL logins 'SqlLogin' and
'SqlLogin2' exist, where 'SqlLogin2' is created with an explicit SID.

```powershell
Configuration Example
{
    param
    (
        [Parameter(Mandatory = $true)]
        [System.Management.Automation.PSCredential]
        $SqlAdministratorCredential,

        [Parameter(Mandatory = $true)]
        [System.Management.Automation.PSCredential]
        $LoginCredential
    )

    Import-DscResource -ModuleName 'SqlServerDsc'

    node localhost
    {
        SqlLogin 'Add_SqlLogin'
        {
            Ensure                         = 'Present'
            Name                           = 'SqlLogin'
            LoginType                      = 'SqlLogin'
            ServerName                     = 'TestServer.company.local'
            InstanceName                   = 'DSC'
            LoginCredential                = $LoginCredential
            LoginMustChangePassword        = $false
            LoginPasswordExpirationEnabled = $true
            LoginPasswordPolicyEnforced    = $true
            PsDscRunAsCredential           = $SqlAdministratorCredential
        }

        SqlLogin 'Add_SqlLogin_Set_Login_Sid'
        {
            Ensure                         = 'Present'
            Name                           = 'SqlLogin2'
            LoginType                      = 'SqlLogin'
            ServerName                     = 'TestServer.company.local'
            InstanceName                   = 'DSC'
            LoginCredential                = $LoginCredential
            LoginMustChangePassword        = $false
            LoginPasswordExpirationEnabled = $true
            LoginPasswordPolicyEnforced    = $true
            PsDscRunAsCredential           = $SqlAdministratorCredential
            Sid                            = '0x5283175DBF354E508FB7582940E87500'
        }
    }
}
```

### Example 2

This example shows how to ensure that the Windows user 'CONTOSO\WindowsUser',
'CONTOSO\WindowsUser2', 'CONTOSO\WindowsUser3',
and Windows group 'CONTOSO\WindowsGroup' exists.

```powershell
Configuration Example
{
    param
    (
        [Parameter(Mandatory = $true)]
        [System.Management.Automation.PSCredential]
        $SqlAdministratorCredential
    )

    Import-DscResource -ModuleName 'SqlServerDsc'

    node localhost
    {
        SqlLogin 'Add_WindowsUser'
        {
            Ensure               = 'Present'
            Name                 = 'CONTOSO\WindowsUser'
            LoginType            = 'WindowsUser'
            ServerName           = 'TestServer.company.local'
            InstanceName         = 'DSC'
            PsDscRunAsCredential = $SqlAdministratorCredential
        }

        SqlLogin 'Add_DisabledWindowsUser'
        {
            Ensure               = 'Present'
            Name                 = 'CONTOSO\WindowsUser2'
            LoginType            = 'WindowsUser'
            ServerName           = 'TestServer.company.local'
            InstanceName         = 'DSC'
            PsDscRunAsCredential = $SqlAdministratorCredential
            Disabled             = $true
        }

        SqlLogin 'Add_WindowsUser_Set_Default_Database'
        {
            Ensure               = 'Present'
            Name                 = 'CONTOSO\WindowsUser3'
            LoginType            = 'WindowsUser'
            ServerName           = 'TestServer.company.local'
            InstanceName         = 'DSC'
            DefaultDatabase      = 'contoso'
            PsDscRunAsCredential = $SqlAdministratorCredential
        }

        SqlLogin 'Add_WindowsGroup'
        {
            Ensure               = 'Present'
            Name                 = 'CONTOSO\WindowsGroup'
            LoginType            = 'WindowsGroup'
            ServerName           = 'TestServer.company.local'
            InstanceName         = 'DSC'
            PsDscRunAsCredential = $SqlAdministratorCredential
        }
    }
}
```

### Example 3

This example shows how to remove the Windows user 'CONTOSO\WindowsUser',
Windows group 'CONTOSO\WindowsGroup', and the SQL Login 'SqlLogin'.

```powershell
Configuration Example
{
    Import-DscResource -ModuleName 'SqlServerDsc'

    node localhost
    {
        SqlLogin 'Remove_WindowsUser'
        {
            Ensure       = 'Absent'
            Name         = 'CONTOSO\WindowsUser'
            LoginType    = 'WindowsUser'
            ServerName   = 'TestServer.company.local'
            InstanceName = 'DSC'
        }

        SqlLogin 'Remove_WindowsGroup'
        {
            Ensure       = 'Absent'
            Name         = 'CONTOSO\WindowsGroup'
            LoginType    = 'WindowsGroup'
            ServerName   = 'TestServer.company.local'
            InstanceName = 'DSC'
        }

        SqlLogin 'Remove_SqlLogin'
        {
            Ensure       = 'Absent'
            Name         = 'SqlLogin'
            LoginType    = 'SqlLogin'
            ServerName   = 'TestServer.company.local'
            InstanceName = 'DSC'
        }
    }
}
```



