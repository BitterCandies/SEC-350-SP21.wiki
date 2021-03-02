The focus of this lab is to move Log01 to MGMT.

### WKS01

This lab begins by configuring WKS01, a basic Windows 10 workstation. I changed the hostname to wks01-tao and created an admin account tao-adm via settings. The IP is 172.16.150.50, and the Netmask is 255.255.255.0. The gateway and DNS are 172.16.150.2. Allow it to be discoverable by other networks.

### FW01

We're adding a nat source rule 15 for the LAN, similar to the DMZ one. This also adds the dns forwarding for the LAN. Add this in the 'conf':
```
# set nat source rule 15 description "NAT FROM LAN to WAN"
# set nat source rule 15 outbound-interface eth0
# set nat source rule 15 source address 172.16.150.0/24
# set nat source rule 15 translation address masquerade
# set service dns forwarding listen-address 172.16.150.2
# set service dns forwarding allow-from 172.16.150.0/24
# commit
# save
```

### FW-MGMT

Boot up the FW-MGMT and make sure Net Adapter 1 is on LAN and 2 is on MGMT. This one also uses VyOS. In 'conf':

```
# set interfaces ethernet eth0 address 172.16.150.3/24
# set interfaces ethernet eth0 description TAO-LAN
# set interfaces ethernet eth1 address 172.16.200.2/28
# set interfaces ethernet eth1 description TAO-MGMT
# set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
# set system name-server 172.16.150.2
# commit
# save
```

That will add the proper ips, netmasks, default gateway, and the dns.

### LOG01

Now we're moving Log01 to the MGMT subnet. The ip is 172.16.200.10/28, Gateway and dns being .200.2 (the FW-MGMT).

### FW-MGMT

To let Log01 have its access to everything else back (it can just ping FW-MGMT), we have to make rules for it. In 'conf':
```
# set nat source rule 10 description "NAT FROM MGMT TO LAN"
# set nat source rule 10 outbound-interface eth0
# set nat source rule 10 source address 172.16.200.0/28
# set nat source rule 10 translation address masquerade
# set service dns forwarding allow-from 172.16.200.0/28
# set service dns forwarding listen-address 172.16.200.2
# set system host-name fw-mgmt-tao
# commit
# save
```

