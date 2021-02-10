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

The lab begins by configuring rw01. Set the adapter to the proper connection (WAN). Change the hostname to rw01-tao. rw01 uses Debian. Therefore:

`adduser tao` makes a new user

`usermod -aG sudo tao` gives them admin

`hostnamectl set-hostname rw01-tao` sets the hostname

Then, reboot via `reboot` to make sure all of the settings are permanent.