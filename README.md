<img width="1493" height="640" alt="image" src="https://github.com/user-attachments/assets/d9aceccb-9d63-44a4-aa42-c97ab1fc33ff" />


# Contents

| Section | Page |
|---|---:|
| [1\. Overview and architecture](#1-overview-and-architecture) | 2 |
| [2\. Prerequisites and quota](#2-prerequisites-and-quota) | 4 |
| [3\. Horizon Edge deployment (Azure)](#3-horizon-edge-deployment-azure) | 5 |
| [4\. Network, DNS, firewall and VPN](#4-network-dns-firewall-and-vpn) | 10 |
| [5\. Identity and access](#5-identity-and-access) | 13 |
| [6\. Images: Marketplace and existing image](#6-images-marketplace-and-existing-image) | 14 |
| [7\. Pools and pool groups](#7-pools-and-pool-groups) | 18 |
| [8\. Single sign-on with the Horizon Cloud CA](#8-single-sign-on-with-the-horizon-cloud-ca) | 20 |
| [9\. Client access and testing](#9-client-access-and-testing) | 22 |
| [10\. Day 2 operations](#10-day-2-operations) | 23 |
| [11\. Troubleshooting reference](#11-troubleshooting-reference) | 25 |
| [12\. Lessons learned](#12-lessons-learned) | 27 |

# 1. Overview and architecture

## 1.1 What Horizon Cloud next-gen on Azure is

Omnissa runs the control plane: the **Horizon Universal Console**, brokering, Edge management and the databases. The customer provides the capacity: an Azure subscription in which the **Horizon Edge** (Edge Gateway and **Unified Access Gateway**, UAG) and the pool VMs are deployed. There are no Connection Servers and no vCenter to manage.

## 1.2 Components and console locations

|  |  |  |
| --- | --- | --- |
| **Component** | **Purpose** | **Console location** |
| Horizon Universal Console | Single management UI for the service | Universal Console home page |
| Horizon Edge | Edge Gateway and UAG, deployed into your Azure subscription | Capacity \> Horizon Edges |
| Images | Golden images from Marketplace or a Custom VM, published to Azure Compute Gallery | Images |
| Pools | VM pools built from a published image | Pools |
| Pool groups and entitlements | Pool groups are entitled to users and AD groups | Desktop and app catalog |
| Identity | AD domain, identity provider (Omnissa Access), SSO configurations | Integrations \> Identity & access |
| Intelligent Hub | Enables the Hub catalog for users | Integrations (Workspace ONE Intelligent Hub card) |


## 1.3 Reference values (generic)

|  |  |
| --- | --- |
| **Item** | **Example value used in this guide** |
| Azure subscription | \<subscription-name\> (existing subscription, PAYG) |
| Azure region | Israel Central |
| Horizon Edge | edge-01; Single VM; HA disabled; version 2610.0.0.0 |
| Edge management subnet | mgmt-subnet, 10.10.1.0/24; Edge management IP 10.10.1.4 |
| Desktop subnet | pool-subnet, 10.10.2.0/24; UAG LB frontend 10.10.2.4; desktop 10.10.2.7 |
| UAG FQDN (internal) | uag.corp.example.local (DNS A record on the DC, pointing to 10.10.2.4) |
| Pool / pool group | pool-example (floating, single session) / pool-group-example (Use SSO on) |
| Image | Win11-Ent 1.0.0 (Windows 11 Enterprise 25H2, Gen2) |
| Horizon Client / Agent | 2609.1 / 8.20.1 |
| Identity | Omnissa Access as IdP; AD domain corp.example.local; test user user1@corp.example.local |
| Service account | svc-example (one account for all roles, by design choice). Type passwords only into the console. |


## 1.4 Horizon 8 to Horizon Cloud next-gen mapping

|  |  |
| --- | --- |
| **Horizon 8 concept** | **Horizon Cloud next-gen equivalent** |
| Connection Server | Control plane (managed by Omnissa) |
| UAG | Deployed as part of the Horizon Edge |
| vCenter and cluster | Azure subscription and region (capacity provider) |
| Golden image / template | Image on the Images page, then published |
| Pool and entitlement | Pool, pool group and entitlement on the pool group |
| AD and identity provider | AD domain under Identity & access, plus an identity provider |

# 2. Prerequisites and quota

## 2.1 Azure subscription and permissions

- Use the subscription that hosts the Edge. An existing subscription can be reused; no new subscription must be created.
- For the Omnissa-managed Enterprise App registration type, the Omnissa service principal needs at least the **Contributor** role on the subscription, assigned in Access control (IAM).
- **Resource providers** must be registered. The deployment checks this and blocks if one is missing. In practice, Microsoft.Security was registered before the Edge was deployed.
- Resource provider list requirement for the subscription:
- Microsoft.Authorization
- Microsoft.Compute
- Microsoft.ContainerService
- Microsoft.KeyVault
- Microsoft.MarketplaceOrdering
- Microsoft.ResourceGraph
- Microsoft.Network
- Microsoft.Resources
- Microsoft.Security
- Microsoft.Storage
- Microsoft.ManagedIdentity
- Check registration in the Azure portal (subscription \> Settings \> Resource providers), or run *az provider* show --namespace \<provider\> --query registrationState -o tsv for each provider.

## 2.2 Quota and VM model (important)

|  |
| --- |
| **Notice:** The pool wizard can request the DSv5 family even when you intend to use Standard\_D2s\_v4 (Ds2\_v4, DSv4 family). In practice, the first pool provisioning failed with QuotaExceeded for standardDSv5Family (quota 0). The DSv5 quota was requested and granted (10 vCPU). The pool was then re-provisioned and the desktop VM was created as Standard\_D2s\_v4. Before you create a pool, check quota for the DSv4 and DSv5 families in the region, and verify the VM model on the pool page before you deploy. |


- Some sizes (D8s\_v4, D16s\_v4, F8s\_v2, A4\_v2) may be blocked by a location restriction until support lifted the **quota**. Standard\_D2s\_v4 was zone-restricted but available as regional.
- Image generation (Gen1 or Gen2) must match the VM model generation.
- Check model availability by running the following command via Azure CloudShell: ***az vm list-usage --location \<region\> -o table, and az vm list-skus --location \<region\> --size \<SKU\> --all -o table.***

# 3. Horizon Edge deployment (Azure)

## 3.1 Choose the Enterprise App registration type

When you add an Azure provider in the Add Horizon Edge wizard, you choose the Enterprise app registration type on the Primary provider page. The two types are **Manual** and **Omnissa managed** (recommended). Omnissa's requirements checklist calls the Omnissa-managed type the recommended method. Both are described below.

|  |  |  |
| --- | --- | --- |
| **Item** | **Omnissa managed (multitenant)** | **Manual (single tenant)** |
| Who creates the identity | Omnissa creates a multitenant app in your Microsoft Entra tenant after you accept the consent link. | You create the app registration (service principal) in Microsoft Entra ID before you start the wizard. |
| What you do in the wizard | On the Primary Provider page, set the type to Omnissa Managed (Recommended). On the Enterprise App Registration page, select Add in the Multitenant Apps section, then select Consent Link in the Actions column. | On the Enterprise App Registration page, under Service principal, enter Application ID, Application Key and Expiry date. |
| Azure role | Assign Contributor (or a suitable custom role) to the multitenant app on the subscription, in Access control (IAM). | Assign Contributor on the subscription to the app registration, in Access control (IAM). Use the same role for every additional service principal. |
| Status you will see | After consent: Role not assigned. After the role is assigned and the status refreshes: Ready. | No consent step. Continue when the wizard accepts the values you entered. |
| Limits | Up to five multitenant apps per Azure provider. | Up to four additional service principals per provider. The Enterprise app registration page shows an Add button and states a maximum of four. |
| Key rotation | Omnissa maintains the credential. Keys are rotated every 30 days in release 2603 and later. | You rotate the client secret before the Expiry date and update it in the provider. Set a calendar reminder. |
| Removing it later | Deleting the multitenant app in Horizon Cloud does not delete it in Azure. Delete it in the Azure portal as well. | Removing the app registration in Entra ID is your decision. Remove the Edge in Horizon Cloud first. |


**Omnissa managed: steps**

1\. In the Horizon Universal Console, go to Capacity \> Horizon Edges \> Add \> Horizon Cloud \> Microsoft Azure.

2\. On the Primary Provider page, set Enterprise App Registration Type to Omnissa Managed (Recommended), then select Next. The fields on this page are the same as for Manual.

3\. On the Enterprise App Registration page, in the Multitenant Apps section, select Add, or select an existing multitenant app in the table. Before consent, the Status column shows Consent Not Granted.

4\. In the Actions column for that app, select Consent Link. Microsoft's Permissions requested page opens. Select Accept. A message confirms that a service principal was created for the tenant, and you are redirected to the Microsoft Azure portal.

5\. In the Azure portal, open Access Control (IAM) for the subscription, and assign the service principal the Contributor role (the minimum role required). Select Add \> Add role assignment, select Contributor on the Role tab, then select Next. On the Members tab, select the service principal, then select Review + assign.

6\. Exit the Azure portal and refresh the Add Horizon Edge page. The Status changes to Role not assigned. Continue when the status shows Ready.


**Manual: steps**

1\. In the Azure portal, go to Microsoft Entra ID \> App registrations \> New registration. Name the app, set Supported account types to Single tenant only (the option for your tenant), leave Redirect URI empty, and select Register. Copy the Application (client) ID and the Directory (tenant) ID from the Overview page.

2\. Open Certificates & secrets \> Client secrets \> New client secret. Enter a Description, choose Expires (the list offers 90 days, 180 days (recommended), 365 days, 545 days, 730 days, or Custom), and select Add. Copy the secret Value immediately and note the expiration date. Never paste the key into chat, email or documents.

3\. Open the subscription, go to Access control (IAM), select Add \> Add role assignment. On the Role tab, select Contributor under Job function roles, then select Next. On the Members tab, select the app registration, then select Review + assign.

4\. In the console, go to Capacity \> Horizon Edges \> Add \> Horizon Cloud \> Microsoft Azure. On the Primary Provider page, enter the provider details and set Enterprise App Registration Type to Manual, then select Next.

5\. On the Enterprise App Registration page, under Service principal, enter Application ID (the client ID), Application Key (the secret Value) and Expiry date. Optional: under Additional Service Principals, select Add to add up to four more, each with the same role. Optional: expand Advanced to add Azure resource tags.

6\. Select Next and continue with Secondary providers (optional) and the remaining pages.


The deployment example in this guide used the Manual method: an app registration with a service principal that holds Contributor on the subscription. For a new deployment, Omnissa's recommended method is the Omnissa-managed type.

|  |
| --- |
| **Which one to pick.** Choose Omnissa managed for a new deployment unless your policy requires you to own the service principal secret. Choose Manual when you must control the secret lifecycle yourself. Do not change the type on an existing Edge without checking the Omnissa documentation first. |


## 3.2 Wizard pages and the choice on each page

The table follows the order of the Add Horizon Edge wizard. Field names are as shown in the console.

|  |  |  |  |
| --- | --- | --- | --- |
| **Step** | **Page** | **What the page shows** | **What to choose** |
| 1 | General information | Horizon Edge name, Description (optional), Next. | Enter a unique Edge name. The description is optional. |
| 2 | Primary provider | Provider name, Subscription ID, Azure cloud type, Azure region, Directory ID, Enterprise app registration type (Manual or Omnissa managed (recommended)), checkbox Dedicate to Horizon gateway appliances, Next. | Select the Enterprise app registration type (3.1). Leave Dedicate to Horizon gateway appliances cleared unless the design needs a dedicated provider. If you select it, add secondary providers for desktops and applications in step 4. |
| 3 | Enterprise app registration | Manual: Service principal with Application ID, Application Key (masked), Expiry date, Advanced, Additional Service Principals (Add, up to four more), Next. Omnissa Managed: Multitenant Apps section with Add, a table with a Status column and an Actions column (Consent Link). | Manual: enter the values from 3.1. Add extra service principals only if you need them. Omnissa Managed: follow the consent steps in 3.1. |
| 4 | Secondary providers (optional) | Add button. Text: up to five unique service principals per provider; each provider up to 5,000 VMs; Horizon Edge up to 20,000 VMs or end-user sessions. | Skip (Next) unless you need more capacity. Add a provider only if you need it. |
| 5 | Networks | A table with Provider name, Region, Status (Subnets with a count) and Edit. Text: select tenant subnets; at least one subnet is required; you can skip this step and add subnets later by editing the Horizon Edge. | Select Edit on the primary provider row and select at least one tenant (desktop) subnet. Save, then Next. |
| 6 | Site | A Site dropdown. | Select the site from the dropdown. Next. |
| 7 | Connectivity | Connectivity type: Azure Private Link (recommended) or Internet. The text states that Private Link is recommended. App Volumes application storage: Fileshare auto-provisioning toggle. Private endpoint subnet: Use Edge Gateway management subnet or Configure custom subnet. | Select Azure Private Link (the wizard's recommendation). Set the Fileshare auto-provisioning toggle as your App Volumes plan requires. Private endpoint subnet: keep Use Edge Gateway management subnet unless you need a custom subnet. Next. |
| 8 | Horizon Edge Gateway | Deployment type: Azure Kubernetes Service or Single virtual machine. Text: AKS supports more than 5,000 sessions; single VM supports fewer than 5,000. An AKS deployment cannot be changed; a single VM can later be changed to AKS. High availability: Disabled. Management subnet. SSO: Use SSO toggle and SSO configurations. Proxy: Use outbound proxy toggle and Advanced. Next. | Deployment type: Single virtual machine (the design in this guide). Omnissa prefers AKS. High availability: Disabled. Use SSO: turn on only after the SSO configuration in section 8 exists, then select it in SSO configurations. Use outbound proxy: keep off unless your network requires a proxy. Next. |
| 9 | Unified Access Gateway | Deployment type: Basic or Advanced (text: Advanced is recommended if a NAT Gateway sits before the UAG load balancer). Access type: External access over the internet (public IP on a layer 4 load balancer), Internal access over a corporate network (load balancer front end in the desktop network), or Internal and external access (both intranet and internet access). Automatic public IP toggle. Internal FQDN. Certificate type (PEM). Certificate: Browse. VM model. Enable high availability. UAG VMs. VM subnet and Management subnet. Advanced. Save. | Deployment type: Basic unless a NAT Gateway sits before the UAG load balancer. Access type: Internal access over a corporate network (this design). Automatic public IP: off for internal access. Internal FQDN: the name you create in DNS (section 4). Certificate type: PEM, then upload the combined file from 3.4. VM model: as allowed by quota (2.2). Enable high availability: off in this design. UAG VMs: 2. VM subnet and Management subnet: select the pool and management subnets. Save. |
| 10 | Review and Deploy | Review the values on every page. Select Deploy only after the checks in section 3.5 are complete. | Check every page before you select Deploy. Do not deploy until section 3.5 is checked. |


## 3.3 Single VM or AKS

- The wizard offers **AKS** and Single VM. A Single VM Edge supports fewer than 5,000 sessions.
- A Single VM Edge can later move to AKS, but it cannot move back.

## 3.4 UAG certificate

- Certificate type **PEM** or PFX. The certificate must use SHA256 with RSA and the Server Authentication EKU.
- If the UAG rejects the upload with 'Private key not found' and 'Certificate chain is incomplete'. The fix is one combined PEM file that contains the private key, the leaf certificate and the root certificate

  
Certificate method (internal CA, WebServer template, SAN = UAG FQDN):

*# On a Linux shell (Azure Cloud Shell). The private key never leaves the shell.*

*openssl req -new -newkey rsa:2048 -nodes -keyout uag.key -out uag.csr \\*

  -subj "/CN=uag.corp.example.local" \\

  -addext "subjectAltName=DNS:uag.corp.example.local"

  
*# On the DC: submit the CSR to the internal CA with the WebServer template*

*certreq -submit -config "dc01.corp.example.local\\corp-ca-example" -attrib "CertificateTemplate:WebServer" uag.csr uag.cer*

  
*# Export the root certificate (Cert:\\LocalMachine\\Root) and encode it as Base64 PEM*

*certutil -encode root.cer root.pem*

  
*# Verify the chain and that the key matches the certificate*

*certutil -verify uag.cer*

*openssl x509 -noout -modulus -in uag.cer | openssl md5*

*openssl rsa -noout -modulus -in uag.key | openssl md5*

  
*# Build the single PEM for the UAG (key, leaf certificate, root)*

*cat uag.cer root.pem uag.key \> uag-full.pem*


## 3.5 Completion order (mandatory)

|  |
| --- |
| **Order matters.** Do not test connectivity or DNS to the UAG until the Edge and the UAG show Ready and Healthy in Capacity \> Horizon Edges. Create the DNS records only after the UAG page is saved. Only then run the checks in 4.5. A failed or incomplete deployment leaves the UAG address unavailable and causes misleading test results. |


- Expected end state: Edge Ready and Connected; UAG Ready and Healthy; UAG listed under the Edge; UAG management network and desktop network shown on the UAG card.

# 4. Network, DNS, firewall and VPN

## 4.1 Required flows

Source of truth: Omnissa, Port and Protocol Requirements for Your Horizon Cloud Deployment in Microsoft Azure: <https://docs.omnissa.com/GetStartedHorizonCloud/PortandProtocolRequirementsforYourHorizonCloudDeploymentinMicrosoftAzure>

|  |  |  |  |
| --- | --- | --- | --- |
| **Source** | **Destination** | **Port and protocol** | **Purpose** |
| Horizon Edge (outbound) | \*.horizon.omnissa.com (regional cloud-sg-\* hosts) | 443/TCP | Cloud control plane and day-2 operations (proxy supported) |
| Horizon Edge (outbound) | \*.azure-devices.net, \*.data.workspaceone.com, \*.blob.core.windows.net | 443/TCP | Control-plane connection, monitoring events, log and image blob access |
| Horizon Edge (outbound) | management.azure.com, login.microsoftonline.com | 443/TCP | Azure Resource Manager and Azure sign-in |
| Horizon Edge (outbound) | softwareupdate.omnissa.com | 443/TCP | Agent and software updates |
| UAG | \*.horizon.omnissa.com (regional endpoints) | 443/TCP and UDP | Fetch the JWK set used to validate session tokens. Must resolve at all times. Bypass SSL inspection. |
| UAG | DNS servers | 53 and 853, TCP/UDP | Name resolution |
| Horizon Client or browser | Azure load balancer in front of the UAG | 443/TCP | Tunneled RDP, CDR, MMR, USB |
| Horizon Client or browser | Azure load balancer in front of the UAG | 8443 or 443/TCP | Blast Extreme through the Blast Secure Gateway (port fixed at Edge deployment) |
| Horizon Client | Azure load balancer in front of the UAG | 443/UDP and 8443/UDP | Blast Extreme data and adaptive transport |
| Clients on restricted networks | cloud.omnissahorizon.com | 443/TCP | Launch access (add any custom Client Access URL) |
| Edge | UAG management network | 9443/TCP | UAG configuration and session statistics. Keep it on the management subnet only. |
| UAG management network | Edge management network | 31443/TCP | UAG availability monitoring |
| UAG | Desktop subnet (Horizon agent) | 22443/TCP and UDP | Blast Extreme. CDR and USB use this path by default. |
| UAG | Desktop subnet (Horizon agent) | 9427/TCP and 32111/TCP (optional) | CDR and MMR, and USB, when separated from Blast |
| Desktop subnet | Domain controllers | Kerberos 88; LDAP 389 and 3268; LDAPS 636 and 3269 (TCP/UDP) | Desktop login and session launch. Without a reachable DC, session launch fails. |
| Horizon Edge | Domain controllers | Kerberos 88; LDAP and LDAPS as above; NTP 123/UDP | Edge AD registration, SSO login and discovery |
| Desktop subnet and management subnet | AD CS servers | 135, 445 and 49152-65535/TCP (RPC) | Domain join for desktops |
| Desktop subnet | DNS servers | 53 and 853, TCP/UDP | Name resolution |
| Desktop subnet | NTP server | 123/UDP | Time synchronization |
| Desktop subnet | \*.horizon.omnissa.com service gateway and -mqtt hosts | 443/TCP and MQTT | Agent operations and VM Hub certificate signing and renewal |
| Horizon agent (desktop) | Horizon Edge | 31883/TCP, MQTT and UDP | Agent to Edge MQTT |
| Desktop subnet | Horizon Edge auth engine (VM-type Edge Gateway) | 32443/TCP | SSO for a VM-type Edge Gateway |
| Desktop subnet | Horizon Edge auth engine (AKS-type Edge Gateway) | 443/TCP | SSO for an AKS-type Edge Gateway |
| Desktop subnet | softwareupdate.omnissa.com | 443/TCP | Agent updates (management subnet only when importing images there) |
| Desktop subnet | CRL distribution points (for example DigiCert) | 80/TCP | VM bootstrap revocation check. If blocked, VM customization fails. |
| Desktop subnet | Azure Private Link endpoint | 443/TCP | Connection service path to the cloud control plane |
| Desktop subnet (App Volumes only) | \*.file.core.windows.net | 445/TCP | App Volumes file shares |
| UAG (optional) | packages.omnissa.com | 443/TCP | Optional, for UEM-managed images |

- UDP needs both forward and reply traffic allowed.
- Do not publish the UAG management port 9443 to the internet.
- The Edge needs the DC ports above for registration, and the UAG needs DNS to resolve \*.horizon.omnissa.com at all times.


## 4.2 DNS

- Set the VNet DNS servers to your DNS server so that the desktops and Edge resolve domain names.
- Create an A record for the UAG internal FQDN on your DNS server’s zone (for example uag, pointing to the UAG load balancer frontend IP).

*Add-DnsServerResourceRecordA -ZoneName "corp.example.local" -Name "uag" -IPv4Address "10.10.2.4" -ComputerName "dc01.corp.example.local"*

- Once done, run *Resolve-DnsName* uag.corp.example.local from Edge and desktop subnets (only after the UAG is Healthy) (3.5).

## 4.3 Option A: no VPN (public access)

- Use when users reach the UAG through a public address (External access).
- Open the flows in 4.1 on the on-premises firewall only where needed. Publish only the UAG external address.
- Never expose the UAG admin port 9443.

## 4.4 Option B: Site-to-Site VPN (reference design)

- Azure VPN Gateway (VpnGw1AZ, **route-based**, active-standby, BGP off), a **Local Network Gateway** for the on-premises VPN device, and a **Site-to-Site** connection with a pre-shared key.
- The VNet needs a **GatewaySubnet** (for example 10.10.255.0/27).
- The Local Network Gateway must list every on-premises subnet that must reach the Horizon network
- The on-premises FW must have a matching IPsec/IKE policy, a route-based tunnel and the same pre-shared key.
- Azure and on-premises address spaces must not overlap.
- On the on-premises side, the network team must route the Horizon subnet through the tunnel and allow the client subnet to reach the UAG on TCP 443 and 8443, plus ICMP for diagnostics.


*# Azure side (bash in Azure Cloud Shell; example names)*

*az network vnet subnet create -g \<rg\> --vnet-name vnet-horizon -n GatewaySubnet --address-prefixes 10.10.255.0/27*

*az network public-ip create -g \<rg\> -n pip-vgw --allocation-method Static --sku Standard --zone 1 2 3 --location \<region\>*

*az network vnet-gateway create -g \<rg\> -n vgw-horizon --location \<region\> --vnet vnet-horizon --public-ip-address pip-vgw --gateway-type Vpn --vpn-type RouteBased --sku VpnGw1AZ --vpn-gateway-generation Generation2 --no-wait*

  
*# The gateway can take 45 minutes or more. Wait until it shows Succeeded:*

*az network vnet-gateway show -g \<rg\> -n vgw-horizon --query provisioningState -o tsv*

*az network local-gateway create -g \<rg\> -n lng-onprem --gateway-ip-address \<onprem-public-ip\> --local-address-prefixes 198.51.100.0/24 --location \<region\>*

*read -s -p "Shared key: " key; echo        # typed locally, not stored in a file*

*az network vpn-connection create -g \<rg\> -n conn-onprem --vnet-gateway1 vgw-horizon --local-gateway2 lng-onprem --shared-key "$key" --location \<region\>*

*unset key*

*az network vpn-connection show -g \<rg\> -n conn-onprem --query connectionStatus -o tsv*

  
*# Add a client subnet later*

*az network local-gateway update -g \<rg\> -n lng-onprem --local-address-prefixes 198.51.100.0/24 192.0.2.0/24*

## 4.5 Validation sequence (after 3.5)

*Resolve-DnsName uag.corp.example.local*

*Test-NetConnection uag.corp.example.local -Port 443*

*Test-NetConnection uag.corp.example.local -Port 8443     # only if Blast uses 8443*

*Test-NetConnection 10.10.1.4 -Port 32443                    # Edge auth engine, SSO only*

*Test-NetConnection 10.10.2.4 -TraceRoute                    # run trace separately, not with -Port*


# 5. Identity and access

## 5.1 Configuration order

1\. In Horizon Universal Console go to Integrations \> Identity & access: add the AD domain (corp.example.local) for machine identity.

2\. Under Identity provider: connect **Omnissa Access** (Omnissa Access Cloud). Status must show Connected.

3\. In Omnissa Access, add the AD security group that will use the desktops, and sync its users. The group must exist in Access before it can be selected in Horizon Cloud.

4\. Create the pool group (7.2). Optional: turn on **Intelligent Hub** (5.3).

5\. Entitle the AD group on the pool group (7.3). The pool group then appears in the desktop catalog.


## 5.2 Why no Virtual Apps Collection is needed

- A Virtual Apps Collection is a Workspace ONE Access object that links to a Horizon environment. Omnissa documents it for the Single-Pod Broker and IBM Cloud integrations, not for the Universal Broker used in this design.
- The entitlement set in Horizon Cloud is what makes the pool visible. No collection was created, and the pool group appeared in the catalog.
- Result: only the AD group and its synced users are needed in Access. A collection would add a second integration path that this design does not use.

## 5.3 Intelligent Hub (optional)

- Integrations \> Workspace ONE Intelligent Hub: Enable Intelligent Hub = Yes. The portal also showed an 'Enforce Intelligent Hub' setting for internal and external users.
- Desktop and app catalog: the pool group row (for example pool-group-example, Floating) appears here after it is created.

|  |
| --- |
| - **Intelligent Hub** is the end-user portal where users sign in and open their desktops and applications. It is optional in this design. Enable it when users should reach their desktops through the Hub. Prerequisite: Omnissa Access is configured as the identity provider (section 5.1).To enable it, go to the Horizon Universal Console, select Integrations, select Manage on the Workspace ONE Intelligent Hub tile, and turn on Enable Intelligent Hub.With the toggle on, the desktops and applications that a user is entitled to appear in the Hub without starting the Horizon client first. The Hub catalog is built from the Horizon Cloud assignments when the user signs in to the Hub. Entitlements are still configured in Horizon Cloud (section 7.3), not in Omnissa Access.If Workspace ONE mode is enabled in the Horizon Universal Console, users must connect through the Hub. |

##  Internal access and Direct connect

- Horizon Cloud can let internal Horizon Client users connect directly to their desktops and agents, without going through the external FQDN of the Unified Access Gateway (UAG). This setting is made per pool group.
- **Internal Users: Direct connect only**. Internal Horizon Client users connect directly and bypass the UAG. If this option is on and "Restrict access to internal users only" is off, external users continue to use the UAG and only internal users use **Direct connect**.
- **Restrict access to internal users only**. The pool group is available only to internal users.
- 

# 6. Images: Marketplace and existing image

## 6.1 Rules for every image

- An image must be **Publish**ed before a pool can use it. A pool can use only published images.
- Publish uses the Azure Custom Script Extension and RunCommand on the image VM. Azure policy must allow them on that VM.
- During publish the image is generalized (Sysprep, or waagent -deprovision plus user) and captured to **Azure Compute Gallery**.
- The Install Horizon Agent option is on by default. Turn it off only if the Agent is already installed manually in the image.
- Publish Error Recovery creates a backup VM if publish fails. Keep it on for test images.
- If the local admin password changed, use Reset VM Password before publishing.


## 6.2 Option A: Microsoft Azure Marketplace

1\. Images \> Add \> Microsoft Azure Marketplace. Enter a unique image name, then Next.

2\. Image source: Microsoft Azure Marketplace. Destination: site, Horizon Edge and provider.

3\. VM details: OS (Windows 11 Enterprise 25H2 in the example), generation (V1 or V2), VM model type and VM model. For V2, the default security type is Trusted launch.

4\. Network: enable a public IP for RDP during customization, select the VNet and the desktop subnet.

5\. Admin credentials for the VM: local admin username and password, used for RDP.

6\. Windows only: tick the Windows license with Software Assurance, then Next. The image is created in the Unpublished state.

7\. RDP to the image VM, install applications, drivers and settings, run the checks in 6.5, then publish (6.6).

Note: Omnissa plans to remove inbound RDP from the internet. For access to the image VM, use Azure Bastion instead of a public IP for RDP.

## 6.3 Option B: existing image (Custom VM)

|  |
| --- |
| **Important.** The Custom VM is converted into an image and deleted after the publish operation. It cannot be used as a VM afterwards. Keep a backup of the VM before you start. |

Requirements for the **Custom VM**:

- You need the required RBAC role on the resource group that contains the VM.
- The VM and its resources must be in the same resource group.
- The VM generation must be Generation 1 or Generation 2.
- The OS must match the OS you select in the UI, because the UI cannot verify it.

1\. Build the VM in Azure, in the region of the provider, in the desktop subnet. The resource group follows the pattern hcs-\<provider-id\>-base-vms. Generation 1 or 2 is supported. The Azure guest agent must show Ready.

2\. Install applications, drivers, OS settings, Windows Updates, Agents and OSOT inside the VM as you would on-premises.

3\. Images \> Add \> Microsoft Azure Custom VM. Enter the image name, then Next.

4\. Image source: Microsoft Azure Custom VM. Destination: site, Horizon Edge and provider.

5\. VM details: select the resource group, then the VM. Select the OS; the UI cannot verify it after selection.

6\. Admin credentials: username up to 20 characters, not ending with a period, not a reserved name such as administrator or guest.

7\. Windows only: tick the Software Assurance license, then Add.

8\. Publish (6.6).

## 6.4 Optimize Image (Azure Marketplace only)

**Optimize Image** is a console action, not a command. It is started from the image details page:

1\. Images \> select the image \> open the version row.

2\. Click the three-dot button (...) next to the Published or Unpublished dropdown, then choose Optimize Image.

3\. Optimize Image is disabled on a Published version. Run it on the unpublished version, before publish.

4\. Wait for the optimization to finish, then check the result before you continue (6.5).


- Optimization writes its logs on the image VM under C:\\osot\\logs. Review them for the actions taken and any errors by running the following command from Azure CloudShell:

*az vm run-command invoke -g \<base-resource-group\> -n \<base-vm-name\> --command-id RunPowerShellScript --scripts "Select-String -Path C:\\osot\\logs\\\*.log -Pattern 'FAIL|ERROR'"*  

- The Windows Update policy NoAutoUpdate may be set to 1 and the Update Orchestrator service (UsoSvc) may be disabled. Windows Update then can not install the pending updates and publish requires zero pending updates. Temporarily enable updates, install the pending updates through the Windows Update COM API (ResultCode 2 means succeeded), confirm pending = 0, restart the VM, then set NoAutoUpdate back to 1 and UsoSvc back to Disabled:

*# Manually enable updates:*  
*az vm run-command invoke -g \<base-rg\> -n \<base-vm\> --command-id RunPowerShellScript --scripts "Set-ItemProperty -Path 'HKLM:\\SOFTWARE\\Policies\\Microsoft\\Windows\\WindowsUpdate\\AU' -Name NoAutoUpdate -Value 0; Set-Service UsoSvc -StartupType Manual; Start-Service bits, wuauserv, UsoSvc"*

*# Search and download updates:*  
*az vm run-command invoke -g \<base-rg\> -n \<base-vm\> --command-id RunPowerShellScript --scripts "UsoClient StartScan; UsoClient StartDownload; UsoClient StartInstall"*

*# Install updates:*  
*az vm run-command invoke -g \<base-rg\> -n \<base-vm\> --command-id RunPowerShellScript --scripts "$s = New-Object -ComObject Microsoft.Update.Session; $r = $s.CreateUpdateSearcher().Search(\\"IsInstalled=0 and Type='Software'\\"); $d = $s.CreateUpdateDownloader(); $d.Updates = $r.Updates; $d.Download() | Out-Null; $i = $s.CreateUpdateInstaller(); $i.Updates = $r.Updates; $res = $i.Install(); \\"ResultCode: $($res.ResultCode) RebootRequired: $($res.RebootRequired)\\""*

*# Check for pending updates:*  
*az vm run-command invoke -g \<base-rg\> -n \<base-vm\> --command-id RunPowerShellScript --scripts "(New-Object -ComObject Microsoft.Update.Session).CreateUpdateSearcher().Search(\\"IsInstalled=0 and Type='Software'\\").Updates.Count"*

*# Reboot VM:*  
*az vm restart -g \<base-rg\> -n \<base-vm\>*

Revert Optimization’s Windows Update settings:  
az vm run-command invoke -g \<base-rg\> -n \<base-vm\> --command-id RunPowerShellScript --scripts "Set-ItemProperty -Path 'HKLM:\\SOFTWARE\\Policies\\Microsoft\\Windows\\WindowsUpdate\\AU' -Name NoAutoUpdate -Value 1; Stop-Service UsoSvc; Set-Service UsoSvc -StartupType Disabled; Stop-Service wuauserv; Set-Service wuauserv -StartupType Manual"  

- After the fix, make sure the publish conditions are met: CDN reachable = True, RebootRequired = False, pending updates = 0.


## 6.5 Pre-publish checklist and commands (Windows)

|  |  |  |
| --- | --- | --- |
| **Check** | **Expected result** | **Command or method** |
| Pending updates | 0 | (*New-Object* -ComObject Microsoft.Update.Session).CreateUpdateSearcher().Search("IsInstalled=0 and Type='Software'").Updates.Count |
| Reboot pending | False | *Test-Path 'HKLM:\\SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\WindowsUpdate\\Auto Update\\RebootRequired'* |
| Update policy | Not blocking updates before the optimization fix | *Get-ItemProperty 'HKLM:\\SOFTWARE\\Policies\\Microsoft\\Windows\\WindowsUpdate\\AU' -Name NoAutoUpdate* |
| Update service | Running or Manual, as the image policy requires | *Get-Service UsoSvc* |
| Restart after updates | Restart completed, then re-check the rows above | *Restart-Computer (only inside the image VM, before publish)* |
| Optimization log | No errors | Review C:\\osot\\logs |
| Applications and drivers | Installed in the image | Manual check |
| Azure guest agent (Custom VM) | Ready | Azure portal, VM Overview |
| Local admin password | Matches the value entered in the console | Reset VM Password in the console if changed |
| Horizon Agent | Installed by publish, or installed manually with the option off | Confirm the option in the publish step |

## 6.6 Publish

1\. Images: open the image in the Ready to Publish state.

2\. On the image details page, select the version, then Unpublished \> Publish.

3\. Set Install Horizon Agent and Publish Error Recovery as needed, then Next.

4\. Wait until the image shows Published. Publish took about 45 minutes in one deployment, including capture to the Compute Gallery.

## 6.7 Updating an image (Marketplace or existing image)

- Both sources use the same process: copy the published version, customize it, publish it, then move the pools with a marker.
- In the Horizon Universal Console, go to Images, select the image, and select the published version. Select Published \> Copy As Image Version, then select Next on the General information page. The new version gets an incremented number (for example, 1.0.0 becomes 2.0.0).
- On the Network page, leave Enable Public IP at its default, select the virtual network and the VMs subnet, and select Save. Refresh until the new version shows Ready to Publish.
- In the Azure portal, open the new version's VM in the resource group that Horizon created. Select Connect \> Bastion and sign in with the local admin username and password you entered when the image was added.
- Install the applications, drivers, and settings you need. Install all Windows updates and reboot until no reboot is pending. Run the checks in 6.5.
- Back in the Horizon Universal Console, go to Images, select the new version, and select Unpublished \> Publish. Turn Install Horizon Agent on or off in the Agent section, as required.
- Move the pools to the new version using the marker steps.
- Moving existing pools:
- Go to Images, select the new version, and select Edit. Add the marker that the pool already uses. All pools with that marker move to the new version. The version must be in the Partially available or Available state.
- Full-clone pools: only new machines use the new version, and existing machines must be rebuilt.
- Dedicated pools: only unassigned VMs are rebuilt.
- Floating pools: existing machines are replaced at logoff. New machines are rebuilt.

# 7. Pools and pool groups

## 7.1 Create the pool (Pools \> Add)

- Provider: Microsoft Azure. Name: pool-example.
- Pool type: floating single session. Floating desktops are non-persistent. The VM is deleted and recreated at each logoff.
- Image: generation, image name, version and marker. Example image: Win11-Ent 1.0.0.
- Destination: site, Horizon Edge and provider. Network: the desktop subnet (pool-subnet). Pool wizard lesson: select the desktop subnet, not the Edge management subnet. In practice, the first attempt used the management subnet and had to be corrected.
- VM model: Standard\_D2s\_v4 for tests. Check the DSv4 and DSv5 quota first (2.2).
- Provisioning: set all desired options.
- Domain join: domain corp.example.local; OU path for the desktops; service account and its password.
- Set Time zone.
- Use Validate and review the screen before Create or Deploy.
- Pool power management and refresh: the refresh option is only available on pools that use Revert to Snapshot. New pools use Delete VM. A pool type cannot be changed on an existing pool.
- Set DEM configuration share path if it is used.

## 7.2 Create the pool group

1. Go to Pools and select the pool (for example pool-example). The counter must show Selected: 1 of 1. Click the ... button, then Add To Pool Group.
2. In the **pool group** form, enter pool-group-example as the Name. The Display name is optional. OS type and Pool group type are inherited from the pool and are read-only (greyed out), so you cannot change them here.
3. On the Pools step, the pool is already selected. Confirm the counter shows Selected: 1 of 1, then select Next.
4. On the Policies step, set Default protocol to Blast Extreme and Preferred client type to Horizon Client. Turn on Internal users: Direct connect only and keep Restrict access to internal users only off. Turn on **Use SSO**. SSO must also be enabled on the Edge Gateway.
5. On the provisioning and timeouts page, set Minimum VMs available per pool, Power off protect time, and the session timeouts. If a warning says some pools use legacy on-demand provisioning, switch those pools to simplified provisioning.
6. Auto Scaling schedule and App Volumes applications are optional. Select Next on each. On Application details, keep Conflict precedence set to Pool group, then select Save.

## 7.3 Entitle users and groups

1\. Open Desktop and app catalog, select the pool group row, and open Entitlement.

2\. Add the AD group (for example hcs-users-example, synced from AD into Omnissa Access, see 5.1).

3\. Confirm the entitlement: the Entitlements tab shows the group and its desktop count.

4\. Re-login to the Hub portal as an entitled user. The desktop appears in the catalog (verified result).

|  |
| --- |
| A user could not see the desktop until the AD group was synced into Access and entitled on the pool group. |

# 8. Single sign-on with the Horizon Cloud CA

## 8.1 Concept and decisions

- The **Horizon Cloud CA** issues short-lived smartcard certificates for SSO. The SSO configuration shows the certificate expiry time.
- The Horizon Cloud CA can be a root CA or an intermediate CA. Omnissa states that intermediate is the PKI best practice. A root CA certificate is valid for 5 years. For Linux VMs, an intermediate CA requires the KDC certificate, the **Intermediate** CA certificate, and the **Root** CA certificate in the trust store. A root CA requires only the KDC certificate.
- An online Microsoft Enterprise CA in the forest publishes its own certificates and CRLs. The publish step in 8.5 is still required for the Horizon Cloud CA.
- Do not configure True SSO (Microsoft CA path) and Horizon Cloud CA SSO on the same domain. The Microsoft CA path needs an enrollment server and enrollment accounts.

## 8.2 Create the SSO configuration

1\. Integrations \> Identity & access \> SSO Configurations \> Add. Choose Horizon Cloud CA (not Microsoft CA, and not Entra ID SSO).

2\. Name: no spaces (example: corp-horizon-cloud-ca).

3\. Certificate Authority: Root or Intermediate.

4\. Configuration domain name: get it from the DC with the command below. Do not type it from memory.

*(Get-ADRootDSE).configurationNamingContext*

*# Expected form: CN=Configuration,DC=corp,DC=example,DC=local*

5\. Select domains: choose corp.example.local.

6\. Add. The status shows Pending until the bundle is published and the Edge is linked.

## 8.3 Download the CA bundle

- SSO Configurations: open the row menu (three dots) \> Download CA bundle.
- The bundle contained four files: a .cer (CA certificate), two .crl files (base and delta) and a .ps1 publish script (dspublish). The script builds its file names from its own name, so do not rename any file.

## 8.4 Verify the bundle before running it (on the DC)

*cd "\<folder where the bundle was extracted\>"*

*Get-AuthenticodeSignature .\\\<bundle-script\>.ps1 | Format-List Status, StatusMessage, SignerCertificate*

*Get-PfxCertificate -FilePath .\\\<bundle-cert\>.cer | Format-List Subject, Issuer, Thumbprint, NotAfter*

*certutil -viewstore -enterprise NTAuth*

- Expected: script signature Status Valid, signed by Omnissa, LLC. Subject equals Issuer (root CA). NotAfter about 5 years out.
- Note: the signer certificate can expire while the signature stays valid when it was timestamped before expiry. PowerShell reports the result.

## 8.5 Publish the bundle (run once, with change approval)

|  |
| --- |
| **Change approval.** The publish script changes the forest configuration (Certification Authorities, AIA, CDP and NTAuthCertificates) and runs *gpupdate* on the DC. Get written approval from the domain owner before you run it. Keep the bundle on the DC only for this step. |


1\. Open PowerShell as Administrator on the DC. Change to the bundle folder.

2\. Set the process policy for this session only: *Set-ExecutionPolicy* -Scope Process -ExecutionPolicy Bypass

3\. Run the script with no parameters: .\\\<bundle-script\>.ps1

4\. At the prompt 'Do you want to publish the CA certificate to AD?', type Y and press Enter. The default is No.

5\. Stop if you see \[ERROR\] or 'Insufficient privileges'. Do not run again before checking the log.

6\. Expected result: *certutil* -dspublish steps for the CA (RootCA), the base CRL, the delta CRL and **NTAuth**CA; *gpupdate* /Target:Computer /Force; then 'Script executed successfully'.

7\. Keep the log file written next to the script (named after the script).


- After publish, run *certutil* -viewstore -enterprise NTAuth to make sure HcsAuthEngine CA is listed and valid for 5 years.
- Active Directory replicates the PKI data to the domain controllers and the domain computers. A Root store check on a desktop is not enough to prove the publish; check NTAuth and the replication status.


|  |
| --- |
| **Rollback.** Run .\\\<bundle-script\>.ps1 -Uninstall and type the CA thumbprint when asked. This removes the CA from NTAuth, AIA, the CA container and the CRL distribution points. It is also a change that needs approval. |

## 8.6 Associate SSO with the Edge and the pool group

1\. Capacity \> Horizon Edges \> select the Edge \> Edit.

2\. Go through the pages with Next to Horizon Edge Gateway. Turn on Use SSO and select the SSO configuration.

3\. Take a screenshot before pressing Save or Finish.

4\. After Save, the SSO configuration shows the Edge in the Horizon Edges column. The status moves from Pending to Valid (typically a few minutes).

5\. Do not reopen the Edit wizard while the status is Pending.

6\. Pool group: confirm Use SSO is on (7.2).

## 8.7 Verify

- SSO configuration: Valid, expiry 5 years from creation, linked to the Edge.
- Test with the Horizon Client, with the desktop launched from the Hub or the client.

Expected: no Windows credential prompt.

# 9. Client access and testing

- Use the **tenant login path**. The client redirects to the identity provider (e.g., Omnissa Access).

Test steps (general, run after the Edge, the pool and SSO are configured):

1\. Confirm that the Edge, the UAG and the pool show Ready or Healthy in Capacity \> Horizon Edges and in Desktop and app catalog.

2\. From an internal client, sign in through the tenant login path and confirm that the identity provider sign-in page appears.

3\. Launch the desktop from the Intelligent Hub or the Horizon Client. Confirm that the session opens and that the user and domain shown on the desktop are the expected ones.

4\. Check the protocol and the connection path (direct or through the UAG) against the policy set on the pool group (7.2).

5\. If external access is published, sign in from an external network through the external address of the UAG and repeat step 3.

6\. If SSO is used, confirm that no Windows credential prompt appears (8.7).

7\. Log off and confirm that a floating desktop is replaced as expected (7.1).

8\. If a step fails, collect the logs as described in chapter 11.

# 10. Day 2 operations

This chapter covers the tasks that keep the environment running after go-live: certificate maintenance, image updates and rollback, and session monitoring.

## 10.1 Certificate maintenance

- The Horizon Edge Gateway is **cloud-managed**. Horizon Cloud keeps its internal services up to date. The Edge appliance operating system and the underlying Kubernetes platform are the parts you maintain. Omnissa states that running an Edge Gateway older than one year carries a security risk, so plan an update window at least once a year.
- The **Gateway VMs** section shows the certificate type and the certificate status. A valid certificate shows Valid with its expiry date and time.
- The Gateway certificate is issued by the **enterprise CA**. Your organization must track its expiry in its own monitoring and PKI process, so renewal does not depend on the console alone.
- To renew, set Certificate type to PEM and select **Browse** to upload the renewed certificate. Use the same certificate requirements as section 3.4, including a Subject Alternative Name (SAN) that matches the UAG FQDN.
- Horizon Cloud CA: the root certificate is valid for five years (section 8.1). Omnissa required Horizon Agents 24.4.0 or later for its 2025 root CA update, so check the agent versions before any CA change.
- Manual Enterprise App registration: the client secret has an expiry date set at creation. Record the date and renew the secret before it expires.

## 10.2 Image updates and rollback

- Publish an update as a new image version (Clone an Image Version, then publish). Then move the **marker** to the new version. Pools that follow the marker refresh automatically.
- Marketplace images: the publish process installs the latest Horizon Agent. Custom images: the minimum Horizon Agent version is 24.4.
- Full-clone pools provision only new machines from the updated image. Existing machines need to be rebuilt.
- Dedicated pools rebuild only unassigned VMs. Assigned VMs receive the new image after they are unassigned.
- Rollback: move the marker back to the previously approved image version. Keep the previous version published until the new version is validated on a test pool.

## 10.3 Session and VM monitoring

- Activate **Agent Data Monitoring** on the Horizon VMs. Session and VM metrics then appear in **Omnissa Intelligence**, in the Monitoring dashboard under Virtual Apps & Desktops. No manual setup is required. This requires a Horizon Universal subscription with the Experience Management for Horizon add-on.
- In the Horizon Universal Console, open Capacity, then Horizon Edges, to review infrastructure monitoring for Edge and UAG clusters and appliances, including usage and health.
- Review session experience data for a test pool in Intelligence. Confirm which latency fields are available in your environment before you include them in operational checks.

# 11. Troubleshooting reference

## 11.1 Logs and tools on the desktop

- Log collection: DCT (Data Collection Tool): C:\\Program Files\\Omnissa\\Horizon Agents\\Horizon Agent\\DCT\\support.bat  

|  |  |
| --- | --- |
| **Command** | **Effect** |
| *support.bat -l* | List the log features and their levels (read only) |
| *support.bat -ld AgentCore* | Show the level of AgentCore (read only) |
| *support.bat -x AgentCore:TRACE* | Set AgentCore to TRACE. Side effects listed by the tool: file type association, published applications, USB redirection, DPI synchronization, client drive redirection, digital watermark |
| *support.bat -x AgentCore:DEBUG* | Restore AgentCore to DEBUG (its default) |
| *support.bat -r* | Reset all features to installation defaults |

## 11.2 SSO flow on the desktop

The table shows the sequence the agent follows when it requests an SSO certificate. Use it to locate the step where a check fails.

|  |  |
| --- | --- |
| **Step** | **What happens** |
| 1. Cloud sends a certificate request | The cloud asks the agent for a short-lived certificate for the SSO configuration. |
| 2. Agent creates a request | The agent generates a key pair and a certificate request. |
| 3. Cloud sends the SSO details | The cloud sends the details the agent needs to request the certificate from the Edge. |
| 4. Agent calls the Edge | The agent requests the certificate from the Edge. |
| 5. Edge returns the certificate | The Edge returns the issued certificate in the response. |
| 6. Logon with the certificate | The agent passes the certificate to the logon provider, and the logon completes without the password prompt. |

## 11.3 Checks when the password prompt appears

1\. In Integrations \> Identity & access \> SSO Configurations, confirm that the SSO configuration shows Valid and is linked to the Edge.

2\. In Capacity \> Horizon Edges, confirm Use SSO is on for the Edge Gateway. In Desktop and app catalog, confirm Use SSO is on for the pool group.

3\. On the domain controller, confirm that the Horizon Cloud CA is in the NTAuth store: *certutil* -viewstore -enterprise NTAuth

4\. From the desktop, confirm that TCP 32443 to the Edge management IP is open: *Test-NetConnection* \<edge-management-IP\> -Port 32443

5\. From the desktop, confirm the proxy setting: *netsh winhttp show proxy*

6\. Confirm that the desktop and the domain controller have the same time: *w32tm* /query /status

7\. Confirm that the Edge FQDN, if used, resolves from the desktop: *Resolve-DnsName* \<edge-FQDN\>

8\. On the domain controller, confirm AD replication before you change anything: *repadmin* /replsummary


## 11.4 Collecting logs for a support case

1\. Start a session on the desktop and run *support.bat* -x AgentCore:TRACE.

2\. Reproduce the logon attempt once, then note the time.

3\. Run *support.bat* -x AgentCore:DEBUG (or *support.bat* -r) to restore the defaults.

4\. Collect the zip from the **vdm-sdct** folder and copy it out of the desktop before logoff.

5\. Record the Edge version, the client version, the timestamps, and the publish log from 8.5.

6\. Sanitize every file before you send it (see the support package note below).

|  |
| --- |
| **Support package.** It is recommended to remove IP addresses, host names, domain names, usernames, tenant URLs and subscription IDs from every file before you send it. Use a consistent mapping so that the support team can match entries. Do not send passwords, keys or key files. Screenshots must be reviewed manually. |

## 11.5 Issues encountered during the build and how they were resolved

- DSv5 quota exceeded during pool provisioning: see 2.2.
- Image generation and VM model mismatch: see 2.2.
- UAG certificate rejected: see 3.4.
- Optimize Image broke Windows Update: see 6.4.
- Edge disconnected because of DNS timeouts from the Edge subnet: network team should allow the management subnet to reach the DNS server.
- A client VDI subnet stayed blocked even after its prefix was added to the Local Network Gateway. The on-premises routing and firewall should be corrected (see 4.4).


# 12. Lessons learned

1\. Build the Edge and UAG completely (**Ready and Healthy**) before DNS and connectivity tests. Test results are misleading otherwise.

2\. Check the quota for DSv4 and DSv5 families and set the VM model explicitly. The pool wizard can default to DSv5.

3\. Add the AD group to Omnissa Access and sync its users before you entitle it in Horizon Cloud. No Virtual Apps Collection is needed for this design.

4\. Do not test through the UAG FQDN directly with the client. Use the tenant login path.

5\. SSO needs three settings, in this order: publish the SSO configuration (Horizon Cloud CA) to AD, turn on Use SSO on the Edge, and turn on Use SSO on the pool group.

6\. Optimize Image can disable Windows Update. Check the update policy and the UsoSvc service before publish.

7\. Floating desktops lose all changes at logoff. Test and collect logs inside the session or use a dedicated pool for debugging.

8\. A Local Network Gateway needs every on-premises subnet that must reach the Horizon network, not only the DC subnet.
