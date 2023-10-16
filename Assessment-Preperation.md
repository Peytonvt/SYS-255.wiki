
***
This journal is a preparation for our SYS-255 upcoming assessment, which will cover the following topics, Firewalls, DHCP, DNS, AD-DS, Group Policy, and more. 
* It's gonna go so well guys!

![peyton_map](https://github.com/Peytonvt/SYS-255/assets/122904217/6820d040-5e76-43bb-8193-d6bee41aa36b)

   I worked with Devin on the Diagram.


# Strategy:
* My approach for this assessment will be to configure everything statically and then approach the services last. Hopefully, this will prove for easier troubleshooting, if something were to go wrong. 

# Troubleshooting Possibilities:
* Allow RFC 1918 on PfSense
* DHCP and ADDs can be built in parallell
* Netmask is always `</24 , 255.255.255.0>`
* 10.0.5.X/24 nmtui
* systemctl restart <service>
* firewall-cmd permanent and reload command
* cable Vsphere adapters
* DNS records must be refreshed

## Firewall Configuration:

My firewall config is here > [Firewall Configuration](https://github.com/Peytonvt/SYS-255/wiki/Lab-1%E2%80%901:-Environment-Setup)

The lab for the firewall is found here > [Firewall Lab](https://docs.google.com/document/d/1-XcJ2gEjgBkTEluPB4NYKCjHchag2m1UZANIAqLSLMU/edit#heading=h.23gysb7e448l)

### Guide:
  * WAN & LAN interfaces need to match there hardware addresses
  * Firewall needs two interfaces
  * Assign DNS
  * Assign Default Gateway
  * Assing IP and Subnets to interfaces

## Config Windows 10 Machine:

Set everything statically (manually). Make sure workstation is set to LAN not WAN

### Windows 10 Configuration:
  * Set Hostname
  * Set IP & Subnet
  * Set Default Gateway
  * Set DNS

## Config Windows Server:

Again, set everything statically, like machine above. Set interfaces to LAN

### Windows Server Config:
  * Set Hostname
  * Set IP & Subnet
  * Set Default Gateway
  * Set DNS

## Config Linux Machine:

This is the last system before services. Interface to LAN.

### Linux Config:

Link to detailed Centos guide her > [Linux](https://github.com/Peytonvt/SYS-255/wiki/Lab-3%E2%80%901:-Linux)

  * Make a new user - Do not user root for everything.

## Config Services:
The order I will do these services in is as follows.
  * DNS + ADDS
  * DHCP
  * Group Policy

**DNS + ADDS:**
Lab is found here > [DNS+ADDS Lab](https://docs.google.com/document/d/1p_SAaRlDF_noFukhFArUedUR1bblM1nifSaRPDSG1tY/edit#heading=h.2ijma45asmp2)

Tech Journal is found here > [Journal](https://github.com/Peytonvt/SYS-255/wiki/Lab-2%E2%80%901:-DNS-&-ADDS-Role)

**DHCP:**
Lab can be found here > [Lab DHCP](https://docs.google.com/document/d/1xNNudD7ch0pSXqaX4MQz4uvHGico4nzwpXnDekzWbws/edit#heading=h.qg0tbd3bytvz)

For other information check Tech Journal here > 

  * If DHCPD service fails check `dhcpd.conf` file
  * Dont forget to allow service in Firewall

**Group Policy:**

Group Policy Lab is found here > [Group Policy Lab](https://docs.google.com/document/d/1x9crY4B8ykKc1JTd3JYN8G-cKPt9YJsb_GH1wrTxhoo/edit#heading=h.qg0tbd3bytvz)
