
***
Lab 01: Virtual Firewall and Windows Config
This lab went over how to setup a firewall within a basic network using pfsense, and how to configure a windows 10 system. 

## Helpful Steps:
 * Be careful with what networks you assign to your adapters, it is possible to mess this up and cross cable. 

### Firewall Setup:
## Assigning MAC's and Rnemaing Interfaces:
 * Select option one in the firewall, which allows you to assign network interfaces via lan or wan. 
 * Confirm you have the correct MAC addresses for the adapters they have been assigned too. 
## Setup of IP Addresses + WAN Interface:
  * For static addresses type address and subnet `<ip/24>`
  * Assign upstream gateway as well
  * Upstream gateway routes between LAN and WAN
## Setup LAN IP addresses:
  * Similar just change the IP
## Setup of IPV4 in Windows
  * Make sure IP is compatible with LAN subnet
  * Assign your subnet
  * Assign default gateway to firewall LAN IP
  * Make your DNS, firewall LAN IP
### Helpful Commands:
```
hostname
```
Prints hostname of the system user is on. 
```
whoami
```
Prints username of the current user
```
ipconfig /all
```
Displays network configuration addresses
```
tracert -h 
```
Traces the route and hops it takes to reach a destination.
## Progress:
Overall this lab went very well and I did not have much difficulty understanding or completing anything.
