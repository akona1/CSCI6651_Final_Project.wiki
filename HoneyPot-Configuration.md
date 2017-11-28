The HoneyPot is a vanilla CentOS 7 installation installed on a [Digital Ocean Droplet](https://www.digitalocean.com/products/compute/). Any customizations performed are listed below.

## Updated the operating system
Use yum to apply all patches to CentOS:
```
# yum update
```

## Created user accounts
Use the Linux command useradd to create our user accounts:
```
# useradd -d /home/rra -c "Ricardo Aliwalas" -m rra
# useradd -d /home/avinash -c "Avinash Konatala" -m avinash
```

## Allow both users to sudo
Add both users to the wheel group 
```
$ grep wheel /etc/group
wheel:x:10:avinash,rra
```
 And uncomment the following in /etc/sudoers (edit via /sbin/visudo) 
```
%wheel	ALL=(ALL)	ALL
```

## Installed ssh public keys
```
$ mkdir /home/avinash/.ssh
$ touch /home/avinash/.ssh/authorized_keys

$ mkdir /home/rra/.ssh
$ touch/home/rra/.ssh/authorized_keys
```
Installed the public keys into ~/.ssh/authorized_keys 

## Lock down access to ~/.ssh/authorized_keys
```
$ chmod 700 /home/rra/.ssh
$ chmod 700 /home/avinash/.ssh

$ chmod 600 /home/rra/.ssh/authorized_keys
$ chmod 600 /home/avinash/.ssh/authorized_keys
```

## Disabled root login and password auth
In /etc/sshd/sshd_config :
```
PermitRootLogin no
PasswordAuthentication no
```
## Change default ssh port
For some security by obscurity, we changed the default ssh TCP port:
In /etc/ssh/sshd_config, we changed
```
Port 22
```
to
```
Port 45678
```
## Configure ssh for each user
Since we only allow ssh key auth, we installed our ssh public keys on the honeypot. Public keys are installed in ~/.ssh/authorized_keys

```
$ cat /home/avinash/.ssh/authorized_keys 
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCXlYljY4eKMqh2hFGzHFXhYmPAMq8YAy31tX29MIg9+YlqYZRT04oAoklSTiCZ855PRkBa3i9JqtL/nQbwazxpjnjJm+dVd+5eLsToqkGxT4MJdIvZ+i9e+Al4mSbDEjRC8ewSOiFjdwncbOEuv6EdEB5KJrrptqnd9LfJc++j+DCPEFSeWlFIo7mDrxT9rCVobFH8zgs/GULS3x0dtdwSV7NM27zggCw63j7hYvyT1ID21hhIvh4qb/wyZXSiw0b7TWDewZU43ZdSTp+cQBvvJ9NdcQnRqiDk1QHaajb0XH7XzIVKCgkGsXfYVc0wERLtp/Vwr2QCwwJOwA+jooZ7 avinash@host
```

Note the permissions on the directory and ssh files:
```
$ ls -ld /home/avinash/.ssh
drwx------. 2 avinash avinash 29 Oct  9 03:30 /home/avinash/.ssh

[jba@ip-172-31-30-231 ~]$ ls -l /home/avinash/.ssh/authorized_keys
-rw-------. 1 avinash avinash 393 Oct  9 03:30 authorized_keys
```
Note that both files are owned by avinash and cannot be read or modified by anyone else. The same process was repeated for user rra. To enable the changes we made to sshd, we need to restart sshd: 
```
$ sudo systemctl restart sshd
```
## Installed Python3
We did this on the HoneyPot and for the clients.
```
$ sudo yum -y groupinstall development
$ sudo yum -y install https://centos7.iuscommunity.org/ius-release.rpm
$ sudo yum -y install python36u
$ sudo yum -y install python36u-pip
$ sudo yum -y install python36u-devel
```

Next: [Firewalld Configuration](https://github.com/akona1/CSCI6651_Final_Project/wiki/Firewalld-Configuration)
