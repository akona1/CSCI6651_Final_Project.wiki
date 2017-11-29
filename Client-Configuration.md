We installed and enabled Firewalld on the client hosts the same as the HoneyPot.

Then we installed our Python program `client.py`. This program pulls the latest `ip.db` from the HoneyPot. We run this out of cron once an hour and stores the db at `/var/tmp/ip.db` .

We then execute the program `update_fw.py`. This program opens the database and for each IP listed executes:
```
ipset add blacklist IPADDR
```

We had two previous versions of the fw_update.py program that used different methods to update Firewalld. Both proved to be ineffective when we reached more than 20k IP's to deny. The ipset feature of Firewalld appears to work rapidly and effectively.

Next: [ipset notes](https://github.com/akona1/CSCI6651_Final_Project/wiki/ipset)
