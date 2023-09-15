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
* To view bash_history file:
  -First connect using ssh
  -"`ls ~`" then "`ls -la ~`"
* To access bash_history file:
  -"`ls .bash_history`"
  -"`cat .bash_history`"
* This will display this bash history
### Linux Commands:
```
pwd
```
(Present Working Directory) - Writes the output of the full path name of your current directory
```
cd home
```
(Current Directory - Home) - Sets the current directory to that of the /home/ directory
```
ls -l
``` 
 Lists long files and directories
```
cd ~
```
(Current Directory - Home (Shortcut)) - A Shortcut for the /home/ directory
```
mkdir <>
```
(Make Directory) - Makes a directory given the parameter]
```
sudo
``` 
(Elevates privileges) - need to be an administrator first, single command sudo
```
sudo -i
```
(Elevates privileges) - need to be an administrator first, multiple command sudo until exited from.
```
Groups
```
Shows the groups your user has been assigned to.
### Success / Progress:
Overall the lab went pretty smoothly, some linux commands and information I had known already from previous labs last year. Other things like configuring the linux networking, I had not done before. Overall the lab proved to be not to difficult or challenging. I learned some useful new concepts and commands, that I look forwards to implementing in the next labs. 

