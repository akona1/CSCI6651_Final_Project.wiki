# Architecture

![Diagram 1](https://github.com/akona1/CSCI6651_Final_Project/blob/master/Diagram1.png)

Our solution consists of the following programs:

|   Host   | Program Name    | Function                                                    |
|:---------|----------------:|:------------------------------------------------------------|
| HoneyPot | `get_ips.sh`    | Fetches denials out of Firewalld log; creates input file    |
| HoneyPot | `update_db.py`  | Reads input file and loads contents into SQLite DB          |
| HoneyPot | `server.py`     | Fields socket connections from client and transfers DB file |
| Client   | `update_fw.py`  | Reads DB/creates and applies iptables deny rules            |
| Client   | `client.py`     | Fetches latest SQLite DB from HoneyPot                      |

## Program Details

Our HoneyPot is a Linux host configured to listen only for inbound ssh connections from a handful of administrator IP addresses. Otherwise, it accepts no inbound connections. All connection attempts aside from admin ssh connections are denied and logged to /var/log/messages.

A denial has the following format in the system log:

```Nov 26 01:22:40 luigi kernel: FINAL_REJECT: IN=eth0 OUT= MAC=76:db:31:2d:76:4c:cc:e1:7f:a8:1b:f0:08:00 SRC=114.36.208.71 DST=67.205.131.5 LEN=52 TOS=0x00 PREC=0x00 TTL=112 ID=16169 DF PROTO=TCP SPT=55955 DPT=445 WINDOW=8192 RES=0x00 SYN URGP=0```

We are interested in the Month, Day, Time, and source IP address of the rejected connection.

A shell script on the HoneyPot called [get_ips.sh](https://github.com/raliw1/CSCI-6651/blob/master/get_ips.sh) runs out of cron every hour and parses `/var/log/messages`. It creates the text file `/tmp/hostile_ips.txt` which contains the date/time/IP address of the attacking hosts.

The parsed text file will look like this (note the file is sorted by IP address):

```Nov 10 01:56:50 99.250.42.68
Nov 12 12:59:15 99.41.195.129
Oct 23 01:29:58 99.44.189.175
Nov 9 21:09:15 99.47.103.198
...
```
Also note that the shell script removes duplicate IP's.

This input file is then loaded into a SQLite database via the Python program [update_db.py](https://github.com/raliw1/CSCI-6651/blob/master/update_db.py) . The database is stored in the file `/var/tmp/ip.db` and contains a single TABLE called Hostile. This TABLE holds the Month/Day/Time/IP .

```$ sqlite3 /var/tmp/ip.db 
SQLite version 3.7.17 2013-05-20 00:56:22
Enter ".help" for instructions
Enter SQL statements terminated with a ";"
sqlite> .tables
Hostile
sqlite> .schema
CREATE TABLE Hostile (mon text, day text, time text, ip text, UNIQUE(ip));
sqlite> 
```
The decision to use a database instead of a flat text file was to give us flexibility on the client side. i.e., some clients might only want to block IP's seen in the wild over the last 30 days.


Next: [HoneyPot Configuration](https://github.com/akona1/CSCI6651_Final_Project/wiki/HoneyPot-Configuration)