# 1) Entra ID Users and Groups:
- In Entra Portal, Created 2 Test Users
- "ASmith@AZ104Projects.onmicrosoft.com" & "BJones@AZ104Projects.onmicrosoft.com"
- In M365 Admin Portal, Assigned Each an Entra P2 License
- (Global Admin (StephMac@AZ104Projects.onmicrosoft.com) Already has a P2 License Assigned, out of 25 Total Trial Licenses)
-
- In Entra Portal, Created 2 SGs
- A) "SG-EnforceCA-MFA" to Test CA Policy
- Users in this SG will have CA Applied
- Added "ASmith" to SG (To Test CA Behaviour Diff bw "Asmith" & "BJones")
- B) "SG-AccessReview" to Test Periodic Access Review
- Users in this SG will be Evaluated by Access Review, to then be Approved/Denied by "Reviewer"
- Added "ASmith" & "BJones" to SG


# 2) Conditional Access Policy:
-
