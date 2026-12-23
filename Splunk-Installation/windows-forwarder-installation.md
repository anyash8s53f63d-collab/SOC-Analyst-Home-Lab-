# Windows Universal Forwarder Installation

## 1. Objective
Install Splunk Universal Forwarder on Windows 11 to prepare for forwarding Windows system and security logs to Splunk Enterprise.

## 2. Environment
- Operating System: Windows 11
- SIEM Platform: Splunk Enterprise
- Forwarding Agent: Splunk Universal Forwarder
- Splunk Server: Ubuntu Virtual Machine

## 3. Installation Steps
1. Visit the official Splunk Universal Forwarder download page.
2. Download the Windows 64-bit installer.
3. Run the MSI installer.
4. Accept the license agreement.
5. Complete the installation using the installer settings.

## 4. Current Progress
- Windows Universal Forwarder downloaded.
- Windows Universal Forwarder installed successfully.
- Connection to the Ubuntu Splunk server: Pending.
- Windows event forwarding: Pending.

## 5. Learning Outcomes
- Understanding Splunk Universal Forwarder.
- Learning Windows log forwarding architecture.
- Understanding SIEM data collection.
- Preparing a Windows endpoint for SOC monitoring.

## 6. Next Steps
- Configure Splunk receiving port.
- Connect Windows Universal Forwarder to Splunk.
- Configure Windows Event Log monitoring.
- Verify incoming Windows events.

Receiving port 9997 enabled, Windows log forwarding not yet verified 
then powershell in windows : Test-NetConnection UBUNTU_IP -Port 9997
return : """  TcpTestSucceeded : True  """
