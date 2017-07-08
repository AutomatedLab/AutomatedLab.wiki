Invoke-LabCommand is a comfortable way to run scripts and ScriptsBlocks defined on your host machine in any lab machine. This cmdlet takes care of the authentication and allows you to send variables and functions to the remote machine. But how can you use cmdlets defined in a PowerShell module that exists on your host machine in a lab VM? With Send-ModuleToPSSession we have provided a way to send any PowerShell module available locally to a lab VM. 

Note: This cmdlet makes use of other functions provided within the AutomatedLab framework to copy files to Hyper-V or Azure machines like Send-Directory and what is provided by the [PSFileTransfer]( https://github.com/AutomatedLab/AutomatedLab/tree/master/PSFileTransfer) module.

Send-ModuleToPSSession will try to send the module using SMB first and if this does not work, using the PSSession.
The module will be copied either to the Program Files\WindowsPowerShell\Modules or to the module path of the user used for opening the PSSession, depending of the scope you set: AllUsers, CurrentUser.
There is also a switch to look for all module dependencies and copy them as well.

## Demo (Problem)
The following code block demos the problem. You have a module locally on your machine and have successfully tested some code. Now you want to invoke that code on all lab machines (Azure or Hyper-V) but the module is not there yet.

``` PowerShell
Import-Lab -Name POSH -NoValidation

#works locally
Get-NTFSAccess -Path C:\

#does not work remotely unless the module has been copied to the machines
$vms = Get-LabVM -Role ADDS
Invoke-LabCommand -ScriptBlock { Get-NTFSAccess -Path C:\ } -ComputerName $vms
```

The error is

```
The term 'Get-NTFSAccess' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included, verify that the path is 
correct and try again.
    + CategoryInfo          : ObjectNotFound: (Get-NTFSAccess:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
    + PSComputerName        : POSHDC1
 
The term 'Get-NTFSAccess' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included, verify that the path is 
correct and try again.
    + CategoryInfo          : ObjectNotFound: (Get-NTFSAccess:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
```

## Demo (Solution)
It requires just one additional line and you can use your local module on the remote machines and this is, how it works:
1. You deploy your lab or import an import an existing one
2. You create a new PSSession to one or more machines
3. You send the module to these sessions
4. Then you can use the module on the lab VM

After using Send-ModuleToPSSession, everything works as desired.

``` PowerShell
Import-Lab -Name POSH -NoValidation

#works locally
Get-NTFSAccess -Path C:\

$vms = Get-LabVM -Role ADDS

#just one line is required to copy the module to the VMs
Send-ModuleToPSSession -Module (Get-Module -Name NTFSSecurity -ListAvailable) -Session (New-LabPSSession -ComputerName $vms)

#now works remotely 
Invoke-LabCommand -ScriptBlock { Get-NTFSAccess -Path C:\ } -ComputerName $vms -PassThru
```
