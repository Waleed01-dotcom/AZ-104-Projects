# 1) App Service Plan:
- Created RG, "RG-Project5" in WestUS 2
- Created a Linux "ASP-Project5", in WestUS 2 (Can be diff Region from RG)
- Pricing Plan as Premium v3 POV3 (No Zone Redundancy Required)


# 2) Web App & Deployment Slots:
- Created an App Service (WebApp), In Same Region as ASP (West US 2, as App Service has to Reside in ASP)
- Globally Unique Name, "WebApp-Project5"
- (This gives a PubEndpoint URL "WebApp-Project5-enaeabe6hsgvhuan.westus2-01.azurewebsites.net")
- Publish "Code", Runtime Stack as "Node 22 LTS", OS as "Linux" (As ASP is Linux)
