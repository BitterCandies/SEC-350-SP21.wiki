The focus of this lab is to move Log01 to MGMT.

### WKS01

This lab begins by configuring WKS01, a basic Windows 10 workstation. I changed the hostname to wks01-tao and created an admin account tao-adm via settings. The IP is 172.16.150.50, and the Netmask is 255.255.255.0. The gateway and DNS are 172.16.150.2. Allow it to be discoverable by other networks.

### FW01

We're adding a nat source rule 15 for the LAN, similar to the DMZ one. Add this:

