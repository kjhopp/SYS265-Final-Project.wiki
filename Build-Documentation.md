Click to jump down to a certain section:

* [Setting up Firewall](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#firewall)

* [Configuring the Management Server](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#managment)

* [Configuring the Domain Controllers](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#domain-controller)

* [Setting up Redundant Domain Controller](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#dc-failover)

* [Configuring the Workstations](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#workstations)

* [Configuring Util](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#util)

* [Ansible Configuration](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#ansible)

* [Redundant Linux DHCP](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#dhcp)

* [Configuring the DFS Share](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#dfs)

* [Configuring Profile Redirect GPO](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#profile-gpo)

* [Installing Docker on an Ubuntu](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#docker)

* [Setting Up Ghost with Docker](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#ghost)

* [Ansible Services](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#ansible-service)

* [Ansible Users](https://github.com/kjhopp/SYS265-Final-Project/wiki/Build-Documentation#ansible-user)

## How to Setup Different Parts of the Environment:
* On every machine but the firewall, make sure the network adapter 1 is set to the group's LAN

## <a name="firewall"></a> Setting up Firewall (fw1-group1)
* Before turning on the firewall machine, make sure that network adapter 1 is cabled to the class's WAN and cable the network adapter 2 with the group's LAN
* When the firewall is turned on, you want to reassign your network interfaces for WAN and LAN and make sure not to use DHCP, don't configure IPv6 and don't use HTTP 
*  Use the pfSense console on a Windows machine for the rest of the firewall configuration to change the hostname, domain, and the primary DNS to the respecting: fw1-group1, group1.local, 8.8.8.8
*  On the pfSense console system wizard you also want to uncheck "Block Private Networks from Entering via WAN", and change the root password to what you want your password to be

## <a name="managment"></a> Configuring the Management Server (mgmt-group1)
* Configure static IP and hostname
* Add remote server, active directory, and DNS tools through the Add Features and Roles in Server Manager

## <a name="domain-controller"></a> Configuring the Domain Controllers (dc1-group1 and dc2-group1)
* On both machines, change the admin password and use `sconfig` to set correct IP addresses and hostnames
* On dc2-group1, set the DNS server to dc1-group1's IP address
* On dc1-group1, install ADDS Role with the following command: `Install-ADDSForest -DomainName group1.local`
* Restart dc1-group1 and dc2-group1, then add dc1-group1 and dc2-group1 as a managed server on mgmt-group1

## <a name="dc-failover"></a> Setting up Redundant Domain Controller
* On Server Manager on mgmt-group1, install the Active Directory and Domain Services role on dc2-group1 and promote the server to a domain controller, and make sure to add the `group1.local` domain and use administrator login credentials, enter DSRM password, check the DNS and GC capabilities, and then restart dc2-group1
* Set the primary DNS on dc1-group1 and dc2-group1 to 127.0.0.1 and the secondary DNS on dc1-group1 to be dc2-group1's IP and vice versa on dc2-group1

## <a name="workstations"></a> Configuring the Workstations (w1-group1 and w2-group1)
* On both machines, under settings, go to ethernet configure a static IP, set the correct DNS
* Change hostnames of the device and join domain in the about of the settings

## <a name="util"></a> Configuring util-group1
* Use nmtui to set hostname
* Configure the correct address, gateway, and DNS server using nmtui

## <a name="ansible"></a> Ansible Configuration
* The user `ansible` was created on all Linux systems in the environment. This means the user was present on docker-group1, dhcp1-group1, dhcp2-group1, mgmt2-group1, and util-group1. The ansible controller was mgmt2-group1. On that server `sudo apt install ansible sshpass python3-paramiko` was ran to install ansible. Then we created an SSH key pair with `ssh-keygen`. 
* From there we copied the ansible user's public key on to all the other Linux systems using `ssh-copy-id`. Then we confirmed that SSH worked with key based authentication on all the systems. Each Linux machine also had a file named `ansible` created in the `/etc/sudoers.d/` directory. The file contained the following line `ansible ALL=(ALL) NOPASSWD: ALL`. This allowed the ansible user to run sudo commands without providing a password. An inventory file was created with all of the ansible nodes listed under the Linux section. Contents of the inventory file can be seen below: 
![unknown2](https://user-images.githubusercontent.com/36739730/115459076-9e9b4480-a1f4-11eb-90b8-f84aabe29f0c.png)
* Finally to test that ansible was working we ran the ping module against all of our Linux servers as shown in the image below:

![unknown](https://user-images.githubusercontent.com/36739730/115459078-9e9b4480-a1f4-11eb-9967-84e8eb5c1722.png)


## <a name="dhcp"></a> Redundant Linux DHCP
> Account setup: on both DHCP servers, each group member had 1 sudoer account.
* Install the DHCP Daemon onto dhcp1-group1 and dhcp2-group1, as normal: 
```sh
sudo yum -y install dhcp
sudo systemctl enable dhcpd # Don't bother starting until after it's configured
# Firewall settings
sudo firewall-cmd --add-service=dhcp --permanent
sudo firewall-cmd --add-port=647/tcp --permanent # this allows the two DHCP servers to coordinate with one another
sudo firewall-cmd --reload
```
* Edit /etc/dhcp/dhcpd.conf, adding the following
```conf
failover peer "group1-dhcp" {
    # this section differs on dhcp1-group1 and dhcp2-group1, so for now leave it blank
}
authoritative;
default-lease-time 3600; # One hour default lease
max-lease-time 7200; # Two hour maximum lease
subnet 172.16.1.0 netmask 255.255.255.0 {
    option routers 172.16.1.2;
    option subnet-mask 255.255.255.0;
    option domain-name "group1.local";
    option domain-name-servers 172.16.1.12, 172.16.1.13;
    pool {
        failover peer "group1-dhcp";
        range 172.16.1.100 172.16.1.150;
    }
}
```
* on dhcp1-group1, add the following into the section that was left blank:
```conf
    primary;
    address 172.16.1.10;
    port 647;
    peer address 172.16.1.11;
    peer port 647;
    max-response-delay 60;
    max-unacked-updates 10;
    load balance max seconds 3;
    # mclt and split should only be set on the primary server
    mclt 3600;
    split 128; # split work evenly between the two DHCP servers
```
* on  dhcp2-group1, instead add the following:
```conf
    secondary;
    address 172.16.1.11;
    port 647;
    peer address 172.16.1.10;
    peer port 647;
    max-response-delay 60;
    max-unacked-updates 10;
    load balance max seconds 3;
```
* now that it's configured, start dhcpd on both servers: `sudo systemctl start dhcpd`

> The above was based on [this guide](https://www.lisenet.com/2018/configure-dhcp-failover-with-dynamic-dns-on-centos-7/).
<details>
<summary> OPTIONAL: create a seperate log file for DHCPD: </summary>
<ul>
<li>create the log file itself: `sudo touch /var/log/dhcpd.log`</li>
<li>configure the rsyslog daemon to redirect logs from the generic syslog to /var/log/dhcpd.log:
<ul><li>Add the following to /etc/rsyslog.conf, in the <code>#### RULES ####</code> section:</li>
</ul><br>
<pre>
# Save the dhcpd logs to /var/log/dhcpd.log
if $programname == 'dhcpd' then /var/log/dhcpd.log
& stop
</pre><br>
<ul><li>add the line `/var/log/dhcpd.log` to /etc/logrotate.d/syslog (right before the block enclosed in curly brackets. It should look something like this:</li></ul><br>
<pre>
/var/log/cron
/var/log/maillog
/var/log/messages
/var/log/secure
/var/log/spooler
/var/log/dhcpd.log
{
    missingok
    sharedscripts
    postrotate
    /bin/kill -HUP `cat /var/run/syslogd.pid 2> /dev/null` 2> /dev/null || true
    endscript
}
</pre><br>
<ul><li>restart rsyslog: <code>sudo systemctl restart rsyslog</code></li></ul>
<p>This part was adapted from <a href="https://askubuntu.com/a/1037029">this Ask Ubuntu answer</a>.</p>
</details>

* On both machines, under settings, go to ethernet configure a static IP, set the correct DNS
* Change hostnames of the device and join domain in the about of the settings

## <a name="dfs"></a> Configuring the DFS Share
- First, you will need to install the file server role on all the servers you want in the DFS share. For this network, we installed the file server role on dfs1-group1 and dfs2-grroup1.
- Once you have the file server role installed on your servers you will want to create a network share on both of the systems. The name of the shares and settings are based on your needs. In this network the files shares are \\dfs1-group1\user-profiles\ and \\dfs2-group1\user-profiles\.
- Next, you will want to install the DFS Namespace role on the server that will host the namespace. For this network we used mgmt01-group1. Then on the namespace server and the DFS replication servers (dfs1-group1 and dfs2-group1) install the DFS Replication role. You will also want to install the DFS management tools on your management machine, in this case, mgmt01-group1.
- Open the DFS management console and create a new namespace. When asked select the namespace server from earlier. Enter the name for the new namespace, for this environment, it was called group-policy. Set the namespace to be domain-based and then create it.
- Now create a new folder in the namespace. To do this right-click the namespace and then select new folder. Enter a name for the share, in this case, we put user-profiles. Then add the network shares we created earlier under the folder targets.
- When asked to create a replication group select yes and follow the prompts on the screen. For this environment, we set dfs1-group1 to be the primary member and used a full mesh topology.

## <a name="profile-gpo"></a> Configuring Profile Redirect GPO
- To redirect all user profiles on the new DFS share you will need to create a GPO. Once you have your GPO created you will want to expand User Configuration, Policies, Windows Settings, Folder Redirection.
- From here right the folder you want redirected and select properties. There you will change the setting to Basic - Redirect Everyone's folder to the same location. For the target folder location, select Create a folder for each user under the root path. Enter your DFS share as the root path.

![GPO](https://user-images.githubusercontent.com/36739730/116150291-2e3b6a00-a6b1-11eb-92ac-8351c12360d9.png)


## <a name="docker"></a> Installing Docker on an Ubuntu
* If you have any old versions of docker uninstall with the following command: `sudo apt-get remove docker docker-engine docker.io containerd runc`
* To install docker, we set up a repository
* First step is to add Docker's official GPG key:
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg` 
* Then use this command to setup a stable repository: 
`echo \'
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`
`
* Next step is to install the Docker Engine
* Before you do, make sure to update the apt package index: `sudo apt-get update`
* Install the latest version fo Docker Engine and containrd: `sudo apt-get install docker-ce docker-ce-cli containerd.io`

## <a name="ghost"></a> Setting Up Ghost with Docker
* To pull ghost: `docker pull ghost`
* Start the ghost instance to listen on the default port of 2368: `docker run -d --name some-ghost ghost`
* Now in order to access the instance from the host without using the container's IP, you can use port mapping: 
local: `docker run -d --name some-ghost -e url=http://localhost:3001 -p 3001:2368 ghost`
everyone else: `docker run -d --name another-ghost -e url=http://localhost:3001 -p 3001:2368 ghost`
![image](https://user-images.githubusercontent.com/56058382/116154979-75c4f480-a6b7-11eb-8bb1-885e7ebd6b68.png)
* Here is the Ghost Dashboard and Posts:
![image](https://user-images.githubusercontent.com/56058382/116165253-78304a00-a6c9-11eb-85e3-66341224c219.png)
![image](https://user-images.githubusercontent.com/56058382/116165291-8c744700-a6c9-11eb-9f1d-6947b0dc3c53.png)


## <a name="ansible-service"></a> Ansible Services
* How to install packages with ansible
* To install an apt-package using ansible:
* Create the following yml file:
![image](https://user-images.githubusercontent.com/56058382/116793404-9664c400-aa94-11eb-92b6-411196dff866.png)
* To deploy run the following ansible-playbook: `ansible-playbook -i inventory /services/apt_package.yml`
* To install a yum-package using ansible:
* Create the following yml file:
![image](https://user-images.githubusercontent.com/56058382/116793461-da57c900-aa94-11eb-849f-fa1f313b0a38.png)
* To deploy run the following ansible-playbook: `ansible-playbook -i inventory /services/yum_deploy.yml`

## <a name="ansible-user"></a> Ansible Users (Linux)
* Create and edit a new .yml file named `LinUsers.yaml` within the /services directory
* Within LinUsers add:
![image](https://user-images.githubusercontent.com/59927935/116731607-e91c7e00-a9b7-11eb-9e73-5c3fe2aea477.png)
* Run `ansible-playbook -i inventory /services/LinUsers.yml` to have ansible create the user on the specified linux machine(s)

## <a name="ansible-user"></a> Ansible Users (Domain)
* Create and edit a new .yml file named `DomainUsers.yaml` within the /services directory
* Within the DomainUsers add:
![image](https://user-images.githubusercontent.com/59927935/116731883-4c0e1500-a9b8-11eb-9ef2-097c02653d5b.png)
* Run `ansible-playbook -i inventory /services/DomainUsers.yml` to have ansible create the Domain user on the specified Windows machine(s) 

## Creating AD Security Group called linux-admins:
* Within Server Manager select Users and Computers 
* Right click on group1.locl, select New>Orginizational Unit
* Name then OU `linux-admins`, make sure the Global Security options are selected
* Add domain users to the linux-admins OU

## Granting linux-admins Sudo Privileges:
* Within the domain joined linux system(s) log in with a user who has sudo privileges
* Edit the sudoers file `vi /etc/sudoers` 
* Add `%group1.local\\linux-admins ALL=(ALL) ALL` to a new line


## Creating a Domain GPO applying a corporate wallpaper to W1, W2, MGMT:
* Within Server Manager select Group Policy Management
* Right click on Group Policy Object and click New and name the GPO `Corp Wallpaer` 
* Edit the Corp Wallpaper GPO 
* Under User Configuration > Administrative Templates > Desktop > Click Desktop. Select `Desktop Wallpaper`
* Enable the setting, and enter `\\MGMT1\wallpapers\corpwallpaper.png` as the location of the wall paper
* Set style to Fill
* Press Apply and Ok  

* Within Group Policy Manager
* Link the GPO to Workstations OU + MGMT OU