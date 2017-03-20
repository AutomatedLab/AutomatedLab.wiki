## Running code in the lab
PowerShell offers a great way to run code on remote machines by means of the cmdlet Invoke-Command. This cmdlet just needs to get a script block to run and computer names. However, connecting to a lab machine that is not in the same security context requires authentication. Also, double-hop authentication scenarios (CredSsp) need some configuration to work.
Another challenge is making local variables and local functions available to remote PowerShell sessions. In this regards AL as a framework gives you some nice tools that are making PowerShell Remoting even more effective.
Lab environments usually do not share the same namespace or DNS servers. Hence AL comes up with its own name resolution system. It lets you connect to the machines with the short names regardless whether they are hosted on Hyper-V or Azure.  

### Invoke-LabCommand
Invoke-LabCommand is like a proxy. It works pretty similar to Invoke-Command but adds a lot of functionality that makes working in a lab even easier. The next sections are describing each of these additional features with some samples.
#### Name Resolution
AL needs to support two different ways of name resolution as it supports labs on the loal Hyper-V and on Windows Azure.
For Hyper-V scenarios AL creates an entry in the LMHosts file. Connecting to Hyper-V VMs created by AL works with the standard naming resolution.
A bit more work is done behind the scenes for VMs hosted on Azure. AL reads the public IP address of the load balancer each machine is connected to and also discovers the public port for WinRM. This information is added to each machine (see AzureConnectionInfo property) and used inside Invoke-LabCommand. Actually the hard work is done inside the cmdlet New-LabPSSession which also caches connections. The cmdlets Enter-LabPSSession and Connect-LabVM are implementing the AL name resolution as well.
Running a command on a specific VM, regardless if it is hosted on Azure or Hyper-V, works like this (Without the PassThru switch, Invoke-LabCommand does not return any data):
``` PowerShell
Invoke-LabCommand -ScriptBlock { Get-Date } -ComputerName Client1 -PassThru
```

Running a command on all lab VMs, regardless if they are hosted on Azure or Hyper-V, works like this:
``` PowerShell
Invoke-LabCommand -ScriptBlock { Get-Date } -ComputerName (Get-LabVM)
```
#### Making local variables and functions available remotely
If you have functions and variables defined locally, they are not available in the remote session. With the using scope (PowerShell 3+) you can access local variables in the remote session but it requires changing the code by adding “$using:” to each variable you want to retrieve from the local scope. Hence this code will no longer work locally which makes debugging your code locally on the VM much harder.
Invoke-LabCommand provides the two parameters “Variable” and “Function”. All the variables and functions given here are pushed to the remove session making them available there.
The following sample demonstrates this by having a local function that just returns the value of a local variable. Invoke-LabCommand runs the same code on a remote machine without changing anything.
The code you may run locally:
``` PowerShell
function Foo
{
    "The calue of '`$someVar' is $someVar"
}

$someVar = 123
Foo
```

To run the same code remotely
``` PowerShell
function Foo
{
    "The calue of '`$someVar' is $someVar"
}

$someVar = 123

Invoke-LabCommand -ComputerName Client1 -ScriptBlock { Foo } -Variable (Get-Variable -Name someVar) -Function (Get-Command -Name Foo)
```
#### Double-Hop Authentication and CredSsp
Every machine deployed with AL has CredSsp enabled as a CredSsp server. This is like running “Enable-WSManCredSSP -Role Server”. Invoke-LabCommand always tries to make a connection with CredSsp. If this does not work you will see a warning and a connection without CredSsp is tried. This is definitely not a best practice for a production environment but makes life much easier in a lab. Using CredSsp you can create a remote session from a remote session which is extremely helpful when installing or setting up a lab.
For example, reading an AD user account from a remote session does not work without CredSsp as reading data from Active Directory requires and authentication from the remote machine to a domain controller. Inside an AL lab the following code works out of the box.
``` PowerShell
Invoke-LabCommand -ComputerName Web1 -ScriptBlock {
    Get-ADUser -Identity John
}
```

