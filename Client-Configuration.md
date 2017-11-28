We installed and enabled Firewalld on the client hosts the same as the HoneyPot.

Then we installed our Python program `client.py`. This program pulls the latest `ip.db` from the HoneyPot. We run this out of cron once an hour.

We then execute the program `fw_update3.py`. This program opens the database and for each IP listed executes:
```
ipset add blacklist IPADDR
```

We had two previous versions of the fw_update.py program that used different methods to update Firewalld. Both proved to be ineffective when we reached more than 20k IP's to deny. The ipset feature of Firewalld appears to work rapidly and effectively.

Next: [Operation](https://github.com/raliw1/CSCI-6651/wiki/Operation)
