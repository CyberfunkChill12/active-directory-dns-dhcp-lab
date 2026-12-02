# Active Directory Domain Services, DNS & DHCP Lab

Building a Windows Server domain controller from scratch in a VirtualBox lab: installing Active Directory Domain Services (AD DS), promoting the server to a domain controller for the `HumzaLab.com` domain, configuring DNS with a reverse lookup zone, and deploying an AD-authorized DHCP server with an IPv4 scope.

![Server Manager showing AD DS, DHCP, DNS and File and Storage Services all healthy](screenshots/06-server-manager-roles.png)

## Lab environment

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Server OS | Windows Server 2022 |
| Domain | `HumzaLab.com` |
| Server roles | AD DS, DNS Server, DHCP Server, File and Storage Services |

## Skills demonstrated

- Installing and configuring Windows Server roles through Server Manager
- Promoting a server to a domain controller and signing in with a domain account
- DNS administration: creating a reverse lookup zone and editing SOA and name server records
- DHCP deployment: authorizing the server in AD DS and creating an IPv4 scope
- Static IP addressing for core network services

## Build steps

### Before you begin: assign a static IP address

A domain controller needs an address that never changes, so domain clients can always reach it for sign-in, DNS and DHCP. In the network adapter's IPv4 properties, set a static IP address, subnet mask, default gateway and DNS server.

![IPv4 properties with a static IP address configured](screenshots/02-static-ip-configuration.png)

### Step 1: Install the AD DS role

1. Open **Server Manager** (running as Administrator) and click **Add Roles and Features**.
2. Click **Next**, then select the installation type.
3. Select the destination server.
4. Under **Server Roles**, check **Active Directory Domain Services**, then click **Add Features**.
5. Keep clicking **Next** until you reach **Confirm installation selections**, then click **Install**.
6. When it finishes, the wizard shows *"Configuration required. Installation succeeded"* on the server. Close the window.

![Confirming the AD DS installation selections](screenshots/01-ad-ds-install-confirmation.png)

### Step 2: Promote the server to a domain controller

1. In Server Manager, click the notification **flag** and choose **Promote this server to a domain controller**.
2. In the **Active Directory Domain Services Configuration Wizard**, select the deployment configuration and enter the domain name.
3. Configure the **Domain Controller Options**, including the Directory Services Restore Mode (DSRM) password.
4. Verify the NetBIOS name assigned to the domain.
5. Specify the locations of the AD DS database, log files and SYSVOL.
6. Review your selections.
7. Once all prerequisite checks pass, click **Install**. This can take several minutes, and the server restarts automatically.

### Step 3: Sign in to the domain

After the restart, sign in as the domain administrator using `DOMAIN\Administrator` and the password of the local Administrator account.

### Step 4: Configure DNS

1. Open **DNS Manager**.
2. Right-click **Reverse Lookup Zones** and select **New Zone**.
3. Choose how the zone data is replicated.
4. Choose an IPv4 or IPv6 reverse lookup zone.
5. Enter the Network ID or the zone name.
6. Select which dynamic updates to allow, then click **Finish**.
7. Open the new zone under **Reverse Lookup Zones**, open the **SOA** record, go to **Name Servers**, click **Edit**, then click **Resolve**.

![Creating a new zone in DNS Manager](screenshots/03-dns-new-zone-wizard.png)

### Step 5: Install and configure DHCP

**Install the role**

1. In Server Manager, select **Add Roles and Features**.
2. Click **Next** until you reach **Server Roles**, check **DHCP Server**, and click **Add Features**.
3. Click **Next**, then **Install**.

![Selecting the DHCP Server role, with AD DS and DNS Server already installed](screenshots/04-dhcp-role-selection.png)

**Authorize the server in AD DS**

4. Click the notification flag and select **Complete DHCP Configuration**.
5. Click **Next**, specify the credentials used to authorize the DHCP server in AD DS, click **Commit**, then **Close**.

**Create an IPv4 scope**

6. In Server Manager, go to **Tools** > **DHCP**.
7. Expand the server, right-click **IPv4** and select **New Scope**.
8. In the **New Scope Wizard**, enter a name and description for the scope.
9. Enter the range of addresses the scope distributes, then set the prefix length and subnet mask.
10. Configure the parent domain, plus the WINS server name and IP address if needed, then click **Finish**.

![Creating an IPv4 scope with the New Scope Wizard](screenshots/05-dhcp-new-scope-wizard.png)

## Result

Server Manager shows all four roles (AD DS, DHCP, DNS, and File and Storage Services) online and healthy on the domain controller, as in the screenshot at the top of this page.

## Possible extensions

- Join a Windows 11 client to the domain and confirm it receives a DHCP lease and resolves names through the domain controller's DNS.
- Create organizational units, users and groups, and apply Group Policy.
- Forward domain controller logs to Wazuh (see my [SIEM Detection Lab](https://github.com/CyberfunkChill12/siem-detection-lab)) and write detections for password spraying, Kerberoasting and privileged group changes.
