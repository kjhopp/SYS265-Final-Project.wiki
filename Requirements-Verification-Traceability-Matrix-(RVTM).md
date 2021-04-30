|  Requirement  |  Description  | Test |
| --- | --- | --- |
| 1  |  Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1. |   [demo](https://drive.google.com/file/d/1ZDfBPiJfwFVbYl1arjXXgYO1bbus7eP6/view?usp=sharing)   |
| 2  | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.  |   [demo](https://drive.google.com/file/d/1d_WVXnTrXHKyU5ej_jY0LFkNrceO2KVG/view?usp=sharing)<br>[demo 2](https://drive.google.com/file/d/1euJClVadOvJGZmN-U4IjDy66YliS1RWg/view?usp=sharing)   |
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. |   [demo](https://drive.google.com/file/d/1d_WVXnTrXHKyU5ej_jY0LFkNrceO2KVG/view?usp=sharing)   |
| 4  | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util using an Ansible playbook. |   [demo](https://drive.google.com/file/d/1d_WVXnTrXHKyU5ej_jY0LFkNrceO2KVG/view?usp=sharing)   |
| 5  | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems  |   [demo](https://drive.google.com/file/d/1ZDfBPiJfwFVbYl1arjXXgYO1bbus7eP6/view?usp=sharing)   |
| 6  | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).  |   [demo](https://drive.google.com/file/d/1uoKPvn-j0PU80wfR0nD2NY1b-9fsusGv/view?usp=sharing)   |
| 7  | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)  |      |
| 8  | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.  |   [demo](https://drive.google.com/file/d/1aB2AtB2w19-6oSfLn880fHYBt-O179ob/view?usp=sharing)   |
| 9  | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.  |   [demo](https://drive.google.com/file/d/1PK4MkPJCs3tsaomvr7LtQ39lo5QFYb-X/view?usp=sharing)   |
| 10  | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.  |   [demo](https://drive.google.com/file/d/1FPB8QKxjN9ew4RzGsF3bbBIGsREg9kvi/view?usp=sharing)   |
| 11  | Use Ansible to install an apt-package.  |      |
| 12  | Use Ansible to install a yum package.  |      |
| 13  | Use Ansible to add a new Linux local user can be an SSH user or one with a password.  |      |
| 14  | Use Ansible to add a new Windows domain user.  |      |