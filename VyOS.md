VyOS uses a configuration 'conf' mode. It also can use tab to auto-fill or suggest the next part of a command.

### DO NOT FORGET TO `COMMIT` AND `SAVE` CHANGES

`# set system host-name {hostname}` will set your hostname.

`# delete interfaces ethernet {eth0} address dhcp` will remove dhcp configuration from an interface.
```
# set interfaces ethernet {eth0} address {ip/netmask}
# set interfaces ethernet {eth0} description {description}
```
These commands will set your ip, and it's highly advisable that you set a description as well. If you exit 'conf' mode, you can use `show interfaces` to list them nicely.