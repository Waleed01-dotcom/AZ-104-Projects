# 1) Entra ID Users and Groups:
- In Entra Portal, Created 2 Test Users
- "ASmith@AZ104Projects.onmicrosoft.com" & "BJones@AZ104Projects.onmicrosoft.com"
- In M365 Admin Portal, Assigned Each an Entra P2 License
- (Global Admin (StephMac@AZ104Projects.onmicrosoft.com) Already has a P2 License Assigned, out of 25 Total Trial Licenses)

<img src="Screenshots/P1 SS1.png" alt="VM Creation">
<img src="Screenshots/P1 SS2.png" alt="VM Creation">

- In Entra Portal, Created 2 SGs:
-
- A) "SG-EnforceCA-MFA", to Test CA Policy Behaviour Diff bw "ASmith" & "BJones"
- Users in this SG will have CA Applied
- Added "ASmith" to SG
<img src="Screenshots/P1 SS3.png" alt="VM Creation">

- B) "SG-AccessReview", to Test Periodic Access Review
- Users in this SG will be Evaluated by Access Review, to then be Approved/Denied by "Reviewer"
- Added "ASmith" & "BJones" to SG
<img src="Screenshots/P1 SS4.png" alt="VM Creation">


# 2) Conditional Access Policy:
- PreReq of CA Policies
- Disable Security Defaults, under Entra "Overview" Page, in "Properties"

<img src="Screenshots/P2 SS1 CA.png" alt="VM Creation">

- Created a New CA Policy Requiring MFA for "SG-EnforceCA-MFA"
- CA Policy Name "CA-RequireMFA"
- Under "Assignments", "Users", Select "Users & Grps" to Apply Policy to, Under "Include", Select "Users/Grps", then "SG-EnforceCA-MFA"
- (For "Exclude", Select Global Admin Account As a Best-Practice, so Admin Doesn't Accidentally get Locked Out of Entra Admin Portal)
- Under "Target Resources", Select "Resources (Formerly Cloud Apps)" to Apply Policy at that Level, Under "Include", Select "All Resources (Formerly All Cloud Apps" 
- ("All Resources (Formerly All Cloud Apps)", Applies this CA Policy at Level of All MS Cloud Apps/Portals)
- Under "Access Controls", Select "Grant Access", then "Require Multifactor Authentication"
- (This will Prompt "SG-EnforceCA-MFA" Users to Setup MFA before They're Granted Access, "Block Access" will just Block for this SG Users)
- (As CA Policy Only Applies to "SG-EnforceCA-MFA", Users like Bob Outside of SG, Won't be Enforced/Prompted for MFA)

<img src="Screenshots/P2 SS2.png" alt="VM Creation">
<img src="Screenshots/P2 SS3.png" alt="VM Creation">

- Testing Done on MS End-User Portals, as MS Admin Portals have a Default MFA Enforcement Policy
- Logged into "MS Login" Portal w "ASmith@AZ104Projects.onmicrosoft.com", Who's a Part of "SG-EnforceCA-MFA", CA Policy Applied Successfully, Showing MFA Authentication in Logs
- Logged into "MS Login" Portal w "BJones@AZ104Projects.onmicrosoft.com", Who's Not a Part of "SG-Enforce-MFA", CA Policy Didn't Apply, Showing Single-Factor Authentication in Logs
- (Sign-In Logs Shown in Part 6)

<img src="Screenshots/P2 SS4 Test CA.png" alt="VM Creation">
<img src="Screenshots/P2 SS5.png" alt="VM Creation">

<img src="Screenshots/P2 SS7.png" alt="VM Creation">
<img src="Screenshots/P2 SS8.png" alt="VM Creation">


# 3) Priviledged Identity Management (PIM):
- In Entra Portal, under PIM Blade, MS Entra Roles, Roles
- Searched for & Selected a Low-Risk Test Role, "Helpdesk Admin"
- Under its Role Settings, "Activation" Settings, Set Duration to 2 Hrs
- "Require Approval to Activate", Select Global Admin (Steph Mac) as Approver
- "Require Justification on Activation" Enabled
<img src="Screenshots/P3 SS1 PIM.png" alt="VM Creation">

- Assigned "ASmith" PIM Role as an Eligible Assignment
<img src="Screenshots/P3 SS2.png" alt="VM Creation">

- Tested PIM Role Assignment
- Logged in as "ASmith" into Entra, under PIM Quickstart, My Roles
- Activated "Helpdesk Admin" Role, Provided a Justification Reason
- Back in Global Admin Account, Approved Role Activation Req
- "Asmith" Now sees Role as Active
- (Role Expires in 2 Hrs (JIT), can be Removed Manually as well via "ASmith" or Global Admin Console)

<img src="Screenshots/P3 SS3 Test PIM.png" alt="VM Creation">
<img src="Screenshots/P3 SS4.png" alt="VM Creation">
<img src="Screenshots/P3 SS5.png" alt="VM Creation">


# 4) Access Review:
- Under "Identity Governance", Created a New Periodic Access Review, "ARWeekly-SG-AccessReview"
- Under Review Type, Select "SG-AccessReview" that's to be Reviewed
- Under Reviews, Select Reviewer (Steph Mac), Specify Review Recurrence, Start/End Date
- Under Settings, Enable "Auto-Apply Results to Resource" (This makes Entra Auto-Remove Denied Users from "SG-AccessReview", After Access Review Completes)
- For "If Reviewers don't Respond", Select "Remove Access" (System Reviews Users that Reviewer hasn't Reviewed, and Denies them, which get Auto-Removed from SG as that was Enabled)
  
<img src="Screenshots/P4 SS1 AR.png" alt="VM Creation">
<img src="Screenshots/P4 SS2.png" alt="VM Creation">

- Testing Access Review
- Login as Same Global Adminm into MS "My Access" Portal
- Approved "ASmith", Denied "BJones"
- Back in Entra Portal, Stopped AR, Completion Auto-Triggered
- Results Auto-Applied to "SG-AccessReview" as "BJones" has been Removed

<img src="Screenshots/P4 SS3 Test AR.png" alt="VM Creation">
<img src="Screenshots/P4 SS4.png" alt="VM Creation">
<img src="Screenshots/P4 SS5.png" alt="VM Creation">


# 5) Sign-In Log Review:
- "ASmith:
<img src="Screenshots/P5 SS1 CA Log.png" alt="VM Creation">
<img src="Screenshots/P5 SS1.2.png" alt="VM Creation">

- "BJones":
<img src="Screenshots/P5 SS2.png" alt="VM Creation">
<img src="Screenshots/P5 SS2.2.png" alt="VM Creation">
