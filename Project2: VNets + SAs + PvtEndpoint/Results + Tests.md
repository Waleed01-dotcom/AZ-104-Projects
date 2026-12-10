# 1) VNet with 2 Subnets:
- Created a VNet "VNet-Project2" in East US, in RG "RG-Project2"
- A "Subnet-Resources" in which a "TestVM-Project2" will reside
- Another "Subnet-PvtEndpoint" for Private Endpoint to Reside in
- (We can put Pvt Endpoint in "Subnet-Resoruces", but Best practice for Pvt Endpoints is Separate Subnets)

<img src="Screenshots/SS1.png" alt="VM Creation">

<img src="Screenshots/SS2.png" alt="VM Creation">


# 2) Storage Account with Public Network Access Disabled
- Created a SA "saproject2" in East US
- (SAs themselves don't Reside in a VNet)

<img src="Screenshots/SS3.png" alt="VM Creation">


# 3) Private Endpoint
- Created one upon SA Creation, right under SA's Networking Blade, "PvtEndpointSA-Project"
- Placed In East US (Doesn't have to be in same Region as SA)
- Resides In "Subnet-PvtEndpoint" In East US, takes an IP (10.0.1.4) from that Subnet's Address Space
- (Private Endpoints in a Region can only communicate w VNets in that Region)
- (Pvt Endpoints in East US To Communicate w VNets in Another Region, we need Global VNet Peering)

<img src="Screenshots/SS4.png" alt="VM Creation">

<img src="Screenshots/SS4.1.png" alt="VM Creation">

<img src="Screenshots/SS4.2.png" alt="VM Creation">

<img src="Screenshots/SS4.3.png" alt="VM Creation">

<img src="Screenshots/SS4.4.png" alt="VM Creation">


# 4) NSG
- Associated to "Subnet-PvtEndpoint"
- Created An Inbound Rule w Priority 100, Allowing "Subnet-Resources" to Reach "Subnet-PvtEndpoint"
- Created Another Inbound Rule w Priority 4000, Denying "VNet" (VNet-Project2, Connected/Peered VNets), to Reach "Any" (Subnet-PvtEndpoint)
- Created An Outbound Rule w Priority 4000, Denying "Any" (Subnet-PvtEndpoint) to Reach "VNet" (VNet-Project2, Connected/Peered VNets)
- ("Subnet-PvtEndpoint" still Auto-Sends Response Packets to "Subnet-Resources", despite Deny Rule)

<img src="Screenshots/SS5.png" alt="VM Creation">

<img src="Screenshots/SS6.png" alt="VM Creation">

<img src="Screenshots/SS7.png" alt="VM Creation">


# 5) ARM Template
- Exported a JSON Template of "RG-Project2"
- Downloaded onto Local PC
- Created a Test RG "RG-Project2-ARMTest" to deploy JSON Template In
- (Re-Running a Template in Same RG, Updates Existing Resources, doesn't create Duplicates)
- Upon Template Deployment, Changed SA Name to "saproject2armtest", as they are to be Globally Unique
- Removed Hardcoded GUID Block (Connection Link bw SA/PvtEndpoint, Component of PvtEndpoints) of Original SA "saproject2", from Template
- (Upon Template Deployment, AZ Auto-Generated New GUID Block for New SA "saproject2armtest", as there's a New PvtEndpoint Connection)
- Succeeded, Test RG Deleted

<img src="Screenshots/SS8 ARM Template.png" alt="VM Creation">

<img src="Screenshots/SS9.png" alt="VM Creation">

<img src="Screenshots/SS10.png" alt="VM Creation">


# 6) Test Connection
- Created a Test VM, Win11
<img src="Screenshots/SS11 Test VM.png" alt="VM Creation">

- In Cmd, Ran "nslookup saproject2.blob.core.windows.net"
- Alias Redirected Req via Pvt DNS Zone, to Resolve SA's PubEndpoint to PvtEndpoint IP (10.0.1.4)
  <img src="Screenshots/SS12.png" alt="VM Creation">

- In PwS, Ran "Test-NetConnection -ComputerName saproject2.blob.core.windows.net -Port 443"
- Results prove NSG Inbound Allow Rule Allows HTTPS Traffic from "Subnet-Resources" To "Subnet-PvtEndpoint"
<img src="Screenshots/SS13.png" alt="VM Creation">

- In PwS, Ran "curl.exe -i https://saproject2.blob.core.windows.net"
- ("Curl" sends Anonymous Public (Unauthenticated) Reqs)
- Proves Test VM in VNet-Project2 (Subnet-Resources), successfully Reached SA over PvtEndpoint
- (Storage Explorer/AZ Portal can then be used inside VM, to Access/Mng SA)
- (Any User/Even Sub Owner, Logging into Storage Explorer/AZ Portal w Entra Account, Will Need Assigned Data-Plane RBAC Role for that SA, to Access/Mng Data Inside)
- (Unless they bypass Entra ID/RBAC via SA's Access Key/SAS Token)
<img src="Screenshots/SS14.png" alt="VM Creation">

- In Local PC Cmd, Ran "nslookup saproject2.blob.core.windows.net"
- Results proved Local PC Resolved PubEndpoint "saproject2.blob.core.windows.net" to SA's PubIP (57.150.155.33), Instead of PvtEndpoint IP (10.0.1.4)
<img src="Screenshots/SS15.png" alt="VM Creation">

- In Cmd, Ran "curl -i https://saproject2.blob.core.windows.net"/?comp=list""
- ("Curl" sends Anonymous Public (Unauthenticated) Reqs)
- Authorization Error proves Req was Blocked at Network Firewall, as SA's Public Network Access is Disabled
- Req Dropped before it could get to Authentication (Creds Check)
<img src="Screenshots/SS16.png" alt="VM Creation">


# 7) End/Delete Resources
- Everything in East US, Except Pvt DNS Zone in Global
<img src="Screenshots/SS17 End.png" alt="VM Creation">
