## Summary

The Office 2013 Role is installing Office 2013 in a predefined standard configuration. There are no options for further customizations yet.

## Requirements
In order to install this role, the Office 2013 ISO image needs to be added to the lab. Adding the ISO works like this:

``` PowerShell
Add-LabIsoImageDefinition -Name Office2013 -Path E:\LabSources\ISOs\en_office_professional_plus_2013_with_sp1_x86_dvd_3928181.iso
```

## Installation Process
The installation is covered when calling 'Install-Lab' without using additional parameters. To start only the Office 2013 installation, you can use 'Install-Lab -Office2013'.

