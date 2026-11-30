# 1) AZ Monitor Alert Rules:
- Created "RG-Project3" w "VM-Project3"
- Created an Alert Rule for "VM-Project3"
- Set a Metric Condition of "Percentage CPU" > 50%
-
- Created an ActionGroup, "ag-project3-alerts" (Disp Name, "Proj3Alert)
- Set Notifs Type as Email, Notif Name "AdminEmail", send to my email
-
- Set Alert Rule "Details"
- Set Severity Level
- Alert Rule (Metric Rule) Name, "alert-vm-high-cpu"
- This Alert Rule (Metric Rule), is attached to ActionGrp "ag-project3-alerts"


# 2) Log Analytics Workspace:
- 
