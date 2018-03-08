# Summary
Adding roles to AutomatedLab was painful and complicated and almost only possible if you know the internals of AutomatedLab and how all the parts are interconnected. The concept of custom roles have been introduced to quickly add new roles to AutomatedLab by just copying some files to the LabSources\CustomRoles folder.


Custom roles can be defined by just one file or can be quite complex. A very simple one that explains all the features of custom roles is the [DemoCustomRole](https://github.com/AutomatedLab/AutomatedLab/wiki/DemoCustomRole). When assigning a custom role to a machine you can specify parameters to make the use flexible.

## The concept in short
Defining a new custom role is as simple as that:
- Create a new folder in LabSources\CustomRoles named after your role
- Create a PS1 file in the newly created folder with the same name

You are done. Now the AutomatedLab cmdlet Get-LabPostInstallationActivity will pick up that new role when using the parameter CustomRole (if PowerShell auto-comlete is quick enough and does not time out).


