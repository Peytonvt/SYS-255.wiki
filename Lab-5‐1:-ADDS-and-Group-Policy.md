
***
Lab 5-1: ADDS and Group Policy
In todays lab we worked on our Active Directory service as well as editing and changing some Group Policys

***
# Configuration / Steps:
## OUI Setup:
* Create a new OUI titled "SYS255"
* within "SYS255", create 3 directories titled:
  -"Accounts","Computers", and "Groups"
* Drag WKS01-Peyton into new "Computers" directory
* Within `SYS255\Groups OU` add a "global security group" called custom-desktop including Alice & Bob
## Group Policy Manager:
* Head to Group Policy Manager
  -Create a new group called `sys255-desktop`
* Add custom-desktop group into the Security Filter
* Remove `Authenticated Users`
* Add Domain Computers
* Head to Delegation tab > Advanced > Uncheck "Apply Group Policy" select Deny
## Changing Policies:
* Within the Group Policy Management Editor head to `User Config > Admin Temp > Desktop
* Find the "Remove Recycle Bin icon from Desktop"
* Enable it by clicking on it and selecting Enable
