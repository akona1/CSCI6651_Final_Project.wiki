ipset is a newish feature for Firewalld (released in v0.4). We tried using conventional block rules in iptables but these did not scale well beyond 20,000 or so rules. We had no issues once ipset was in place.

ipset allows you to assign many IP or MAC addresses to a single rule. So instead of having a block rule for each hostile IP, we have a single rule that utilizes an ipset that we add addresses to.

To enable the feature, we create an IPv4 ipset called `blacklist`, with initial hash size of 4096 and a 1-month timeout. We kept the 1-month timeout even though our IP database had ~2 months worth of denied addresses. 
```
# ipset create blacklist hash:ip family inet hashsize 4096 timeout 4294967
```

Tell Firewalld to block this list (actually drops the pkts from the hostile IP w/o logging:
```
# firewall-cmd --permanent --direct --add-rule ipv4 filter INPUT 0 -m set --match-set blacklist src -j DROP
# firewall-cmd --reload
```

To add an IP to the blacklist: 
```
# ipset add blacklist 192.168.56.104
```
The program `update_fw.py` runs via cronjob on the client. It fetches IP's from `/var/tmp/ip.db`, crafts the ipset command above for each IP and executes the command.

To verify that the ipset blacklist is referenced on the running ruleset:
```
# iptables -L -n -v | grep blacklist
    0     0 DROP       all  --  *      *       0.0.0.0/0            0.0.0.0/0            match-set blacklist src
```

Verified via tcpdump - incoming pkts are blocked w/o logging. In this case, no ICMP-reply is sent qne that no corresponding SYN-ACK is sent. The connections are simply ignored. Also, they are not logged to /var/log/messages either as this would consume resources on the client.

Note that in this example, we are running server.py on 192.168.56.109 and added 192.168.56.104 to the blacklist:
```
# tcpdump -n -i enp0s8 not port 22
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on enp0s8, link-type EN10MB (Ethernet), capture size 262144 bytes
14:24:08.051185 IP 192.168.56.104 > 192.168.56.109: ICMP echo request, id 1645, seq 1, length 64
14:24:09.051643 IP 192.168.56.104 > 192.168.56.109: ICMP echo request, id 1645, seq 2, length 64
14:24:10.051710 IP 192.168.56.104 > 192.168.56.109: ICMP echo request, id 1645, seq 3, length 64
14:24:11.051406 IP 192.168.56.104 > 192.168.56.109: ICMP echo request, id 1645, seq 4, length 64
...
14:25:28.389307 IP 192.168.56.104.34478 > 192.168.56.109.http: Flags [S], seq 260257384, win 29200, options [mss 1460,sackOK,TS val 77964800 ecr 0,nop,wscale 7], length 0
14:25:29.392272 IP 192.168.56.104.34478 > 192.168.56.109.http: Flags [S], seq 260257384, win 29200, options [mss 1460,sackOK,TS val 77965804 ecr 0,nop,wscale 7], length 0
14:25:31.396232 IP 192.168.56.104.34478 > 192.168.56.109.http: Flags [S], seq 260257384, win 29200, options [mss 1460,sackOK,TS val 77967808 ecr 0,nop,wscale 7], length 0
```

Note that all of the ipset rules were created programatically by fw_update3.py . We discovered ipset [here](https://forum.linode.com/viewtopic.php?t=13634&p=70521). Documentation is located at [[http://www.firewalld.org/documentation/ipset/]].

Next: [Operation](https://github.com/akona1/CSCI6651_Final_Project/wiki/Operation)