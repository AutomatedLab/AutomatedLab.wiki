## Summary

The Office 2016 Role is installing Office 2013 in a predefined standard configuration. If not customized, Office 2016 is installed in the computer licensing mode. There is an option to switch to shared computer activation.

## Role Assignment
The role can be assigned to a machine like this:
``` PowerShell
Add-LabMachineDefinition -Name Client1 -OperatingSystem 'Windows 10 Enterprise' -Roles Office2016

$role = Get-LabMachineRoleDefinition -Role Office2016 -Properties @{ SharedComputerLicensing = '1' }
Add-LabMachineDefinition -Name Client2 -OperatingSystem 'Windows 10 Enterprise' -Roles $role
```

## Requirements
In order to install this role, the Office 2016 ISO image needs to be added to the lab. Adding the ISO works like this:

``` PowerShell
Add-LabIsoImageDefinition -Name Office2016 -Path E:\LabSources\ISOs\en_office_professional_plus_2016_x86_x64_dvd_6962141.iso
```

## Installation Process
The installation is covered when calling 'Install-Lab' without using additional parameters. To start only the Office 2016 installation, you can use 'Install-Lab -Office2016'.

