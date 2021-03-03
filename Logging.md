This Lab is specifically about storing logs, and specifically working with splunk.

### LOG01

Start by re-commenting the lines in /etc/rsyslog.conf

```
#$ModLoad imudp
#$UDPServerRun 514
#$ModLoad imtcp
#$InputTCPServerRun 514
```

Copy the following into a new file; /etc/rsyslog.d/03-sec350.conf
```
module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"

string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
     action(type="omfile" dynaFile="DynFile")
}
```

Restart rsyslog on log01 and use `logger -t` on web01 to test that the log is correct.

**You can also get the file using wget and by using `wget http://10.0.17.3/sec350/03-sec350.conf` make sure the file goes into /etc/rsyslog.d and if it does not work, check the SELinux context. Use `ls -Z 03-sec350.conf` and make sure it's identified as a system object like `listen.conf` is. This can then be fixed by using `sudo chcon --reference=listen.conf 03-sec350.conf`. Re-check the 03-sec350.conf context. If it's correct, it should begin logging properly.**

Check the directory structure of /var/log and make sure /remote-syslog/ is in /log. Inside of /remote-syslog should be /web01-tao/*.log _there should be at least 1 log file_.

### WEB01

On web01, edit the /etc/rsyslog.d/sec350.conf file and add a line

`authpriv.* @172.16.50.5`

Then restart rsyslog. Go to rw01 and ssh into web01. Purposefully fail the password and then get in. This will show up in the log.

### FW01

In `conf`:

`set system syslog host 172.16.50.5 facility authpriv level info`

`commit`, `save`. Exit and login again. Fail the password at least once and then get in. Fw01 should show up in log01's /remote-syslog.

### LOG01

`yum install tree`

This will make it easier to see the log files in /remote-syslog. Now download Splunk.

```
wget -c http://10.0.17.3/sec350/splunk-8.0.5.rpm

rpm -ivh splunk-8.0.5.rpm

cd /opt/splunk/bin

./splunk start --accept-license
```

It'll ask you to set an admin login and password.

`./splunk enable boot-start`

Add 8000/tcp to the firewall.

`firewall-cmd --add-port 8000/tcp --permanent`

`firewall-cmd --reload`

### RW01

Go to http://172.16.50.5:8000. Select settings > data inputs > files and directories > new local file and directory. Enter /var/log/remote-syslog under file or directory. Choose `select` and find `linux_messages_syslog` in the drop-down menu. Choose Segment in path and then put in `4`. As in the 4th segment of the path.

/var/log/remote-syslog/**hostname** would be the fourth segment.

In the find bar (top right), put in `index="remote-syslog"`. It says `Last 24 Hours` but in case any of the devices don't have the proper time synchronized, put `All Time` to see all of the log files.

### FW01

In `conf`:

```
set service ssh listen-address 10.0.17.146
commit
save
```

### LOG ENTRIES

Use Champlain Viewportal. Open Putty and put in 192.168.4.32. Use port 2222. Login with the cyber.local login. Then ssh vyos@10.0.17.146. Fail a couple times and then get in and ssh tao@172.16.50.3. Use `logger -t` to make a new log entry. Check splunk on rw01 for log entries. fw01's time may not be synchronized correctly. It either needs to rely on an NTP server, or add a time-zone manually with:

`set system time-zone America/New_York`