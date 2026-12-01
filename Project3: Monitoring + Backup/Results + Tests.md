# 1) AZ Monitor Alert Rules:
- Created "RG-Project3" w "VM-Project3" in Region "Canada Central"
- Created an Alert Rule for "VM-Project3", in VM's Blade
- Set a Metric Condition of "Percentage CPU" > 50%
- 
- Created an ActionGroup under Same Blade, "ag-project3-alerts" (Disp Name, "Proj3Alert)
- Set Notifs Type as Email, Notif Name "AdminEmail", send to my email
- Location (Region) set to East US, doesn't have to be Same as VM/RG
-
- Set Alert Rule "Details"
- Set Severity Level
- Alert Rule (Metric Rule) Name, "alert-vm-high-cpu"
- Location (Region) is set to "Global" by default, cannot be Selected
- Leave "Automatically Resolve Alerts" as Enabled
- This Alert Rule (Metric Rule) "alert-vm-high-cpu", is attached to ActionGrp "ag-project3-alerts"
-
- Tested Metric Alert Rule Trigger
- In VM PwS, Ran Cmd "1..2 | ForEach-Object { Start-Job -ScriptBlock { $result = 1; while ($true) { $result = [math]::Sqrt(999999) } } }"
- This Cmd Starts 2 Background Jobs, 1 for Each of 2 vCPUs, Pushes CPU Usage to 100%
- After 5-6 Min, Alert gets fired, Email Notif Received
- To Stop Background Jobs, Ran Cmd "Get-Job | Stop-Job; Get-Job | Remove-Job"
- 
- As "Auto Resolve Alerts" was Enabled
- 5 Min After Stopping Jobs, Another Notif Email is received stating "Alert was Resolved"


# 2) Log Analytics Workspace:
- Created a LAW "LAW-Project3", in Same Region as VM "Canada Central", can be Diff Region
- 
- Created Data Collection Rule, "dcr-win-project3", Should be in Same Region as LAW
- Via DCR, Connected "VM-Project3" (Resource) to "LAW-Project3" (Destination)
- Select Data Source (Event Log Types, "Error", "Warning", "Info") that are Collected from Resource (VM)
- (DCR Auto-Installs AMA (AZ Monitoring Agent Ext) onto VM, To Stream Selected Event Logs, from VM to LAW)
-
- Ran KQL Query in LAW
-  Event
| where EventLog == "System"
| where EventLevelName in ("Error", "Warning")
| project TimeGenerated, Computer, Source, EventID, EventLevelName, RenderedDescription
| order by TimeGenerated desc
