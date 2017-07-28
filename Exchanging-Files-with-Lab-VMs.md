Summary
One basic requirement is sending files to a lab machine as well as receiving files. Both is supported by AutomatedLab, for files and also directory trees.
This feature works with Hyper-V VMs as well as Azure VMs.

How to use it – send
To send a file or directory to a lab machine, only the local source path and the machine name is required. There is no difference whether the machine is on Hyper-V or Azure.
If the target path is not defined, the file or folder will be put in C:\.
The parameter ComputerName is an array and data can be copied to a single or multiple machines with a single command.
The following command copies a file to the specified machine trying SMB first and falling back to WinRM. Copy-LabFileItem wraps the cmelets Send-File and Send-Directory, both define in the PSFileTransfer module.

``` PowerShell
Copy-LabFileItem -Path D:\File1.txt -ComuterName LabVM1 -DestinationFolder C:\Temp
```

Using the PSFileTransfer cmdlets directly:
``` PowerShell
$s = New-LabPSSession LabVM1
Send-File -Path C:\File1.txt -Session $s
Send-Directory -Path C:\Temp -Session $s
```

How to use it – receive
This also works the other way around. If some process creates files on a lab machine that are required for another process on another lab machine, you can retrieve and re-send the file to another machine.
For example, this process is used in the AutomatedLab’s certificate functions like Get-LabCAInstallCertificates.
``` PowerShell
Receive-File -Source $sourceFile -Destination $tempDestination -Session $caSession 
```
Internals
Hyper-V machines are usually reachable from the host by SMB. However, it is not sure or pretty unlikely if the other way works as well, accessing the host machines from the VM.
Copy-LabFileItem always tries SMB first. If this does not work, it uses the PowerShell session and transfers the file as a Byte[]. Reading and writing a file as a byte array, serializing the by byte array and sending it over the network is much slower than SMB but totally sufficient for most scenarios. If you transfer large files, make sure SMB works from the host to the VMs.
All the functions of the module PSFileTransfer do not rely on other modules of AutomatedLab and can be used 
