# 1) App Service Plan:
- Created RG, "RG-Project5" in WestUS 2
- Created a Linux "ASP-Project5", in WestUS 2 (Can be diff Region from RG)
- Pricing Plan as Premium v3 POV3 w Deployment Slots (No Zone Redundancy Required)


# 2) Web App & Deployment Slots:
- Created an App Service (WebApp), In Same Region as ASP (West US 2, as App Service has to Reside in ASP)
- Globally Unique Name, "WebApp-Project5"
- (This gives a PubEndpoint URL (Def Domain) "WebApp-Project5-enaeabe6hsgvhuan.westus2-01.azurewebsites.net")
- Publish "Code", Runtime Stack as "Node 22 LTS", OS as "Linux" (As ASP is Linux)
-
- Created a New GitHub Repo, "AZ104-Project5-WebApp"
- Created "package.Json" & "index.js"
- 
- In WebApp's "Deployment Center" Blade: Connected GitHub Repo to App Service WebApp, for App Code Deployment (CI/CD)
- "Workflow Option" as "Add a Workflow", this Generates an Instruction File "main_webapp-project5.yml", For GitHub, adds it to GitHub Repo
- "Authentication Type" as "User-Assigned Identity", this Generates a Mgd Identity "oidc-msi-81ab" in Same Sub (Resides in Same RG/Region as App Service)
- Upon Save, The First Build/Deploy is Triggered
- (Instruction File "main_webapp-project5.yml" is added into GitHub Repo, GitHub Reads It, Packages (Builds) "index.js" & "package.json" into a Zipped Package)
- (GitHub logs into AZ Sub via "oidc-msi-81ab" Mgd Identity, Pushes Zipped Package into "WebApp-Project5" to Deploy App Code)
- App Code Deployed, Accessing Web App's Def Domain (PubEndpoint) Proves
- (As this is a CI/CD Pipeline, Anytime "index.js" is Editted/Commited in GitHub, it Auto-Rebuilds Updated Package, Pushes it to WebApp)


# 3) Slot Swap
- Above was "Prod" Slot
- Now Deploying "Staging" Slot
