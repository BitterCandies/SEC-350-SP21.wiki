This will follow the Routing and DMZ Lab.
The initial setup is as follows:
* fw01-tao
   * WAN/24 - 10.0.17.146
   * DMZ/29 - 172.16.50.2
   * LAN/24 - 172.16.50.2
   * vyos/Ch@mpl@1n!21
* web01-tao
   * DMZ/29 - 172.16.50.3
   * root/Ch@mpl@1n!21
* log01-tao
   * DMZ/29 - 172.16.50.5
   * root/Ch@mpl@1n!21
* rw01-tao
   * WAN/24 - 10.0.17.46
   * champuser/Ch@mpl@1n!21
* wks01-tao _the following is not yet prepared_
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
* ca
   * 172.16.200.12
   * root/Ch@mpl@1n!21

### RW01

The lab begins by configuring rw01. Set the adapter to the proper connection (WAN). Change the hostname to rw01-tao. rw01 uses Debian. Therefore:

`adduser tao` makes a new user

`usermod -aG sudo tao` gives them admin

`hostnamectl set-hostname rw01-tao` sets the hostname

Then, reboot via `reboot` to make sure all of the settings are permanent. Default Gateway and DNS are 10.0.17.2. Once these are set, rw01 should be able to connect to Champlain.edu's website.

### FW01

Now, on fw01, set the adapters to WAN, DMZ, and add a new device, select network adapter, and set that adapter to LAN. This firewall uses VyOS. Once you login with the default, you can use `conf` to enter configuration mode. Do this to set the system hostname via 

`set system host-name fw01-tao`. 

Then, commit the change and save it (kinda like Gitbash with the Commit/Push).

In configuration mode, check the interfaces via `show interfaces`. If eth0 has DHCP, delete the configuration for it.

`delete interfaces ethernet eth0 address dhcp`

Set the eth0 address as needed.

`set interfaces ethernet eth0 address 10.0.17.146/24`

`set interfaces ethernet eth0 description SEC350-WAN` *Set descriptions for yourself, you'll appreciate it.

`set interfaces ethernet eth1 address 172.16.50.2/29`

`set interfaces ethernet eth1 description TAO-DMZ`

`set interfaces ethernet eth2 address 172.16.150.2/24`

`set interfaces ethernet eth2 description TAO-LAN`

`commit`, `save`. Exit, and then `show interfaces`. Everything should be filled in properly, except for 127.0.0.1/8.

Then for WAN we set default gateway and DNS. `conf`:

`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`

`set system name-server 10.0.17.2`

`commit`, `save`. This should let you reach the interweb.

### WEB01

Net Adapter should be DMZ. Linux has nmtui. Set it to manual IPv4 Configuration and give it 172.16.50.3/29, with Gateway and DNS as 172.16.50.2. Automatically connect. Set hostname to web01-tao. Make a new admin user.

`useradd tao`

`passwd tao` _enter the password_

`usermod -aG wheel tao`

Now logout and login to make sure you can use the new user and that the hostname was configured properly.

### Back to FW01

Now we set the NAT and DNS Forwarding for FW01. `conf`:

`set nat source rule 10 description "NAT FROM DMZ to WAN"

`set nat source rule 10 outbound-interface eth0`

`set nat source rule 10 source address 172.16.50.0/29`

`set nat source rule 10 translation address masquerade`

`commit`, `save`. To check, use `show nat source rule 10` and it should give you all of the details you've just entered. *_At this point you should be able to ping 8.8.8.8, but not google.com_

Back to `conf` if you didn't exit:

`set service dns forwarding listen-address 172.16.50.2`

`set service dns forwarding allow-from 172.16.50.0/29`

`commit`, `save`. Now you should be able to ping google.com

### LOG01

On Log01, set it to DMZ and give it 172.16.50.5. Set the hostname and create a sudo-user like with web01.

### WEB01

Install httpd if it's not already there, or make sure that it is active and enabled. Add 80 and 443 tcp to the firewall.

`firewall-cmd --add-port 80/tcp --permanent`

`firewall-cmd --add-port 443/tcp --permanent`

`firewall-cmd --reload`

Then check `firewall-cmd --list-all` to make sure they're properly there.

### RW01

Go back to rw01 and now change the setting to route to fw01's WAN. Go to the wired connection settings and click on routes. Then add a route. Address 172.16.50.0 Netmask 255.255.255.248 Gateway 10.0.17.146. Disconnect and reconnect. Then go to 172.16.50.3 on the web browser and it should give you web01's apache test page.

### LOG01

Like with the 80/443 tcp ports on web01, add 514/udp and 514/tcp on log01's firewall-cmd. Then, edit the /etc/rsyslog.conf. It's a mild edit, you uncomment 4 lines.

`$ModLoad imudp`

`$UDPServerRun 514`

`$ModLoad imtcp`

`$InputTCPServerRun 514`

Check to make sure this was done correctly by using `sudo netstat -tupan | grep 514`

### WEB01

Create the file /etc/rsyslog.d/sec350.conf with a single line on it:

`user.notice @172.16.50.5`

The user is the syslog facility, the notice is the syslog priority. @ refers to UDP, @@ would refer to TCP. And of course, the ip of log01. Restart rsyslog `systemctl restart rsyslog`.

On Log01 use `tail -f /var/log/messages` which will load the new log messages in real time. Then on Web01:

`logger -t test TESTFROMWEB01TOLOG01`

If all of this has been successful, you shuld be able to ssh login from rw01 to web01, and then from that session to log01.