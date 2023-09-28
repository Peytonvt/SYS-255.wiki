
***
Lab 5-2: Securing SSH
In todays lab we worked on disabling root user SSH login into DHCP01, this is a security practice, as we do not want people removing into root. We also identified the reasoning behind root user ids.

***

# Config / Steps:
## Disabling SSH Root Login
* In order to do this we need to head to the directory `/etc/ssh/sshd_config`
* Using a text editor edit the `PermitRootLogin` option
* replace `Yes` with `No`
* This will disable root ssh access.
## Importance:
* The importance of doing this is too not allow a potential attack to ssh and try to guess the root users password. 
## Completion:
Overall this lab went well and I had no issues figuring anything out.