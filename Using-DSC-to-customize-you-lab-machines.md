Invoke-LabDSCConfiguration is the counterpart to Inoke-LabCommand. As described in [Running custom commands using Invoke-LabCommand](https://github.com/AutomatedLab/AutomatedLab/wiki/Running-Custom-Commands-using-Invoke-LabCommand), Invoke-LabCommand is a very powerful cmdlet to customize your lab environment after the initial deployment. Invoke-LabDSCConfiguration can be even more powerful if your customizations can be achieved using PowerShell DSC.

Invoke-LabDSCConfiguration offers the same level of comfort as Invoke-LabCommand, maybe even more as it handles also some of the complexities coming with DSC. You do not have to care about authentication, copying resources or configuring the Local Configuration Manager (if in push mode).

> Note: If you are not familiar with DSC, please consult the documentation published on MSDN [Windows PowerShell Desired State Configuration Overview](https://msdn.microsoft.com/en-us/powershell/dsc/overview).

In order to use Invoke-LabDSCConfiguration, you have to define a local configuration on your host machine and you must have the required DSC resources available on your host machine as well. To demonstrate how Invoke-LabDSCConfiguration works, this article features two demos. The first is extremely simple and does not use any non-standard DSC resourfes. The second is much more complex, uses the [xWebAdministration](https://github.com/PowerShell/xWebAdministration) DSC Resource and configuration data.

## Demo 1
This configuration is just creating a single file with whatever content you define in the configuration data. The MOF file is created locally on the host in \LabSources\DscConfigurations. The MOF file is then pushed to the lab machines specified by the ComputerName parameter. Import-Lab is used to make the lab data available in a new PowerShell session.

``` PowerShell
Import-lab -Name POSH -NoValidation

configuration Demo1
{
    File TestFile1
    {
        DestinationPath = 'C:\TestFile1.txt'
        Ensure = 'Present'
        Contents = $ConfigurationData.FileContent
    }
}

$ConfigurationData = @{
    AllNodes = @()
    FileContent = '123'
}

Invoke-LabDscConfiguration -Configuration (Get-Command -Name Demo1) `
-ConfigurationData $ConfigurationData -ComputerName poshfs1
```

## Demo 2


In following example, the File is configured on some lab machines using the DSC resource xComputerManagement. Invoke-LabDSCConfiguration pushes the configuration including the DSC resource to all machines specified and configures the Local Configuration Manager (LCM) accordingly with default values. The configuration will be applied each 15 minutes on the lab VMs unless you re-configure the LCM or overwrite the configuration.



You can install the resource in PowerShell right from the PowerShell Gallery.

Install-Module …


