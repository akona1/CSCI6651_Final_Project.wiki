* We started off doing a wireless project using a Raspberry Pi 3 so lost a bit of time going down that road.
* For the dynamic firewall, we wanted to use real firewall denials which required us to spend a fair amount of time standing up a legit HoneyPot. We actually started out with (3) HoneyPots - one in AWS, one in Azure and the one in Digital Ocean. We pared it down to a single HoneyPot but it would have been interesting to compare the data.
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
which generates the `/etc/firewalld/zones/public.xml` file and then reloads it. This redlined the CPU for hours without ever returning. The Firewalls mailing list said XML files more than 25k lines would fail. We verified that...
* Finally we discovered `ipset` which did the trick. It effectively uses a single iptables rule.
* So we did get a get bogged down coding failed solutions but we believe that is a realistic scenario. Something we will all run into in the workforce. The goal is to fail fast, move on without getting too bogged down.
