# Lab Telemetry
AutomatedLab will start to collect telemetry starting with version 5.0. This is an opt-out collection and you will be asked once to specify whether or not you want to send us telemetry data. It is important for us to stress that we of course do not collect any personally identifiable data. We simply want to know what you do with AutomatedLabs.
## What metrics are collected?
We are collecting the following metrics with Azure Application Insights:
- Lab started - Timestamp
  - Amount of Machines
  - Used roles
  - Your AutomatedLab version
  - Your OS version
  - Your PowerShell version
  - The lab hypervisor type, i.e. Hyper-V, VMWare or Azure
- Lab finished - Timestamp
  - DayOfWeek
  - Time taken in seconds
- Coarse Geolocation (Country you are coming from) - Your IP address is NOT recorded.  
You can find all code that is used to provide telemetry here to inspect it yourself: https://github.com/AutomatedLab/AutomatedLab/blob/master/LabXml/Telemetry/LabTelemetry.cs  
If you are not connected to the internet, telemetry will silently fail. If no data can be sent, it will silently fail as well. There is no noticeable impact, and telemetry is sent only twice. Once at the beginning and once at the end of Install-Lab.
## Why collect data at all?
We are collecting this data to get an insight where and how AutomatedLab is used. We would like to see which roles are popular, how big the average lab is and how long it takes to deploy.
We plan to release this info as a nice Power BI dashboard so that all of you can see the fruits of your labor.
## I want to opt out!
Sure thing. Either of the following works:
- Create an environmental variable called AUTOMATEDLAB_TELEMETRY_OPTOUT which contains 1, true, or yes
- Use the cmdlet ```Disable-LabTelemetry```  
If at any time you want to re-enable telemetry, set the variable to 0, false or no or call ```Enable-LabTelemetry```