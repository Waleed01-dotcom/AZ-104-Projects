# 1) App Service Plan:
- Created RG, "RG-Project5" in WestUS 2
- Created a Linux "ASP-Project5", in WestUS 2 (Can be diff Region from RG)
- Pricing Plan as Premium v3 POV3 w Deployment Slots (No Zone Redundancy Required)
  
<img src="Screenshots/P1 SS1.png" alt="VM Creation">

# 2A) WebApp & Deployment Slots:
- Created an App Service (WebApp), In Same Region as ASP (West US 2, as App Service has to Reside in ASP)
- Globally Unique Name, "WebApp-Project5"
- (This gives a PubEndpoint URL (Def Domain) "WebApp-Project5-enaeabe6hsgvhuan.westus2-01.azurewebsites.net")
- (WebApp's Pub/Pvt IP is Not Same as Underlying VM Instance's Pub/Pvt IP, as this VM is PAAS/MS Mngd)
- Publish "Code", Runtime Stack as "Node 22 LTS", OS as "Linux" (As ASP is Linux)
- AppInsight Enabled
- Default Prod Slot
  
<img src="Screenshots/P2 SS1.png" alt="VM Creation">

- Created a New GitHub Repo, "AZ104-Project5-WebApp"
- Created "package.Json", App Service Reads "scripts": { "start": "node index.js" } to know How to launch App
- Created "index.js", Actual App Code, which is Pulled by App
- These are Created in Main Branch, Will be Connecting to Prod Slot

<img src="Screenshots/P2 SS2.png" alt="VM Creation">
<img src="Screenshots/P2 SS3.png" alt="VM Creation">

- To Deploy App Code:
- In WebApp's "Deployment Center" Blade: Connected GitHub Repo (Main Branch) to App Service WebApp Prod Slot, via CI/CD
- "Workflow Option" as "Add a Workflow", this Generates an Instruction File "main_webapp-project5.yml", Uploads it to GitHub Repo
- "Authentication Type" as "User-Assigned Identity", this Generates a Mgd Identity "oidc-msi-81ab" in Same Sub (Uses RBAC & Resides in Same RG/Region as App Service, Basic Authentication wouldn't use RBAC or Generate a Mgd Identity)
- Upon Save, The First Build/Deploy of Prod Slot is Triggered
- (Instruction File "main_webapp-project5.yml" is added into "main" Branch, GitHub Reads It, Packages (Builds) "index.js" & "package.json" into a Zipped Package)
- (GitHub logs into AZ Sub via "oidc-msi-81ab" Mgd Identity, Pushes Zipped Package from  "main" Branch into Prod "WebApp-Project5" to Deploy App Code)

<img src="Screenshots/P2 SS4.png" alt="VM Creation">
<img src="Screenshots/P2 SS4.2.png" alt="VM Creation">
<img src="Screenshots/P2 SS4.3.png" alt="VM Creation">
<img src="Screenshots/P2 SS5.png" alt="VM Creation">
<img src="Screenshots/P2 SS6.png" alt="VM Creation">
<img src="Screenshots/P2 SS7 YML File.png" alt="VM Creation">
<img src="Screenshots/P2 SS8 oidc.png" alt="VM Creation">

- Under WebApps's Blade, Added an Env Variable App Setting "App_ENV", w Value "Production Env"
- Deployment Slot Setting Enabled, as this Pins Env Variable to Prod Slot, Despite Slot Swaps
- (Env Variable being a Runtime Variable injected directly into Server's OS Memory, App Code "process.env.APP_ENV" in "index.js", Pulls it & Changes "Def Env" to "Prod Env", without us editing code)
  
  <img src="Screenshots/P2 SS9 Env Variable.png" alt="VM Creation">
  
- App Code Deployed & Prod WebApp Runs Live, Accessing WebApp via Def Domain (PubEndpoint) Proves
- (As this is a CI/CD Pipeline, Anytime "index.js" is Editted/Commited in GitHub, it Auto-Rebuilds Updated Package, Pushes it to WebApp)

<img src="Screenshots/P2 SS10 Access WebApp.png" alt="VM Creation">

# 2B) Deploying "Staging" Slot (WebApp-Project5-staging):
- WebApp's Blade, Under Deployment Slots, Add Slot
- Name "staging", Gets Own Def Domain/PubEndpoint URL (webapp-project5-staging-ajbng4c2escya4ew.westus2-01.azurewebsites.net)

<img src="Screenshots/P2 SS11 Staging Slot.png" alt="VM Creation">
<img src="Screenshots/P2 SS12.png" alt="VM Creation">

- Under Staging Blade, Added Env Variable App Setting, "App_Env" w Value "Staging Env", Deployment Slot Setting Enabled

<img src="Screenshots/P2 SS13 Env Variable.png" alt="VM Creation">

- In GitHub, Created New Branch "staging" (Sourced from "main")
- "staging" Branch has everything (App Code & YML) Copied Over from "main" branch
- In "index.js", changed "Version: 1.0 (Production)" to "Version: 2.0 (Staging)"
- In "Package.json", can Optionally change "Version: 1.0.0" to "Version: 2.0.0", though this line is Not Read by WebApp, will have No Effects
- For "main_webapp-project5.yml", as that's Coded to Only Push to "main" branch, having it stay in "staging" branch will have No Effects on Staging App Deployment

<img src="Screenshots/P2 SS14 Staging Branch.png" alt="VM Creation">
<img src="Screenshots/P2 SS15.png" alt="VM Creation">
<img src="Screenshots/P2 SS16.png" alt="VM Creation">
  
- To Deploy App Code (Same Mechanism as 2A)
- In Staging Slot's "Deployment Center" Blade: Connected GitHub Repo (Staging Branch) to App Service WebApp Staging Slot, via CI/CD
- "Workflow Option", Select "Add a workflow", this Uploads a New Instruction File "staging_webapp-project5(staging).yml", to GitHub Repo's "staging" Branch
- "Authentication Type", Select "User-assigned identity", this Generates a New Mgd Identity "oidc-msi-a8d1" for "staging" branch
- Upon Save, First Build & Deploy of Staging Slot is Triggered
- (Instruction YML File is added into "staging" Branch, GitHub Reads It, Packages (Builds) "index.js" & "package.json" into a Zipped Package)
- (GitHub logs into AZ Sub via "oidc-msi-a8d1" Mgd Identity, Pushes Zipped Package from "staging" Branch into Staging "WebApp-Project5/staging" to Deploy App Code)

<img src="Screenshots/P2 SS17 Deployment Center.png" alt="VM Creation">
<img src="Screenshots/P2 SS19.png" alt="VM Creation">
<img src="Screenshots/P2 SS20.png" alt="VM Creation">
<img src="Screenshots/P2 SS18 YML.png" alt="VM Creation">

- App Code Deployed & Staging App Runs Live, Accessing Def Domain (PubEndpoint) Proves

<img src="Screenshots/P2 SS21 Access StagingWebApp.png" alt="VM Creation">

# 3) Slot Swap:
- (ASP's Shared Compute/RAM: All Deployment Slots Added are Hosted on Same ASP's VM Instances, All Apps/Deployment Slots in ASP share Same CPU/RAM)
- (Directly or Indirectly: Restarting/Stopping an App Service like "WebApp-Project5", Only Affects that Specific Prod Slot - Does Not Affect: Underlying VM, Any Other Slots or Apps Hosted on that VM)

- In Prod WebApp's "Deployment Slots" Blade, Swapped Prod Slot w Staging Slot

<img src="Screenshots/P3 SS1 Swap.png" alt="VM Creation">

- App Code (Zipped Package), Env Variables (App Settings/Connection Strings), Get Swapped bw Slots
- Except Slot Sticky Env Variables, like "App_Env" App Setting having  "Deployment Slot Setting" Enabled
- (For App Setting "ApplicationInsightsAgent_EXTENSION_VERSION" Not getting Swapped from Prod to Staging; AppInsights was Only Enabled on Prod Slot Upon WebApp Creation, For Staging Slot; Can Enable AppInsights After Slot Creation)

<img src="Screenshots/P3 SS2 Env Variables.png" alt="VM Creation">

- Accessing Both Slots' Live Running Apps via Their Def Domains, Proves Swap Worked as Expected (Zero-Downtime Deployment)
- (Swapped Slots back to Original Afterwards, for Clean Labelling)

<img src="Screenshots/P3 SS3 Swap Test Access.png" alt="VM Creation">

# 4A) AutoScaling via Metric-Based Condition:
- (Applies to All Apps/Slots in ASP)
- In ASP's Blade, Select "Scale Out"; Under "Scaling", Select "Rule-Based"

<img src="Screenshots/P4 SS1.png" alt="VM Creation">

- In "AutoScale Setting" Blade, Select "Custom Autoscale"
- Name AutoScale Setting "AutoScale-ASP-Project5"
- Under "Default" Condition, Set "Scale Mode" as "Based on Metric", Set Instance Limits for this Condition as Min 1, Max 3, Def 1
- (Def Condition Cannot be Schedule-Based/Have a Set Schedule, as it's Executed when No Other Conditions are being Executed)
- To Create Metric Trigger Rules (Scale Rules), Select "Add a Rule" to Add Scale-Out Rule

<img src="Screenshots/P4 SS2 ScaleOut Rule.png" alt="VM Creation">

- Select "Add a Rule" Again, To Add Scale-In Rule
- (Under Condition's Instance Limits, For "Default", Acts as a Safety Fallback:)
- (When Scaling Out/In Rules are Set in Condition, and In Case Resource (App) Metrics become Unavailable, "Default" will AutoScale Count to that Number, Unless Count is Already Above "Default")
- (If there are No Scaling Out/In Rules Set in Condition, "Default" will AutoScale Count to that Number, Unless Count is Already Above "Default")

<img src="Screenshots/P4 SS3 ScaleIn Rule.png" alt="VM Creation">

- Testing Metric-Based Condition (Can Test from Any App/Slot, Outcome Reflects Identically, as VM Instances are Shared Entirely)
- In "WebApp-Project5" Blade, Under "Dev Tool", "SSH", Select "Go" (Opens an SSH Terminal in New Browser Tab)
- (SSH IP 169.254.130.3 is an Internal link-local Docker bridge IP Assigned strictly to The Running App (WebApp) Container, inside Underlying VM Instance)
- Ran Cmd to Burn CPU, Spawning 2 Background Loop Jobs to Push Single P0v3 vCPU to ~100% Usage
- Raises Instance Count By 1, Totalling 2 (Scale Out Rule Succeeds)

<img src="Screenshots/P4 SS4 Testing Condition1.png" alt="VM Creation">
<img src="Screenshots/P4 SS5.png" alt="VM Creation">
<img src="Screenshots/P4 SS6.png" alt="VM Creation">

- Ran Cmd, to Kill Background Loop Jobs
- Drops Instance Count by 1, Totalling back to 1 (Scale In Rule Succeeds)

<img src="Screenshots/P4 SS7.png" alt="VM Creation">
<img src="Screenshots/P4 SS8.png" alt="VM Creation">

# 4B) AutoScaling via Schedule-Based Condition:
- (Applies to All Apps/Slots in ASP)
- In "AutoScale Setting" Blade, Select "Add Scale Condition", Name "Weekday-Morning-Spike"
- (FYI An Active Schedule-Based Condition Overrides "Default" Condition)

<img src="Screenshots/P4 SS9 Condition2.png" alt="VM Creation">

- Testing Schedule-Based Condition (Can Test from Any App/Slot, Outcome Reflects Identically, as VM Instances are Shared Entirely)
- When Start Time hits, Instance Jumps to 2, Purely on Schedule (Scales Out)

<img src="Screenshots/P4 SS10 Testing Condition2.png" alt="VM Creation">

- When End Time Hits, Instance Drops back to 1 as this Condition's Execution Ends
- ("Default" Condition Takes Over, w Min 1 Instance)

<img src="Screenshots/P4 SS11.png" alt="VM Creation">

# 5) Backup Configuration:
- Created a SA "saproject5backups", LRS, in Same Region (WestUS2), as "WebApp-Project5"
- (Has to be Same Sub as Target App, Can be Diff Region, would cost more for Cross-Region Communication)
- Pub Network Access Enabled, as "WebApp-Project5" will Reach SA Container Over Pub Internet, via Auto-Generated (BTS AZ Mngd) SAS Token, w Expiry of 50+ Years
- (FYI SAS Tokens can Also be Generated w Pub Network Access Disabled, via VNet/PvtEndpoint)
- Created a Container in SA, "container-webappproj5"
- (Anonymous Access Disabled/Private, as SAS Overrides Container Level Anonymous Access Setting)

<img src="Screenshots/P5 SS1.png" alt="VM Creation">
<img src="Screenshots/P5 SS2.png" alt="VM Creation">

- In "WebApp-Project5"'s "Backup Blade" (Automatic Backups are being taken already, Config Can't be Changed)
- Select "Configure Custom Backups", Time Zone as Local EST (UTC-5)
- (Setting "Retention Days" to 0, Means Keep Forever, Set to 7)
- ("Keep at least one backup" Enabled, So Retention Cleanup After 7 Days, Never deletes Last Remaining Backup)
- (Auto Backups are Cleaned-Up After 30 Days)

<img src="Screenshots/P5 SS3 Config Custom Backup.png" alt="VM Creation">

- Tested Custom Backup Config
- When Future Start Time Hits, First Custom Backup is taken, Backup Data Stored in Target SA Container
- WebApp continues taking Custom Auto-Backups Every Hour as set, We can do a Manual Backup via "Backup Now" Opt
- We can Restore Any Backup from Backups List
- (Auto Backups Data is stored in MS Mngd SA as LRS (Same DC as WebApp), Can't Protect Against Full Region Outage) - (Custom Backups Stored in a GRS SA are used for Cross-Region DR)

<img src="Screenshots/P5 SS4 Testing Custom Backup Config.png" alt="VM Creation">
<img src="Screenshots/P5 SS5.png" alt="VM Creation">

# 6) End/Delete Resources
- Majority of Resources in West US 2
- AppInsight, Smart Detector Alert Rule, LAW, Action Group: Were Auto-Created by Def during App Service Creation, as "AppInsights" was Enabled

<img src="Screenshots/P6 SS1 End.png" alt="VM Creation">
<img src="Screenshots/P6 SS2.png" alt="VM Creation">
