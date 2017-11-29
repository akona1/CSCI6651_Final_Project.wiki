* We started off doing a wireless project using a Raspberry Pi 3 so lost a bit of time going down that road. We prototyped a device advertised an SSID, let users connect to it, then forwarded the connections on to the intended destination. Essentially a man-in-the-middle device. It worked and was fun but we we're not confident on creating a Python project around that. For one, we were forwarding to an SSID that required no auth so making that work on say the UNH campus could have been a challenge...
* We ended up doing the dynamic firewall. We wanted to use real firewall denials which required us to spend a fair amount of time standing up a legit HoneyPot. We actually started out with (3) HoneyPots - one in AWS, one in Azure and the one in Digital Ocean. We pared it down to a single HoneyPot but it would have been interesting to compare the data.
* We did get bogged down looking for an efficient method of dynamically adding the denial rules on the clients. Initially we had something like the following which used the firewall-cmd wrapper to add the denial rule.
```
# read entries in db
db = sqlite3.connect(mydb)
c = db.execute('select ip from Hostile')
for row in c:
    ip = c.fetchone()
    
    chk = "iptables -L -n | grep " + ip[0]
    chk2 = chk + " > /dev/null 2>&1"
    addrule = "firewall-cmd --zone=drop --add-source=" + ip[0] + "/32"
    addrule2 = addrule + " > /dev/null 2>&1"

    ret = os.system(chk2)
    if ret != 0:
        os.system(addrule2)
```
This fell apart when trying to add >20k denial rules. It took more than one second per IP to add.
* We then tried something like
```
# open new drop.xml file ('w' deletes existing file)
f = open('/usr/local/sbin/drop.xml', 'w')
f.write("<?xml version=\"1.0\" encoding=\"utf-8\"?>\n")
f.write("<zone target=\"DROP\">\n")
f.write("  <short>Drop</short>\n")
f.write("  <description>DROP ZONE</description>\n")

# read entries in db
db = sqlite3.connect(mydb)
c = db.execute('select ip from Hostile')
for row in c:
    ip = c.fetchone()
    rule = "  <source address=\"" + ip[0] + "/32\"/>\n"
    f.write(rule)

f.write("</zone>\n")
f.close()

os.system("cp -f /usr/local/sbin/drop.xml /etc/firewalld/zones")
os.system("systemctl reload firewalld")
```
which generates the `/etc/firewalld/zones/public.xml` file and then reloads it. This redlined the client's CPU for hours without ever returning. The Firewalld mailing list said XML files more than 25k lines would fail. We verified that...
* Finally we discovered `ipset` which did the trick. It effectively uses a single iptables rule which is far less expensive resource-wise. Starting with zero deny rules, it takes about 1 minute to load more than 62k IP's:
```
fwclient# time /usr/local/sbin/fw_update3.py

real	1m4.982s
user	0m22.965s
sys	0m29.620s
```

* So we did get a get bogged down coding failed solutions but quickly moved on to try other solutions.
* Ideally we would have liked to run `client.py` on a second VM on the internet but we verified by running the `client.py` and `update_fw.py` on VirtualBox VM's. A CentOS7 VM using 1gb/1cpu was easily able to load 27k IP's into the blacklist ipset. We added internal IP's and verified the blocks. Overall, the solution turned out successful and clients can easily be tuned in terms of how often they update and also when the IP's expire.
