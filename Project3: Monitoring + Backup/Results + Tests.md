# 1) AZ Monitor Alert Rules:
- Created "RG-Project3" w "VM-Project3" in Region "Canada Central"
- Created a Metric Alert Rule for "VM-Project3", in VM's Blade
- (Metric-Based Alerts, w Conditions as Metrics)
- Set a Metric Condition of "Percentage CPU" > 50%
  
<img src="Screenshots/P1 SS1.png" alt="VM Creation">

- Created an ActionGroup under Same Blade, "ag-project3-alerts" (Disp Name, "Proj3Alert)
- Set Notifs Type as Email, Notif Name "AdminEmail", send to my email
- Location (Region) set to East US, doesn't have to be Same as VM/RG

<img src="Screenshots/P1 SS2.png" alt="VM Creation">

- Set Metric Alert Rule Creation "Details"
- Set Severity Level
- Alert Rule Name, "alert-vm-high-cpu"
- Region set to "Global" By Def, Can't Change
- Leave "Automatically Resolve Alerts" as Enabled
- This Metric Alert Rule "alert-vm-high-cpu", is attached to ActionGrp "ag-project3-alerts"

<img src="Screenshots/P1 SS3.png" alt="VM Creation">

- Tested Metric Alert Rule Trigger
- In VM PwS, Ran Cmd "1..2 | ForEach-Object { Start-Job -ScriptBlock { $result = 1; while ($true) { $result = [math]::Sqrt(999999) } } }"
- This Cmd Starts 2 Background Jobs, 1 for Each of 2 vCPUs, Pushes CPU Usage to 100%
- Metric Alert Rule is Fired
- After 5-6 Min, AZ Monitor Fires AG's Email Notif Alert
- To Stop Background Jobs, Ran Cmd "Get-Job | Stop-Job; Get-Job | Remove-Job"

<img src="Screenshots/P1 SS5.png" alt="VM Creation">

<img src="Screenshots/P1 SS7.png" alt="VM Creation">

<img src="Screenshots/P1 SS6.png" alt="VM Creation">

- As "Auto Resolve Alerts" was Enabled
- 5 Min After Stopping Jobs, Another Alert Notif Email Received, stating "Alert was Resolved"
- Alert moved from "Fired" State to "Resolved" State (Stateful Alert)

<img src="Screenshots/P1 SS8.png" alt="VM Creation">

<img src="Screenshots/P1 SS9.png" alt="VM Creation">


# 2) Log Analytics Workspace:
- Created a LAW "LAW-Project3", in Same Region as VM, "Canada Central" (Can be Diff Region)
- (A LAW supports Cross-Region Collection via DCE, Can Collect Logs from Multiple Resources Across Any Region/RG within Tenant)

<img src="Screenshots/P2 SS1.png" alt="VM Creation">

- Created a DCR (Data Collection Rule), "dcr-win-project3", Should be in Same Region as LAW
- Via DCR, Connected "VM-Project3" (Resource) to "LAW-Project3" (Destination)
- Select Data Source (Event Log Types, in this case "Error", "Warning", "Info") Collected from Resource (VM)
- (DCR Auto-Installs AMA (AZ Monitoring Agent Ext) onto VM, To Stream Selected Event Logs, via DCR, from VM to LAW)
- (If DCE is Config'd; AMA Streams Data from VM to DCE First, DCE forwards to DCR, DCR forwards to LAW)
- A VM only gets One AMA extension installed, Though We can associate multiple DCRs to Same VM (One DCR for security events going to Workspace A, One DCR for performance counters going to Workspace B)

<img src="Screenshots/P2 SS2 DCR.png" alt="VM Creation">

<img src="Screenshots/P2 SS3.png" alt="VM Creation">

<img src="Screenshots/P2 SS3.2.png" alt="VM Creation">

<img src="Screenshots/P2 SS4.png" alt="VM Creation">

<img src="Screenshots/P2 SS5.png" alt="VM Creation">

- Ran KQL Query in LAW's Blade, to get Event Logs for "Error", "Warning"
- Confirmed that Logs are coming thru

<img src="Screenshots/P2 SS6 KQL Query.png" alt="VM Creation">

- Created a Log Alert Rule under LAW's Blade, under "Monitoring, Alerts"
- (Query-Based Alerts w Conditions as an Inserted Query)
- Condition Tab, Select Signal "Custom Log Search"
- For Search Query, insert Same Query of "Error" & "Warning"
- This Query Runs On/Searches Thru Logs coming into LAW from VM
- Results Returned by this Query, Trigger Alert Fire
- Select "Measurement", "Aggregation Type" like "Count", Time-Intervals Query Runs On, like 5 Min
- Select "Alert Logic", like Operator "Greater Than", Threshold Value "0"
- Action Tab, select Same ActionGrp "AG-Project3-Alerts"
- Details Tab, Region should be same as LAW
- Select Severity Level
- Type Log Alert Rule Name "alert-win-system-errors"
- This Log Alert Rule "alert-win-system-errors", is attached to ActionGrp "ag-project3-alerts"

<img src="Screenshots/P2 SS7 Log Alert Rule.png" alt="VM Creation">

- Tested Log Alert Rule Trigger
- In VM PwS, Ran Cmd "eventcreate /ID 999 /L SYSTEM /T ERROR /SO "Project3Test" /D "Testing Log Alert Rule""
- With this Cmd, an Event999 Error Log Event from VM is sent to LAW
- AZ Monitor Runs KQL Query in LAW, Error Log Event is detected (Count/Threshold Value 0 Exceeds)
- Log Alert Rule is Fired
- AZ Monitor Fires AG's Alert Notif Email

<img src="Screenshots/P2 SS8 Log Alert Rule Test.png" alt="VM Creation">

<img src="Screenshots/P2 SS9.png" alt="VM Creation">

<img src="Screenshots/P2 SS10.png" alt="VM Creation">

- As "Auto Resolve Alerts" was Not Enabled
- No "Resolved" Alert Email Notif is sent
- Alert Remains in "Fired" State (Stateless Alert)
 
<img src="Screenshots/P2 SS11.png" alt="VM Creation">


# 3) AZ Backup & Restore:
- Created an RSV, "rsv-project3"
- Should be in Same Region (Canada Central) as VM that is to be BackedUp
- GRS By Def

<img src="Screenshots/P3 SS1.png" alt="VM Creation">

- Under RSV Blade, Config'd a Backup (Settings), Via Default Backup Policy (Once a day Backup)
- Generated a Manual Backup/Recovery Point via "Backup Now", as a First Full Shot BackUp, Takes up to 45Min to Complete
- (Subsequent Backups Afterwards are Incremental Recovery Points, Completing Much Faster)

<img src="Screenshots/P3 SS3.png" alt="VM Creation">

<img src="Screenshots/P3 SS5.png" alt="VM Creation">

- To Initiate a Test Restore (Restore VM Disks) from Recovery Point
- Created a Staging SA, should be in Same Region as RSV (Canada Central)
- (Staging SA is Required Upon Restoring VM Disks/Creating New VM from Recovery Point)
- (Raw VHD Data/Deployment Metadata, is Temporarily Copied into Staging SA Container, while Rebuilding VM Disks from Recovery Point)

<img src="Screenshots/P3 SS1.3.png" alt="VM Creation">

<img src="Screenshots/P3 SS1.2.png" alt="VM Creation">

- Initiated a Test Restore
- Chose Same RG as VM/RSV (RG-Project3) for Rebuilt/Restored Disk to be Stored in, as a Standalone Managed Disk
- (No matter which RG Selected, Standalone Disk will be Restored To (Placed In) VM/RSV Region (Canada East))
- (Unless CRR Enabled, Requires GRS RSV To Use Region Pairs, Only works at Vault-Standard Tier, Also Allows Using Staging SA from Pair Region) 
- Test Restore Completed in 1Min as Recovery Point stays in Snapshot Tier for 2-Days, Restores Disk to Same Region as VM/RSV (Canada Central)
- (After 2-Day Window, Recovery Point moves to Vault-Standard Tier, Restoring Takes 20Min to Rebuild/Download Disk from RSV, Restores Disk to Either VM/RSV Region or CRR Pair Region)

<img src="Screenshots/P3 SS4.png" alt="VM Creation">

<img src="Screenshots/P3 SS6.png" alt="VM Creation">


# 4) End/Delete Resources
- Majority of Resources in Canada Central
<img src="Screenshots/P3 SS7 End.png" alt="VM Creation">
