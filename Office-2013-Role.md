## Summary

The Office 2013 Role is installing Office 2013 in a predefined standard configuration. If not customized, Office 2013 is installed in the computer licensing mode. There is an option to switch to shared computer activation.

## Role Assignment
The role can be assigned to a machine like this:
``` PowerShell
Add-LabMachineDefinition -Name Client1 -OperatingSystem 'Windows 10 Enterprise' -Roles Office2013
```

## Requirements
In order to install this role, the Office 2013 ISO image needs to be added to the lab. Adding the ISO works like this:

``` PowerShell
Add-LabIsoImageDefinition -Name Office2013 -Path E:\LabSources\ISOs\en_office_professional_plus_2013_with_sp1_x86_dvd_3928181.iso
```

## Installation Process
The installation is covered when calling 'Install-Lab' without using additional parameters. To start only the Office 2013 installation, you can use 'Install-Lab -Office2013'.