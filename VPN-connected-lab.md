# Sample: VPN-connected lab
The VPN lab deploys one lab on Azure and one lab on Hyper-V. The machines deployed resemble the PowerShell workshop lab and consist of:  
- RootDC
- DC
- File server
- Web server
- On-Premises: Router  
The router will be configured to connect to your Azure lab by establishing a site-to-site VPN connection. Your Azure lab is extended by the appropriate gateway to handle the incoming connection.
