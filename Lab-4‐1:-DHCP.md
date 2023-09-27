
***
Lab 4-1: DHCP
The purpose of this assignment was to configure the DHCP server and then use the DHCP service on WKS01. 

***
### Helpful Information / Steps:
## Initial Config:
* Install `Putty` onto AD01 in order to ssh into DHCP01.
  - Must disable "Internet Explorer Enhanced Security Configuration"
* SSH into DHCP via `Putty` on AD01
## Config DHCP:
* Using VIM text editor, enter command `vi /etc/dhcp/dhcpd.conf`
  - This will grant us access to the config file for dhcpd.
* We must add some lines of code here, enabling our DHCP server and setting basic parameters
* `i` will allow us to insert our cursor
```
subnet 10.0.5.0 netmask 255.255.255.0 {
        option routers 10.0.5.2;
        option subnet-mask 255.255.255.0;
        option domain-name "peyton.local";
        option domain-name-servers 10.0.5.5;
        range 10.0.5.100 10.0.5.150;
}
```
* In order to confirm these changes we must, first press `esc` followed by :q to exit
## Starting DHCP Services:
* to start "dhcpd" we need to use the following command,
```
systemctl start dhcpd
```
* to check our dhcpd server status use the following command,
```
systemctl status dhcpd
```
* if active: = active (running) our DHCP is up and running.
* Now we must enable the service to start upon boot or it wont work after a restart
```
systemctl enable dhcpd
```
## Configuring Firewall to allow DHCP requests
* For this we need to use a couple of commands,
```
firewall-cmd --list-all
```
* Lists firewall config info
```
firewall-cmd --add-service=dhcp --permanent
```
* Add's DHCP to allowed firewall services
```
firewall-cmd --reload
```
* Reloads firewall config to confirm changes
* Repeat list of firewall settings to check if it worked
* Exit when finished (twice for putty)
## Config Windows DHCP Client
* enter IPV4 Adapter settings
* Config to obtain automatically
* `ipconfig /all` to check if DHCP was configured correctly
## Changing DHCP Lease time
* in order to change the default DHCPD lease time we must head back to the `/etc/dhcp/dhcpd.conf` using vim editor
* Once in add two lines about the subnet line as follows
```
default-lease-time 3600;
max-lease-time 14400;
```
* upon confirming these changes the default lease time will now be 1 hour with a max of 4 hours.
* Must release ip again and renew as well
## Completion / Progress:
Overall this lab went extremely well, I had partners Devin and Skylar and we all assisted each other as necessary. Very smooth lab with minimal complications. Looking forwards to the next one!
