# 1) VM Creation

- Created a 2019 DC VM, "VM1-Project1"
- Size: Standard L2aos v4 (2 vcpus, 16 GiB memory)
- In East US
- In RG "RG-Project1"
- (Screenshots may show a 2025 DC VM, with Size in D Series, that was changed as ADE Task ahead is Not Compatible with that setup)

<img src="Screenshots/VM RBAC SS1.png" alt="VM Creation">


# 2) Custom RBAC Role Assignment

- Created a Test User in Entra, as "Project1User"
- Created a Custom RBAC Role "Project1 VM Operator" at RG level Blade
- (Custom Roles can Only be created at Sub/RG Level Blade, under "AssignableScopes" we choose which Scopes the Role can be Assigned at)
- In "VM1-Project1" IAM Blade, Added Custom RBAC At VM Scope
- Assigned Role to Test User "Project1User"
- Tested User's Permissions/Access = Success

<img src="Screenshots/SS3.png" alt="VM Creation">

<img src="Screenshots/SS2.png" alt="VM Creation">

<img src="Screenshots/SS4.png" alt="VM Creation">


# 3) Azure Policy

- Created an Azure Policy that Enforces a Tagging Requirement on All Resources inside the Scope that it's assigned to
- Excluded VM Extensions as Tags cannot be added on them, Exclusions don't evaluate the Specified Resource at all
- Marks Exisiting Resources as Non-Compliant until Required Tag is added on them, Non-Compliant Resources' Config cannot be Updated until Resource is made Compliant
- Denies New Resources being created without Required Tag
- Tested Policy by Assigning to different scopes:
- Added Required Tag to Existing Non-Compliant Resources, as well as attempted to create New Resource without Tag = Policy Succeeded
- (Policy applied at a Scope includes that Scope itself as an Evaluated Resource in Compliance List, like a Sub Scope)
- (Though RGs are Blocked from Compliance List, Regardless of Scope and PolicyMode being Indexed/All)
- (Excluded Resources are also Blocked from Compliance List, as they are not Evaluated At All)

<img src="Screenshots/SS5 AZ Policy.png" alt="VM Creation">

<img src="Screenshots/SS6.png" alt="VM Creation">

<img src="Screenshots/SS7.png" alt="VM Creation">

<img src="Screenshots/SS8.png" alt="VM Creation">

<img src="Screenshots/SS9.png" alt="VM Creation">

<img src="Screenshots/SS10.png" alt="VM Creation">


# 4) Azure Disk Encryption (Bitlocker Encr)

- Created a Key Vault and an ADE Key (KEK), stored in Key Vault
- Setup ADE under VM Disks Blade, using KEK from Key Vault
- Choose to Encrypt OS Disk or OS + Data Disks
- (ADE Only supports VM Sizes V5 or Older)
- ADE Setup Installs an ADE Ext on the VM
- Stores a BEK Secret in Key Vault for Disk's Bitlocker Encryption
- Succeeded as shown below

<img src="Screenshots/SS11 ADE.png" alt="VM Creation">

<img src="Screenshots/SS12.png" alt="VM Creation">

<img src="Screenshots/SS13.png" alt="VM Creation">

<img src="Screenshots/SS14.png" alt="VM Creation">


# 5) Cost Mngmt Alert

- Setup a Budget Alert at a Threshold
- Succeeded

  <img src="Screenshots/SS15 Budget.png" alt="VM Creation">

  <img src="Screenshots/SS16.png" alt="VM Creation">


# 6) End/Delete Resources
- Everything in East US
<img src="Screenshots/SS17 End.png" alt="VM Creation">
