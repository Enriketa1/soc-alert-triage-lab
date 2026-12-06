# Wazuh & Sysmon Detection Engineering — lab guide

Status: reproducible lab design; public verification pending. Use only a Windows VM and Wazuh manager you control. No employer data is included.

## Objective
Collect Sysmon process creation telemetry and validate a benign detection workflow.

## Procedure
1. Install Sysmon from Microsoft Sysinternals in a disposable Windows VM. Verify its signature.
2. Configure process creation collection and verify Event ID 1 in Microsoft-Windows-Sysmon/Operational.
3. Add the following localfile block inside the Wazuh agent configuration, after backing up the file:
```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```
4. Restart WazuhSvc. Run whoami.exe in the lab.
5. Verify local telemetry with:
```powershell
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=1} -MaxEvents 10
```
6. Search Wazuh for Event ID 1 and the process image ending in whoami.exe. Event collection does not guarantee alert indexing; verify manager rules and archive configuration separately.

## Evidence checklist
Record UTC time, process image, parent image, event ID, and whether the event was visible locally and centrally. Remove hostnames, usernames and network identifiers before sharing.

## Interpretation
whoami.exe is a benign test of telemetry, not proof of malicious activity. Document false positives and distinguish collection failures from detection failures.
