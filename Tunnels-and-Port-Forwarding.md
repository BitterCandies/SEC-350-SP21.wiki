### WEB01

We start by changing WEB01's index.html. We do this by going to /etc/httpd/conf.d/welcome.conf in vi. It'll say that we can disable the initial welcome page by commenting out all of the lines below. Do that. Then, go to /var/www/html/ and create index.html. I put
```
<html>
<body>
<p> web01-tao </p>
</body>
</html>
```
as my index.html. If we `sudo systemctl restart httpd` and re-open the browser, it should give us the new index.html.

### FW01

Now we create a new port forwarding NAT rule.
```
# set nat destination rule 10 description "Port Forwarding HTTP from WAN to Web01"
# set nat destination rule 10 destination port 80
# set nat destination rule 10 inbound-interface eth0
# set nat destination rule 10 protocol tcp
# set nat destination rule 10 translation address 172.16.50.3
# commit
# save
```
This should allow us to browse web01 using the firewall IP, which in my case is `10.0.17.146`. Then, we'll use the champlain viewportal's PuTTY to SSH to the sec350 linux server. Notice that we use Port 2222, and IP 192.168.4.32, but when we do ifconfig in the console, it comes up as 10.0.17.3. This is the WAN server, and we can get web01 through that by using .146. 

On the PuTTY, we create a new save session called SEC350-SSH-TUNNEL. In Connection > SSH > Tunnels, we make sure the source port is 8080, and that it's on Dynamic Auto mode. We add that, and then go back to session and click save. So then we login to the jumpbox simply by pressing open on the loaded SEC350-SSh-TUNNEL session. Firefox was easier to configure, so in 'options' then 'network settings', we could select Manual Proxy Configuration. We simply set SOCKS Host to localhost, and the port to 8080. That should let us get to 10.0.17.146 simply from the firefox browser on the viewportal, instead of through the jumpbox. Be sure to disable the proxy settings on firefox, and then close jumpbox and be sure that you can connect to the internet again.