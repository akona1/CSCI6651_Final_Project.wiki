On the HoneyPot, we configured Firewalld to deny and log all connections (except inbound ssh from our own IP's).

## Install Firewalld
```
$ sudo yum install firewalld
```

## Set zone to Public
Set zone to public by adding the following to `/etc/sysconfig/network-scripts/ifcfg-eth0`:
```
ZONE=public
```
Verify active zone:
```
$ sudo firewall-cmd --get-active-zones
```
Next: [Client Configuration](https://github.com/akona1/CSCI6651_Final_Project/wiki/Client-Configuration)
## Remove unneeded rules
Remove dhcpv6-client rule since we do not need it: 
```
$ sudo firewall-cmd --zone=public --list-services 
$ sudo firewall-cmd --zone=public --remove-service=dhcpv6-client
$ sudo firewall-cmd --zone=public --list-services 
```

## Allow ssh to port 45678
Since we are running sshd on TCP port 45678, allow my cable modem and also the UNH network to access the HoneyPot: 
```
$ sudo firewall-cmd --permanent --zone=public --add-rich-rule 'rule family="ipv4" source address="73.4.70.15/32" port port="45678" protocol="tcp" accept'
$ sudo firewall-cmd --permanent --zone=public --add-rich-rule 'rule family="ipv4" source address="198.254.26.0/23" port port="45678" protocol="tcp" accept'
```

## Save Firewalld changes
```
$ sudo firewall-cmd --runtime-to-permanent
```

## Public zone
The file /etc/firewalld/zones/public.xml should look like this now: 
```
# cat /etc/firewalld/zones/public.xml
<?xml version="1.0" encoding="utf-8"?>
<zone>
  <short>Public</short>
  <description>PUBLIC ZONE</description>
  <interface name="eth0"/>
  <service name="ssh"/>
  <service name="http"/>
  <forward-port to-port="2222" protocol="tcp" port="22"/>
  <rule family="ipv4">
    <source address="73.4.70.15/32"/>
    <port protocol="tcp" port="45678"/>
    <accept/>
  <rule family="ipv4">
    <source address="198.254.26.0/23"/>
    <port protocol="tcp" port="45678"/>
    <accept/>
  </rule>
</zone>
```

## Turn on logging
Make firewalld log to syslog by putting the following in '/etc/sysconfig/firewalld' : 
```
FIREWALLD_ARGS=--debug=10
```

 Also add to '/etc/firewalld/firewalld.conf' :
```
LogDenied=all
```

## Restart/Reload Firewalld
```
$ sudo systemctl restart firewalld
```

## Denying an IP on the fly
We initially used the following method for blocking an IP address using Firewalld:
```
# firewall-cmd --zone=drop --add-source=IPADDR/32
```
We ended up using ipset instead of this method as it was much more robust. This method is detailed on the [IPSet](https://github.com/akona1/CSCI6651_Final_Project/wiki/ipset) page.

Next: [Client Configuration](https://github.com/akona1/CSCI6651_Final_Project/wiki/Client-Configuration)