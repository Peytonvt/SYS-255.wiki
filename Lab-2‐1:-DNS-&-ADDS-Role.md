***
Assignment Lab 2-1: ADDS and DNS

This lab goes over setting up AD01, WK01, and FK01 machines. As well as configuring DNS Server. 
# Helpful Steps:

***
## Configuration:
* Open Server Manager
* Set Ip, Netmask, Gateway, and DNS on AD01 then reboot
* Install ADDS Role
* Promote to primary domain controller
* Add DNS Record
* Setup zones for reverse and forward
* Create users
* Group users (adm)
* Join WKS01 to domain

## Useful Commands:
```
hostname
```
Displays name of computer being used
```
ping
```
pings the specified host until stopped
```
whoami
```
displays the effective username of the current user
```
nslookup
```
used to query Domain Name System to obtain the mapping between DN and IP.

***

## Progress:
Overall this lab went decently smoothly, I encountered an error with the user groups. I had forgetten to add a zone for the firewall, which resulted in me not being able to nslookup. After the issue was fixed everything worked fine and the rest of the lab went smoothly. 



