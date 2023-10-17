
***
Lab 6-1: Server Core & Remote Admin Tools
In this lab, we learned how to setup a Windows 2019 Server Core machine to act as a file server. We also connected FS01 to AD02 using RSAT and File Services

***
## Config:
### FS01 Requirements:
* hostname = FS01-firstname
* Domain = yourdomain.local ([FQDN](https://en.wikipedia.org/wiki/Fully_qualified_domain_name) = fs01-firstname.yourdomain.local)
* IP = 10.0.5.8
* Gateway & DNS IP’s
* Join the server to your AD domain, after new OS is configured as previous OS’s
* Connect to new server from ad02 using RSAT and add the File Services Role
* Create a security group
### SConfig:
* Config the Networking to match Comp Name, Domain, IP info, etc
* Connect to AD domain
### Setup File Server Resource Manager:
* Inside AD02 install FSRM
## Progress:
Overall this lab went really, well I had no issues and I didn't take me much time. 