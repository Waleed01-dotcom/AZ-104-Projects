# 1) Entra ID Users and Groups:
- In Entra Portal, Created 2 Test Users
- "ASmith@AZ104Projects.onmicrosoft.com" & "BJones@AZ104Projects.onmicrosoft.com"
- In M365 Admin Portal, Assigned Each an Entra P2 License
- (Global Admin (StephMac@AZ104Projects.onmicrosoft.com) Already has a P2 License Assigned, out of 25 Total Trial Licenses)
-
- In Entra Portal, Created 2 SGs
- A) "SG-EnforceCA-MFA", to Test CA Policy Behaviour Diff bw "ASmith" & "BJones"
- Users in this SG will have CA Applied
- Added "ASmith" to SG
- B) "SG-AccessReview", to Test Periodic Access Review
- Users in this SG will be Evaluated by Access Review, to then be Approved/Denied by "Reviewer"
- Added "ASmith" & "BJones" to SG


# 2) Conditional Access Policy:
- PreReq of CA Policies
- Disable Security Defaults, under Entra "Overview" Page, in "Properties"
- 
- Creating a New CA Policy Requiring MFA for "SG-EnforceCA-MFA"
- CA Policy Name "CA-RequireMFA"
- Under "Assignments", "Users", Select "Users & Grps" to Apply Policy to, Under "Include", Select "Users/Grps", then "SG-EnforceCA-MFA"
- (For "Exclude", Select Global Admin Account As a Best-Practice, so Admin Doesn't Accidentally get Locked Out of Entra Admin Portal)
- Under "Target Resources", Select "Resources (Formerly Cloud Apps)" to Apply Policy to, Under "Include", "Select Resources", then "Microsoft Admin Portal"
- (Microsoft Admin Portals, Applies this CA Policy to Entra Admin Center, M365 Admin Portals in a Standalone Entra Tenant without AZ Sub)
- Under "Access Controls", Select "Grant Access", then "Require Multifactor Authentication"
- (This will Prompt "SG-EnforceCA-MFA" Users to Setup MFA before Granting Access, "Block Access" will just Block for this SG Users)
-
- Testing CA Policy
- 
