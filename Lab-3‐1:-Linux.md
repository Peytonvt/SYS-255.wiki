***
Assignment Lab 3-1: Linux

This lab went over setting up our dhcp01-peyton virtual Linux machine. this involved multiple configuration steps as well as running commands to make sure everything worked smoothly. 
 
***
## Configuration/Steps:

### Configuring Networking/User:
* Login using defaults
* Check IP using `ifconfig`
* Navigate to 'IPv4 Configuration'
  -Set to "Manual"
* Enter IP Addr, Gateway, DNS, and Hostname
* Add username + password using, `root`, `useradd`, `passwd`, and `usermod`
### Networking Test:
* Under user not /Root/, ping google.com, ad01, and fw01
* Successful = next step's
### DNS Config:
* Enter DNS Manager from AD01
* Find Forward lookup zones
* Config DHCP01 by adding A and PTR records.
  -(New Host) assign domain to ip
* Once done head to "Reverse Lookup Zones"
  -Make sure DHCP is in reverse lookup zones
* If working WKS01 should ping dhcp01-peyton without domain specification. 
### Remote Access:
* To connect to dhcp01 from wks01 using powershell perform the following,
  -"ssh peyton@dhcp01-peyton"
  - If successful you should be greated with a terminal from [peyton@dhcp01-peyton ~}$ 
### Bash History:
* To access bash_history:
  -First connect using ssh
  -"`ls ~`" then "`ls -la ~`"


