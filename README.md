# Step-by-StepInstallation-Wazuh-Agent
Step by StepInstallation Wazuh Agent

**-Open Powershell as Administrator-**
**-Download Wazuh Agent-**

Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.8.2-1.msi -OutFile $env:TEMP\wazuh-agent.msi

**-Install and Register in Manager (change agent name)-**

msiexec.exe /i $env:TEMP\wazuh-agent.msi WAZUH_MANAGER="192.168.0.100" WAZUH_AGENT_NAME="WIN11-MAIN-PC"

**-Start Service-**

Start-Service WazuhSvc

**-Verify Service-**

Get-Service WazuhSvc

**In wazuh dashboard select agents then deploy new agent**
**Then select what OS dows the new agent is using **
**Then add the manager IP address**
**then input Agent Name**
**then copy the generated command and paste it in Powershell**
**then after the installation verify in the dashboard if the agent is enrolled**
