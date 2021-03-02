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

### FW01

So on here now we gotta add a new static route, this time directing packets to MGMT through the FW-MGMT LAN IP (aka .150.3). In conf:

```
# set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
# commit
# save
```

### WEB01 and FW01

These both need to reconfigure their logs to send their logs to Log01's new ip. Delete the remote-syslog in log01 to make it clear that there will be new logs in it. 

#### WEB01

In /etc/rsyslog.d/sec350.conf:
```
user.notice @172.16.200.10
authpriv.* @172.16.200.10
```

and then restart rsyslog.

#### FW01

In 'conf':
```
# delete system syslog host 172.16.50.5
# set system syslog host 172.16.200.10 facility authpriv level info
# commit
# save
```

#### FW-MGMT

In 'conf':
```
# set system syslog host 172.16.200.10 facility authpriv level info
# commit
# save
```

### MGMT

Start up and configure MGMT01 (on net adapter MGMT). Hostname, mgmt01-tao, make an admin account called tao-adm. Set IP, 172.16.200.11. Netmask 255.255.255.240. Gateway & DNS, 172.16.200.2.