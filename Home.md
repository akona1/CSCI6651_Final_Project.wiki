# Project: Dynamic Firewall
## Overview/Motivation
There are many things you can do to properly harden a server that will be exposed to the internet. Among them:
* Keep your operating system up-to-date and patched
* Keep layered products like Apache, NGiNX, Tomcat, etc up-to-date and patched
* Disable root logins via ssh, use keys, disable password auth, limit remote access to certain IP's or networks
* Require users to use sudo to run privileged commands
* Configure system logging and log rotation to capture all events, ideally log to a remote server
* Disable all services except those necessary for the server to function
* Use a firewall and/or place the server on a DMZ
 
Despite following these and other steps, a public server is still vulnerable to attack. If you are running a public web server, for example, you must allow access to TCP ports 80 and 443 for HTTP and HTTPS. Any weakness in your web software can be exploited. Is there a way to minimize your exposure to known hostile parties?

Suppose you were to create a HoneyPot. A server that served no purpose and was not advertised in any way. No DNS entries to lead people there. Any traffic directed at this host was either by error or, more likely, by people or bots scanning the host for vulnerabilities. Running a HoneyPot and logging all connection attempts is an excellent way to harvest known hostile IP addresses.

Our goal is to create a database of known hostile IP addresses and distribute this "blacklist" to our clients. Potential clients include web servers looking to reduce their surface area of attack. The blacklist contains real IP's actively attacking hosts. In addition, our client program automatically drops connection attempts from blacklisted IP's.

In short, we programmatically create a real-time blacklist of hostile IP's which are automatically denied by clients. Our finished product could be categorized as a **Intrusion Prevention System.**

Next: [Architecture](https://github.com/akona1/CSCI6651_Final_Project/wiki/Architecture)


