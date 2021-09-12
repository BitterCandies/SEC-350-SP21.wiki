VyOS uses a configuration 'conf' mode. It also can use tab to auto-fill or suggest the next part of a command. *Note that everything in curly brackets {} are either placeholders or examples.

### DO NOT FORGET TO `COMMIT` AND `SAVE` CHANGES

`# set system host-name {hostname}` will set your hostname.

`# delete interfaces ethernet {eth0} address dhcp` will remove dhcp configuration from an interface.
```
# set interfaces ethernet {ex. eth0} address {ip/netmask}
# set interfaces ethernet {ex. eth0} description {description}
```
These commands will set your ip, and it's highly advisable that you set a description as well. If you exit 'conf' mode, you can use `show interfaces` to list them nicely. To set a default gateway and the DNS, use:
```
# set protocols static route 0.0.0.0/0 next-hop {ip}

# set system name-server {ip}
```
The default gateway command can also be used to set any static routes. Then you can also make NAT source rules and set DNS Forwarding by doing:
```
# set nat source rule {ex. 10} description {description}
# set nat source rule {10} outbound-interface {ex. eth0}
# set nat source rule {10} source address {ip/netmask}
# set nat source rule {10} translation address masquerade

# set service dns forwarding listen-address {ip}
# set service dns forwarding allow-from {ip/netmask}
```
It's highly useful to have a description for the nat source rules.

`# set system syslog host {ip} facility authpriv level info` this will allow the given ip to receive log messages from the main device.

`# set service ssh listen-address {ip}` and if the device has multiple set interfaces, this will tell ssh what interface to listen on.

As for setting the time-zone, the default is UTC. But the time zone can be set via:

`# set system time-zone {ex. America/New_York, UTC, etc.}`

To add a new admin user, put the following into 'conf' mode:
```
# set system login user {username}
# set system login user {same username} authentication plaintext-password {password}
```
Note: There are other options than just plaintext-password.

If an account on VyOS happens to receive a public key, this key needs to be loaded in on 'conf'. This can be done with:

`# loadkey {username} {path to key, ex. /home/tao/.ssh/id_rsa.pub}`

This should authorize the key. The /home/tao/.ssh/ should have id_rsa.pub, but also authorized_keys. 

### ZONE-POLICIES AND FIREWALLS

Firewalls and zone-policies work one-way only. Which means if there is your LAN network and WAN network, there is a firewall for traffic from LAN to WAN. AND a separate firewall for traffic from WAN to LAN. First, set the zone-policy zones to interfaces.
```
# set zone-policy zone {network name, ex. 'WAN'} interface {ex. eth0}
# set zone-policy zone {ex. LAN} interface {ex. eth0}
```
Then, you start setting up the firewalls. They can be set with settings like 'default-action drop', meaning that they will, by default, drop all packets going that direction. There is also 'enable-default-log' which will create log messages for all packets that the firewall catches. Then you must set the zones and give them respective firewalls.
```
# set firewall name {ex. WAN-to-LAN} default-action drop
# set firewall name {ex. LAN-to-WAN} enable-default-log

# set zone-policy zone LAN from WAN firewall name WAN-to-LAN
# set zone-policy zone WAN from LAN firewall name LAN-to-WAN
```
Capital letters are extremely important in regards to interface and firewall names. LAn is different from LAN.

Similar to the nat source rules, the firewall rules can have rule numbers. For example, a firewall rule that allows HTTP.
```
# set firewall name {ex. WAN-to-LAN} rule {ex. 10} action accept
# set firewall name {WAN-to-LAN} rule {10} destination address {ip}
# set firewall name {WAN-to-LAN} rule {10} destination port 80
# set firewall name {WAN-to-LAN} rule {10} protocol tcp
# set firewall name {WAN-to-LAN} rule {10} description {description}
```
If LAN-to-WAN has 'default-action drop', then for TCP we'll want to enable packets for established connections to pass.
```
# set firewall name {ex. LAN-to-WAN} rule {ex. 1} action accept
# set firewall name {LAN-to-WAN} rule {1} state established enable
```

### [VRRP](https://docs.vyos.io/en/latest/configuration/highavailability/index.html) (Virtual Router Redundancy Protocol)
This command requires the interface, vrid, and virtual address.
```
# set high-availability vrrp group {group name} vrid {vrid #}
# set high-availability vrrp group {group name} interface {interface}
# set high-availability vrrp group {group name} virtual-address {ip/netmask}
```
The VRID should be the same across devices, and it's a good idea to make the group name the same too (not sure if that will actually affect the way they interact). Since the point of it is redundancy, the virtual address should be the same across the respective devices too. When this redundancy is set up, there is one more thing you can set to make sure a specific device is prioritized first over the backup device.
```
# set high-availability vrrp group {group name} priority {#1-255}
```
The priority number should be anywhere from 1 to 255. The higher the number, the higher the priority. In order to check the status of the vrrp's, you can do:
```
# run show vrrp
```
This should list the vrrp groups, their interfaces, vrids, and their state. Their state is whether that specific device (that the command is run on) is the 'MASTER'. Devices with less priority or not currently being prioritized will be in state 'BACKUP'. 
