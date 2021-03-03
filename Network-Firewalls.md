### Pre-requisites

We have to make sure we can do the following before the lab:
* rw01 can ping web01 and browse to web01
* web01 can ping wks01
* web01 can ping log01
* log01 can ping wks01 and web01

### FW01

First is to create the zone-policy zones. It's important to think of these zones and the following firewall zone-policies as one-way things. For example, LAN to WAN is one, and then WAN to LAN is an entirely separate one. In 'conf':

```
# set zone-policy zone WAN interface eth0
# set zone-policy zone DMZ interface eth1
# set zone-policy zone LAN interface eth2
# commit
# save
```

As soon as that is finished, the only working thing should be:
* log01 ping to wks01

After that, we'll focus on the WAN and DMZ firewalls.

```
# set firewall name WAN-to-DMZ default-action drop
# set firewall name WAN-to-DMZ enable-default-log
# set firewall name DMZ-to-WAN default-action drop
# set firewall name DMZ-to-WAN enable-default-log
# set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ
# set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN
# commit
# save
```
It's extremely important that the capital letters are correct in the firewall names, and in  the zone policy zone names (such as dMZ vs DMZ). It will think of them as different if they have different capital letters.

These firewall rules can be tested via using rw01 to 'wget' web01, which will fail, and the firewall rule should end up in the logs. OUTSIDE of 'conf', `tail /var/log/messages` should list it (iirc, this had a problem which resulted in me using `cat /var/log/messages`).

Next, we shall allow everything from WAN (in this case, rw01), to connect to web01's http page.
```
# set firewall name WAN-to-DMZ rule 10 action accept
# set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
# set firewall name WAN-to-DMZ rule 10 destination port 80
# set firewall name WAN-to-DMZ rule 10 protocol tcp
# set firewall name WAN-to-DMZ rule 10 description "Allow WAN Access to Web01 HTTP"
# commit
# save
```

Attempting to connect again should still fail because packets from web01 can't get to WAN.

```
# set firewall name DMZ-to-WAN rule 1 action accept
# set firewall name DMZ-to-WAN rule 1 state established enable
# commit
# save
```

After that, we'll focus on rules between DMZ and LAN.

```
# set firewall name DMZ-to-LAN default-action drop
# set firewall name DMZ-to-LAN enable-default-log
# set firewall name LAN-to-DMZ default-action drop
# set firewall name LAN-to-DMZ enable-default-log
# set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
# set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
# commit
# save
```

These default rules will see that a `logger -t` message from web01 will still get dropped, even though fw01 doesn't necessarily know that MGMT is there still. So then we make a rule similar to web01's DMZ rule to allow the messages through.

```
# set firewall name DMZ-to-LAN rule 10 action accept
# set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
# set firewall name DMZ-to-LAN rule 10 destination port 514
# set firewall name DMZ-to-LAN rule 10 protocol udp
# set firewall name DMZ-to-LAN rule 10 description "Allow log messages from DMZ to Log01"
# commit
# save
```

It's shown in the fw01 log, when the message from web01 is dropped, that the `logger -t` messages user UDP and port 514, so that's why those are specified. After this rule, sending a `logger -t` message should work now.

#### LOG01

Checking for that message can use this cmd:

`sudo find /var/log/remote-syslog/web01-tao -iname "*testfw*" -exec cat {} \;`

These messages do not need a `state established enable` rule bc UDP only needs one-way connection. TCP handshake is what makes TCP require it.

### FW01

Back on fw01, now we work on LAN to DMZ again. We need to allow stuff to browse to web01.

```
# set firewall name LAN-to-DMZ rule 10 action accept
# set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
# set firewall name LAN-to-DMZ rule 10 destination port 80
# set firewall name LAN-to-DMZ rule 10 protocol tcp
# set firewall name LAN-to-DMZ rule 10 description "Allow LAN Access to Web01 HTTP"
# set firewall name DMZ-to-LAN rule 1 action accept
# set firewall name DMZ-to-LAN rule 1 state established enable
# commit
# save
```

This should do the same with web01 and LAN that we did with web01 and WAN. After this, it's the final side of the triangle - LAN and WAN. This one needs to be a lot more open.

```
# set firewall name LAN-to-WAN default-action drop
# set firewall name LAN-to-WAN enable-default-log
# set firewall name WAN-to-LAN default-action drop
# set firewall name WAN-to-LAN enable-default-log
# set zone-policy zone WAN from LAN firewall name LAN-to-WAN
# set zone-policy zone LAN from WAN firewall name WAN-to-LAN
# set firewall name LAN-to-WAN rule 1 action accept
# set firewall name WAN-to-LAN rule 1 action accept
# set firewall name WAN-to-LAN rule 1 state established enable
# commit
# save
```

### FW-MGMT

We'll hop on over to FW-MGMT to do the same type of stuff. First, wks01 should be able to ping log01 and browser to splunk on log01. After that, we get into the zones and firewalls.

```
# set zone-policy zone LAN interface eth0
# set zone-policy zone MGMT interface eth1
# set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN
# set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT
# set firewall name LAN-to-MGMT rule 10 action accept
# set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10
# set firewall name LAN-to-MGMT rule 10 destination port 514
# set firewall name LAN-to-MGMT rule 10 protocol udp
# set firewall name LAN-to-MGMT rule 10 description "Allow log messages from LAN to Log01"
# set firewall name LAN-to-MGMT rule 20 action accept
# set firewall name LAN-to-MGMT rule 20 destination address 172.16.200.10
# set firewall name LAN-to-MGMT rule 20 protocol icmp
# set firewall name LAN-to-MGMT rule 1 action accept
# set firewall name LAN-to-MGMT rule 1 state established enable
# commit
# save
```

Then we work on MGMT to LAN.

```
# set firewall name MGMT-to-LAN default-action drop
# set firewall name MGMT-to-LAN enable-default-log
# set firewall name MGMT-to-LAN rule 1 action accept
# commit
# save
```

That should allow us to do another 'logger -t', this time testing fw-mgmt's firewalls. And then, on mgmt01, we should be able to browser to web01 and ping google.com.

Setup is currently:
* fw01-tao
   * WAN/24 - 10.0.17.146
   * DMZ/29 - 172.16.50.2
   * LAN/24 - 172.16.150.2
   * vyos/Ch@mpl@1n!21
* web01-tao
   * DMZ/29 - 172.16.50.3
   * root/Ch@mpl@1n!21
* log01-tao
   * MGMT/28 - 172.16.200.10
   * root/Ch@mpl@1n!21
* rw01-tao
   * WAN/24 - 10.0.17.46
   * champuser/Ch@mpl@1n!21
* wks01-tao
   * LAN/24 - 172.16.150.50
   * tao/_usualpass_
* wks-linux-tao
   * LAN/24 - 172.16.150.51
* fw-mgmt-tao
   * LAN/24 - 172.16.150.3
      * vyos/Ch@mpl@1n!21
   * MGMT/28 - 172.16.200.2
* mgmt01-tao
   * sec350.local - 172.16.200.11
   * tao/_usualpass_
* ca_
   * 172.16.200.12
   * root/Ch@mpl@1n!21