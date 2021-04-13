## Network Setup Diagram
![image](https://user-images.githubusercontent.com/56058382/114318133-9b5bd680-9ad9-11eb-81f4-64aa7020fa71.png)

## How to Setup Different Parts of the Environment:
* On every machine but the firewall, make sure the network adapter 1 is set to the group's LAN

## Setting up Firewall (fw1-group1)
* Before turning on the firewall machine, make sure that network adapter 1 is cabled to the class's WAN and cable the network adapter 2 with the group's LAN
* When the firewall is turned on, you want to reassign your network interfaces for WAN and LAN and make sure not to use DHCP, don't configure IPv6 and don't use HTTP 
*  Use the pfSense console on a Windows machine for the rest of the firewall configuration to change the hostname, domain, and the primary DNS to the respecting: fw1-group1, group1.local, 8.8.8.8
*  On the pfSense console system wizard you also want to uncheck "Block Private Networks from Entering via WAN", and change the root password to what you want your password to be

