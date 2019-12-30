## Summary
All version of SQL Server from 2008 to 2017 are covered by AutomatedLab. AL knows about standard parameters for all roles but allows a fair amount of customization. For standard scenarios it is totally sufficient to assign the desired SQL Server role to a machine. This leaves everything on default which should be fine if you just need a database in your lab.

## Role Assignment
The simple assignment that takes the default settings is only on line of code. It works the same for SQL 2008 to 2017. The role names are: SQLServer2008, SQLServer2008R2, SQLServer2012, SQLServer2014, SQLServer2016 and SQLServer2017.

``` PowerShell
Add-LabMachineDefinition -Name SQL1 -OperatingSystem 'Windows 2012 R2 SERVERDATACENTER' -Roles SQLServer2012
```

The next example demonstrates the usage of all available parameters:
``` PowerShell
$role = Get-LabMachineRoleDefinition -Role SQLServer2016 @{
    Features = 'SQL,Tools'
    InstanceName = 'Instance1'
    SQLSvcAccount = 'contoso\install'
    SQLSvcPassword = 'Somepass1'
    AgtSvcStartupType = 'Automatic'
}
Add-LabMachineDefinition -Name SQL2 -DomainName contoso.com -Roles $role
```

## SQL on Azure

In case you are using SQL Server on Azure, we will automatically try to deploy the SQL SKU instead of a standard Windows server instance. In order to circumvent that and create a standard VM with your own configuration, please provide any role properties like Features or an instance name. This will trigger our cmdlets to select a normal VM image SKU instead.

## Installation Process
The installation is done when calling 'Install-Lab' without using additional parameters. To start only the SQL Server installation, you can use 'Install-Lab -SQLServers.
Requirements
This role cannot be assigned to a client OS. Some SQL versions require a certain version of the .net Framework. AL takes care about this prerequisite.
When working on Hyper-V you must add the SQL Server ISO file to the lab. The name of the ISO must have the same name as the SQL role you want to install.
Add-LabIsoImageDefinition -Name SQLServer2014 -Path $labSources\ISOs\en_sql_server_2014_standard_edition_with_service_pack_2_x64_dvd_8961564.iso
On Azure, this is not required. AL select an image with SQL Server already installed.

## Install sample databases  
To install the official sample databases, you can simply say so in your role definition.  
```powershell
$role = Get-LabMachineRoleDefinition -Role SQLServer2014 -Properties @{InstallSampleDatabase = 'true' }
Add-LabMachineDefinition -Name POSHDB1 -Memory 2GB -Roles $role
```  
This will automatically pull the current version of the database fitting your SQL edition from the download links specified in the module manifest, AutomatedLab.psd1.  
Additionally, you can use the following cmdlet after your lab has been installed:  
```powershell
Install-LabSqlSampleDatabases -Machine (Get-LabVm -Role SQLServer2014 | Select-Object -First 1)
```

## Parameters and Default Values
The following table contains all the parameters the SQL role offers including the default values. All these parameters are actually provided by the SQL Server installation routine. For further documentation please refer to [Install SQL Server from the Command Prompt](https://docs.microsoft.com/en-us/sql/database-engine/install-windows/install-sql-server-2016-from-the-command-prompt#Install). SQL Server supports way more parameters as defines in the table below, however AL can only handle these ones yet.

* Features:                        SQL,AS,RS,IS,Tools
* InstanceName:                    MSSQLServer
* Collation:                       Latin1_General_CI_AS
* SQLSvcAccount:                   NT Authority\Network Service
* SQLSvcPassword:
* AgtSvcAccount:                   NT Authority\System
* AgtSvcPassword:
* RsSvcAccount:                    NT Authority\Network Service
* RsSvcPassword:
* AgtSvcStartupType:               Disabled
* BrowserSvcStartupType:           Disabled
* RsSvcStartupType:                Automatic
* AsSysAdminAccounts:              BUILTIN\Administrators
* AsSvcAccount:                    NT Authority\System
* IsSvcAccount:                    NT Authority\System
* SQLSysAdminAccounts:             BUILTIN\Administrators
* InstallSampleDatabase:           true, false
* ConfigurationFile:

## Internals
The SQL Server installation is running in a scheduled job. For troubleshooting logs and the command that is actually used to trigger the installation can be found in the directory C:\DeployDebug.
If more than one SQL Server is defined in the lab, up to four are installed in parallel. If a configuration file is specified alongside parameters the configuration file will be copied to all necessary machines and used automatically.  
In case accounts are used that are neither BUILTIN or NT Authority accounts, they will be created either locally (if no domain is specified) or domain-wide (if the username is domain\user or user@domain).

##Configuration File
The following configuration file was tested:

```
;SQL Server 2012 Configuration File
[OPTIONS]
; Specifies a Setup work flow, like INSTALL, UNINSTALL, or UPGRADE. This is a required parameter. 
ACTION="Install"
; Detailed help for command line argument ENU has not been defined yet. 
ENU="True"
; Parameter that controls the user interface behavior. Valid values are Normal for the full UI,AutoAdvance for a simplied UI, and EnableUIOnServerCore for bypassing Server Core setup GUI block. 
;UIMODE="Normal"
; Setup will not display any user interface. 
QUIET="True"
; Setup will display progress only, without any user interaction. 
QUIETSIMPLE="False"
; Specify whether SQL Server Setup should discover and include product updates. The valid values are True and False or 1 and 0. By default SQL Server Setup will include updates that are found. 
UpdateEnabled="False"
; Specifies features to install, uninstall, or upgrade. The list of top-level features include SQL, AS, RS, IS, MDS, and Tools. The SQL feature will install the Database Engine, Replication, Full-Text, and Data Quality Services (DQS) server. The Tools feature will install Management Tools, Books online components, SQL Server Data Tools, and other shared components. 
FEATURES=SQLENGINE,RS,Tools
; Specify the location where SQL Server Setup will obtain product updates. The valid values are "MU" to search Microsoft Update, a valid folder path, a relative path such as .\MyUpdates or a UNC share. By default SQL Server Setup will search Microsoft Update or a Windows Update service through the Window Server Update Services. 
UpdateSource="MU"
; Displays the command line parameters usage 
HELP="False"
; Specifies that the detailed Setup log should be piped to the console. 
INDICATEPROGRESS="False"
; Specifies that Setup should install into WOW64. This command line argument is not supported on an IA64 or a 32-bit system. 
X86="False"
; Specify the root installation directory for shared components.  This directory remains unchanged after shared components are already installed. 
INSTALLSHAREDDIR="C:\Program Files\Microsoft SQL Server"
; Specify the root installation directory for the WOW64 shared components.  This directory remains unchanged after WOW64 shared components are already installed. 
INSTALLSHAREDWOWDIR="C:\Program Files (x86)\Microsoft SQL Server"
; Specify a default or named instance. MSSQLSERVER is the default instance for non-Express editions and SQLExpress for Express editions. This parameter is required when installing the SQL Server Database Engine (SQL), Analysis Services (AS), or Reporting Services (RS). 
INSTANCENAME="CONFIG"
; Specify the Instance ID for the SQL Server features you have specified. SQL Server directory structure, registry structure, and service names will incorporate the instance ID of the SQL Server instance. 
INSTANCEID="CONFIG"
; Specify that SQL Server feature usage data can be collected and sent to Microsoft. Specify 1 or True to enable and 0 or False to disable this feature. 
SQMREPORTING="False"
; Specify if errors can be reported to Microsoft to improve future SQL Server releases. Specify 1 or True to enable and 0 or False to disable this feature. 
ERRORREPORTING="False"
; Specify the installation directory. 
INSTANCEDIR="C:\Program Files\Microsoft SQL Server"
; Agent account name 
AGTSVCACCOUNT="NT Service\SQLAgent$CONFIG"
; Auto-start service after installation.  
AGTSVCSTARTUPTYPE="Manual"
; CM brick TCP communication port 
COMMFABRICPORT="0"
; How matrix will use private networks 
COMMFABRICNETWORKLEVEL="0"
; How inter brick communication will be protected 
COMMFABRICENCRYPTION="0"
; TCP port used by the CM brick 
MATRIXCMBRICKCOMMPORT="0"
; Startup type for the SQL Server service. 
SQLSVCSTARTUPTYPE="Automatic"
; Level to enable FILESTREAM feature at (0, 1, 2 or 3). 
FILESTREAMLEVEL="0"
; Set to "1" to enable RANU for SQL Server Express. 
ENABLERANU="False"
; Specifies a Windows collation or an SQL collation to use for the Database Engine. 
SQLCOLLATION="SQL_Latin1_General_CP1_CI_AS"
; Account for SQL Server service: Domain\User or system account. 
SQLSVCACCOUNT="NT Service\MSSQL$CONFIG"
; Windows account(s) to provision as SQL Server system administrators. 
SQLSYSADMINACCOUNTS="Administrators"
; The default is Windows Authentication. Use "SQL" for Mixed Mode Authentication. 
SECURITYMODE="SQL"
; Provision current user as a Database Engine system administrator for SQL Server 2012 Express. 
ADDCURRENTUSERASSQLADMIN="False"
; Specify 0 to disable or 1 to enable the TCP/IP protocol. 
TCPENABLED="1"
; Specify 0 to disable or 1 to enable the Named Pipes protocol. 
NPENABLED="1"
; Startup type for Browser Service. 
BROWSERSVCSTARTUPTYPE="Automatic"
; Specifies the password for the SQL Server SA account.
SAPWD="Somepass1"
```
