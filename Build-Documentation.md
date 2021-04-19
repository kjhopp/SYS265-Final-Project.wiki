# How to Setup Different Parts of the Environment:
On every machine but the firewall, make sure the network adapter 1 is set to the group's LAN

## Setting up Firewall (fw1-group1)
* Before turning on the firewall machine, make sure that network adapter 1 is cabled to the class's WAN and cable the network adapter 2 with the group's LAN
* When the firewall is turned on, you want to reassign your network interfaces for WAN and LAN and make sure not to use DHCP, don't configure IPv6 and don't use HTTP 
*  Use the pfSense console on a Windows machine for the rest of the firewall configuration to change the hostname, domain, and the primary DNS to the respecting: fw1-group1, group1.local, 8.8.8.8
*  On the pfSense console system wizard you also want to uncheck "Block Private Networks from Entering via WAN", and change the root password to what you want your password to be

## Configuring the Management Server (mgmt-group1)
* Configure static IP and hostname
* Add remote server, active directory, and DNS tools through the Add Features and Roles in Server Manager

## Configuring the Domain Controllers (dc1-group1 and dc2-group1)
* On both machines, change the admin password and use `sconfig` to set correct IP addresses and hostnames
* On dc2-group1, set the DNS server to dc1-group1's IP address
* On dc1-group1, install ADDS Role with the following command: `Install-ADDSForest -DomainName group1.local`
* Restart dc1-group1 and dc2-group1, then add dc1-group1 and dc2-group1 as a managed server on mgmt-group1

## Setting up Redundant Domain Controller
* On Server Manager on mgmt-group1, install the Active Directory and Domain Services role on dc2-group1 and promote the server to a domain controller, and make sure to add the `group1.local` domain and use administrator login credentials, enter DSRM password, check the DNS and GC capabilities, and then restart dc2-group1
* Set the primary DNS on dc1-group1 and dc2-group1 to 127.0.0.1 and the secondary DNS on dc1-group1 to be dc2-group1's IP and vice versa on dc2-group1

## Configuring the Workstations (w1-group1 and w2-group1)
* On both machines, under settings, go to ethernet configure a static IP, set the correct DNS
* Change hostnames of the device and join domain in the about of the settings
 
## Configuring util-group1
* 

## Ansible Configuration
* 

## Redundant Linux DHCP
* 

